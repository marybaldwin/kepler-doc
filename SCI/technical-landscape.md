# Technical Landscape

All technical analysis must pass the review test in
[`GOAL.md`](GOAL.md): SCI is fixed, representation is the task, existing OTel
conventions are reuse-first, and hardware-representation ownership remains open.

## Fixed Versus Open

| Fixed by SCI | Open for the Assembly |
| --- | --- |
| Formula: `(E × I + M) / R` | OTel representation of each component |
| SCI is a rate | Metrics, resources/entities, events, or derived values |
| Location-based I | Namespaces, names, units, and attributes |
| No offsets or neutralisations | Provenance and method-disclosure schema |
| Consistent functional unit | How R attaches to telemetry and composes |
| Boundary and method disclosure | What is required, recommended, or opt-in |
| Measurement or modelling allowed | Whether the composite score is emitted or derived |

## Representation Building Blocks

- **Metrics** fit numeric values over time. Instrument choice controls aggregation.
- **Resources/entities** identify the thing producing telemetry and may fit
  relatively static hardware or boundary properties.
- **Attributes** qualify measurements but require cardinality, privacy, cost, and
  verbosity discipline.
- **Events/logs** fit point-in-time records such as a completed SCI calculation.
- **Spans** fit operations with duration, not merely a completed calculation.

## Component Design Terrain

### E: Energy

Strong prior art exists:

- `hw.energy` and `hw.host.energy` are counters in joules.
- OTel recommends reporting energy rather than deriving it from sampled power.
- Kepler demonstrates hardware-backed Pod and Node energy collection, container
  attribution, and per-workload visibility.

Open issues include software boundary, workload attribution, reserved versus used
capacity, measurement versus estimation, aggregation temporality, and mapping
hardware energy to application work.

Kepler's CPU power-source design is not limited to RAPL. RAPL/powercap is one
current source, and additional sources may be added. Any OTel representation
should therefore describe the measured quantity, hardware scope, source method,
and attribution method without encoding one sensor technology into the metric
name.

### I: Carbon Intensity

The value varies by location and time. A usable representation may need:

- Value and unit
- Geographic or grid boundary
- Effective timestamp or time window
- Data provider and dataset
- Average, short-run marginal, or long-run marginal method
- Measured, supplied, or modelled provenance

These fields can create cardinality and provenance complexity.

### M: Embodied Emissions

SCI allocates embodied emissions as `M = TE × TS × RS`:

- TE: total embodied emissions
- TS: time share reserved for the software
- RS: resource share reserved for the software

The main representation fork is whether these values are runtime metrics,
properties of hardware resources/entities, calculation inputs, or a combination.
Data availability is often sparse or model-based and should be represented
honestly.

### R: Functional Unit

R is a modelling decision that describes useful work, such as a request, user,
job, transaction, or device. It:

- Turns emissions into a rate
- Must be consistent across components
- May require disclosed conversion factors
- May map to existing business or application telemetry
- Can introduce high-cardinality labels if modelled carelessly

### Complete SCI Calculation

A key decision is whether to standardise:

- Only the observable components, allowing backends to derive SCI
- A complete SCI result as a point-in-time event or metric
- Both components and completed calculations

Any design needs an end-to-end example showing units, time windows, boundaries,
aggregation, and the exact relationship to R.

## Cross-Cutting Design Tests

For every proposed field or signal, ask:

1. What user decision does it enable?
2. Is it fixed by SCI or introduced by the telemetry design?
3. Does an existing OTel convention already represent it?
4. What is its aggregation behaviour?
5. What boundary, time window, and method apply?
6. Could it expose sensitive data or create uncontrolled cardinality?
7. Can Kepler or another implementation produce it?
8. Can a general-purpose backend query and compose it?

## Implementation Constraints

- Reuse existing conventions and attributes where possible.
- Use flat attributes and a minimal useful schema.
- Use UCUM units; gCO2e requires explicit treatment.
- Assign appropriate requirement levels.
- Start new conventions at `development` stability.
- Provide codeowners and YAML definitions.
- Prototype before or alongside formal proposal work.
