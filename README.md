# Platform — a self-service internal developer platform (learning build)

> The front door. This is the product page a reviewer opens first. It ties together a constellation of repos that together form a working platform, built over 4 months while learning platform/SRE engineering from fundamentals up.

**Status:** 🚧 building (Month _ of 4) · **Cloud:** Azure (AKS) · **Author:** [Maddy3260](https://github.com/Maddy3260)

## What this is
A paved-road platform: a developer clones a template → gets a service deployed via GitOps → observable with SLOs and alerts → without filing a ticket. Built to learn how every layer actually works, not just to wire tools.

## Architecture (fill the diagram as pieces land)
```
                          ┌─────────────────────────┐
   developer  ── clone ─▶ │  golden-path-template   │   self-service entry
                          └───────────┬─────────────┘
                                      │ produces
                                      ▼
   platform-tooling (Go) ──▶  sample-service  ──┐
   (CLI + controller/webhook)                   │ GitOps
                                                 ▼
   platform-infra (Terraform) ─▶ AKS cluster ◀── platform-gitops (Argo CD)
        │ uses                                    │ deploys
        ▼                                         ▼
   platform-modules (tested TF)         observability (OTel→Prometheus→Grafana)
                                                 │
                                                 ▼
                                         SLOs + burn-rate alerts (SRE)
```
> Replace with a real diagram (draw.io / mermaid / excalidraw) once components exist. `docs/architecture.md` holds the long version.

## The repos
| Repo | Role | Status |
|---|---|---|
| [platform-eng-journey](https://github.com/Maddy3260/platform-eng-journey) | Learning log, notes, the plan, self-tests | ✅ live |
| [platform-tooling](https://github.com/Maddy3260/platform-tooling) | Go: namespace-bootstrap CLI + controller/webhook | ⬜ Wk3 |
| [platform-infra](https://github.com/Maddy3260/platform-infra) | Terraform → AKS cluster + environment | ⬜ Wk10 |
| [platform-modules](https://github.com/Maddy3260/platform-modules) | Reusable, tested Terraform modules | ⬜ Wk11 |
| [platform-gitops](https://github.com/Maddy3260/platform-gitops) | Argo CD app-of-apps, desired state | ⬜ Wk12 |
| [golden-path-template](https://github.com/Maddy3260/golden-path-template) | Self-service service template | ⬜ Wk14 |
| [sample-service](https://github.com/Maddy3260/sample-service) | Demo app riding the golden path | ⬜ Wk15 |

## Why it's built this way
See [platform-eng-journey/PLAN.md](https://github.com/Maddy3260/platform-eng-journey/blob/main/PLAN.md) for the reasoning and [SYSTEM.md](https://github.com/Maddy3260/platform-eng-journey/blob/main/SYSTEM.md) for how it's executed.
