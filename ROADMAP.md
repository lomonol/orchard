# Roadmap

Phases are milestones, not dates. A phase starts only when the one before it passes its exit gate. Design: [`docs/plan.md`](docs/plan.md). Reasons: [`docs/decisions.md`](docs/decisions.md).

| Phase | Name | Status |
| :- | :--- | :--- |
| 0 | Plan and design decisions | In progress |
| 1 | MVP: the governance loop | Not started |
| 2 | Real connectors and fuller sandbox | Not started |
| 3 | Teams: leads, meetings, multi-user | Not started |
| 4 | Self-improvement at scale | Not started |
| 5 | Release readiness | Not started |

## Phase 0: Plan and design decisions

- Product and system plan ([`docs/plan.md`](docs/plan.md)).
- Decision log ([`docs/decisions.md`](docs/decisions.md)).
- MVP scope, build order and exit gate ([`docs/mvp.md`](docs/mvp.md)).
- **Exit:** every open question in `docs/mvp.md` that blocks T1 is answered.

## Phase 1: MVP, the governance loop (v0.1)

A thin version of every part, run end to end on the Highland Roasters example with built-in demo connectors. Full detail: [`docs/mvp.md`](docs/mvp.md).

- Install, setup wizard, tool gateway, three demo connectors.
- Architect org chart and policy register.
- Sandbox with seeded data, role suites, promotion gate, scorecard.
- Boards, dispatcher, handoff router, limits, budgets, pause.
- Owner Approval with hash-bound payloads and the executor.
- Scoped hybrid search, append-only redacted traces.
- QA agent with owner approval on every proposal; role versions and rollback.
- **Exit:** the 14 exit-gate tests in `docs/mvp.md` pass in CI.

## Phase 2: Real connectors and fuller sandbox (v0.2)

- First real connectors: one e-commerce platform (orders, read), one email account (drafts and send), one payment or accounting system (money).
- Contract fixtures recorded from each real API; known mock differences listed on the scorecard.
- Simulation Theater: step-by-step replay with gateway decisions and state diffs.
- Per-tool, per-template loosening of `external_send` after a passing suite.
- **Exit:** the Highland Roasters suite passes against mocks built from the real connectors' fixtures, and one pilot install runs for two weeks with no gate bypass in its traces.

## Phase 3: Teams (v0.3)

- Department leads reviewing worker output.
- Bounded standups and the executive channel, with figures inserted from the database.
- Multiple users with roles (owner, manager, viewer).
- **Exit:** lead-review and meeting tests pass; meeting reports never contain a figure that differs from the database.

## Phase 4: Self-improvement at scale (v0.4)

- Scheduled QA runs.
- Opt-in automatic promotion for `skill_gap` and `knowledge_gap` fixes that pass the full suite. Policy and prompt changes stay owner-approved.
- Optional reranker, if retrieval tests show a gain.
- Automatic quarantine tuning from pilot data.
- **Exit:** on pilot data, no auto-promoted change ever fails a later safety test.

## Phase 5: Release readiness (v1.0)

- Licence file and offline licence keys with edition gating.
- One-line installer, upgrade and backup guides.
- Security architecture document and an outside security review.
- Interactive demo using the Highland Roasters sandbox.
- **Exit:** security review findings closed; install-to-first-promoted-agent works from the docs alone.
