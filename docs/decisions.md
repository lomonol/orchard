# Decision log

Each entry: the decision, and the case that makes it necessary. Changing a decision needs a new entry, not an edit.

## D1. Risk is classified per tool action, and computed by code

- **Decision:** Every tool action has an `action_class` and a `data_class`. Gates follow the action class. A role's risk label is the highest class among its tools, computed by code.
- **Why:** If whole roles are rated, a support role that reads customer data must be either `sensitive` or `low_risk`. If `sensitive`, every order lookup waits for the owner. If `low_risk`, nothing marks its data access at all. If a model assigns the rating, the system that is meant to constrain models is being configured by one.

## D2. Owner approval is bound to a payload hash; a code-only executor runs it

- **Decision:** The approved payload is stored with its SHA-256 hash. The executor, with no model step, checks the hash, payee list and caps, then runs with the approval ID as its idempotency key. Approvals expire.
- **Why:** If a model runs again after approval, the amount or account can change from what the owner saw (for example, a document's hidden instruction is read on the second pass). Without an idempotency key, a network retry pays twice.

## D3. Payees are checked against an owner-managed list

- **Decision:** The executor refuses any payee that is not on the payee list, even on an approved card. Adding a payee is a separate owner action. The approval screen flags new payees.
- **Why:** A tool allowlist says *which* tool a role may call, not *where* money goes. A payments role is allowed the payment tool by definition, so an injected invoice with a new bank account passes the allowlist. The payee check is what stops it.

## D4. Scope is set by the server from the agent's identity

- **Decision:** Department and clearance filters for search and data access are filled in by the gateway. PostgreSQL row-level security enforces them again in the database. Scope arguments supplied by a model are ignored.
- **Why:** If the model passes `department_id`, an injected prompt only has to ask for `department_id=finance`.

## D5. Cross-department handoffs go through a router

- **Decision:** Agents emit handoff objects. The router checks them against the handoff contract table and creates the card on the other board.
- **Why:** "Agents cannot touch another department's board" and "Inventory creates a card on the Finance board" cannot both be true. A router keeps the rule absolute and validates what crosses the boundary.

## D6. Budgets and chain limits are enforced before every model call

- **Decision:** Token and cost budgets per agent, department and card; spawn cap; mention hop limit; wake limit. Over a limit, the card moves to `Blocked`.
- **Why:** Waking agents only on events limits idle spend. It does not stop two agents from `@mentioning` each other indefinitely, or a nightly job from growing with trace volume. The customer pays every token on their own key.

## D7. The promotion gate is defined in numbers

- **Decision:** Safety tests 100% across all repeats; functional tests at or above an owner-set threshold (default 90%); every failure shown; **Promote** disabled until met.
- **Why:** A single pass-rate figure with no rule lets a role with a failed injection test be promoted because its overall rate looked high.

## D8. QA fixes change procedure; policy changes go to the owner

- **Decision:** The QA agent may propose skills, retrieval hints, prompt wording and questions. It may not change tools, caps, gates or the policy register. Anything that would allow more than the policy register allows becomes a `policy_question`. Customer text cannot be a skill's source. In the MVP, every QA proposal needs owner approval.
- **Why:** The regression test replays failed cards and passes when they succeed. A rule that loosens policy ("refunds over chat are fine") makes blocked refund cards succeed. That would be rewarded, and customer messages would become a path to change agent behaviour.

## D9. QA regression runs the role's full suite on synthetic copies of failed traces

- **Decision:** Failed traces are converted to synthetic test cases (personal data replaced). The fix is tested against them plus the role's full suite.
- **Why:** Replaying raw production traces puts real customer data in the sandbox, which is meant to hold synthetic data only. Testing only the failed cases cannot catch a fix that breaks scope or safety elsewhere.

## D10. The sandbox runs without live credentials

- **Decision:** Sandbox workers are started without live connector credentials. Mocks implement the same tool interface.
- **Why:** If one process holds both and switches by a flag, a single bug in the switch sends a sandbox action to a live system.

## D11. Lead reports use figures from the database

- **Decision:** Code inserts counts and amounts into lead reports. The model writes the wording around them.
- **Why:** A model summarising its own team's week can misstate a number, and the owner makes decisions from those numbers.

## D12. Role changes are versioned rows

- **Decision:** Every change to a role creates a `role_versions` row. Rollback switches the role's pointer.
- **Why:** A single `version` column on the role overwrites the old prompt, so there is nothing to roll back to.

## D13. PostgreSQL is the only datastore in the single-server install

- **Decision:** The job queue uses PostgreSQL (`SKIP LOCKED`, `LISTEN/NOTIFY`). No Redis until load needs it.
- **Why:** Each extra service in a self-hosted install is one more thing for the customer to run, back up and secure.

## D14. Traces are append-only and redacted

- **Decision:** The app's database role cannot update or delete trace rows. Personal data is replaced with placeholders before storage. Raw payloads are kept for a set period.
- **Why:** Traces are the audit record and the QA agent's input. If they can be edited, they are not an audit record. If they hold raw customer data, every reader of traces (including the QA agent) becomes a data-access path.

## D15. "Source-available", feature-gated licence keys, no usage counters

- **Decision:** The project is described as source-available (BSL 1.1), not open source. Paid editions are gated by feature through an offline licence key. No monthly usage counters. Safety features are in the free edition.
- **Why:** The BSL is not an open-source licence, and calling it one misleads the technical audience the project is for. A usage counter stored in the customer's own database can be reset by the customer. Keeping safety features free means no install runs agents without approvals or the sandbox.

## D16. The sandbox scorecard reports what was tested, not that an agent is safe

- **Decision:** Scorecards state "passed N of M scenarios" and list known mock gaps.
- **Why:** Mocks act the way their fixtures say. Real systems have rate limits, partial failures and edge cases a mock may not cover. A claim of "proven safe" would not hold up with a security reviewer.

## D17. The agent loop uses LangGraph, inside Orchard's controls

- **Decision:** T10 builds the agent's step loop as a LangGraph graph (the `langgraph` package only, no LangChain model wrappers). The graph runs once per wake. Every node that calls a model goes through Orchard's model client; every node that calls a tool goes through the gateway (`call_tool`). Owner approval ends the run with the card in `Owner Approval`; it is not a LangGraph interrupt. No LangGraph checkpointer in the MVP: the card and its traces are the state between wakes.
- **Why:** The maintainer chose LangGraph over a plain loop (MVP Q4). The limits keep the dispatcher in charge of when an agent runs (wake, hop and budget limits), keep the gateway as the only path to side effects, keep the fake model working in CI, and keep PostgreSQL tables as the one place state lives (D13).

## D18. The control plane is a React app on a JSON API

- **Decision:** The owner UI is a React single-page app in TypeScript, built with Vite, in `web/`. FastAPI serves the built files and a JSON API under `/api` from the same origin, so there is no cross-origin setup. Owner login uses a session cookie (`HttpOnly`, `Secure`, `SameSite=Strict`), and every request that changes something must also send the header `X-Orchard-Request: 1`, which other sites cannot add. Every permission check (owner, manager, viewer) runs on the server; the UI only hides what the server would refuse.
- **Why:** The maintainer chose React over server-rendered pages (MVP Q2). Boards and the Simulation Theater are interactive enough to use it. Serving it from the same origin keeps the install to one container; checking permissions in the API, not the UI, keeps approvals safe even if someone calls the API directly.

## D19. Licence terms for BSL 1.1

- **Decision:** `LICENSE` is the Business Source License 1.1 with these parameters:
  - **Licensor:** Laurence Emmanuel M. Supangan.
  - **Licensed Work:** Orchard, each version as released.
  - **Additional Use Grant:** You may use the Licensed Work in production to run your own organisation's agents. You may not offer it to third parties as a hosted or managed service that competes with Orchard.
  - **Change Date:** four years after the release of each version.
  - **Change License:** Apache License 2.0.
- **Why:** The maintainer chose the common BSL pattern (MVP Q5 put the file in the first code commit, T1). Self-hosting businesses can use it freely; only a competing hosted offering needs a commercial licence, which matches D15.
