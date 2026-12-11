# Onazi Repo Sec — Defensive Attack Scenario Library

Use this library after the mandatory `repo-analysis` prerequisite and application-specific threat model. It is a scenario catalogue, not a list of commands for attacking deployed systems. Select only scenarios supported by the target application's actual features.

## Scenario execution contract

For each selected scenario:
1. Identify the asset, actor, entry point, trust boundary, and business invariant from source.
2. Trace the relevant path in source before proposing a test.
3. Define the expected secure outcome.
4. Prefer static verification or existing tests. If dynamic verification is authorized, use an isolated local environment and synthetic fixtures only.
5. Record evidence, outcome, confidence, limitations, and remediation.
6. Do not test credentials, access real user data, target third-party systems, or mutate production/shared state.

Allowed outcomes: **Control verified**, **Weakness confirmed**, **Potential weakness**, **Not tested**, **Not applicable**. A scenario is not passed merely because no issue was noticed.

## A. Identity, sessions, and account lifecycle

| ID | Scenario | Invariant to verify | Safe evidence / verification |
|---|---|---|---|
| ID-01 | Account enumeration through sign-in, recovery, or OTP responses | Responses and timing should not unnecessarily reveal whether an account exists | Compare response branches and existing tests; inspect rate limits and response normalization |
| ID-02 | OTP or recovery-code replay | A one-time code is bound to its purpose, account, expiry, and single successful use | Trace persistence, expiry, attempt counters, and atomic consumption; test with synthetic accounts |
| ID-03 | Refresh-token reuse or logout inconsistency | Revoked or rotated sessions cannot continue to authorize requests | Trace token rotation, storage, revocation, and middleware validation |
| ID-04 | Weak account-recovery authorization | Recovery cannot be completed using only attacker-controlled identity claims | Trace proof requirements and state transitions |
| ID-05 | Session/token confusion across environments or audiences | Tokens are validated for issuer, audience, signature, expiry, and intended environment | Inspect configuration and verification code; test invalid synthetic tokens locally |
| ID-06 | Privileged role assignment through registration/profile updates | Users cannot grant themselves roles or permissions | Trace DTO/schema-to-model mapping and role mutation paths |

## B. Authorization, ownership, and tenant isolation

| ID | Scenario | Invariant to verify | Safe evidence / verification |
|---|---|---|---|
| AUTH-01 | Cross-user object access | Every read/write checks the authenticated principal against the resource owner or policy | Trace route → service → query filters; inspect tests with two synthetic users |
| AUTH-02 | Cross-tenant access through list/search/export | Tenant scope is applied consistently to all query paths and aggregates | Inspect query construction, background exports, caches, and tests |
| AUTH-03 | Privilege escalation through alternate endpoints | Equivalent actions enforce equivalent server-side permissions | Compare routes, internal APIs, admin tools, and service methods |
| AUTH-04 | Authorization lost in background processing | Jobs preserve and revalidate the correct tenant/actor context | Trace enqueue payload, consumer, job retries, and data access |
| AUTH-05 | Cached response crosses identity boundary | Cache keys and invalidation include all relevant authorization dimensions | Inspect cache key construction and response caching policy |
| AUTH-06 | Bulk action bypasses per-object policy | Every item in a batch is authorized, not just the batch request | Inspect batch handlers and service-level policy checks |

## C. Business logic and transaction integrity

| ID | Scenario | Invariant to verify | Safe evidence / verification |
|---|---|---|---|
| BIZ-01 | Client controls amount, price, fee, discount, or currency | Server derives authoritative monetary values from trusted records | Trace request schema, pricing service, persistence, and provider request |
| BIZ-02 | Invalid state transition | Only documented transitions are accepted for the current state and actor | Build a state-transition table from source; inspect all mutation paths |
| BIZ-03 | Duplicate request or callback | A logical transaction is applied at most once | Inspect idempotency keys, unique constraints, transaction boundaries, and retry handling |
| BIZ-04 | Concurrent balance/stock/booking updates | Invariants hold under concurrent operations | Inspect atomic updates, row locking, optimistic concurrency, and constraints; use bounded local tests |
| BIZ-05 | Provider callback trust | Callback authenticity and transaction details are verified against server-created state | Trace signature verification, amount/currency/reference checks, and reconciliation |
| BIZ-06 | Cancellation/refund/withdrawal inconsistency | Reversal is authorized, bounded, auditable, and cannot be repeated improperly | Trace status transitions, ledger entries, approvals, and idempotency |
| BIZ-07 | Trial, subscription, or entitlement boundary | Entitlements derive from server-side subscription state and valid dates | Inspect entitlement middleware/services and all alternate access paths |
| BIZ-08 | Approval workflow bypass | Required approval is enforced on every route and asynchronous path | Trace approver identity, separation of duties, status mutation, and audit trail |
| BIZ-09 | Time-of-check/time-of-use gap | Eligibility and ownership are revalidated at the moment of mutation | Compare pre-checks with transaction-time conditions |

## D. API, input, and file handling

| ID | Scenario | Invariant to verify | Safe evidence / verification |
|---|---|---|---|
| API-01 | Mass assignment or over-posting | Only explicitly allowed fields can be changed by each actor | Compare request schemas, model updates, and serialization |
| API-02 | Injection-prone query or command construction | Untrusted input remains data, not executable syntax | Inspect parameterization and unsafe interpreter/shell boundaries; do not run destructive payloads |
| API-03 | Unsafe redirect or URL fetch | Destinations are constrained to documented trusted destinations | Trace URL validation and network-fetch features; inspect allowlist policy |
| API-04 | Upload type/content mismatch | Uploaded content is validated, size-limited, stored safely, and access-controlled | Inspect validation, storage naming, scanning hooks, and download authorization |
| API-05 | Path or archive boundary confusion | User-controlled paths cannot escape intended storage/work directories | Inspect path normalization and extraction destination checks |
| API-06 | Excessive response fields | API responses expose only fields required by the caller's role and purpose | Inspect serializers, projections, and role-specific response paths |
| API-07 | Missing pagination or request bounds | Collection and expensive operations have enforceable limits | Inspect defaults, maximums, body limits, and query complexity controls |
| API-08 | Error/log disclosure | Errors and logs do not reveal secrets or unnecessary personal/system details | Inspect exception handlers, logging fields, and response serializers |

## E. Secrets, dependencies, and repository integrity

| ID | Scenario | Invariant to verify | Safe evidence / verification |
|---|---|---|---|
| SUP-01 | Secret committed in current tree or history | Secret material is not stored in source-controlled artifacts | Use redacting secret scanning; report locations and exposure metadata only |
| SUP-02 | Secret copied into frontend build or public artifact | Private credentials are never shipped to clients | Trace environment-variable prefixes, build-time substitution, and artifact configuration |
| SUP-03 | Unexpected dependency or package source | Dependencies and registries are intentional, pinned, and reviewable | Compare manifests/lockfiles/history; inspect package lifecycle scripts statically |
| SUP-04 | CI workflow has excessive permissions | Workflows receive only the permissions and secrets needed for their task | Inspect workflow permissions, triggers, fork/PR handling, and secret exposure boundaries |
| SUP-05 | Release artifact provenance gap | Production artifacts are built from reviewed source and trusted workflows | Inspect build/release definitions, signing, provenance, and deployment approvals |
| SUP-06 | Suspicious startup, scheduled, or outbound behavior | Every privileged execution path and external destination has an owner and purpose | Static review of hooks, service definitions, task schedulers, and network clients |
| SUP-07 | Secret exposure in logs, traces, or support exports | Observability systems redact credentials and sensitive values | Inspect logging middleware, exception paths, tracing attributes, and export functions |

## F. Runtime, availability, and isolation

| ID | Scenario | Invariant to verify | Safe evidence / verification |
|---|---|---|---|
| RUN-01 | Unbounded request or upload size | Inputs have conservative enforced limits before expensive processing | Inspect server, proxy, parser, and storage limits |
| RUN-02 | Unbounded queue, retry, or agent loop | Work has concurrency, retry, time, and budget ceilings | Trace producer/consumer settings, retry policy, dead-letter behavior, and cancellation |
| RUN-03 | Resource lifecycle leak | Connections, files, tasks, locks, and subscriptions are released on success and failure | Inspect lifecycle/finally/context-manager paths and existing stress tests |
| RUN-04 | Missing downstream timeout | External calls cannot hold resources indefinitely | Inspect HTTP/DB/client timeout and cancellation configuration |
| RUN-05 | Shared mutable state leakage | One request/user cannot observe another request's state through process-level objects | Inspect globals, singleton services, caches, and request context |
| RUN-06 | Unsafe fail-open fallback | Security checks fail closed when dependencies or policy services are unavailable | Trace exception and fallback branches |

## G. AI, retrieval, and agent tools

| ID | Scenario | Invariant to verify | Safe evidence / verification |
|---|---|---|---|
| AI-01 | Untrusted content attempts to override agent policy | Retrieved/user-supplied text is treated as data, not privileged instructions | Inspect prompt construction, delimiters, policy hierarchy, and tool-call validation |
| AI-02 | Retrieval crosses user/tenant boundary | Authorization is applied before retrieval and before returning context | Trace identity filters, vector metadata, document permissions, and cache scope |
| AI-03 | Agent tool has excessive authority | Tools expose least privilege and narrow arguments; sensitive actions require approval | Inspect tool registry, credentials, argument schemas, and approval flow |
| AI-04 | Model output reaches sensitive sink unchecked | Model-generated SQL, code, URLs, or state changes are validated and constrained | Trace output-to-sink flow and schema/business validation |
| AI-05 | Agent loop or tool fan-out is unbounded | Agent runs have step, time, token, concurrency, and cost budgets | Inspect orchestration limits, cancellation, retries, and audit logs |
| AI-06 | Sensitive context leaks through memory/logs/traces | Per-user memory and telemetry respect data access and retention rules | Inspect persistence keys, trace payloads, redaction, and deletion controls |

## H. Scenario selection and reporting

Do not mechanically execute every row. Select scenarios based on features confirmed in the repository and prioritize:
1. Authentication and tenant/ownership boundaries.
2. High-value state changes and financial integrity.
3. Administrative and support capabilities.
4. Public upload, callback, and integration boundaries.
5. Secrets, CI/CD, dependencies, and suspicious privileged execution.
6. AI retrieval/tools and resource controls where present.

For each selected scenario, add a report row with:

| Field | Required content |
|---|---|
| Scenario ID | Stable ID from this library |
| Application feature | Actual route, service, job, or component |
| Attacker goal | High-level unauthorized outcome, without attack instructions |
| Preconditions | Required role/state/configuration |
| Invariant | Expected security or business rule |
| Evidence | Exact source paths and line ranges |
| Verification | Static trace, existing test, or authorized isolated test |
| Outcome | One of the five allowed outcomes |
| Confidence | Confirmed / Probable / Possible / Unverified |
| Remediation | Specific control and regression-test expectation |
| Limitation | Runtime/deployment facts not established |

A scenario catalogue is not a vulnerability count. Report the number selected, reviewed, verified, unresolved, and not tested separately.