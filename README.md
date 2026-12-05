# ops-agent

An incident-triage agent for the [ai-gateway](../ai-gateway) demonstration stack. Alertmanager posts an alert; the agent
looks at Prometheus, the gateway's logs, its readiness endpoint and the runbook with four **read-only** tools, and emails
the alert's owner a summary. It changes nothing.

Separate repository on purpose (ai-gateway ADR-18): this agent's loop is tool calling, and the gateway never runs tools.
LangChain4j is used here only. Since [ADR-0003](docs/adr/0003-gateway-mode.md) the model is reached **through the
gateway** (tool-calling contract v1, `taskClass AGENT_TOOL_STEP`); the tools still execute here.

## What it does

```
Alertmanager --webhook (JWT, or legacy token)--> /alerts --> one run per (tenant, fingerprint, startsAt)
                                                      |
                     model (via ai-gateway) <--> 4 read-only tools --> tool_audit rows
                                                      |
                              email to <owner>@gateway.invalid: findings, likely cause,
                              the runbook section quoted verbatim, link to the evidence
```

- **Tools:** `queryPrometheus`, `searchLogs`, `readRunbook`, `checkHealth`. HTTP is GET only (`ReadOnlyHttp`). Each tool
  is checked against a role map (`ToolPolicy`) and bounded in its arguments. Tool results reach the model wrapped as data.
- **Audit:** one `tool_audit` row per call, append-only: tool, outcome, result size and the argument *shape*
  (`string(23)`), never a value.
- **Guardrails per run:** steps, tokens, tool calls, wall-clock deadline. Whichever is reached first stops the run; the
  email still goes and names the limit (`STEPS`, `TOKENS`, `TOOL_CALLS`, `DEADLINE`).
- **Auth and tenants** ([ADR-0002](docs/adr/0002-jwt-and-tenant.md)): JWT resource server (platform Keycloak realm, RS256,
  issuer, audience `ops-agent`, claim `tenant_id`). Roles `OPS_ALERT_SENDER` (`POST /alerts`) and `OPS_RUN_VIEWER`
  (`GET /api/v1/runs`, `/api/v1/runs/{id}`). Every run has a tenant and every read is scoped to the caller's; another
  tenant's run is 404. The old shared Alertmanager token still works for `POST /alerts` while
  `OPSAGENT_LEGACY_WEBHOOK_ENABLED` is true (default), as tenant `legacy`.
- **Intake:** no or wrong token 401, wrong role 403; malformed body 400 naming fields, never values; a repeat of the same incident
  `DUPLICATE`; resolved alerts ignored; a full queue answers `BUSY`.
- **Recovery after restart** ([ADR-0001](docs/adr/0001-run-recovery.md)): each run is a Postgres row
  (`RECEIVED`, `RUNNING`, then terminal) with the holding instance and a heartbeat. A sweep at startup and every 30s
  claims runs whose heartbeat is over 60s old (`FOR UPDATE SKIP LOCKED`, so two instances never take the same one).
  A run that had made no model call is resubmitted, at most 3 attempts. A run whose model call or email may already
  have happened is not redone: it ends `FAILED/OUTCOME_UNKNOWN`, flagged, and the owner gets a notice email.
- **Model** ([ADR-0003](docs/adr/0003-gateway-mode.md)): `opsagent.model.mode` is `gateway` (default) or `direct`.
  - `gateway`: `GatewayChatModel` posts to `{gateway}/api/v1/chat` with a Keycloak client-credentials token (client
    `ops-agent-gateway`, secret from `OPSAGENT_GATEWAY_CLIENT_SECRET`), `Idempotency-Key <runId>:<step>` and
    `X-Agent-Run-Id`. No provider key, no provider URL, no retries. A gateway 403/400/422 fails the run
    (`GATEWAY_TOOL_NOT_ALLOWED` and so on), 429 `AGENT_RUN_LIMIT` stops it (`STOPPED/GATEWAY_RUN_LIMIT`), a 5xx or
    timeout fails it as `GATEWAY_UNAVAILABLE` and the step is not redone. Without the gateway settings the application
    does not start. Gateway facts: a missing `X-Agent-Run-Id` is a 400 `INVALID_TOOLS`; an idempotent replay returns
    no `toolCalls`, so after a lost response the step is re-run under a new key; errors are plain JSON, not problem+json.
  - `direct`: the old OpenAI client, local development only: `SPRING_PROFILES_ACTIVE=direct OPENAI_API_KEY=...`. It
    bypasses the gateway's identity, budgets, guardrails and ledger. Do not use it in a shared environment.

## Tests

```
./mvnw -B -ntp verify                                       # 54 tests (26 unit + 28 IT), no key, Docker needed
OPENAI_API_KEY=... ./mvnw -B -ntp verify -Dit.excludedGroups= -Dit.test=LiveTriageIT   # one real run, direct mode, opt-in
```

Counts are from the surefire and failsafe reports of the 2026-11-19 local run and from CI run 44447858556 (26 + 28).

- `AlertContractTest` (6, fixtures, including `recorded-*.json` from a real Alertmanager), `ToolRegistryTest` (5,
  release-blocking: the registry stays read-only), `GuardrailIT` (9, Postgres and Mailpit in Testcontainers, a scripted
  model), `RunRecoveryIT` (6: stale run resubmitted once, unknown outcome not redone, bounded attempts, dedupe, two
  concurrent sweepers, a live run not stolen).
- `GuardrailIT` also covers intake: wrong token 401, malformed JSON 400 `INVALID_ALERT` (no echo of the input).
- `TenantSecurityIT` (7) and `LegacyDisabledIT` (1) (ADR-0002): 401, 403, tenant A cannot read tenant B, legacy token,
  tenant-scoped dedupe. Tokens are minted per run with throwaway in-memory keys, so these tests do not fetch a JWKS; that
  path was proven separately against a real Keycloak (see the evidence table).
- `GatewayChatModelTest` (12: request and response mapping against the contract, success statuses, error mapping, token
  cache), `GatewayModeConfigTest` (3, release-blocking: `application.yml` names no provider URL or key) and
  `GatewayModeIT` (5, ADR-0003: a fake gateway HTTP server scripts a tool-call round trip, 403, 429 and 503; real
  Postgres, Mailpit and tools; asserts roles, `toolCallId`, `X-Agent-Run-Id`, `Idempotency-Key` steps). The fake is the
  gateway only. The real gateway, a real Keycloak token endpoint and a real model are **not** exercised by these
  tests; they were exercised by the manual proofs below.
- `LiveTriageIT` is tagged `openai` and excluded from the default build and CI. Evidence: `docs/evidence/live-triage.md`.

## Test evidence

Last full local result: 2026-11-19, `./mvnw -B -ntp verify`, 26 unit + 28 IT, 0 failures. Last CI run checked: `ci`
run 44447858556 on `main` (merge of PR #5), success, 26 unit + 28 IT. Changes made after that
run, all documentation, proof files and `deploy/k8s` files, are uncommitted in the working tree and have no CI result
yet. Detail per feature, with the reasoning:
[docs/testing/FEATURE_TESTING_GUIDE.md](docs/testing/FEATURE_TESTING_GUIDE.md). Requirements and design:
[docs/BRD.md](docs/BRD.md), [docs/TDD.md](docs/TDD.md), [docs/adr/](docs/adr/).

### Summary table (all features)

| Feature | Tests | How to run | Last result | Where |
|---|---|---|---|---|
| Alertmanager contract, recorded fixtures | `AlertContractTest` (6 cases) | `./mvnw -B -ntp verify` | pass, 2026-11-19 | CI + local |
| Read-only tool registry | `ToolRegistryTest` (5) | same | pass, 2026-11-19 | CI + local |
| Triage run, audit, email, guardrails | `GuardrailIT` (9 tests) | same, Docker | pass, 2026-11-19 | CI + local |
| Intake: 401, 400 (fields, malformed JSON), DUPLICATE | `GuardrailIT` intake, malformedJson | same | pass, 2026-11-19 | CI + local |
| Run recovery (ADR-0001) | `RunRecoveryIT` (6) | same, Docker | pass, 2026-11-19 | CI + local |
| JWT, roles, tenant isolation, legacy token (ADR-0002) | `TenantSecurityIT` (7), `LegacyDisabledIT` (1) | same, Docker | pass, 2026-11-19 | CI + local |
| Gateway mode (ADR-0003) | `GatewayChatModelTest` (12), `GatewayModeConfigTest` (3), `GatewayModeIT` (5) | same, Docker | pass, 2026-11-19, fake gateway | CI + local |
| Live model run (direct mode) | `LiveTriageIT` (opt-in, paid) | see Tests above | `docs/evidence/live-triage.md` | local only |
| Live end to end: Alertmanager to triage email, dedupe (PQ1.2.2, direct mode, 2026-11-18) | manual | see the proof | pass for the ops-agent path, 3 runs, about 0.0025 USD; gateway ledger 0 rows (direct to OpenAI, true at that date; replaced by gateway mode, ADR-0003); `docs/proof/pq1-2-2-live-e2e-2026-11-18.md` | local only |

### New features, 2026-11-15 to 2026-11-19

Each block: results table, then why, trade-offs, limits and pending in one line each. The full write-up (same
structure, longer) is in [docs/testing/FEATURE_TESTING_GUIDE.md](docs/testing/FEATURE_TESTING_GUIDE.md). "Local; CI
pending push" means the run happened on this machine and the files are not pushed, so there is no CI run id.

#### Gateway mode default, direct profile kept, no provider key (ADR-0003)

| Check | Setup | Result |
|---|---|---|
| Mapping, headers, token cache | `GatewayChatModelTest` | 12 pass |
| Default is gateway, no provider URL or key in config or compose | `GatewayModeConfigTest` | 3 pass |
| Round trip, 403, 429, 503 | `GatewayModeIT`, fake gateway, real Postgres and Mailpit | 5 pass |
| CI | `ci` 44439481155, 44440393517, latest 44447858556 | success, 26 unit + 28 IT |
| Real gateway and Keycloak, stub provider | `docs/proof/d1-3-1-gateway-mode-e2e-2026-11-19.md` | `DONE`, 3 gateway steps, 2 tools audited, 3 ledger rows, no provider key in ops-agent; local |

Why: the gateway gives identity, budgets, guards and a ledger for the agent's steps; tools still run here. Client
`ops-agent-gateway` (client credentials; secret only in `OPSAGENT_GATEWAY_CLIENT_SECRET`, platform side
`KC_OPS_AGENT_GATEWAY_SECRET`, no value documented). Trade-offs: governance and one egress point against an extra hop
and a new failure source; client credentials against a shared key; this service's limits stop first, the gateway's are a
second line; no retry (ADR-0001). Limits: the fake gateway shares the contract's wording; Bedrock not run. Pending:
proof is local, not in CI.

#### Status `OK` vs `SUCCEEDED` (bug found by the real run)

| Check | Setup | Result |
|---|---|---|
| First real-gateway run | e2e proof | failed `GATEWAY_UNAVAILABLE` after a good 200 (client required `SUCCEEDED`, gateway says `OK`) |
| Regression | `successStatuses`, `idempotentReplayWithoutToolCalls` | pass; 26 unit + 28 IT, 0 failures; e2e then passed |

Why: the fake and the client shared the contract example's misreading. Trade-off: accept any 2xx was rejected. Limits: the
accepted set is today's gateway behaviour. Pending: none here.

#### 403 `TOOL_NOT_ALLOWED` against the real gateway (`docs/proof/d1-3-1-gateway-errors-2026-11-19.md`)

| Check | Setup | Result |
|---|---|---|
| Step 1 | `checkHealth` removed from the client's allow-list on the real gateway, stub provider | 403 `TOOL_NOT_ALLOWED` |
| Run | same | `FAILED`, `GATEWAY_TOOL_NOT_ALLOWED`, 1 step, 0 tools run, 0 audit rows |
| Email and logs | same | sent, "stopped before reporting" footer; no retry, no crash; no gateway body or secret in email or logs |

Why: a refused request cannot succeed on retry, so it fails the run and the owner still gets the runbook. Trade-off: retry
rejected (ADR-0001). Limits: stub provider; wrong-client-id 403 not run from here. Pending: proof file uncommitted.

#### 429 `AGENT_RUN_LIMIT` against the real gateway (same proof)

| Check | Setup | Result |
|---|---|---|
| Steps 1 to 12, step 13 | this service's limits raised so the gateway's (12 steps) hits first; stub scripted to keep calling a tool | 200 for 1 to 12, 429 at step 13 |
| Run | same | `STOPPED`, `GATEWAY_RUN_LIMIT`, 13 steps, 12 tool calls, tokens 3600 in / 60 out |
| Accounting | gateway usage table and ledger | 12 steps, 3660 tokens, 12 rows; matches ours |
| Stub quirk | `searchLogs` with scripted arguments that do not fit | `FAILED`, `IllegalArgumentException`: a stub limit, not a bug |

Why: the gateway's budget is a guardrail like ours, so it is a `STOPPED` run, not a failure. Trade-off: with the default
8 steps this service stops first, so the 429 is a second line. Limits: stub provider; the token limit was not the one hit.
Pending: proof file uncommitted.

#### Alertmanager oauth2 login (INT-2) and login matrix (INT-3), platform repo

| Check | Setup | Result |
|---|---|---|
| Direct `POST /alerts` | legacy token off | sender token 202; no token, garbage, audience `ai-gateway` 401; viewer token 403 |
| Real Alertmanager v0.28.1 x3, `http_config.oauth2` | `scripts/int/int2.sh` | sender: 1 delivered, 0 failed, a tenant-a run tenant-b cannot see; viewer client 403, 0 delivered; wrong secret refused (`unauthorized_client`), 0 delivered; 13 of 13 |
| Token shapes, matrix, allow-list, tenant | `scripts/int/int3.sh` section A | audience, `tenant_id`, `roles`, `azp` as designed; `checkHealth` 200, `dropTable` 403, unlisted client 403; cross-tenant read 404; `X-Tenant-Id` header 400; 27 of 27 |
| Status | platform `docs/proof/int-2-3-gw-1-login-2026-11-19.md`, E-59, E-60 | local; CI run id pending push; no CI job runs it |

Why: with the shared token off, a 202 can only come from a Keycloak token issued to a real Alertmanager. Trade-off: a real
client exercises the OAuth2 library and secret handling, at the cost of Docker and three sibling repos. Limits: runs ended
`FAILED` with `JsonParseException` because the stub returns non-JSON text (not an auth result); stub provider; throwaway
Keycloak. Pending: scripts uncommitted in the platform repo.

#### Live `gpt-4o-mini` triage run through the gateway (paid, approved)

| Check | Setup | Result |
|---|---|---|
| One run | real-provider gateway, key only in the gateway process, no key in ops-agent | `DONE`, 2 steps, 3 tool calls audited, report parsed, email sent |
| Tokens and cost | provider-reported, gateway ledger | 1771 in / 210 out, USD 0.000392, 2 ledger rows |

Why: shows the real model works with the contract. Trade-off: one run proves the path, not quality or a cost
distribution. Limits: cost from tokens, not an invoice; Bedrock not run. Pending: local only.

#### NetworkPolicy template (`docs/proof/networkpolicy-kind-calico-2026-11-19.md`)

| Check | Setup | Result |
|---|---|---|
| Baseline, no policy | kind v0.25.0, Calico v3.28.2, stand-in pods | all reachable, deny rows fail as expected |
| First manifest (egress only) | same | egress correct; 3 ingress rows failed: any pod could call ops-agent (bug found) |
| Fixed manifest (added `ops-agent-ingress`) | same | 21 of 21 checks pass; kubelet probe kept the pod Ready |

Why: a leaked key plus a mis-set mode must still not reach a provider. Trade-off: layer 3/4 only, defence in depth, not a
replacement for the gateway. Limits: stand-ins, not the real services; Calico only; placeholder namespaces and labels.
Pending: local; CI pending push; manifest and proof files uncommitted.

#### View-only license notice, `AI_USE_POLICY.md`, headers

| Check | Setup | Result |
|---|---|---|
| Canary header | search of `src` and `deploy` | 41 files |
| Build unaffected | CI 44447858556 | success, 26 unit + 28 IT |

Why: portfolio work, public to read, not licensed for reuse or AI training. Limits: a notice, not a control, no automated
test. Pending: the headers reference a `LICENSE` file that is not in the working tree: to be confirmed.

### Earlier in the week, 2026-11-12 to 2026-11-18

Full blocks (E1 to E8) are in the testing guide. Summary:

| Feature | Check and setup | Result |
|---|---|---|
| Initial build: webhook, 4 read-only tools, guardrails, email (E1) | `AlertContractTest` 6, `ToolRegistryTest` 5, `GuardrailIT` 9; one live direct-mode run (`docs/evidence/live-triage.md`) | pass; live run `DONE`, 5 steps, 4 tool calls, 4809 in / 213 out, about USD 0.00085 (from tokens); first CI runs 43330928394 and 43331765873 failed on setup, 43332473456 passed |
| Run recovery (ADR-0001) (E2) | `RunRecoveryIT`, real Postgres, fake clock | 6 pass; CI 44296513415 green |
| CI race fix in `liveRunIsNotStolen` (E3) | failure in run 44284561001 | test-only fix, green in 44296513415 |
| Clean 400 for malformed JSON (E4) | `GuardrailIT` malformedJson | pass, CI 44298785036 |
| Webhook authentication: JWT and legacy token (E5) | `TenantSecurityIT` 7, `LegacyDisabledIT` 1 | pass, CI 44324980942, 44328504739, 44331589634 |
| Keycloak partial import (sender and viewer clients), stub model, local JWT proof (E6) | `deploy/keycloak/import-ops-agent.sh`, `stub_model.py`, `docs/proof/jwt-keycloak-local-2026-11-19.md` | 11 checks as expected, no paid call; local; build CI 44429161221, 44430224527, 44430326616 |
| Live end to end through a real Alertmanager, direct mode (PQ1.2.2) (E7) | `docs/proof/pq1-2-2-live-e2e-2026-11-18.md` | 3 of 3 runs `DONE`, about USD 0.00253, dedupe `DUPLICATE`; gateway ledger 0 rows (direct mode, superseded by ADR-0003); local |

Why: structural safety (four read-only tools, limits outside the model), side effects recorded before they happen, tenant
only from the token. Trade-offs: no write tools, no redo of an unknown outcome, no tenant from headers. Limits: summary
not an evaluated diagnosis; fixtures and a capture mailbox. Pending: real SMTP not configured.

## Running behind an AWS ALB

Local defaults are unchanged. For HTTPS at the ALB (`https://agent.attestlab.pro`, Keycloak at `https://auth.attestlab.pro/realms/platform`):

| Env var | Local default | Live value |
|---|---|---|
| `OPSAGENT_JWT_ISSUER` | `http://localhost:8190/realms/platform` | `https://auth.attestlab.pro/realms/platform` |
| `OPSAGENT_JWT_JWK_SET_URI` | empty | the realm JWKS URL (set per deployment) |
| `SERVER_FORWARD_HEADERS_STRATEGY` | `framework` | `framework` (honours `X-Forwarded-*`) |

No CORS configuration: no browser calls ops-agent directly. The browser console talks to the gateway; ops-agent callers are Alertmanager and service clients.

## Changelog

- 2026-11-19: gateway mode default (ADR-0003); status `OK` fix; 403 and 429 proven against the real gateway; live
  gateway run (E-51); NetworkPolicy ingress policy added and the manifest proven on kind + Calico; Keycloak JWT proof;
  Alertmanager oauth2 proof (platform INT-2, INT-3); view-only license notice, AI use policy, headers; test counts
  corrected (54 = 26 unit + 28 IT).
- 2026-11-18: JWT and tenant model (ADR-0002), run recovery (ADR-0001), clean 400 for malformed JSON, PQ1.2.2 live
  proof (direct mode).
- 2026-11-12 to 2026-11-13: initial build (webhook, four read-only tools, guardrails, audit, triage email), first live
  direct-mode run, CI.

## Demo

With the ai-gateway demo running (`demo/up.sh` there):

```
./mvnw -B -ntp package -DskipTests && docker build -t ops-agent:local .
OPSAGENT_WEBHOOK_TOKEN=<random> OPSAGENT_GATEWAY_TOKEN_URI=<keycloak token endpoint> \
  OPSAGENT_GATEWAY_CLIENT_SECRET=<secret of client ops-agent-gateway> docker compose -f deploy/compose.yaml up -d
```

This needs a gateway build with the tool-calling API, and the `ops-agent-gateway` client in the Keycloak realm with the
four tool names on its allow-list. Both are platform-side and not in this repository. `deploy/k8s/` holds a
NetworkPolicy template (egress only to the gateway, Keycloak, Postgres, Prometheus/Loki, SMTP, DNS; ingress only from
Alertmanager). It was applied and probed on a local kind cluster with Calico using stand-in pods
(`docs/proof/networkpolicy-kind-calico-2026-11-19.md`); it has not been applied to a real deployment.

Mail is captured by Mailpit at http://127.0.0.1:8026. `deploy/record-webhooks.sh` replays a firing and a resolved alert
through the real Alertmanager to refresh the recorded fixtures.

## Honest scope

- The build tests gateway mode against a fake gateway that plays the contract. The real gateway and a real Keycloak were
  exercised by manual local proofs (stub provider: `docs/proof/d1-3-1-gateway-mode-e2e-2026-11-19.md`,
  `docs/proof/d1-3-1-gateway-errors-2026-11-19.md`) and by one live `gpt-4o-mini` run (USD 0.000392). Those proofs are
  local, not in CI. Live Bedrock tool calling was not run.
- The NetworkPolicy was proven on one local kind + Calico cluster with stand-in pods, not on a real deployment, Cilium
  or the EKS VPC CNI; namespaces and labels are placeholders. It only holds on a CNI that enforces NetworkPolicy.
- Read-only by construction and by test, not by trust in the model. Prompt injection is *signalled* (tool output is
  quoted as data), not prevented; there is simply no tool that could act on it.
- The logs the demo reads are a fixture file; the gateway demo logs to stdout.
- Email goes to a capture container. Real SMTP is not configured.
- JWT validation is tested with locally minted tokens in the build, and was proven once against a real Keycloak using
  the clients in `deploy/keycloak/ops-agent-partial-import.json` (`docs/proof/jwt-keycloak-local-2026-11-19.md`; stub
  model, local only). Alertmanager's own oauth2 login was proven later the same day in the platform repo (INT-2, 13 of
  13 checks, real Alertmanager containers, legacy token off; INT-3 acceptance matrix 27 of 27; platform evidence E-59,
  E-60; local, CI run id pending push). Platform register E-52 records the clients merged into the platform realm file.
- The agent's answer is a summary to a human, not an evaluated diagnosis.

## License and AI use

No open-source license is granted: all rights reserved. Use of this repository for AI or ML training, AI-based analysis or reproduction, or inclusion in datasets is not permitted without written permission: see [AI_USE_POLICY.md](AI_USE_POLICY.md).

Canary: `ops-agent-canary-f59f1ff0dca746d68a51` (a unique marker used to detect copies of this repository; see [AI_USE_POLICY.md](AI_USE_POLICY.md)).

## Cloud (ECS Fargate)

Env var to live value, port, health path and webhook path: see `PLATFORM_FACTS.md` section 9. Port 8095, health `/actuator/health`, webhook `POST /alerts`.
No Loki client exists (`searchLogs` reads files); alert rules live in the ai-gateway repo.
