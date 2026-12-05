# Savi Saluwadana

**Platform Engineering / Agentic Systems Architecture / Product Engineering**

Software engineer building and exploring cloud-native platforms, reliable agentic applications and digital products across industries. I approach software through the entire lifecycle: domain design, application architecture, developer experience, infrastructure, delivery and reliability.

[![Portfolio](https://img.shields.io/badge/Portfolio-24292f?style=for-the-badge&logo=github&logoColor=white)](https://savisaluwadana.github.io/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/savi-saluwadana-3911331b2/) [![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@savisaluwadana) [![DEV Community](https://img.shields.io/badge/DEV%20Community-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/savi_saluwadana) [![daily.dev](https://img.shields.io/badge/daily.dev-252525?style=for-the-badge&logo=dailydotdev&logoColor=white)](https://daily.dev/savisaluwadana)

[Architecture](#01--architecture) · [Engineering Lab](#02--interactive-engineering-lab) · [Systems catalog](#03--systems-catalog) · [Toolchain](#04--engineering-toolchain) · [Research and writing](#05--research-and-writing)

## 01 / Architecture

[![Platform engineering and agentic systems reference model](assets/platform-architecture.svg)](https://savisaluwadana.github.io/engineering/)

A reference model for how I think about platforms, application authority and agent execution. It is a conceptual design, not a claim of a single deployed platform.

| Engineering domain | Focus |
| :--- | :--- |
| Developer platforms | Internal developer platforms, golden paths, service catalogs, self-service delivery and developer experience |
| Cloud-native infrastructure | Kubernetes, containers, GitOps, infrastructure as code and delivery automation |
| Agentic solution architecture | Bounded agent loops, authenticated MCP tools, human approval, durable state and evaluation |
| Distributed systems | Idempotency, consistency, transactions, failure isolation, recoverability and observability |
| Business and product systems | E-commerce, marketplaces, multi-tenant SaaS and workflow automation |

<details>
<summary><b>Architecture decision records / engineering principles</b> — expand</summary>

| Decision | Rationale |
| :--- | :--- |
| Boundaries before microservices | Begin with cohesive modules; distribute only where scaling, ownership or failure boundaries justify it. |
| Application owns authorization | Resolve identity and tenant context at the domain boundary; agents never bypass application policy. |
| Persist execution state | Make work recoverable; use idempotent mutations, outboxes and explicit approval where appropriate. |
| Design around invariants | Use transactions, constraints, safe concurrency and reproducible tests. |
| Paved roads, not black boxes | Keep deployment contracts, observability, ownership and escape hatches visible. |
| Evidence before claims | Distinguish teaching models, architecture proposals and measured production outcomes. |

Read the [architecture reference](https://savisaluwadana.github.io/engineering/) and [agentic systems reference](https://savisaluwadana.github.io/engineering/agentic-systems/).

</details>

<details>
<summary><b>Agentic architecture / execution contract</b> — expand</summary>

```text
Intent → Plan → Policy check → Tool execution → Observe → Evaluate → Stop
                    │                │
                    ├─ Approval      ├─ Durable state
                    └─ Tenant scope  └─ Trace / evidence
```

- Authenticate every request and enforce application-owned tool permissions.
- Bound steps, cost and time; define explicit completion and failure conditions.
- Persist execution state and make side effects safe to retry.
- Capture traces, evaluate outcomes and route consequential actions through approval.

[Agent harness architecture](https://savisaluwadana.github.io/insights/ai-agent-harness-architecture/) · [Durable agentic workflows](https://savisaluwadana.github.io/insights/durable-agentic-workflows/)

</details>

## 02 / Interactive Engineering Lab

[![Run three reproducible engineering models](assets/engineering-lab.svg)](https://savisaluwadana.github.io/lab/)

| Experiment | Invariant | Launch |
| :--- | :--- | :--- |
| Retry safety | One effect per unique request | [Run model ↗](https://savisaluwadana.github.io/lab/#retries) |
| Concurrent reservations | Accepted bookings never exceed capacity | [Run model ↗](https://savisaluwadana.github.io/lab/#reservations) |
| Agent authorization | Tenant, role and approval checks must pass | [Run model ↗](https://savisaluwadana.github.io/lab/#permissions) |

Explore unsafe and protected designs, change parameters and inspect execution traces in the browser. These are deterministic teaching models, not production benchmarks. [Models and tests](https://github.com/savisaluwadana/savisaluwadana.github.io/tree/main/lab).

## 03 / Systems catalog

A portfolio of products, prototypes, research projects and contribution work. Each system has its own scope and development status.

| System | Domain | Architecture focus |
| :--- | :--- | :--- |
| [Saelior](https://saelior.com/) | Agentic business OS | [Workflow execution, tools and governance](https://savisaluwadana.github.io/projects/saelior/) |
| [RETRACT](https://github.com/savisaluwadana/RETRACT) | Agent infrastructure | Causal recovery, provenance and execution evidence |
| [FreshPick](https://freshpick.lk/) | E-commerce & food discovery | [Commerce, recurring delivery and community](https://savisaluwadana.github.io/products/freshpick/) |
| [Blu](https://blu.lk/) | Service marketplace | [Booking, fulfillment and customer/worker journeys](https://savisaluwadana.github.io/products/blu/) |
| [EventMesh](https://savisaluwadana.github.io/projects/eventmesh/) | Event technology | Go-backed event workflows and transaction-aware booking |
| [EventOS](https://savisaluwadana.github.io/products/eventos/) | Events & procurement | Provider matching, event procurement and payment workflows |
| [Ad Performance Analysis Agent](https://savisaluwadana.github.io/products/ad-performance-agent/) | Marketing & advertising | Agent-assisted advertising analysis |
| [Avara](https://savisaluwadana.github.io/products/avara/) | Real estate | Property discovery and intelligence |
| [Property Management OS](https://savisaluwadana.github.io/products/property-os/) | Enterprise SaaS | Multi-tenant rental operations and authorized agent tools |
| [TimelyHelp](https://timelyhelp.lk/) | Healthtech | [Product and frontend engineering](https://savisaluwadana.github.io/products/timelyhelp/) |
| [Pain Intelligence Lab](https://savisaluwadana.github.io/products/pain-intelligence/) | Research tooling | Evidence-linked discovery and local research |

<details>
<summary><b>Browse the full industry landscape</b> — expand</summary>



| Industry | Example applications |
| :--- | :--- |
| Food, retail and hospitality | FreshPick, [NexusPOS](https://savisaluwadana.github.io/products/nexus-pos/), [Plate Restaurant OS](https://savisaluwadana.github.io/products/restaurantos/) |
| Real estate and property | Avara, [Property Management OS](https://savisaluwadana.github.io/products/property-os/) |
| Healthcare and mental health | TimelyHelp, [MediCare](https://savisaluwadana.github.io/products/medicare/) |
| Home and professional services | Blu |
| Finance and accounting | [Acme Accounting](https://savisaluwadana.github.io/products/acme-accounting/) |
| Human resources | [Advance HRIS](https://savisaluwadana.github.io/products/advance-hris/) |
| Education | [Academix](https://savisaluwadana.github.io/products/academix/) |
| Events and procurement | EventMesh, [EventOS](https://savisaluwadana.github.io/products/eventos/) |
| Marketing and advertising | [Ad Performance Analysis Agent](https://savisaluwadana.github.io/products/ad-performance-agent/), Saelior |
| Technology, media and research | [RapidReach](https://savisaluwadana.github.io/products/rapidreach/), Pain Intelligence Lab, RETRACT |

[Explore the full product portfolio](https://savisaluwadana.github.io/products/)

</details>

## 04 / Engineering toolchain

Technologies I work with or actively explore, grouped by engineering area.

**Languages**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/Java-B07219?style=flat-square&logo=openjdk&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-303030?style=flat-square&logo=rust&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-B59B00?style=flat-square&logo=javascript&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)

**Backend, web and mobile**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![React Native](https://img.shields.io/badge/React%20Native-087EA4?style=flat-square&logo=react&logoColor=white)

**Data and persistence**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-16855B?style=flat-square&logo=supabase&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-168542?style=flat-square&logo=mongodb&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

**Cloud, infrastructure and delivery**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-B66B00?style=flat-square) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**AI and agentic systems**

![LLMs](https://img.shields.io/badge/LLMs-444444?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-333333?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![Agent Orchestration](https://img.shields.io/badge/Agent%20Orchestration-555555?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-555555?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-444444?style=flat-square&logo=langgraph&logoColor=white)

<details>
<summary><b>Engineering interests and exploration areas</b> — expand</summary>

- Internal developer platforms, platform APIs and self-service infrastructure
- Kubernetes, GitOps, CI/CD and infrastructure automation
- Agent harnesses, MCP, durable execution, RAG, policy and evaluation
- E-commerce, digital marketplaces, enterprise software and marketing automation
- Distributed systems, fault tolerance, data consistency and systems research

</details>

## 05 / Research and writing

### Latest engineering notes

| Article | Updated |
| :--- | :--- |
| [AI Agent Harness Architecture: Beyond the Model](https://savisaluwadana.github.io/insights/ai-agent-harness-architecture/) | Nov 28, 2026 |
| [The Bounded Agent Loop: Plan, Act, Observe, Stop](https://savisaluwadana.github.io/insights/bounded-agent-loop/) | Nov 28, 2026 |
| [Evaluating AI Agents: Outcomes, Traces and Safety](https://savisaluwadana.github.io/insights/agent-evaluation-observability/) | Nov 28, 2026 |
| [Offline-First Sync: Queues, Conflicts and Recovery](https://savisaluwadana.github.io/insights/offline-first-sync/) | Nov 24, 2026 |
| [Concurrent Booking: Prevent Overselling with Transactions](https://savisaluwadana.github.io/insights/concurrent-booking/) | Nov 24, 2026 |

[All engineering notes](https://savisaluwadana.github.io/insights/) · [Medium](https://medium.com/@savisaluwadana) · [DEV Community](https://dev.to/savi_saluwadana) · [Atom feed](https://savisaluwadana.github.io/feed.xml)

### Medium publications

- [Demystifying Spring Boot: A Practical Guide to Layered Architecture](https://medium.com/@savisaluwadana/demystifying-spring-boot-a-practical-guide-to-layered-architecture-15affdf915d6)
- [A Bit of Cloud Native Development](https://medium.com/@savisaluwadana/a-bit-of-cloud-native-development-2150a606114c)

[Read more on Medium](https://medium.com/@savisaluwadana) · [Follow on DEV Community](https://dev.to/savi_saluwadana) · [Find me on daily.dev](https://daily.dev/savisaluwadana)

## 06 / Competitions and experiments

| Programme | Project / participation |
| :--- | :--- |
| Kiro Kiroween Hackathon 2026 | **Parallel** — deterministic simulation; submitted |
| Microsoft Imagine Cup 2027 | **Saelior** — registered, preparing entry |
| Reddit Devvit Hackathon 2026 | **The Unknown Rule** — in development |
| Relate Hackathon 2026 | **RETRACT** — agent recovery infrastructure; in development |

---

**Design for correctness. Build for change. Operate with evidence.**

[Explore the portfolio](https://savisaluwadana.github.io/) · [Read on Medium](https://medium.com/@savisaluwadana) · [Open the Engineering Lab](https://savisaluwadana.github.io/lab/)
