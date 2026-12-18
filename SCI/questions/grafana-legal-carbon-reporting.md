# Grafana Legal Carbon Reporting: What Was Missing?

## Plain-English Answer

The team could build a broad carbon report, but it could not reliably connect
that total to a particular software product, customer, workload, or unit of
useful work.

Provider carbon tools answered “what did this account report?” OpenTelemetry and
SCI need to help answer a different question: “what carbon is attributable to
this software for this amount of useful work, and how was that number produced?”

## Concrete Example

At Grafana Labs, Legal needed a defensible emissions view for customer questions
and future reporting. Data came from three cloud providers and a travel supplier,
with different permissions, formats, methods, scopes, and reporting delays. A
small group manually combined it into a dashboard. The result was useful for an
organization-level baseline, but could not produce a trustworthy
customer-specific Grafana Cloud footprint or a software SCI rate.

See [`../grafana-carbon-reporting-case.md`](../grafana-carbon-reporting-case.md)
for the private evidence synthesis.

## Principle Connection

SCI is a rate, not a total:

`SCI = (E × I + M) / R`

The organization-level report did not supply compatible software-level E, I, M,
and R. OTel conventions should preserve those inputs and their provenance while
reusing existing resource identity, cloud, Kubernetes, container, system, and
hardware conventions.

## Delta

- **Total versus rate:** a GHG inventory total is not an SCI score.
- **Account versus software boundary:** a provider account does not map directly
  to a product or tenant.
- **Provider methodology versus SCI I and M:** market-based reporting and Scope 3
  categories do not automatically satisfy SCI's location-based I and allocated
  embodied M.
- **Delayed report versus runtime telemetry:** time windows must be aligned before
  data can be composed.
- **Number versus evidence:** source, method, allocation, version, exclusions,
  and uncertainty are needed to interpret a value.

## Status

Working first-hand evidence for Discover Round 1. First-person wording and four
specific facts remain for Mary to confirm before submission.
