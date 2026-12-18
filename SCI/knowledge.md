# SCI for OpenTelemetry: Foundational Knowledge

## One-Sentence Summary

The SCI for OpenTelemetry project is creating an agreed blueprint for expressing
the ISO-standard Software Carbon Intensity formula through OpenTelemetry semantic
conventions so software carbon data can be emitted, transported, and interpreted
consistently across observability tools.

## What We Are Working On, and Why It Matters

Two worlds are meeting here.

Software has a carbon footprint. The Software Carbon Intensity (SCI)
specification, published as an international standard (ISO/IEC 21031:2024), gives
a consistent way to measure it:

**SCI = (E x I + M) / R**

OpenTelemetry (OTel) is the open standard the software industry uses to observe
how systems behave: the traces, metrics and logs that almost every modern platform
emits. Its **semantic conventions** are the shared vocabulary that makes all that
telemetry mean the same thing everywhere.

Today there is no agreed way to express carbon intensity as native OpenTelemetry
telemetry. If there were, carbon could be measured and reported with the same
tools teams already use for performance and reliability, instead of being bolted
on afterwards.

Closing that gap is what this Assembly exists to do.

This framing operates within the fixed-input and reuse-first requirements in
[`GOAL.md`](GOAL.md).

## The Problem

The Software Carbon Intensity specification defines how to calculate a carbon
emissions rate for a software system. OpenTelemetry provides a shared telemetry
model and vocabulary, but it does not yet provide agreed conventions for SCI.

Without shared conventions, implementers choose different metric names, units,
attributes, boundaries, and data models. That prevents reliable interoperability,
standard dashboards, and portable calculations across collectors, backends, and
energy-measurement tools.

## Fixed Input: The SCI Specification

SCI is defined by ISO/IEC 21031:2024 as:

`SCI = ((E × I) + M) per R`

| Term | Meaning | Reference unit or expression |
| --- | --- | --- |
| E | Energy consumed by the software | kWh in SCI; existing OTel hardware energy metrics use joules |
| I | Location-based carbon intensity of electricity | gCO2e/kWh |
| M | Embodied emissions allocated to the software | gCO2e; `M = TE × TS × RS` |
| R | Functional unit of useful work | for example, request, user, job, transaction, or device |

Key constraints:

- SCI is a **rate**, not an absolute emissions total.
- It is designed to support action and abatement.
- Offsets and neutralisations cannot reduce an SCI score.
- Carbon intensity is region-specific and excludes market-based measures.
- A consistent functional unit must be used across the software boundary.
- The software boundary and quantification methods must be disclosed.
- Measurement and model-based calculation are both permitted when disclosed.
- The published SCI specification encourages the most granular real-world data
  available and permits best-estimate models when that data cannot be obtained.
  It formally describes measurement and calculation/model approaches; it does
  not define "cost basis" as a separate third quantification category. A
  spend-based estimate should be treated as a model or proxy with its
  assumptions disclosed.
- The boundary can include supporting compute, storage, networking, memory,
  observability, delivery pipelines, testing, ML training, resilience systems,
  and relevant end-user or edge devices.

The SCI method itself is not up for redesign in this Assembly.

## SCI Procedure

The research note summarises the SCI procedure in five steps:

1. **Bound** the software system.
2. **Scale** it by choosing the functional unit.
3. **Define** the quantification method for each component.
4. **Quantify** a rate for each component and aggregate the component scores.
5. **Report** the score, boundary, and methodology.

Practical teaching material may abbreviate this to Bound, Scale, Define, and
Quantify before discussing disclosure separately. For Assembly work, retain the
published five-step procedure: reporting is part of SCI, not an optional
afterthought.

## Practical Application Guidance

The worked **Applying the SCI** module adds a useful implementation preference:
start with real-world measurement, use disclosed models where measurement is not
possible, and treat cost-based estimates as a weaker model or proxy. This does
not create three formal SCI quantification categories; the published
specification defines measurement and calculation/model approaches.

Its payment-API example chooses transactions as R and combines modelled energy,
location-based grid intensity, and reference embodied-emissions data. It
illustrates why a credible SCI result needs the boundary, functional unit,
period, sources, and methods—not only the final number.

See [`applying-sci.md`](applying-sci.md) for the worked calculation and the
boundary, score-reuse, cadence, comparison, and certification cautions.

## What the Assembly Is Deciding

The core question is:

> How should each part of `SCI = (E × I + M) / R` be expressed through
> OpenTelemetry semantic conventions?

The work covers:

- Scope, users, use cases, and explicit exclusions
- Namespace, units, and reuse of existing conventions
- Operational emissions: E and I
- Embodied carbon: M
- Functional unit and composition: R and the complete calculation
- Whether the composite SCI score is emitted or derived
- Boundary, provenance, allocation, and method disclosure

The Assembly is not deciding:

- Whether SCI is the right formula
- Whether offsets should count
- Whether market-based carbon-intensity measures should be used
- Whether OpenTelemetry governance will accept the eventual proposal
- Final semantic-convention YAML
- Every implementation detail for every instrumentation

## Deliverable Path

Current upstream material describes this sequence:

1. The Assembly reaches consensus on a **blueprint**.
2. The blueprint records decisions, reasoning, votes, and a worked SCI example.
3. The blueprint is rendered into draft semantic conventions.
4. Assembly participants review the draft for fidelity.
5. The proposal goes to the OpenTelemetry Semantic Conventions SIG.
6. Instrumentation and collector-level implementations follow through the OTel
   community, Kepler, and other tool vendors.

## Strategic Adoption Goal

The desired downstream outcome is OpenTelemetry adoption of semantic conventions
that make SCI consistently computable across instruments, collectors, and
backends.

The adoption case must be framed in OTel terms. OTel standardises telemetry
structures, not organisational carbon accounting. The proposal should therefore
standardise the SCI components, context, and relationships a backend needs while
leaving the fixed SCI method outside OTel governance.

See [`adoption-strategy.md`](adoption-strategy.md).

## OpenTelemetry Starting Point

The work should reuse existing conventions wherever they fit:

- `hw.energy` and `hw.host.energy`: counters in joules
- `hw.power` and `hw.host.power`: gauges in watts
- `hw.*`: hardware component identity
- `system.*`, `k8s.*`, and `container.*`: system and workload context
- `cloud.region`: location context relevant to carbon intensity

New semantic conventions are expected to:

- Use UCUM metric units
- Control attribute cardinality
- Use requirement levels deliberately
- Prefer flat, queryable attributes over complex nested values
- Have codeowners
- Be expressed in YAML
- Begin at `development` stability
- Be supported by prototype evidence

## Prior Art

- **Kepler** demonstrates production collection and attribution of Kubernetes
  workload energy.
- **Aether by re-cinq** demonstrates exporting infrastructure carbon emissions
  through OpenTelemetry.
- **RETIT with UAS Munich** demonstrated a complete SCI calculation over
  OpenTelemetry, including the functional unit.
- **GSF Real-Time Cloud** previously concluded that cloud carbon metrics belong
  in OpenTelemetry semantic conventions.

Prior art is evidence of feasibility. It does not receive special standing in
the Assembly and should not dictate conventions around one tool's current output.

## Evidence From SCI Use Cases

Published examples show SCI being used for cloud application baselines,
before-and-after code optimisation, operational banking dashboards, lab energy
measurement, carbon-aware scheduling, and CI/CD benchmarking. Domain work for AI
and the web shows that one formula must also support distributed lifecycle and
delivery-chain boundaries.

The sources consistently reinforce:

- R must match the useful work and domain.
- Boundary and methodology disclosure are necessary for comparison.
- Measured and modelled values often coexist.
- Managed services and embodied emissions frequently require approximation.
- Location and time resolution for I vary widely.
- A final score is not interpretable without its component and provenance data.

See [`use-cases.md`](use-cases.md) for the evidence, caveats, and resulting OTel
use cases.

## First-Hand Grafana Labs Evidence

Mary's Grafana Labs carbon-reporting work provides the core concrete example for
Discover Round 1. Legal needed a defensible organization-level emissions view,
but the inputs were fragmented across cloud providers and a travel supplier.
Initial collection was manual, permission-dependent, delayed, and difficult to
keep current; later automated provider pipelines improved repeatability.

The remaining gap was software-level meaning. A cloud-account total could not
show carbon per product, customer, workload, or useful-work unit. More granular
Kubernetes energy could support engineering decisions, but required attribution
models and did not cover the complete cloud boundary. The case therefore
demonstrates both why SCI-computable OTel conventions matter and why an SCI rate
must not be presented as a replacement for organizational GHG accounting.

See [`grafana-carbon-reporting-case.md`](grafana-carbon-reporting-case.md) for the
private synthesis and handling limits.

## Kepler Connection

Kepler is a Prometheus exporter that collects available Node energy or power
data, attributes active energy to processes and workloads, and provides
per-workload visibility for containers and Pods.

The underlying problem has two parts. First, cloud users can normally see CPU
and memory activity but not the physical electricity meter hidden below the
virtualization layer. Second, a visible Node-level meter still describes shared
hardware rather than one workload. Kepler can provide a measured hardware
foundation where a suitable meter is accessible, but its workload result uses an
attribution rule. Source and allocation lineage must therefore remain visible.

Project message: **"Let's make every watt matter."**

Kepler is directly relevant to E, but its design must not be reduced to one
hardware interface. RAPL/powercap is one current CPU power source; the project
may extend CPU power sources beyond RAPL. The Assembly must still decide how
existing energy signals, software boundaries, functional units,
carbon-intensity provenance, embodied emissions, and complete SCI calculations
compose in a vendor-neutral model.

Kepler is not part of the fixed SCI method and is not required to calculate SCI.
Its strategic role is to make E observable and actionable in Kubernetes, provide
prototype evidence for OTel conventions, and connect the resulting energy data
to the cloud-native community. In short: **SCI gives Kepler's energy data a
consistent carbon meaning; Kepler gives SCI a credible cloud-native data path.**

Kepler's incomplete coverage of a full SCI boundary is partly addressable and
partly inherent. Additional hardware sources can improve coverage, but physical
meters observe hardware while SCI boundaries describe software. On shared
infrastructure, some allocation remains unavoidable. The working objective is
therefore **measurement-first, not measurement-only**: maximise real-world
evidence, disclose what was measured, and model only the translation that cannot
be directly observed.

Potential Kepler contributions include:

- Evidence about what workload energy can be collected in practice
- Evidence that a semantic convention should describe the energy quantity,
  hardware scope, and method without being tied to one sensor implementation
- Mapping current Kepler output to existing OTel hardware and workload concepts
- Prototype data for proposed conventions

See [`colleague-power-monitoring-note.md`](colleague-power-monitoring-note.md)
for the verified climate-relevant extraction, excluded material, and adoption
claims that still require primary-source support.
- Feedback on aggregation boundaries, overhead, accuracy, and cardinality

No decision has yet been recorded that Kepler adoption or prototyping is an
Assembly deliverable.

## Contributor Context

Mary participates as an individual expert, not as an employer representative.
Her working lens combines more than 20 years of product leadership with current
work as a freelance CPO, Kepler contributor, and `#TCG-env` contributor. Relevant
prior roles include product leadership at Grafana Labs and Pivotal Labs.

This context is useful for contributing:

- User journeys and problem framing
- Observability product and ecosystem experience
- Kepler implementation and adoption knowledge
- A bridge between technical design, usability, and standards adoption

## Known Source Tensions

These should remain visible until official material resolves them:

- The orientation deck says 33 participants; onboarding material says around 40.
- The Assembly Research Note describes Kepler prior art as eBPF-based. That
  describes legacy Kepler 0.9 and earlier; current Kepler 0.10 and later uses
  read-only `/proc` and `/sys` access and does not require BPF capabilities.
- The public schedule and orientation describe roughly 10–12 weeks, while the
  current FAQ says roughly 12–16 weeks. August leave may make the schedule fluid.
- Earlier project-page wording describes submission-ready semantic conventions as
  the Assembly output. Current upstream README, handbook, and orientation minutes
  say the Assembly produces the blueprint and conventions are drafted afterward.
- The **Applying the SCI** module names four calculation steps; the published SCI
  specification names five and includes **Report**.
- The module presents direct measurement, models, and cost basis as a practical
  preference order. The specification formally defines measurement and
  calculation/model approaches; cost basis is a model or proxy.
- The module says a component outside operational control may reasonably be
  excluded. The specification's controlling boundary test is whether supporting
  infrastructure or systems significantly contribute. Operational control can
  explain a limitation, but this repository does not treat it as an automatic
  exemption.

For working purposes, the current upstream repository and orientation minutes take
precedence: **the Assembly produces the blueprint**.
