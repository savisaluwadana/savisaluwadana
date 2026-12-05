# Savi Saluwadana

**Software engineer exploring systems architecture, platform engineering and reliable agentic AI.**

I build and study software from the application layer to the infrastructure that runs it. My current focus is on Go backends, PostgreSQL, Kubernetes, distributed systems and agent runtimes that remain predictable when things fail.

[Portfolio](https://savisaluwadana.github.io/) · [Architecture](https://savisaluwadana.github.io/engineering/) · [Engineering Lab](https://savisaluwadana.github.io/lab/) · [Writing](https://savisaluwadana.github.io/insights/) · [LinkedIn](https://www.linkedin.com/in/savi-saluwadana-3911331b2/)

## Architecture principles

| Principle | What it means in practice |
| :--- | :--- |
| Boundaries before microservices | Start with cohesive domain modules. Extract services when independent ownership, scaling or failure isolation justifies the cost. |
| Correctness before convenience | Make invariants explicit. Use transactions, constraints and idempotency to protect state under retries and concurrency. |
| Authority belongs to the application | Enforce tenant isolation and permissions at the domain boundary. Agent tools use the same authorized interfaces as other clients. |
| Durable execution over fragile orchestration | Persist workflow state, design for recovery, separate proposals from side effects and require approval for consequential actions. |
| Abstraction without opacity | Build paved roads for developers while preserving observability, ownership, failure signals and escape hatches. |
| Evidence over assumptions | Use reproducible tests, traces and measured experiments. Distinguish implemented behavior from proposals and simulated outcomes. |

## Interactive Engineering Lab

[![Explore the Engineering Lab — three interactive models for retries, concurrency and authorization](assets/engineering-lab.svg)](https://savisaluwadana.github.io/lab/)

Explore the behavior of a system, not just its architecture diagram. Change the inputs, compare unsafe and protected designs, and inspect the execution traces.

| Experiment | Explore |
| :--- | :--- |
| [Idempotent retries](https://savisaluwadana.github.io/lab/#retries) | How duplicate deliveries cause duplicate side effects, and how deduplication changes the outcome. |
| [Concurrent reservations](https://savisaluwadana.github.io/lab/#reservations) | Why check-then-write can oversell capacity, and how serialized decisions preserve the invariant. |
| [Agent authorization](https://savisaluwadana.github.io/lab/#permissions) | How tenant context, application roles and human approval constrain agent actions. |

These are deterministic teaching models, not production benchmarks. [Inspect the models and tests](https://github.com/savisaluwadana/savisaluwadana.github.io/tree/main/lab).

## Latest engineering notes

| Article | Updated |
| :--- | :--- |
| [AI Agent Harness Architecture: Beyond the Model](https://savisaluwadana.github.io/insights/ai-agent-harness-architecture/) | Nov 28, 2026 |
| [The Bounded Agent Loop: Plan, Act, Observe, Stop](https://savisaluwadana.github.io/insights/bounded-agent-loop/) | Nov 28, 2026 |
| [Evaluating AI Agents: Outcomes, Traces and Safety](https://savisaluwadana.github.io/insights/agent-evaluation-observability/) | Nov 28, 2026 |
| [Offline-First Sync: Queues, Conflicts and Recovery](https://savisaluwadana.github.io/insights/offline-first-sync/) | Nov 24, 2026 |
| [Concurrent Booking: Prevent Overselling with Transactions](https://savisaluwadana.github.io/insights/concurrent-booking/) | Nov 24, 2026 |

[All engineering notes](https://savisaluwadana.github.io/insights/) · [Medium](https://medium.com/@savisaluwadana) · [DEV Community](https://dev.to/savi_saluwadana) · [Atom feed](https://savisaluwadana.github.io/feed.xml)

## Selected systems and open source

- [Saelior](https://savisaluwadana.github.io/projects/saelior/) — an agentic business platform in development, exploring controlled execution, workflows and human oversight.
- [EventMesh](https://savisaluwadana.github.io/projects/eventmesh/) — a local event platform pilot exploring Go-backed workflows and transaction-aware booking.
- [OpenChoreo](https://github.com/openchoreo/openchoreo) — a CNCF Sandbox internal developer platform; I have contributed to the project and written about its architecture.

[Explore the project directory](https://savisaluwadana.github.io/products/) · [Public source and design notes](https://savisaluwadana.github.io/open-source/)

---

*Build systems that are understandable, recoverable and safe to evolve.*
