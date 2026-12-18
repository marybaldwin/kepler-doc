# Assembly Research Note

Local reference copy of the official Assembly research note. This is reference
material, not a deliberation result. The project goal and glossary remain the
mandatory starting points for answering Assembly questions.

## Read This First

### What This Assembly Is Deciding

We are not redefining SCI. We are deciding how SCI should be represented in
OpenTelemetry.

### The Core Question

How should each part of **SCI = (E x I + M) / R** be expressed through
OpenTelemetry semantic conventions?

### What You Need to Know Before Deliberation

- SCI is a rate, not a total.
- SCI is fixed by ISO/IEC 21031:2024; the Assembly decides representation, not
  methodology.
- OpenTelemetry standardises telemetry structures, not organisational carbon
  accounting.
- Energy already has OpenTelemetry precedent through `hw.energy`.
- New conventions need codeowners, YAML definitions, `development` stability,
  and prototype evidence.

## Overview

The Software Carbon Intensity (SCI) specification, ISO/IEC 21031:2024, measures
software carbon as a rate of emissions per unit of useful work:

**SCI = (E x I + M) / R**

E is the energy the software uses, I the carbon intensity of the grid supplying
it, M the embodied carbon of the hardware, and R the unit of useful work the
score is expressed per.

OpenTelemetry's semantic conventions are the shared vocabulary that makes
telemetry mean the same thing everywhere. Today there is no agreed way to express
SCI as native OpenTelemetry telemetry.

The Assembly's task is to agree how each part of the formula should be represented
in OpenTelemetry. The SCI methodology is fixed by the ISO standard; what is open
is its representation, not its definition.

### What Participants Are Not Being Asked to Decide

- Whether SCI is the right formula
- Whether offsets should count
- Whether SCI should use market-based measures for carbon intensity
- Whether OpenTelemetry governance should accept the proposal
- The final YAML wording of the semantic conventions
- The final implementation details for every instrumentation

## Suggested Reading Paths

### If You Know OpenTelemetry but Not SCI

Read: Overview → Track A → Track B recap.

### If You Know Carbon or Sustainability Measurement but Not OpenTelemetry

Read: Overview → Track B → Track A recap.

## Track A: The SCI Specification, for the OpenTelemetry Reader

Track A summarises SCI for readers whose background is OpenTelemetry rather than
carbon measurement. It is reference material, not a deliberation input.

### What SCI Is

SCI is a rate, not a total. It expresses emissions per unit of useful work, not
absolute emissions. A total falls when a system does less work; a rate falls only
when work is done more efficiently. SCI measures efficiency, and offsets cannot
reduce it.

**SCI = (E x I + M) per R**

This is often written compactly as `(E x I + M) / R`, but the specification
frames R as the functional unit the score is expressed per.

### The SCI Procedure

The specification defines five steps:

1. **Bound:** decide the software boundary.
2. **Scale:** pick the functional unit that describes how the application scales.
3. **Define:** decide the quantification method for each component in the
   boundary.
4. **Quantify:** calculate a rate for every component; the whole application SCI
   is the sum of the component SCI values.
5. **Report:** disclose the SCI score, software boundary, and calculation
   methodology.

### What Each Formula Component Means

**E, energy.** Energy consumed by the software system for a functional unit of
work, in kWh. Energy consumption should include all hardware reserved or
provisioned for the software, not only the hardware actually used. In OTel,
energy corresponds to existing hardware conventions such as `hw.energy` and
`hw.host.energy`, though OTel reports energy in joules. The open questions concern
boundary and instrument type, not the definition of energy.

**I, carbon intensity.** Emissions per unit of energy, in gCO2eq/kWh. SCI defines
I as region-specific grid carbon intensity. If electricity consumption is
connected to a grid, short-run marginal, long-run marginal, or average emissions
grid intensity may be used, excluding market-based measures. I is location-based,
and identical work in different regions or times can yield different SCI scores.

**M, embodied emissions.** Emissions from the creation and disposal of hardware,
in gCO2eq, allocated to the software through time-share and resource-share:
`M = TE * TS * RS`. TE is total embodied emissions, TS the time-share reserved
for the software, and RS the resource-share reserved for the software. M must not
include market-based measures.

**R, the functional unit.** The unit of useful work the score is expressed per
and the term that converts a total to a rate. R must reflect how the application
scales; candidate units include per user, request, job, or device. R is a modelling
decision, not only a measurement, and determines what every other component is
measured against. A consistent R must be used across all components in the
software boundary. Different component units must be converted to the aggregate
functional unit, with conversion factors disclosed.

### What Is Fixed by ISO

SCI is fixed for this Assembly by the GSF SCI specification, published as
ISO/IEC 21031:2024. The Assembly decides how SCI is represented in OpenTelemetry,
not how SCI is calculated.

Two constraints are frequently unexpected:

- **SCI is action-oriented.** The score falls when software uses less energy,
  uses less hardware, or shifts work to lower-carbon energy sources.
- **Offsets and neutralisations cannot reduce a score.** SCI is stricter than
  most organisational carbon accounting.

The software boundary is not limited to application code. It includes supporting
infrastructure and systems that significantly contribute to operation, such as
compute, storage, networking, memory, monitoring, logging, build and deploy
pipelines, testing, ML training, backup, redundancy, failover, and relevant
end-user, IoT, or edge devices.

Each component in the software boundary may be quantified through measurement
using real-world data or calculation using models. Disclosure is mandatory: the
SCI score, software boundary, and calculation methodology must be reported.
Method and boundary disclosure is therefore cross-cutting information the
conventions must carry.

### What Is Open for This Assembly

The Assembly decides:

- How each component becomes an OpenTelemetry representation
- Which existing conventions are reused
- Where boundaries sit
- How R is expressed
- How the components compose
- Whether the SCI score is represented or derived

### Track A Recap

- SCI is fixed by ISO/IEC 21031:2024.
- SCI is a rate, not a total.
- SCI measures emissions per unit of useful work.
- Offsets and neutralisations do not reduce SCI.
- I is region-specific and excludes market-based measures.
- Boundary and quantification method must be disclosed.
- The Assembly decides representation, not methodology.

## Track B: The OpenTelemetry Landscape, for the Sustainability Reader

Track B summarises how OpenTelemetry represents things for readers whose
background is carbon or sustainability measurement. It is reference material,
not a deliberation input.

### What OpenTelemetry Represents

OpenTelemetry currently supports traces, metrics, logs, and baggage as signals.
Profiles are emerging, and events are treated as a specific type of log. Spans
are the units that make up traces. Resources describe the entity producing
telemetry rather than being a signal in their own right.

Carbon telemetry may use metrics for numeric quantities, resources for the
entities and boundaries those quantities belong to, logs or events for completed
calculation records, and possibly traces or spans when carbon data must attach to
units of work. The representation of each SCI component is a decision, not a
given.

### What Metrics Are

A metric is recorded through an instrument, and the instrument type carries
meaning. Common kinds include Counter, UpDownCounter, Gauge, and Histogram, with
synchronous and asynchronous variants. A Counter accumulates a value that only
rises. A Gauge reports a current value. A Histogram records a distribution.

Most SCI components are numeric, so metrics are central. Instrument choice
determines how a backend aggregates the data.

### What Resources and Entities Are

A resource describes the entity producing telemetry, while metric attributes
describe individual measurements. OpenTelemetry formalises this through its
entity model.

Embodied carbon and the software boundary may be properties of a thing, not
events in a stream. Whether M is a metric emitted over time, an attribute declared
on a resource, or represented through an entity model is a genuine design fork.

### What Semantic Conventions Are

Semantic conventions standardise common names and structures for telemetry data
across traces, metrics, logs, profiles, and resources.

This favours standardising the observable components of a calculation. A
composite SCI score needs an explicit decision: represent it as telemetry in its
own right, or standardise the components and document backend derivation.

### Attributes and Requirement Levels

Attributes are key-value pairs that qualify telemetry, such as region, boundary,
or method. Each attribute needs a requirement level. Only essential and always
available attributes should be Required. Attributes that may be sensitive,
expensive, verbose, or high-cardinality should be Opt-In.

Carbon-intensity provenance, detailed boundary identifiers, and method-disclosure
fields are design-sensitive. Their requirement levels are blueprint decisions,
not drafting details.

### Attribute Discipline and Complexity

Convention authors should reuse existing attributes, define new ones only where
there is clear end-user value, and avoid capturing every available detail.
Complex or structured attributes are difficult for backends to index and query,
so conventions should prefer flat attributes.

Boundaries, disclosures, allocation models, and provenance chains can become
nested quickly. The Assembly should start from the smallest useful set and add
detail incrementally through prototype feedback.

### Stability, Ownership, and Prototyping

New semantic conventions must have codeowners, should be defined in YAML, and
should begin at `development` stability. OpenTelemetry strongly recommends
prototyping proposed conventions in one or more instrumentations before or
alongside proposal work.

Feasibility evidence gathered during the Assembly has direct downstream value. A
proposal backed by real telemetry, reasonable overhead, and cross-technology
terminology will be easier to progress than an abstract design.

### The Hardware Conventions

Existing conventions define:

- `hw.energy`: Counter in joules
- `hw.power`: Gauge in watts
- `hw.host.energy`: Counter for the whole physical host
- `hw.host.power`: Gauge for the whole physical host

They recommend reporting energy in preference to power. Component identity is
carried on `hw.*` attributes such as `hw.id` and `hw.type`; host identity lives on
resource attributes, not the metric.

E should build on this precedent, plus `system.*`, `k8s.*`, `container.*`, and
`cloud.region`, rather than inventing a parallel energy vocabulary.

### Units and Namespace

OpenTelemetry metric units should follow UCUM. Naming follows dotted namespaces.
Energy fits through joules, but carbon-equivalent units such as gCO2e require
explicit design treatment. The naming home, such as `carbon.*` or
`sustainability.*`, is an early decision.

### Spans, Events, and Completed Calculations

Spans describe operations with duration. Point-in-time occurrences should use
events.

A completed SCI calculation is a point-in-time record, so if represented directly
it is more naturally an event or log candidate. A span is appropriate only for
the calculation process itself when that operation has duration and observability
value.

### Track B Recap

- Use existing conventions where possible.
- Metrics fit numeric quantities.
- Resources describe telemetry-producing entities.
- Spans are for operations with duration.
- Events and logs fit point-in-time records.
- Control attributes for sensitivity, cost, verbosity, and cardinality.
- New conventions need codeowners, YAML, `development` stability, and prototype
  evidence.

## Prior-Art Register

Prior art shows that energy has OTel precedent, workload energy is collectable,
carbon export exists, full SCI calculation has been demonstrated, and earlier GSF
work supports OTel semantic conventions for cloud carbon metrics.

| Prior art | What it is | Why it matters |
| --- | --- | --- |
| OpenTelemetry hardware conventions | Energy and power metrics in joules and watts at `development` stability | Reuse-first anchor for E |
| OTel system, Kubernetes, container, and cloud conventions | Existing compute, orchestration, workload, and location conventions | Signals the blueprint can build on |
| Kepler | eBPF-based energy attribution for Kubernetes workloads | Workload energy is collectable in production |
| Aether by re-cinq | OTel exporter that calculates cloud-infrastructure carbon emissions | Carbon can be exported through OTel today |
| RETIT with UAS Munich | Direct SCI calculation over OTel, presented at the GSF Global Summit 2024 | The full pipeline, including R, is achievable |
| GSF Real-Time Cloud | GSF project that concluded cloud carbon metrics should be OTel semantic conventions | Independent institutional direction |

Prior art is reference evidence only and has no special standing in deliberation.
Candidate positions must be framed around what a backend must be able to compute,
not what any specific tool emits.
