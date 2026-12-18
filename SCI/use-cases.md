# SCI Use Cases and Adoption Evidence

This document summarises published examples of SCI adoption and domain-specific
application. It is intended to help the SCI for OpenTelemetry Assembly understand
who uses SCI, which decisions they make, what data they can obtain, and where
translation gaps appear.

## Review Status

- Project goal and guardrails reviewed: complete
- Glossary reviewed: complete
- Research note reviewed: complete
- E, I, M, and R delta scan completed: complete
- Plain-language review completed: complete
- Source review date: 30 July 2026

## Evidence Caution

These sources do not all provide the same kind or strength of evidence:

- **Implementation case studies** describe an organisation applying some or all
  of SCI to a real or reference application.
- **Domain adaptations** show how SCI's fixed formula is applied to a domain such
  as AI or the web; they are not evidence of one organisation calculating a
  production SCI score.
- **Adoption stories** summarise progress and reported results across projects.
- **The SCI Guide index** is explicitly marked as draft and not officially
  supported. Its submissions are useful prior art, not ratified guidance.

Many reported results depend on estimates, models, vendor data, extrapolation, or
incomplete boundaries. They should not be described as exact or universally
comparable "true emissions" without those qualifications.

Mary's Grafana Labs material is first-hand, private evidence rather than a
published case study. The synthesis omits sensitive figures, links, personal
data, and customer-identifying detail. It must not be presented as an audited
company statement.

## At a Glance

| Source | Evidence type | Main use | Key SCI feature | Main OTel lesson |
| --- | --- | --- | --- | --- |
| [Grafana Labs carbon reporting](grafana-carbon-reporting-case.md) | Private first-hand project evidence | Give Legal a defensible emissions view and investigate product-level attribution | Exposes the difference between a broad total and an SCI rate | Provider totals need a provenance-preserving bridge to software identity, E, I, M, and R |
| [SCI standard origin](https://greensoftware.foundation/stories/sci-measurement/) | Adoption history | Give engineers an actionable rate instead of an annual total | R makes cross-scale efficiency visible | Telemetry must support engineering action, not only reporting |
| [SCI for AI](https://greensoftware.foundation/stories/sci-for-ai/) | Domain adaptation | Measure carbon across an AI system's lifecycle | Provider and Consumer boundaries across six stages | Boundary identity and lifecycle composition are essential |
| [SCI for Web](https://greensoftware.foundation/stories/sci-for-web/) | Domain adaptation | Measure the full web delivery chain | Servers, networks, third parties, and end-user devices | Distributed components need one disclosed boundary and R |
| [Accenture](https://greensoftware.foundation/articles/how-accenture-implemented-the-sci-specification-score-to-track-software-emissions/) | Implementation | Baseline a cloud reference application per API call | Mixed telemetry and model-based calculation | Method, source, approximation, and exclusions must travel with values |
| [CAST](https://greensoftware.foundation/articles/decarbonizing-software-how-cast-applied-the-sci-metric/) | Implementation | Compare software before and after code optimisation | Controlled functional scenario and baseline comparison | Link measurements to version, scenario, and unchanged methodology |
| [NTT DATA / ISP](https://greensoftware.foundation/articles/building-green-software-through-standards-and-collaboration/) | Implementation and operational dashboard | Find emissions hotspots and guide optimisation | Current SCI and resource breakdowns | Backends need filterable, composable data without uncontrolled cardinality |
| [SCI Guide case-study index](https://sci-guide.greensoftware.foundation/CaseStudies/) | Draft catalog | Show SCI across cloud, on-premises, edge, AI, finance, and CI/CD | Wide variety of boundaries and functional units | A convention must be domain-neutral and preserve method disclosure |
| [AVEVA](https://github.com/Green-Software-Foundation/sci-guide/blob/dev/use-case-submissions/AVEVA_case_study.md) | Implementation experiment | Measure application energy on customer-operated hardware | External power measurement and baseline subtraction | Direct measurement still leaves boundary, allocation, I, and R questions |

## 0. Grafana Labs Carbon Reporting

### Problem and user

Grafana Labs' Legal team needed a defensible, understandable carbon view for
customer questions and future reporting. The source data lived in separate AWS,
Google Cloud, Azure, and travel-supplier systems. It differed in permissions,
schema, method, scope, and reporting cadence.

A small group manually exported and reconciled it into a dashboard. That gave
Legal a broad organization-level baseline, but it was costly to refresh and
could become stale. It could not reliably answer the more granular question:
“What is the footprint of this software product, customer, tenant, or unit of
useful work?”

The project ultimately delivered a consolidated Carbon Emissions Report across
the three cloud providers and business travel, with absolute totals, GHG scopes,
regions, services, and trends. Mary confirmed the final dashboard outcome from
the supplied screenshot on 30 July 2026. The delivered report solved a real
top-down reporting problem; it did not display an SCI rate or its E, I, M, and R
components.

### What it shows

- Top-down provider totals are useful for broad coverage but do not map directly
  to software boundaries.
- More granular Kubernetes energy can support engineering action, but may mix
  measurement and modelled attribution and omit managed or supporting services.
- Legal users need a clear result; technical users need the provenance and
  limitations behind it.
- Market-based and location-based values may both appear in provider systems, but
  SCI I is location-based.
- Greenhouse-gas scopes do not map automatically to SCI E, I, and M.
- Customer or tenant attribution raises security, privacy, access, and
  cardinality concerns as well as calculation questions.

### OTel relevance

The case supports conventions that let a backend connect software activity to
energy, grid intensity, embodied emissions, and useful work without hiding where
each value came from. It does not support making OpenTelemetry responsible for
organizational GHG accounting or claiming that an SCI rate replaces an absolute
emissions total.

The detailed private synthesis is in
[`grafana-carbon-reporting-case.md`](grafana-carbon-reporting-case.md).

## 1. SCI Standard Origin and Adoption

### Problem and user

Annual organisational carbon totals were too broad for software engineers to see
whether a code, architecture, or deployment change improved the software itself.
SCI introduced a rate per useful unit of work so teams could compare versions and
take action.

### What the adoption story shows

- The rate-based design works across cloud, on-premises, serverless, and desktop
  contexts.
- R is the part that makes the same formula adaptable to different software.
- Offsets are excluded so the score moves through energy efficiency, hardware
  efficiency, or carbon-aware operation.
- The story reports implementations in banking, consulting, infrastructure, AI,
  and software intelligence.

### OTel relevance

The primary OTel use case is not corporate accounting. It is giving engineers a
portable signal they can connect to performance, reliability, architecture, and
deployment choices. A final score without boundary, R, and method data would not
support trustworthy comparison.

## 2. SCI for AI

### Problem and user

AI measurement often covers only training or inference. SCI for AI extends the
fixed SCI method across the full lifecycle for AI practitioners, infrastructure
providers, consumers, and decision-makers.

### Boundary and functional-unit lessons

The ratified specification defines:

- Six lifecycle stages: Prepare, Data Engineering, Model Training, System
  Integration, Runtime Operations, and End-of-Life
- Two measurement boundaries: Provider score and Consumer score
- Coverage across classical machine learning, computer vision, natural-language
  processing, generative AI, and agentic systems

The source does not provide one production calculation with a published E, I, M,
R, and result. It is evidence that one SCI formula must support multiple owners,
lifecycle stages, and functional units.

### OTel relevance

- Telemetry may come from different organisations and resources.
- Training, inference, data preparation, and integration may use different native
  work units before conversion to the aggregate R.
- Provider and Consumer boundaries require explicit identity and ownership.
- Lifecycle coverage makes provenance and aggregation more important than a
  single metric name.

## 3. SCI for Web

### Problem and user

Existing web-carbon tools used different boundaries and assumptions. Results were
therefore difficult to compare or validate.

SCI for Web targets frontend developers, backend and infrastructure engineers,
design practitioners, product owners, and technical managers.

### Boundary lessons

The design covers the full delivery chain:

- Servers and backend infrastructure
- Networks and content delivery
- Browser-side execution
- End-user devices
- Third-party analytics, advertising, CDNs, and authentication

Supplier data should be used where available; otherwise defaults may be used with
explicit disclosure. The design also calls for accuracy proportionate to the
participant's control and integration with existing workflows.

### OTel relevance

- One web interaction can cross resources owned by several parties.
- Third-party and client-side energy cannot be inferred from server telemetry
  alone.
- The convention must allow measured and modelled components to coexist without
  hiding which is which.
- The boundary must prevent apparent improvement caused by shifting work or
  emissions to an excluded component.
- R must reflect delivered web functionality, not merely server request count.

## 4. Accenture Cloud Reference Application

### Purpose

Accenture used SCI to establish a baseline for an internal cloud reference
application and track future reductions.

### SCI setup

- **Boundary:** API gateway, Kubernetes compute, managed database, and reporting.
  External networking and end-user devices were excluded from the first version.
- **R:** API requests.
- **E:** derived from average monthly production CPU-utilisation telemetry and
  energy curves or third-party calculation APIs.
- **I:** sourced according to node location using country- or US state-level
  emission-factor data.
- **M:** estimated by mapping VM types to comparable bare-metal hardware and
  allocating manufacturer lifecycle emissions by virtual-core share.
- **Opaque service treatment:** the managed API gateway was assigned 5% of total
  application emissions because underlying server and utilisation data were not
  exposed.
- **Reported result:** 0.025 gCO2 per API across about 890,000 average monthly API
  requests.

### Caveats

The authors explicitly say the inputs were approximated and should not be used as
carbon-accounting data. Their goal was a repeatable baseline that could be reduced
using the same method.

### OTel relevance

- Production telemetry and model outputs need a common representation.
- Every value needs a method label: measured, inferred, vendor-supplied, or
  approximated.
- Managed services require explicit gaps rather than unexplained numbers.
- Boundary inclusions and exclusions must be available with the calculation.
- R needs both the unit type and a request count covering the same period as E.

## 5. CAST Application Optimisation

### Purpose

CAST combined SCI with static software analysis to identify inefficient code,
optimise an enterprise application, and compare the result with a baseline.

### SCI setup

- **Boundary:** portal and database.
- **R:** a repeatable stress-test scenario representing a typical day, containing
  about 10,000 API endpoint calls.
- **Measurement:** more than 200 runs before and after changes on dedicated cloud
  hardware.
- **Primary observed change:** execution duration; the source says no other
  reliable direct metric was available for the software.
- **Calculation:** the duration reduction was applied to operational energy and
  the hardware time-reservation part of embodied emissions.
- **Other inputs:** manufacturer specifications for energy and embodied-carbon
  baselines, a four-year hardware life assumption, and external carbon-intensity
  data.

### Reported outcome

- Ten code deficiencies addressed in four person-days
- About 5% shorter execution duration
- Potential savings of more than 1,000 kWh and roughly 400 kg CO2 per year if the
  identified deficiencies were fixed

The annual savings are modeled or extrapolated outcomes, not direct annual
metering.

### OTel relevance

- A benchmark or scenario must have a stable identity.
- Software version and before/after methodology must be connected to telemetry.
- Duration can be evidence but is not the same quantity as E; the conversion
  model must be disclosed.
- Baseline comparisons are valid only when boundaries, assumptions, models, R,
  and measurement method remain the same.

## 6. NTT DATA and Intesa Sanpaolo

### Purpose

NTT DATA Italy and Intesa Sanpaolo created a monitoring tool and dashboard to
track software and hardware emissions across a complex banking environment.

### Operational use

The dashboard reportedly provides:

- Current SCI score
- CO2e emissions in kilograms
- Emissions breakdown by resource use
- Filters for time period, service, office, application, and environment
- Identification of high-consumption or high-emission areas

The same source describes NTT DATA Japan using the Carbon Aware SDK and Kepler to
build a Kubernetes scheduler that can move workloads toward lower-carbon
locations.

The SCI Guide separately lists an NTT DATA on-premises three-tier web case using a
TPC-W e-commerce workload. It measured what was available, estimated missing
values from published sources, and allocated M over an assumed four-year lifetime.

### OTel relevance

- SCI data needs to support both current operational views and historical
  comparisons.
- Service, application, environment, office, and resource dimensions are useful
  but may create high cardinality.
- Current I must align with the energy interval; "real time" does not remove that
  requirement.
- Kepler shows a path for workload energy, while location-aware scheduling shows
  why grid region and time must be preserved.
- A dashboard calculation needs traceable links back to E, I, M, R, boundary, and
  method rather than only a final number.

## 7. SCI Guide Case-Study Catalog

The draft index shows how widely SCI can be applied:

| Example | System or decision | Notable measurement idea |
| --- | --- | --- |
| Dow / Microsoft | Compare Neo4j and TigerGraph | Load tests through an API |
| NTT DATA on-premises web | Three-tier e-commerce system | TPC-W scenario; measured and estimated data |
| Microsoft eShop | Monolithic e-commerce application | Web-application reference deployment |
| Microsoft GreenAI | Compare two image-classification models | SCI delta between InceptionV3 and DenseNet |
| Farm Insights | Raspberry Pi sensor application | Whole-device external power meter |
| Endava | Fraud-detection API | Transaction risk-scoring workload |
| UBS | Two banking applications | Baseline available enterprise data |
| Green Metrics Tool | Containerised software in CI/CD | Executable usage scenario plus energy, network, and R instrumentation |
| AFAS SB | Cloud financial platform | Production baseline plus controlled optimisation |

### OTel relevance

No single functional unit or hardware boundary fits all of these systems. The
shared convention must represent the SCI components and their relationships while
letting each domain choose and disclose an appropriate R.

The Green Metrics Tool is especially relevant as a workflow example: it polls
multiple measurement sources during an executable usage scenario, obtains R from
the application, and calculates SCI in infrastructure-as-code that can live in a
repository or CI/CD pipeline.

## 8. AVEVA External Power Measurement

### Purpose

AVEVA designed a lab system for products deployed on customer-controlled,
heterogeneous hardware where production energy telemetry may be unavailable.

### Measurement setup

- A high-precision benchtop power supply measures the whole computer as a black
  box, with reported power precision of 0.01 W.
- A Raspberry Pi collects voltage, current, power, and energy into AVEVA Data Hub.
- Tests can compare one machine sequentially or two identical machines in
  parallel.
- Application energy is calculated from the difference between a baseline system
  and a loaded system, multiplied by duration.

### SCI setup

- **Boundary:** all software on the small-form-factor PC, including the operating
  system, drivers, prerequisites, product, deployed application, and simulated
  data; a hypervisor supports distributed systems.
- **R candidates:** tags, database transactions, client/server interactions,
  objects, scripts, alarms, or events. The case uses a typical deployment load
  within licensing boundaries and says a finer per-unit breakdown remains future
  work.
- **E example:** `(16.009 W - 11.335 W) × 8,322 h = 39 kWh`.
- **I example:** 2019 global annual average of 474.8 gCO2e/kWh.
- **Operational-emissions example:** 18,517.2 gCO2.
- **M example:** `350,000 gCO2 × 20% time-share × 100% resource-share =
  70,000 gCO2`.

### Important deltas

- Subtracting baseline system power isolates incremental application energy, but
  SCI says E includes energy consumed by all hardware reserved or provisioned for
  the software. The relationship between these boundaries needs resolution.
- A global annual-average I loses the location and time sensitivity that makes SCI
  carbon-aware.
- The example lists possible functional units but does not complete a stable
  per-unit R for the heterogeneous product set.
- Direct power measurement still requires integration over time to produce E and
  conversion from kWh to OTel's joules.
- The measurement boundary for E and the 100% dedicated-resource assumption for M
  must remain consistent.

### OTel relevance

- OTel must represent external measurements as well as in-host telemetry.
- Baseline and loaded runs need identities, timestamps, versions, and comparable
  conditions.
- Power samples, derived energy, and the derivation method must remain
  distinguishable.
- Lab telemetry could provide validation evidence for energy tools such as Kepler.

## 9. Worked Payment-API Teaching Example

The user-provided **Applying the SCI** module describes a hypothetical cloud
payment API processing 50 million transactions per year. It includes application
servers, a database, and networking; uses transaction as R; models E from CPU
utilisation because provider energy data is unavailable; uses a location-based
grid factor for I; and uses reference server data for M.

The illustrative calculation combines 40,000 kgCO2e of operational emissions and
10,000 kgCO2e of embodied emissions, then divides 50 million grams by 50 million
transactions to produce `1 gCO2e/transaction`.

This is useful teaching evidence, not a production case study. It demonstrates
the complete relationship between boundary, useful work, mixed data methods, and
the final rate. It also exposes comparison and time-window requirements: a later
`0.8 gCO2e/transaction` result demonstrates improvement only if the boundary, R,
methods, allocation, and relevant conditions remain comparable.

See [`applying-sci.md`](applying-sci.md) for the full interpretation and source
deltas.

## Cross-Case User Needs

### Engineer or SRE

Compare versions, configurations, regions, and schedules to find changes that
reduce SCI without losing performance or reliability.

### Sustainability Practitioner

Inspect boundary, method, data source, assumptions, and uncertainty before using a
score or comparison.

### Product or Portfolio Leader

Prioritise applications and improvements using a consistent rate while retaining
the context needed to avoid false comparisons.

### Tool or Platform Builder

Collect E, I, M, and R from different sources, preserve provenance, and deliver
portable calculations to dashboards or pipelines.

### Infrastructure Operator

Use current energy and grid information to identify hotspots or move flexible
workloads to lower-carbon times or regions.

## Candidate OTel Use Cases

These are working use cases, not Assembly decisions:

1. **Production baseline:** combine measured and modelled components for a service
   and report SCI per request or transaction.
2. **Before/after comparison:** compare two software versions with the same
   boundary, R, and methodology.
3. **Operational dashboard:** show current and historical SCI components by
   service, application, environment, and resource.
4. **Carbon-aware operation:** combine workload energy with time- and
   location-specific I to guide scheduling.
5. **Lab validation:** compare in-host or modelled energy against an external
   whole-device meter.
6. **CI/CD benchmark:** run an executable functional scenario and publish E, I, M,
   R, and the calculation record for each release.
7. **Distributed lifecycle:** compose provider and consumer components across AI
   or web delivery boundaries.

## Deltas Surfaced by the Use Cases

- **Measured versus modeled:** nearly every implementation mixes the two.
- **Incremental versus allocated energy:** AVEVA subtracts baseline power while
  SCI includes reserved or provisioned hardware.
- **Managed-service opacity:** Accenture could not obtain underlying data for an
  API gateway.
- **Proxy versus direct measurement:** CAST used duration to model changes in E
  and M.
- **Coarse versus time-specific I:** annual, country, state, or global averages
  appear alongside real-time operational use cases.
- **Embodied-data gaps:** implementations map VM types to hardware models or use
  manufacturer specifications and assumed lifetimes.
- **Functional-unit diversity:** API calls, scenarios, users, devices, jobs,
  model runs, transactions, and domain-specific units all occur.
- **Partial boundaries:** external networks, end-user devices, third parties, or
  lifecycle stages are sometimes excluded because data is unavailable.
- **Result provenance:** reported numbers may be measured, estimated, potential,
  extrapolated, or intended only as a repeatable baseline.

These deltas are maintained in [`deltas.md`](deltas.md).
