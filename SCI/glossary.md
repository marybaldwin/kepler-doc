# Assembly Glossary

Terms are grouped by originating domain. This glossary follows the official
Assembly glossary snapshot recorded in [`sources.md`](sources.md). Definitions
describe the shared vocabulary; they do not override the fixed-input and
reuse-first charter in [`GOAL.md`](GOAL.md).

## Plain-English Quick Reference

Use these meanings by default when answering Assembly questions. Introduce more
technical wording only when the distinction matters, and explain it immediately.

| Term | Plain-English meaning |
| --- | --- |
| SCI | Carbon emissions per unit of useful work. |
| E | Energy used by software for a functional unit of work. |
| I | Region-specific carbon intensity of electricity. |
| M | Embodied emissions of hardware allocated to software. |
| R | Useful work unit, such as request, user, job, or device. |
| Metric | Numeric measurement captured at runtime. |
| Resource | Entity producing telemetry. |
| Attribute | Key-value metadata attached to telemetry. |
| Semantic convention | Shared naming and structure rules for telemetry. |
| Cardinality | Number of unique attribute combinations. |
| Delta | A difference between an SCI requirement and its current OTel representation that must be translated or resolved. |
| Hardware sensor | A device or operating-system interface that reports energy, power, voltage, or current for hardware. |
| Direct measurement | A value read from a meter or sensor at the scope that sensor covers. |
| Attribution | A rule for assigning part of a shared hardware measurement to a workload. |
| Modelled allocation | Dividing a shared total using a calculation or proxy because separate meters are unavailable. |
| Measured foundation plus modelled attribution | A result whose total comes from a real measurement but whose workload share is calculated. |
| Node CPU activity | The share of a machine's available processor time that was busy rather than idle during an interval. |
| Infrastructure | The physical equipment, virtual resources, and supporting services needed to run software. |
| Organization-level carbon total | The emissions reported for a company, account, or reporting boundary over a period. It is not automatically an SCI score. |
| Top-down carbon data | A total supplied for a broad boundary, such as a cloud account, which may need allocation before it describes software. |
| Bottom-up carbon data | Energy or emissions built from runtime resources and workloads, which may be granular but incomplete. |
| Data freshness | How recently the source was updated and which activity period it describes. |
| Hardware | The physical machines, devices, and components on which software ultimately runs. |
| Published component score | An SCI score disclosed by another party that may be reusable only when its boundary, R, units, time, and method are compatible. |
| Calculation cadence | How often an SCI result is calculated, such as hourly, daily, or weekly. |
| Self-certification | A public, applicant-attested SCI disclosure whose completeness is checked; it is not an independent audit of accuracy. |

## From the SCI World

- **SCI:** Software Carbon Intensity, a rate of carbon emissions per unit of
  useful work, defined by the formula **SCI = (E x I + M) / R**.
- **E, energy:** the energy consumed by the software, in kilowatt-hours.
- **I, carbon intensity:** the carbon emitted per unit of energy for a given
  location and time, in grams of CO2-equivalent per kilowatt-hour.
- **M, embodied carbon:** the emissions from manufacturing and disposing of the
  hardware the software runs on, apportioned to the software.
- **R, functional unit:** the unit of useful work the score is expressed per, for
  example per user, per API call, or per transaction. R is what turns a total
  into a rate.
- **gCO2e:** grams of carbon-dioxide equivalent, the common unit for expressing a
  quantity of emissions.
- **Operational versus embodied:** operational emissions come from running the
  software (E and I); embodied emissions come from the hardware existing at all
  (M).
- **Absolute emissions:** a total quantity of emissions. Unlike SCI, a total can
  fall simply because the system performs less work.
- **Organization-level carbon total / GHG inventory:** emissions reported for a
  company or another accounting boundary over a period, often grouped into
  greenhouse-gas scopes. It can inform an SCI boundary but is not automatically
  an SCI score because it may not describe the same software, I method, embodied
  allocation, or R.
- **Top-down carbon data:** a broad total supplied by a cloud provider, supplier,
  meter, or accounting process. It helps establish overall coverage but may be
  delayed or too coarse to assign to a product, tenant, workload, or useful-work
  unit.
- **Bottom-up carbon data:** energy or emissions assembled from runtime
  infrastructure, services, and workloads. It can support engineering action but
  may omit managed services or supporting systems and often requires allocation.
- **Greenhouse-gas scopes:** accounting categories for direct and value-chain
  emissions. They describe an organizational reporting framework; they do not
  map automatically to SCI's E, I, and M.
- **Business normalization versus R:** an organization may divide emissions by
  revenue, employee count, or another business measure. Such a ratio is SCI's R
  only if it is the declared unit of useful work, reflects how the application
  scales, and is used consistently across the software boundary.
- **Action-oriented:** designed so a lower score reflects physical emissions
  reduction through less energy, less hardware, or lower-carbon energy.
- **Abatement:** a real-world reduction in emissions.
- **Offset / neutralisation:** an external action used to compensate for
  emissions. Offsets and neutralisations cannot reduce an SCI score.
- **Location-based carbon intensity:** grid carbon intensity associated with the
  location and time where electricity is consumed.
- **Cloud region:** a geographical region defined by a cloud provider where a
  resource operates. It is not necessarily the same boundary as an electricity
  grid.
- **Electricity-grid region:** the geographic or operational grid area whose
  carbon intensity applies to consumed electricity.
- **Effective time / time window:** the moment or interval during which a value
  applies.
- **Data freshness:** when a source was last updated and which activity interval
  it covers. A newly retrieved value can still describe activity from months
  earlier.
- **Energy-weighted carbon intensity:** carbon intensity combined across time
  periods in proportion to the energy consumed in each period.
- **Market-based measure:** an accounting measure based on contractual energy
  instruments. SCI excludes it from I and M.
- **Average emissions intensity:** average grid emissions per unit of electricity.
- **Short-run marginal intensity:** emissions associated with a near-term change
  in electricity demand.
- **Long-run marginal intensity:** emissions associated with longer-term changes
  in electricity demand and supply.
- **Software boundary:** the software components and supporting infrastructure
  included in an SCI calculation.
- **Infrastructure:** a broad term covering what software depends on. It can be
  physical, such as servers and cooling; logical, such as VMs and Kubernetes
  clusters; or a managed/supporting service, such as a database, monitoring
  system, backup service, or deployment pipeline.
- **Physical infrastructure:** tangible equipment and facilities such as
  servers, processors, storage devices, network switches, racks, power systems,
  and cooling.
- **Logical or virtual infrastructure:** software-defined resources such as VMs,
  containers, Kubernetes Nodes, serverless functions, virtual networks, and
  managed cloud services. These are not physical equipment, but they use and
  reserve shares of physical infrastructure.
- **Quantification method:** the disclosed method used to measure a component
  with real-world data or calculate it using a model.
- **Measurement-led:** based primarily on real-world telemetry from a meter,
  sensor, or supplier rather than a calculated proxy.
- **Hybrid measurement and model:** a result that begins with measured data and
  then applies an allocation or other model. Current Kepler workload energy is
  an example: Node energy can be hardware-reported, while workload shares are
  attributed using activity.
- **Cost-based proxy:** an estimate that infers energy or emissions from money
  spent. The published SCI specification does not define this as a separate
  quantification category; if used, it is a model or proxy whose assumptions and
  fitness for the boundary must be disclosed.
- **Practical evidence preference:** use real-world measurement where available,
  then a disclosed model, with cost-based estimation as a weaker model or proxy.
  This is implementation guidance, not three formal SCI quantification
  categories.
- **Provider-supplied energy data:** energy information reported by a cloud or
  infrastructure provider. Its classification depends on the provider's source,
  physical scope, allocation, and modelling; "provider-supplied" does not by
  itself mean directly measured.
- **Published component score:** an SCI score already calculated and disclosed
  for a component. Reuse requires compatible boundary, R, units, period, method,
  and allocation assumptions.
- **Calculation cadence:** how often a score is produced. Cadence does not replace
  the need for E, I, M, and R to cover the same time window.
- **Self-certification:** applicant attestation plus a completeness review and
  public disclosure. Under the current GSF programme it is not third-party
  validation of the method, arithmetic, or score.
- **Measurement-first, not measurement-only:** use the most granular real-world
  data available, then use disclosed models or allocations where the physical
  measurement boundary does not match the software boundary.
- **Physical measurement boundary:** the equipment or circuit a meter actually
  covers. This can differ from the logical software boundary, especially on
  shared or distributed infrastructure.
- **TE, total embodied emissions:** the total emissions associated with creating
  and disposing of a hardware resource.
- **TS, time-share:** the proportion of a hardware resource's life reserved for
  the software.
- **RS, resource-share:** the proportion of the hardware resource reserved for
  the software.
- **Aggregate functional unit:** the common R used across all components in the
  software boundary.
- **Conversion factor:** the disclosed relationship used to convert a component
  measured with another functional unit into the aggregate R.

## From the OpenTelemetry World

- **OpenTelemetry (OTel):** the open standard for telemetry: the traces, metrics,
  logs, and related signals that systems emit.
- **Semantic conventions (semconv):** the shared definitions that make a piece of
  telemetry mean the same thing everywhere.
- **Signal:** a kind of telemetry. The taxonomy is spans, metrics, events,
  resources, and profiles.
- **Baggage:** context propagated across service boundaries as key-value pairs.
- **Trace:** the end-to-end record composed of spans for a distributed request or
  workflow.
- **Profile:** telemetry describing where a program consumes resources over time;
  profile support is emerging in OpenTelemetry.
- **Attribute:** a key-value pair attached to a signal, for example
  `cloud.region`.
- **Metric and instrument:** a measured value over time; the instrument is how it
  is recorded, such as a counter, gauge, or histogram.
- **Backend:** a system that receives, stores, queries, aggregates, or visualises
  telemetry.
- **Aggregation:** combining measurements over attributes, resources, or time;
  instrument choice affects valid aggregation behaviour.
- **Counter:** an instrument that accumulates a value that only rises.
- **UpDownCounter:** an instrument whose value may increase or decrease.
- **Gauge:** an instrument that reports a current value.
- **Histogram:** an instrument that records a distribution of measurements.
- **Synchronous instrument:** an instrument recorded directly when an operation
  occurs.
- **Asynchronous instrument:** an instrument observed through a callback rather
  than recorded inline.
- **Span:** a timed operation within a trace.
- **Event:** a point-in-time occurrence.
- **Resource / entity:** the thing producing the telemetry and its identity.
- **Entity model:** OpenTelemetry's formal model for identifying and describing
  entities associated with telemetry.
- **Namespace:** the naming home for a group of conventions, for example `hw.*`.
- **Dotted namespace:** OTel's hierarchical naming pattern, such as
  `cloud.region` or `hw.energy`.
- **Requirement level:** how strongly an attribute is expected: Required,
  Recommended, or Opt-In.
- **Stability level:** how settled a convention is; new conventions start at
  `development`.
- **Cardinality:** how many distinct values an attribute can take;
  high-cardinality attributes are constrained to Opt-In.
- **UCUM:** the unit code system OpenTelemetry uses for metric units. It matters
  here because gCO2e is not a UCUM unit, which creates a decision for the
  Assembly.
- **Registry:** the catalogue in which an attribute is registered.
- **Codeowners:** the people responsible for a convention.
- **SIG:** the Special Interest Group that governs semantic conventions.
- **Instrumentation:** the code that emits the telemetry.
- **`hw.energy`:** existing OTel Counter for energy consumed by a hardware
  component, reported in joules.
- **`hw.host.energy`:** existing OTel Counter for energy consumed by the whole
  physical host, reported in joules.
- **`hw.power`:** existing OTel Gauge for a hardware component's current power,
  reported in watts.
- **`hw.host.power`:** existing OTel Gauge for the whole physical host's current
  power, reported in watts.
- **`hw.id` / `hw.type`:** existing attributes that identify and classify a
  hardware component.
- **`system.*`, `k8s.*`, and `container.*`:** existing convention families for
  system, Kubernetes, and container context.
- **`cloud.region`:** existing attribute describing a cloud region; potentially
  relevant to location-based carbon intensity.
- **Provenance:** information describing where a value came from and how it was
  obtained.
- **Method disclosure:** telemetry or accompanying information that states how a
  value was measured or modelled.
- **Structured attribute:** an attribute containing a complex value. Such values
  are harder for backends to index and query than flat attributes.
- **Prototype evidence:** implementation evidence showing that a proposed
  convention can produce useful telemetry with acceptable overhead.
- **Kepler:** the Kubernetes-based Efficient Power Level Exporter, a Prometheus
  exporter that measures energy consumption at Pod and Node level by reading
  hardware sensors, attributing it to containers, and providing per-workload
  visibility into where energy goes. It is an example of existing cloud-native
  energy tooling that the conventions might build on.
- **CPU power source:** Kepler's source of CPU energy or power data. The design
  can support more than one source, so Kepler must not be defined as limited to
  RAPL.
- **RAPL / powercap:** RAPL means Running Average Power Limit. Despite that name,
  Kepler mainly uses its cumulative energy-reporting counters rather than its
  power-limiting controls. Linux exposes the counters through the powercap
  interface for available CPU-related zones. The zones may cover a package,
  cores, DRAM, uncore components, or a broader platform scope, depending on the
  machine. RAPL is one current Kepler CPU power source, not the limit of Kepler's
  design.
- **HWMon:** the Linux hardware-monitoring interface. Kepler can experimentally
  use HWMon energy, power, or paired voltage-and-current readings when supported
  sensors are exposed.
- **BMC / Redfish:** a Baseboard Management Controller is a small management
  computer built into a physical server. Redfish is an API that can expose data
  from it, including platform power. Although Kepler reaches it through an API,
  the underlying source is server hardware telemetry rather than a cloud billing
  or carbon-data service.
- **Cloud-provider energy data:** energy or power information supplied or
  estimated by a cloud provider. This is different from Kepler reading an
  accessible hardware or operating-system power source on the host.
- **Direct measurement versus attribution:** a hardware counter can directly
  measure energy only for the hardware scope it covers. A pod, container,
  process, or VM normally has no dedicated power sensor, so Kepler assigns a
  share of node active energy using CPU time. That assigned value is an
  attribution, not a direct per-workload sensor reading.
- **Node CPU activity / CPU usage ratio:** the fraction of total processor time
  that Linux reports as active across the whole Node during an interval. Kepler
  reads it from `/proc/stat` and uses it to split Node energy into active and
  idle shares. It is an attribution input, not energy and not SCI's useful-work
  unit R.
- **eBPF:** Linux kernel technology used by legacy Kepler 0.9 and earlier to
  observe workload activity. Current Kepler 0.10 and later uses read-only
  `/proc` and `/sys` access and does not require BPF capabilities.
- **Aether:** a re-cinq OpenTelemetry exporter that calculates carbon emissions
  for cloud infrastructure.
- **RETIT:** prior work with UAS Munich demonstrating an SCI calculation over
  OpenTelemetry, including R.
- **GSF Real-Time Cloud:** prior GSF work that concluded cloud carbon metrics
  should be defined as OpenTelemetry semantic conventions.
- **Federated semantic conventions:** an approach in which conventions for a
  specific domain are maintained by that domain's group within a shared registry,
  rather than centrally. This was raised during orientation as one possible shape
  for the output; it is not an Assembly decision.

## From the Assembly World

- **Assembly:** a structured, time-bound process convened by GSF for experts to
  reach documented agreement on a specific question, run asynchronously by
  email.
- **Harmony:** the tooling and templates that run an Assembly end to end,
  covering participant management, round emails, response capture, synthesis,
  and the decision record.
- **Facilitator:** the neutral role that runs the process, sets the rhythm, and
  never takes a side on the substance. Decisions belong to participants;
  facilitation ensures a fair hearing.
- **Project Lead:** the substantive owner of the question the Assembly is
  convened around. The Project Lead shapes scope and content but does not run the
  process.
- **Participant:** an expert confirmed into the Assembly, holding equal standing
  regardless of seniority or organisation.
- **Topic:** bounded questions the Assembly works through end to end. Topics run
  in order, close fully before the next opens, and do not reopen.
- **Round:** one pass through a single phase of a topic, with its own email,
  response window, and deadline.
- **Phase:** one of the three stages a topic moves through, always in the order
  Discover, Deliberate, Decide.
- **Discover:** the opening phase. Participants receive open questions and reply
  free-form and privately. Discover is the entry ticket for the rest of the
  topic.
- **Deliberate:** the middle phase. Participants receive three candidate
  positions and rate each from 0 to 10 with comments, using shared anchors so
  ratings mean the same thing across participants.
- **Decide:** the closing phase. Participants receive one proposed position and
  return a single verdict: Endorse, Consent, or Object.
- **Candidate statement:** a possible answer to a design question, drafted for
  the group to assess in Deliberate or Decide.
- **Endorse / Consent / Object:** the three verdicts available in Decide. Endorse
  is active support; Consent is "I can live with this"; Object means the position
  cannot go forward as written and must be accompanied by what would need to
  change.
- **Silence-is-consent:** the rule that a non-response inside a Decide window is
  recorded as consent. There is no abstention.
- **Objection:** a formal block in Decide. It triggers discussion, a revised
  candidate, and a further Decide round. Objectors commit to helping resolve the
  objection.
- **Synthesis:** the anonymised write-up shared after a round closes, opening with
  what changed because of the group's input.
