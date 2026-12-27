# How to Choose a Tech Stack

Choose the smallest set of technologies that meets your requirements and that you can operate.

## 1. Define Requirements First

- **Product:** what it does, who uses it, which platforms.
- **Load:** expected traffic, data volume, latency and availability.
- **Constraints:** team skills, budget, deadline, hardware.
- **Obligations:** security, privacy, compliance, licensing.

Write them down with numbers where possible. "Fast" is not a requirement; "95% of requests under 300 ms" is.

## 2. Start With Defaults

| Layer | Default | Change when |
|---|---|---|
| Architecture | Modular monolith | Parts need independent scaling or ownership |
| Frontend | Server-rendered or static HTML | Interaction justifies React, Vue or Svelte |
| Backend | The language your team knows well | A measured requirement rules it out |
| Database | PostgreSQL | The data or access pattern does not fit |
| Cache and queue | None | Measurements or background work require one |
| Deployment | Managed platform or one server | Availability or scale requires more |

## 3. Match Language to Workload

| Workload | Candidates |
|---|---|
| Web apps, APIs, data work | Python, TypeScript |
| Network services, infrastructure tools | Go |
| Low-level or tightly resource-bound components | Rust |

Profile before switching for performance. Queries and network calls are often the bottleneck.

## 4. Evaluate Each Choice

- Does it meet a written requirement?
- Who on the team can maintain it?
- Is it actively maintained and documented?
- Is its license acceptable?
- What does it cost to run, upgrade and replace?

Prototype the riskiest assumption before committing.

## 5. Record the Decision

For each significant choice, note the context, options, decision and trade-offs in an Architecture Decision Record. Revisit it when the requirements change.

## Warning Signs

- A tool chosen because it is popular.
- Microservices or Kubernetes without an operational need.
- A second database without a distinct workload.
- Optimizing problems nobody has measured.
- A component no one owns.

Developer tools such as editors and terminals affect productivity, but choose them separately from the application stack.
