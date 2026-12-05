---
type: study-note
tags: [devops, cicd, deployment, monitoring]
---
# 🚀 DevOps and CI/CD

DevOps connects development and operations through shared ownership, automation, feedback and reliable delivery.

- CI: integrate frequently and run automated checks.
- Continuous Delivery: keep changes deployable; production may need approval.
- Continuous Deployment: qualifying changes automatically reach production.

~~~mermaid
flowchart LR
 C[Commit] --> B[Build]
 B --> T[Tests]
 T --> S[Static analysis]
 S --> I[Image build]
 I --> V[Security scan]
 V --> ST[Staging]
 ST --> IT[Smoke tests]
 IT --> P[Production]
 P --> M[Monitor]
~~~

Build once and promote the same artifact. Include tests, dependency/image scans, deployment verification and rollback.

| Strategy | Idea | Trade-off |
|---|---|---|
| Rolling | Replace instances gradually | Mixed versions briefly |
| Blue-green | Switch traffic between environments | Extra capacity |
| Canary | Small traffic share to new version | Needs routing/metrics |
| Recreate | Stop old then start new | Downtime |

Plan backward-compatible DB migrations; app rollback cannot always reverse schema changes.

Infrastructure as Code (e.g. Terraform) defines infra in version control. Protect state and credentials. Keep config separate from image. Use secrets manager/CI secret store; never print secrets. Give CI identities least privilege.

Monitor availability, latency (p50/p95/p99), traffic, errors and saturation (CPU, memory, DB connections, queue depth).

- SLI: measured indicator.
- SLO: target for SLI.
- SLA: formal commitment.
- Error budget: allowed unreliability under SLO.

Incident response: detect → assess impact → mitigate → communicate → restore → blameless postmortem → improvements.

## Interview questions
1. CI vs delivery vs deployment?
2. Blue-green vs canary?
3. What should block a release?
4. How protect secrets?
5. What metrics show health?
6. What is error budget?
