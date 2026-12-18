# SCI-to-OpenTelemetry Delta Register

A **delta** is a meaningful difference between what SCI requires and what
OpenTelemetry already represents. A delta is not automatically a defect or a
reason to create a new convention. It is a translation issue that must be made
visible, resolved through reuse or conversion where possible, and raised as an
open design question where necessary.

This is a working register, not a list of Assembly decisions.

## Mandatory Formula-Component Scan

Use E, I, M, and R as the primary frame for discovering deltas. For each
component, first state what SCI fixes, then examine what must be translated into
OpenTelemetry.

### E: Energy

SCI fixes E as energy consumed by the software for a functional unit of work, in
kWh. It includes all hardware reserved or provisioned for the software, not only
hardware actually used. The definition of energy is not open; its OTel boundary
and instrument representation are open.

Check for these deltas:

- **Unit:** SCI uses kWh; `hw.energy` and `hw.host.energy` use joules.
- **Subject:** SCI describes software-system energy; existing OTel conventions
  describe hardware-component or host energy.
- **Allocation:** SCI includes reserved or provisioned hardware; a physical
  counter reports consumed energy and does not by itself allocate it to software.
- **Measurement versus attribution:** a node-level hardware counter can be
  measured directly, while pod, container, process, or VM energy may be an
  attributed share rather than a sensor reading at that workload scope.
- **Sensor coverage:** a CPU package or component counter may omit other hardware
  inside the software boundary. A broader platform counter is not available on
  every machine.
- **Idle and reservation:** an attribution method that assigns only active energy
  to workloads can omit idle or reserved capacity that SCI requires E to include.
- **Activity proxy:** CPU activity is utilisation, not energy. Current Kepler
  uses it to split measured Node energy into active and idle shares, so the
  relationship is an attribution rule that must not redefine SCI E.
- **Mixed-method lineage:** a single exported result can combine a measured
  hardware input with a modelled allocation. Method must be described at the
  value and scope being used, rather than labelling an entire tool "measured."
- **Physical versus logical boundary:** meters observe machines, components, or
  circuits; SCI describes a software system that may share or span them. Even a
  highly accurate meter cannot directly identify a logical workload's share.
- **Infrastructure meaning:** SCI boundaries can name physical equipment,
  virtual resources, and supporting services, while E and M ultimately originate
  in physical energy and hardware. The representation must connect these layers
  without treating a VM as a physical machine or counting the same energy twice.
- **Source direction:** some meters expose cumulative energy from which power is
  derived; others expose power that must be integrated over time to derive
  energy. The exported unit alone does not disclose which path was used.
- **Implementation version:** Kepler 0.10 and later is a ground-up rewrite with
  different collection and attribution behaviour from Kepler 0.9 and earlier.
  Evidence must identify the version rather than combining current and archived
  behaviour.
- **Source extensibility:** RAPL/powercap is an implementation example, not the
  definition of Kepler's CPU power source. OTel conventions must remain
  source-neutral as Kepler and other tools add hardware sources.
- **Cloud hardware access:** a workload can run in a cloud VM without the
  provider exposing the physical host's hardware counters. "Runs in the cloud"
  does not identify whether E was hardware-measured, provider-supplied, or
  modelled.
- **Functional unit:** E must be associated with R, while a hardware energy
  counter is not inherently tied to a request, user, job, or device.
- **Boundary:** a software system can span multiple hosts and supporting systems.
- **Instrument:** the Assembly must decide how existing counters and any
  estimation path participate in SCI without redefining E.

### I: Carbon Intensity

SCI fixes I as region-specific grid carbon intensity in gCO2eq/kWh. Allowed
location-based approaches include average, short-run marginal, and long-run
marginal grid intensity. Market-based measures are excluded.

Check for these deltas:

- **Unit:** OTel's UCUM rules do not provide a straightforward inherited gCO2eq
  per kWh representation.
- **Location:** `cloud.region` may identify infrastructure location but not
  necessarily the relevant electricity-grid region.
- **Time:** I changes over time and must align with the energy-consumption window.
- **Method:** average, short-run marginal, and long-run marginal values are not
  interchangeable and need disclosure.
- **Exclusion:** a generic carbon value could be market-based, which SCI forbids.
- **Provenance:** provider, dataset, method, location, and effective time may be
  necessary to interpret the value.
- **Composition:** E and I must refer to compatible locations and time windows
  before multiplication.

Why this matters in OTel:

- `cloud.region` identifies a region defined by a cloud provider. It can help
  locate the workload, but it does not necessarily identify the electricity grid
  that supplied the energy.
- Resource attributes describe where telemetry comes from, but I can change while
  that resource remains in the same place. Location context alone cannot carry
  the time-varying value.
- OTel metric points carry timestamps or time windows. A Gauge can carry a sampled
  current value, but Gauges have no default additive aggregation. This makes a
  time-aware metric a plausible starting point for I, not a settled decision.
- An energy Counter may be cumulative while I is a sampled value. Multiplying the
  entire cumulative E by the latest I would misstate emissions whenever I changed
  during the accumulation period.
- When I changes within an energy interval, operational emissions need compatible
  time slices or an energy-weighted intensity. A simple unweighted average of I
  can also be wrong if energy use varies between slices.

Working implications, not Assembly decisions:

1. Reuse `cloud.region` as workload-location context where applicable, not as an
   unquestioned substitute for electricity-grid region.
2. Preserve the I value's effective time or window and align it with the E
   interval used in the calculation.
3. Record enough provenance to distinguish average, short-run marginal, and
   long-run marginal methods and to exclude market-based values.
4. Treat a different SCI result for identical work in another region or time as
   expected behaviour, provided boundary, R, and calculation method remain
   comparable.
5. Test calculation examples in which I changes during a cumulative energy
   interval; a constant-I example will not expose this delta.

### M: Embodied Emissions

SCI fixes M as emissions from creating and disposing of hardware, allocated to
software as `M = TE × TS × RS`. TE is total embodied emissions, TS is time-share,
and RS is resource-share. Market-based measures are excluded.

Check for these deltas:

- **Unit:** gCO2eq has the same OTel unit-system question as other carbon values.
- **Lifecycle data:** OTel does not currently provide an agreed SCI record for a
  hardware resource's total embodied emissions.
- **Allocation inputs:** TE, TS, and RS have no agreed semantic conventions.
- **Representation:** relatively static hardware facts may fit a resource/entity,
  while allocated M may be a metric or calculation result.
- **Identity:** allocation requires a reliable connection between software and
  the specific hardware whose embodied emissions are being shared.
- **Time and reservation:** time-share and resource-share describe allocation,
  which may differ from observed utilisation.
- **Method and provenance:** manufacturer data, lifecycle models, assumptions,
  and missing data must be distinguishable.
- **Ownership:** new hardware representation may belong to this Assembly or the
  GSF hardware group; that remains open.

### R: Functional Unit

SCI fixes R as the unit of useful work that turns emissions into a rate. R must
reflect how the application scales, be consistent across the software boundary,
and disclose conversions from any different component-level unit.

Check for these deltas:

- **Meaning:** R is a modelling choice about useful work, not merely a
  measurement name.
- **Type and count:** a complete representation may need both the kind of useful
  work and the quantity completed.
- **Existing signals:** requests, users, jobs, and devices may appear in different
  OTel signals and conventions, with no generic SCI functional-unit contract.
- **Consistency:** E, I, and M must all compose against the same aggregate R.
- **Conversion:** component-level functional units may require disclosed
  conversion factors.
- **Boundary and time:** the R count must cover the same system boundary and time
  window as the emissions numerator.
- **Cardinality:** representing arbitrary functional-unit names or identifiers can
  produce too many unique attribute combinations.
- **Computation:** the Assembly must decide whether R and the final rate are
  emitted, derived by a backend, or both.

## Known Deltas

| Area | SCI side | OpenTelemetry side | Translation question |
| --- | --- | --- | --- |
| Energy unit | E is expressed in kilowatt-hours. | `hw.energy` and `hw.host.energy` report joules. | Where and how is the conversion recorded or performed? `1 kWh = 3,600,000 J`. |
| Power versus energy | SCI requires energy consumed over work. | OTel provides both energy counters and power gauges, while recommending energy where available. | Should SCI composition use energy directly and treat power-based derivation as an explicitly disclosed estimate? |
| Energy boundary | SCI includes all hardware reserved or provisioned for the software. | Hardware energy metrics describe physical components or hosts. | How is hardware energy attributed to the full software boundary, including reserved capacity? |
| Hardware reading versus workload attribution | E may be measured or modelled, with the quantification method disclosed. | Kepler can read node hardware counters but attributes active energy to pods, containers, processes, and VMs using CPU time. | How does telemetry distinguish a direct reading from an attributed value and identify the allocation method? |
| Sensor coverage | E covers all hardware reserved or provisioned inside the software boundary. | RAPL zones can cover CPU package, cores, DRAM, uncore, or PSys depending on the machine; broader HWMon, GPU, and Redfish support is experimental in current Kepler. | How is included hardware scope disclosed, and how are missing components handled? |
| Idle and reserved energy | E includes reserved or provisioned hardware, not only hardware actively used. | Current Kepler workload attribution distributes node active energy based on CPU time and does not assign the node's idle share to workloads. | What SCI-consistent rule accounts for idle or reserved energy without treating Kepler's workload metric as complete E? |
| CPU activity versus energy | SCI E is energy consumed inside the software boundary. | Current Kepler reads Node CPU activity from `/proc/stat` and uses the ratio to divide hardware energy into active and idle shares. CPU utilisation is an allocation proxy, not an energy measurement. | How should the attribution method be disclosed so CPU activity is not mistaken for measured E or useful-work R? |
| Mixed measurement and model | SCI allows real-world measurement and calculation through models when the method is disclosed. | Kepler can begin with measured Node-zone energy, derive power or active/idle shares, and attribute workload energy using CPU time. | How can OTel preserve the lineage from measured source through derived and attributed values instead of applying one method label to all Kepler metrics? |
| Physical meter versus software boundary | SCI E covers the declared software boundary, including reserved or provisioned hardware and significant supporting systems. | Hardware meters cover physical zones, devices, hosts, racks, or facilities; software workloads can share and span those scopes. | How are measured physical totals mapped to the logical software boundary, and which parts require allocation even when measurement is available? |
| Physical versus logical infrastructure | The SCI boundary includes the infrastructure and supporting systems significant to the software. | OTel resources can describe physical hosts, VMs, containers, Kubernetes resources, or managed services at different layers. | How are logical resources linked to their physical energy and embodied-hardware shares without omission or double counting? |
| Source composition and double counting | Each E, I, M, and R input must describe the declared boundary and be included once in a compatible calculation. | OTel can aggregate values from several providers, resources, and pipelines, but ordinary metric identity does not establish whether their accounting boundaries overlap. | What calculation membership, source-boundary, and lineage information is needed to prevent overlapping provider, supplier, modelled, or runtime values from being counted twice? |
| Cost-based proxy | SCI encourages granular real-world data and permits best-estimate models when necessary. | A cost-to-energy estimate is neither a hardware reading nor a formal third SCI quantification category. | If a spend-based proxy is used, how are its conversion assumptions, resolution, coverage, and uncertainty disclosed? |
| Energy-to-power derivation | SCI needs energy over the calculation window. | A RAPL energy counter yields power through `Δenergy / Δtime`; a power-only sensor yields energy through integration over time. | What source and derivation metadata must accompany the resulting OTel metric? |
| Source-neutral representation | SCI fixes the meaning and boundary of E, not a hardware interface. | Kepler may extend its CPU power sources beyond RAPL, and other tools may use different sensors or models. | How can OTel reuse one energy vocabulary while disclosing the source and method without putting `rapl` or another implementation into the metric name? |
| Cloud access and fallback | E may be measured or modelled when the method is disclosed. | Current Kepler needs an accessible production power-meter backend. A typical cloud VM may hide RAPL and HWMon; Kepler does not automatically replace them with cloud billing or carbon API data. | How should telemetry distinguish host measurement, BMC measurement, cloud-provider data, and modelled estimates while allowing tools to add new sources? |
| Implementation evidence versus dependency | SCI is tool-neutral and does not require Kepler. | Kepler is strong Kubernetes implementation and prototype evidence for E, but an OTel convention must work for other energy sources and environments. | How can the Assembly use Kepler to prove feasibility without making Kepler a normative dependency or designing the convention around its current output? |
| Carbon unit | I uses gCO2e/kWh and emissions use gCO2e. | OTel metric units follow UCUM, where gCO2e is not a straightforward inherited unit. | How should carbon-equivalent units be represented without violating OTel unit rules? |
| Carbon context | I depends on location, time, and an allowed grid-intensity method. | `cloud.region` provides location context but not the complete grid boundary, time window, provider, or method. | Which existing attributes can be reused, and what minimum additional provenance is necessary? |
| Carbon method | SCI permits average, short-run marginal, or long-run marginal grid intensity and excludes market-based measures. | OTel has no agreed SCI carbon-intensity method vocabulary. | How is the allowed method disclosed in plain, queryable telemetry? |
| Embodied allocation | M is allocated using `TE × TS × RS`. | OTel has no agreed representation for SCI embodied emissions or their allocation inputs. | Are these metrics, resource/entity properties, calculation inputs, or a combination? |
| Functional unit | R is a consistent useful-work unit across the whole software boundary. | OTel can observe requests, jobs, users, and devices in different signals, but has no agreed SCI functional-unit representation. | How is R identified, counted, and shared across all SCI components? |
| Rate versus telemetry value | SCI is a rate per R. | OTel instruments may emit cumulative values, current values, or distributions. | Which values are emitted, and where is the SCI rate calculated? |
| Composite calculation | SCI defines a complete calculation from E, I, M, and R. | OTel usually standardises observable components; no native SCI calculation record exists. | Is the SCI score emitted, derived by a backend, or both? |
| Adoption ask | The desired outcome is consistent use of the SCI calculation. | OTel standardises telemetry structures rather than organisational carbon accounting. | Frame the ask as SCI-computable semantic conventions, not as making OTel own the SCI method. |
| Boundary disclosure | SCI requires the software boundary and methodology to be disclosed. | OTel resources and attributes identify telemetry context but do not define an SCI boundary record. | How are distributed components associated with one disclosed calculation boundary? |
| Measurement versus modelling | SCI permits real-world measurement and model-based calculation when disclosed. | OTel values do not automatically explain whether they were measured, supplied, estimated, or modelled. | What provenance and method fields are necessary? |
| Supporting systems | SCI can include monitoring, logging, delivery pipelines, testing, backup, failover, and edge devices. | Their telemetry may come from unrelated resources and time windows. | How are significant supporting systems composed without creating an unbounded model? |
| Completed calculation | SCI reporting produces a calculation result with boundary and method disclosure. | A point-in-time result fits an event/log more naturally than a span; numeric components may be metrics. | Which signal represents the completed record, if it is represented at all? |
| Hardware ownership | SCI depends on hardware energy and embodied emissions. | Hardware conventions already exist in OTel, while some new hardware representation may belong to the GSF hardware group. | Which parts belong in this Assembly, and which should be routed elsewhere? |
| Convention versus default emission | SCI requires a complete calculation and disclosure, but not every application can directly produce E, I, M, and R. | OTel requirement levels determine what instrumentation should emit by default; expensive, unavailable, sensitive, or high-cardinality fields should be Opt-In. | Which foundational signals can reasonably be default, and which require explicit sustainability instrumentation or external enrichment? |
| Local telemetry versus external enrichment | I and M often come from grid, supplier, lifecycle, or reference datasets outside the running application. | Application instrumentation normally observes local runtime behaviour and may not know the applicable grid, physical hardware, or embodied data. | Which values should software emit, and which should collectors or backends enrich without hiding provenance? |

## Deltas Surfaced by the Grafana Labs Reporting Case

See [`grafana-carbon-reporting-case.md`](grafana-carbon-reporting-case.md) for the
private, first-hand evidence synthesis.

- **Organization total versus SCI rate:** Legal needed a broad emissions total;
  SCI expresses emissions per unit of useful work. Both can be valid, but they
  answer different questions.
- **Cloud account versus software boundary:** provider reports covered accounts
  or billing structures, while the desired result concerned Grafana Cloud,
  products, clusters, customers, or tenants.
- **GHG scope versus SCI component:** provider Scope 2 and Scope 3 categories do
  not map automatically to E × I and allocated M. Their lifecycle and allocation
  boundaries must be checked.
- **Market-based report versus location-based I:** provider dashboards can expose
  both methods. Market-based values may belong in corporate reporting but cannot
  supply SCI I.
- **Provider total versus underlying energy:** a carbon total can be reported
  without portable energy data. OTel cannot recover SCI E unless the source
  exposes it or a disclosed model is used.
- **Fresh retrieval versus fresh activity:** a value retrieved today may describe
  cloud activity from months earlier. Retrieval time and effective activity
  window are different.
- **Cross-provider normalization:** units, schemas, reporting periods, region
  labels, service categories, and methodologies differed. Converting the unit
  alone does not make the values comparable.
- **Top-down completeness versus bottom-up actionability:** account totals can
  have broad coverage but little workload detail; runtime energy can be granular
  but omit managed services and supporting systems.
- **Manual report versus reproducible calculation:** a dashboard can display a
  number after assumptions and conversions have been lost. The calculation
  record needs boundary, method, source, version, exclusions, and time.
- **Source composition versus double counting:** cloud, supplier, modelled, and
  runtime inputs can describe overlapping activity. A calculation needs enough
  source-boundary and lineage information to include each contribution once.
- **Business ratio versus functional unit:** emissions per revenue or employee
  can support organizational reporting, but it is not automatically R for a
  software system.
- **Customer attribution versus cardinality and privacy:** a per-tenant result may
  be useful, but customer identity should not become an uncontrolled default
  metric attribute or expose sensitive data.
- **Self-service versus access control:** sustainability users need to retrieve
  and understand results without privileged cloud-console access, while source
  credentials and personal data still require least-privilege controls.
- **Measurement value versus collection overhead:** frequent exports, queries,
  agents, and high-cardinality storage can add material cost and resource use.
  Requirement levels and prototype evidence must account for the overhead of the
  sustainability telemetry itself.

## Deltas Surfaced by Published Use Cases

See [`use-cases.md`](use-cases.md) for source-level detail.

- **Incremental versus reserved energy:** AVEVA subtracts idle-system power to
  isolate application energy, while SCI says E includes hardware reserved or
  provisioned for the software.
- **Managed-service opacity:** Accenture approximated an API gateway because the
  provider did not expose its infrastructure or utilisation.
- **Duration versus energy:** CAST measured execution time and used the change to
  model changes in E and M.
- **Coarse versus time-specific I:** cases use global annual, national, state, and
  current carbon-intensity values.
- **Incomplete or proxy R:** some cases use a composite scenario or deployment
  load before resolving a stable per-unit measure.
- **Embodied-emissions estimation:** VM-to-server mapping, manufacturer data,
  assumed hardware lifetimes, and allocation models are common.
- **Partial boundaries:** networks, end-user devices, third-party services, or
  lifecycle stages may be excluded because data is unavailable.
- **Claim type:** results can be measured, modeled, estimated, extrapolated,
  potential, or intended only as a repeatable baseline.

## Deltas Surfaced by the Applying-SCI Module

- **Four-step teaching shorthand versus five-step procedure:** the module lists
  Bound, Scale, Define, and Quantify; the published specification also requires
  Report. An OTel design must not make disclosure disappear because it is not a
  runtime numeric component.
- **Practical hierarchy versus formal method taxonomy:** measurement, models, and
  cost basis are presented as a preference order. SCI formally defines
  measurement and calculation/model approaches; cost basis remains a proxy
  inside the model category.
- **Provider-supplied versus directly measured:** cloud-provider energy data may
  contain measurement, allocation, or modelling. Provenance and scope are needed
  before it can be labelled direct measurement.
- **Significance versus operational control:** the SCI boundary requires
  significant supporting systems. Lack of control can explain missing data but
  does not automatically show that a component is insignificant.
- **Published-score reuse versus safe composition:** a disclosed component score
  cannot simply be added to another SCI result unless boundary, R, units, time,
  method, version, and allocation are compatible.
- **Cadence versus aligned time:** hourly or weekly calculation is possible, but
  E, I, M, and R must still describe the same interval. Embodied emissions need
  consistent time-share allocation.
- **Specific result versus valid comparison:** a move from `1.0` to `0.8
  gCO2e/transaction` supports an engineering claim only if boundary, R, methods,
  allocations, and operating conditions remain comparable.
- **Disclosure certification versus score validation:** the current GSF
  programme checks whether required disclosure is present; it does not verify
  the methodology, arithmetic, or accuracy. Telemetry provenance still matters.

## Delta Types to Check

After scanning E, I, M, and R, actively look for:

- **Meaning:** do SCI and OTel use the same word differently?
- **Unit:** do they express the same quantity in different units?
- **Boundary:** do they include different components or resources?
- **Time:** do values apply to different timestamps or windows?
- **Aggregation:** can the OTel instrument be combined in the way SCI requires?
- **Identity:** can all components be tied to the same software boundary and R?
- **Provenance:** can a user tell where a value came from and how it was obtained?
- **Representation:** is the concept a metric, attribute, resource/entity, event,
  derived value, or something OTel does not yet express?
- **Requirement:** does SCI require information that OTel treats as optional or
  does not define?
- **Governance:** does the change belong to this Assembly, the OTel SIG, or
  another GSF group?

## How to Handle a Delta

1. State the difference in plain language.
2. Cite the relevant SCI requirement and existing OTel precedent.
3. Reuse or convert existing OTel data where that preserves meaning.
4. Identify information lost in the conversion or mapping.
5. Propose something new only when the remaining gap is clear.
6. Record whether the delta is resolved, still open, or outside this Assembly.
