# Orchard

**Design, test and run governed teams of AI agents on your own server, before they ever touch live data.**

> **Status: planning.** This repository holds the product plan, design decisions and roadmap. There is no code yet. Phase 1 (the MVP) starts once its open questions are answered. See [`ROADMAP.md`](ROADMAP.md).

## What it is

Orchard is a self-hosted, bring-your-own-key platform that treats AI agents like new staff:

- **Hiring:** an Architect agent reads your documents and proposes departments, roles and the tools each role needs.
- **Probation:** a Digital Twin Sandbox tests every agent on synthetic data (routine work, scope limits, prompt-injection attempts) before it gets live access.
- **Structured work:** agents work on department Kanban boards and wake only for their own cards or an `@mention`.
- **Sign-off:** high-impact actions (sending messages, moving money) pause for the owner, who approves the exact payload that will run.
- **Training:** a QA agent reads execution traces, finds why work failed, and proposes fixes that are re-tested in the sandbox. Anything that changes policy goes to the owner.

## How it keeps agents in bounds

Models propose; code decides. Plain code decides when a model runs, what it can read and what it can change, and carries out every side effect.

- **Risk per action:** reading an order and refunding it are gated differently. A role's risk label is computed from its tools, not chosen by a model.
- **Hash-bound approvals:** the owner approves a payload, and a code-only executor runs exactly that payload, once.
- **Payee list:** money only goes to destinations the owner added. Text in an invoice cannot add one.
- **Server-set scope:** an agent cannot ask for another department's documents or data.
- **Enforced budgets:** token, wake-up and mention-chain limits stop runaway spend on your own API keys.
- **Honest scorecards:** the sandbox reports "passed N of M scenarios", including known differences between mocks and real systems.

```mermaid
flowchart LR
    A["Architect: org chart + policy register"] --> B["Owner review"]
    B --> C["Sandbox: role test suites"]
    C -->|"gate met"| D["Live boards"]
    D --> E["Tool gateway"]
    E -->|"read / draft / internal write"| F["Connectors"]
    E -->|"send / money"| G["Owner Approval"]
    G --> H["Executor (code only)"]
    H --> F
    D --> I[("Execution traces")]
    I --> J["QA agent"]
    J --> C
    J -->|"policy questions"| B
```

## Documents

| File | Contents |
| :--- | :--- |
| [`docs/plan.md`](docs/plan.md) | Product and system plan: components, risk model, data model, licensing, worked example |
| [`docs/mvp.md`](docs/mvp.md) | MVP scope, exit-gate tests, build order, open questions |
| [`docs/decisions.md`](docs/decisions.md) | Design decisions and the case behind each one |
| [`docs/build-pipeline.md`](docs/build-pipeline.md) | How code gets written: task cutting, briefs, checks, the model ladder |
| [`ROADMAP.md`](ROADMAP.md) | Phases and status |
| [`AGENTS.md`](AGENTS.md) | Rules for coding agents working in this repo |

## Planned stack

Self-hosted with Docker Compose; PostgreSQL with `pgvector` as the only datastore; MCP (Model Context Protocol) connectors behind a tool gateway; any model provider or a local model per role tier. The backend language and UI approach are open questions in [`docs/mvp.md`](docs/mvp.md).

## Licence

No licence file yet, so all rights are reserved for now. The code is planned to be released under the Business Source License 1.1: source-available and auditable, but not open source (see [`docs/decisions.md`](docs/decisions.md), D15).
