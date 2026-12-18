# Possible Solutions for Kepler and SCI E

Status: candidate solution inventory. These are not Kepler roadmap commitments,
Assembly decisions, or proposed OTel conventions.

The shorter, prioritised working backlog is
[`kepler-roadmap-ideas.md`](kepler-roadmap-ideas.md).

## Goal

Move from a partial hardware reading toward the most faithful, granular, and
disclosed representation of SCI E that is practical for a software boundary.

The working principle is:

> **Measurement-first, not measurement-only.**

Kepler should measure as much real energy as practical, preserve the original
measurements, and disclose any derivation or allocation needed to connect
physical hardware to logical workloads.

No single solution makes a shared, distributed software system fully measurable.
The candidates below form layers that can be combined.

## 1. Expand Direct Measurement Coverage

### More CPU Power Sources

Extend Kepler's pluggable CPU power-source design beyond the sources currently
available. This can improve architecture, processor, operating-system, and
provider coverage without making RAPL part of the general energy definition.

Key requirement: keep metric names source-neutral and disclose which backend
produced the value.

### Whole-Machine Meters

Prefer a whole-machine source when one is available and the SCI boundary needs
the whole host. Possible inputs include:

- a broad platform energy zone;
- a server-management controller;
- an external machine meter; or
- a provider-exposed whole-host reading.

This can capture components that a CPU-package counter misses. It still cannot
identify each shared workload's exact share.

### Whole-Rack or Power-Distribution Meters

Integrate rack-level or power-distribution measurements where operators control
the data centre. These can capture power-supply losses and equipment omitted by
component sensors.

The solution needs a clear allocation from rack to host and from host to
workload, with protection against double counting lower-level meters.

### Redfish Server-Management Data

Develop and validate Kepler's Redfish support as a broader platform-power source.
Redfish travels through an API, but its underlying value can come from physical
server-management hardware.

Open questions include availability, refresh rate, credentials, vendor
differences, and whether the reading covers the full server.

### GPU and Other Accelerators

Expand and stabilise GPU measurement, then support other accelerator types where
credible telemetry exists.

Allocation should use accelerator-specific process or workload evidence rather
than assuming CPU time represents accelerator energy.

### Memory Energy

Use memory-domain hardware counters where available. Where direct counters are
missing, evaluate a disclosed model based on reserved capacity and activity.

SCI requires reserved or provisioned hardware, so memory allocation should not be
reduced to utilisation alone.

### Storage Energy

Add storage-device or storage-service energy inputs where available. Candidates
include device telemetry, measured storage-system totals, provider data, or
models based on provisioned capacity and I/O.

The method must distinguish capacity reserved for the software from observed
reads and writes.

### Network Energy

Integrate measured network-equipment totals or a disclosed network-energy model.
Network paths often cross infrastructure that a workload cannot observe, so
provider and public reference data may be necessary.

Avoid implying that transferred bytes are themselves energy; they are a model
input.

### Data-Centre Overhead

Include energy needed to operate the data centre, such as cooling and power
conversion. Possible paths include:

- direct facility and cooling measurements;
- a measured, time-specific efficiency factor; or
- a disclosed provider-supplied or modelled efficiency factor.

A generic annual value may be usable when nothing better exists, but its lower
time and location resolution should be visible.

### External-Meter Input

Allow laboratory, wall-power, rack, or facility meters to feed the same
source-neutral energy pipeline as in-host sensors.

External meters can validate in-host readings and support dedicated devices.
They need time synchronisation and a reliable link to the hardware and software
boundary they cover.

### Cloud-Provider Power Sources

Create a pluggable path for provider-supplied energy or power data when public-
cloud VMs cannot access host sensors.

The source must be classified accurately:

- hardware measurement exposed by the provider;
- provider-calculated allocation;
- provider model or estimate; or
- cost- or usage-based proxy.

Provider data should not be relabelled as direct Kepler hardware measurement.

### Automatic Capability Discovery

At startup, detect which energy zones, devices, accelerators, platform meters,
and provider sources are available.

Publish the selected sources and missing capabilities so an operator knows what
Kepler can and cannot see before using the data for SCI.

## 2. Improve Workload and Boundary Allocation

### Resource-Specific Attribution

Use the best available activity signal for each energy domain:

- CPU time for CPU active energy;
- accelerator process data for GPU or accelerator energy;
- reserved capacity and activity for memory;
- provisioned capacity and I/O for storage; and
- measured or modelled traffic paths for networking.

This is more faithful than using CPU activity as a universal proxy.

### SCI-Consistent Idle-Energy Allocation

Define candidate policies for assigning idle energy to software that reserves or
provisions the hardware.

Possible evidence includes:

- exclusive ownership;
- Kubernetes resource requests;
- dedicated node pools;
- tenant or namespace reservations;
- capacity reservations; and
- declared shares of a software boundary.

The policy must conserve the measured total and avoid allocating the same idle
energy more than once.

### Reserved-Capacity Evidence

Collect reservation and provisioning information separately from utilisation.
CPU time says what ran; reservations say what capacity was held for the software.

This distinction is necessary because SCI E includes reserved or provisioned
hardware, not only energy associated with active use.

### Dedicated-Resource Fast Path

Detect or declare when one software boundary exclusively owns a machine or
device. In that case, the whole measured energy—including idle energy—can be
assigned without a shared-workload model.

The exclusivity claim and time window must be verifiable.

### Unattributed-Energy Bucket

Expose energy that cannot yet be assigned instead of silently discarding it.

For every physical scope and interval:

`measured total = attributed energy + unattributed energy`

This makes gaps visible and supports later refinement without inventing
precision.

### Energy-Conservation Checks

Continuously verify that component, active, idle, workload, and unassigned values
reconcile with the measured source according to the declared model.

These checks should identify double counting, missing workloads, counter resets,
wraparound, and overlapping meters.

### Multi-Node Software Boundaries

Provide a way to group energy from multiple Nodes and supporting systems into one
declared software boundary.

The grouping needs stable identity, matching time windows, and safeguards against
including the same resource in more than one calculation unintentionally.

### Shared-Service Allocation

Define how databases, gateways, observability, build systems, backup, failover,
and other shared services contribute to a software boundary.

Possible allocation evidence includes requests, transactions, data volume,
reserved capacity, or another disclosed functional relationship. One universal
rule is unlikely to fit every service.

### Boundary Manifest

Create a machine-readable description of:

- included software components;
- physical and cloud resources;
- significant supporting systems;
- expected energy sources;
- allocation relationships; and
- declared exclusions.

This could sit outside hot-path telemetry while giving a backend the context
needed to compose E.

### Kepler Self-Overhead

Measure or bound the energy and resource overhead introduced by Kepler itself.
State whether that overhead is included in the monitored software boundary.

## 3. Make Coverage, Method, and Quality Explicit

### Measurement-Lineage Metadata

For every energy value, preserve whether it is:

- directly reported by a hardware or operating-system source;
- derived from measured power or energy;
- split into active and idle shares;
- attributed to a workload;
- supplied by a provider; or
- modelled from another proxy.

Do not apply one blanket "measured" label to all Kepler output.

### Physical-Scope Metadata

Identify exactly what the source covers, such as CPU package, DRAM, accelerator,
whole host, rack, or facility.

Hardware scope should be separate from the logical software boundary.

### Coverage Report

Produce an inventory showing:

- components measured;
- components modelled;
- components attributed;
- missing components;
- included idle or reserved energy; and
- supporting systems outside current coverage.

Prefer an honest inventory over a single "completeness percentage" that could
imply false precision.

### Method and Configuration Provenance

Record the Kepler version, power-source backend, zone selection, sampling
interval, attribution version, relevant configuration, and model identifiers.

This makes results reproducible and prevents current and legacy Kepler behaviour
from being combined.

### Uncertainty and Data-Quality Signals

Where credible, attach information such as:

- meter accuracy or published variation;
- model uncertainty;
- stale or missing samples;
- provider resolution;
- calibration date; and
- fallback use.

Uncertainty should not be invented where it cannot be supported.

### Explicit Missing-Data Behaviour

When no production meter is available, fail clearly or expose a no-data status.
Do not silently use synthetic values.

If a modelled fallback is introduced in the future, require explicit
configuration and method disclosure.

### Time Synchronisation

Align hardware readings, workload activity, provider data, and later I values to
compatible time windows.

This prevents energy from one interval being multiplied by the carbon intensity
of another.

## 4. Compose Kepler with OpenTelemetry and SCI

### Reuse Existing OTel Energy Conventions

Map suitable physical measurements to existing `hw.energy`, `hw.host.energy`,
`hw.power`, and `hw.host.power` conventions.

Reuse `system.*`, `k8s.*`, and `container.*` context where suitable. Introduce
new fields only for documented gaps such as source method, boundary composition,
or allocation lineage.

### Keep Metric Names Source-Neutral

Do not place `rapl`, `redfish`, a cloud-provider name, or another implementation
inside the general energy metric name.

Represent the source and method through controlled metadata.

### Define Joule-to-kWh Composition

Keep OTel energy in joules where existing conventions require it, and define a
consistent backend conversion to SCI's kWh:

`1 kWh = 3,600,000 J`

Avoid duplicating the same energy in both units in ways that can be summed twice.

### Align E with I

Connect the energy interval to the correct location-based grid region, effective
time, method, and provenance for I.

Kepler does not need to own the grid-data source, but its energy telemetry must
be composable with it.

### Compose M and R Separately

Join Kepler's E evidence with:

- embodied-emissions data and the `TE × TS × RS` allocation for M; and
- an application-defined count of useful work for R.

CPU activity and workload identity must not be mistaken for R.

### Calculation Record

Consider a completed SCI calculation record that links:

- E inputs and their coverage;
- I and its location/time/method;
- M and its allocation;
- R and its meaning;
- the software boundary;
- conversions and models; and
- the resulting SCI rate.

Whether this is emitted, derived in a backend, or both remains an Assembly
decision.

## 5. Validate and Build Confidence

### External-Meter Calibration

Compare Kepler readings with trusted whole-device, rack, or laboratory meters
under controlled workloads.

Use the results to document bias and coverage, not to assume one calibration
applies to every machine.

### Dedicated-versus-Shared Tests

Run the same workload:

- alone on a dedicated machine;
- alongside controlled competing workloads; and
- under different idle and reservation conditions.

This tests whether attribution behaves predictably when the physical total stays
measurable but ownership changes.

### Cross-Hardware Test Matrix

Test different processor architectures, meter backends, GPU types, server
vendors, cloud environments, and missing-sensor scenarios.

Publish which combinations provide component, host, or workload coverage.

### Component-Reconciliation Tests

Where component and whole-machine meters coexist, compare their totals and
document expected gaps such as power-supply losses or unmetered devices.

Do not sum overlapping scopes without an explicit composition rule.

### End-to-End SCI Prototype

Build one prototype that combines:

1. Kepler energy;
2. location- and time-specific I;
3. allocated M;
4. application-defined R; and
5. a disclosed software boundary.

The prototype should run through a general-purpose OTel pipeline and backend,
showing that the proposed conventions are useful beyond Kepler.

### Action-Oriented Evaluation

Test whether the resulting data supports real decisions:

- compare two releases;
- identify an energy-heavy workload;
- consolidate or resize reserved capacity;
- move work to a lower-carbon time or location; and
- compare the same useful work under a consistent boundary and method.

SCI is a rate, not a total, so evaluations must include R.

## Recommended First Moves

These are working priorities, not commitments:

1. **Publish source and scope clearly.** Users should know which meter, hardware
   zone, and method produced every value.
2. **Expose a coverage report and unattributed energy.** Make missing components
   and unallocated idle energy visible.
3. **Design an SCI-consistent idle/reserved allocation.** Use reservation
   evidence as well as activity.
4. **Stabilise broader host measurement.** Advance whole-machine and Redfish
   paths while preserving component readings.
5. **Use resource-specific attribution.** Do not make CPU time the universal
   proxy for GPU, memory, storage, and network energy.
6. **Map Kepler to existing OTel conventions.** Prove a source-neutral path using
   `hw.*`, `system.*`, `k8s.*`, and `container.*`.
7. **Validate against external meters.** Quantify coverage and attribution
   behaviour on dedicated and shared systems.
8. **Build one end-to-end SCI prototype.** Combine E, I, M, and R without making
   Kepler a normative dependency.

## Review Questions for Every Candidate

- Does it improve measurement coverage, allocation, disclosure, or action?
- Does it preserve the fixed meaning of SCI E?
- Does it include reserved or provisioned hardware where required?
- Does it distinguish physical scope from software boundary?
- Does it conserve measured energy and avoid double counting?
- Does it disclose measured, derived, attributed, provider-supplied, or modelled
  lineage?
- Does it reuse existing OTel conventions before creating anything new?
- Can implementations other than Kepler use the same representation?
- Does the work belong to Kepler, the Assembly, an OTel SIG, a provider, or the
  GSF hardware group?
