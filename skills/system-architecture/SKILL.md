---
name: system-architecture
description: "Use when making system-level structural decisions: choosing an architectural style, defining service boundaries, evaluating architecture characteristics (scalability, deployability, reliability), or documenting architecture decisions. For code and module level design, use the software-architecture skill instead."
---

# System Architecture

Use this skill for system-level design decisions: architectural style selection,
service boundary definition, architecture characteristic trade-offs, and
decision documentation. For code and module level design, use the
`software-architecture` skill instead.

## Default Lens

- Start from architecture characteristics, not preferred styles.
- Everything is a trade-off — name what is being gained and what is being given up.
- The *why* behind a decision is more valuable than the decision itself.
- Default to the simplest style that meets the required characteristics.
- Name the constraint that requires a process, host or network boundary.
  Compare it with what a module in the existing deployment can achieve.

## Decision Workflow

1. Identify the requirements that constrain the design. Give each a scenario and a measurable target where possible.
2. Note which characteristics are in conflict — those conflicts are the real design problem.
3. Sketch at least two architectural approaches and compare their characteristic trade-offs explicitly.
4. Choose the style that satisfies the must-have characteristics at the lowest structural cost.
5. Document the decision as an ADR: context, decision, consequences, alternatives considered.

## Architecture Characteristics

Derive these from stakeholders and domain requirements, not from preference:

- **Scalability** — handles growing load by adding resources
- **Elasticity** — scales up and down rapidly in response to bursts
- **Deployability** — how easily and safely individual pieces can be released
- **Reliability / Availability** — tolerates failures and stays operational
- **Performance** — responds within required latency bounds
- **Security** — controls access and protects data
- **Testability** — can be verified in isolation
- **Observability** — internal state is visible and traceable

Never optimize for all characteristics simultaneously. Pick the ones that most constrain the design and accept the trade-offs on the rest.

## Architectural Styles Cheat Sheet

| Style | Optimize For | Cost | Use When |
|---|---|---|---|
| Layered monolith | Simplicity, speed to start | Scalability, deployability | Small team, simple domain, internal tooling |
| Modular monolith | Domain isolation without distribution | Slightly more upfront design | Growing team, clear domains, before going distributed |
| Service-based | Deployability, domain isolation | Shared database limits data isolation | Mid-size team moving off a monolith |
| Event-driven | Decoupling, async scalability | Traceability, ordering, error handling | High-volume async workflows, loose coupling needed |
| Microservices | Independent deployability, team autonomy | Operational complexity, data consistency | Large org, truly independent teams, high deployability is critical |
| Microkernel | Extensibility, plug-in ecosystem | Plug-in contract complexity | Platform products with third-party extensions |
| Pipeline | Throughput, composable transforms | Not suited for interactive use | ETL, batch processing, data transformation |

## Modularity Heuristics

- **High cohesion**: things inside a module are strongly related
- **Low coupling**: modules depend on each other as little as possible
- **Domain partitioning** (split by business capability) scales better than technical partitioning (split by layer) as the team grows
- The **architecture quantum** is the smallest unit that is independently deployable with its own characteristics — design around it
- Count incoming and outgoing dependencies to estimate the impact of change.
  Check change history before inferring how often a module changes.

## Fitness Functions

Encode architecture constraints as automated checks so they survive over time:

- Dependency direction tests (nothing in domain should import infra)
- Coupling metrics thresholds
- Performance budgets in CI
- Security and compliance scans
- Cycle detection between modules

## Architecture Decision Records

Every significant structural decision should be recorded:

```
# ADR-NNN: [Short title]

## Context
What situation or constraint led to this decision?

## Decision
What was decided?

## Consequences
What does this enable? What does it make harder?

## Alternatives Considered
What else was evaluated and why was it not chosen?
```

## Relationship to Domain-Driven Design

When different parts of a system use distinct business models, use
`domain-driven-design` to map the contexts and their relationships.
Evaluate deployment boundaries separately:

- A single bounded context can be a module in a monolith, a service in a
  service-based architecture, or a microservice — the choice is a system
  architecture decision driven by the deployment and team characteristics, not
  the domain model itself.
- A shared kernel can require coordinated releases. Check whether the
  proposed deployments can actually change independently.
- High coupling between bounded contexts is a signal to reconsider the context
  boundaries before choosing a distributed style.

## When To Escalate Complexity

Consider separate deployment for independent scaling, fault isolation,
security boundaries, specialized hardware or separate release cycles.
Compare the benefit with network latency, partial failures, consistency
requirements and the cost of operating each component.

For example, a GPU worker might run on a separate host while the API and
database stay together. Test what the API does when the worker is unavailable.
If requests can wait, a durable queue may help; budget for duplicate delivery,
backlogs and recovery. If callers need an immediate answer, define a deadline
and an explicit failure response.

Use `service-development` for startup, request handling, worker lifecycle
and operational checks within each deployment.

## Reference

See [references/principles.md](references/principles.md) for the full
system architecture checklist.

See [references/fosa-chapters.md](references/fosa-chapters.md) for chapter
summaries from *Fundamentals of Software Architecture* (Richards & Ford),
which is the primary source for the principles in this skill.
