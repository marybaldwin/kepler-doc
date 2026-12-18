# Is Kepler Core to the SCI Mission?

Status: working analysis, not an Assembly decision.

## Research Note Baseline

The fixed core is the SCI formula and method:

`SCI = (E × I + M) / R`

The Assembly's task is to represent that method faithfully in OpenTelemetry,
reusing suitable conventions. The Research Note treats Kepler as prior art and
implementation evidence that workload energy can be collected in production.
The project guardrails explicitly say that Kepler is not a privileged or
normative design.

## Plain-English Answer

**Kepler is not core to the SCI specification, but it is strategically important
to making SCI practical in cloud-native systems.**

SCI must work without Kepler and outside Kubernetes. Kepler's special value is
that it turns E—the energy used by software—from an abstract formula input into
operational telemetry associated with Nodes, Pods, containers, and workloads.

In short:

> SCI gives Kepler's energy data a consistent carbon meaning. Kepler gives SCI a
> credible cloud-native data path.

## How Kepler Helps

1. **Makes E observable.** It reads energy or power from hardware sources and
   exposes energy at Node and Pod level.
2. **Connects hardware to software.** It attributes shared hardware energy to
   containers and workloads, showing where energy goes.
3. **Provides prototype evidence.** It can test whether proposed OTel conventions
   are emit-able, queryable, sufficiently accurate, and affordable in production.
4. **Exposes the real deltas.** Its telemetry makes unit, sensor coverage,
   active-versus-reserved energy, attribution, method, temporality, and
   cardinality questions concrete.
5. **Creates an adoption path.** Kubernetes and observability teams can work with
   energy through their existing Prometheus and cloud-native workflows.
6. **Supports action.** Workload visibility can help teams compare releases,
   identify energy-heavy services, and combine energy with location- and
   time-specific grid intensity for carbon-aware decisions.

## Concrete SCI Example

Hypothetical example:

- Kepler supplies 3,600,000 joules of workload-energy evidence for a disclosed
  boundary and time window. That converts to `E = 1 kWh`.
- A grid-data source supplies location-based `I = 200 gCO2e/kWh` for the same
  location and time.
- Hardware lifecycle data supplies allocated `M = 20 gCO2e`.
- The application reports `R = 10,000 requests` as its useful work.

The calculation is:

`SCI = ((1 × 200) + 20) / 10,000 = 0.022 gCO2e per request`

Kepler helped supply E. It did not supply or define I, M, R, the software
boundary, or the complete SCI method.

A published NTT DATA example also combined Kepler with the Carbon Aware SDK in a
Kubernetes scheduler that could move work toward lower-carbon locations. This
shows the operational value of combining workload energy with location- and
time-specific I; it is implementation evidence rather than a complete or
normative SCI design.

## Principle Connection

Kepler supports three project principles:

- **Reuse existing cloud-native energy tooling.**
- **Measured or modelled, with the method disclosed.**
- **Prototype evidence, not a privileged or normative design.**

For OTel adoption, Kepler can demonstrate that source-neutral energy conventions
compose with existing `hw.*`, `system.*`, `k8s.*`, and `container.*` context.
The conventions must still work for another exporter, a wall-power meter, a
cloud-provider estimate, or a non-Kubernetes environment.

## Delta or Open Decision

Kepler does not resolve these questions by itself:

- whether its attributed workload energy covers SCI's reserved or provisioned
  boundary;
- how joules are converted and composed with SCI's kWh;
- how measurement source, hardware scope, and attribution method are disclosed;
- how E aligns with the location and time of I;
- how M and R are represented;
- whether the completed SCI score is emitted or calculated in a backend; and
- whether new hardware representation belongs to this Assembly or the GSF
  hardware group.

The strategic guardrail is therefore:

**Use Kepler as a reference implementation and adoption bridge, but never make it
a requirement for SCI or encode its current implementation into the standard.**

## E, I, M, and R Check

- **E:** Kepler's primary contribution; unit, boundary, scope, attribution, and
  method still require explicit treatment.
- **I:** Kepler can provide the workload time and location context needed for
  alignment, but a valid location-based grid-intensity source is separate.
- **M:** Kepler does not provide the required `TE × TS × RS` lifecycle allocation.
- **R:** workload identity or CPU time is not automatically useful work; the
  application must define and count a consistent functional unit.

## Sources

- [Core task and guardrails](../GOAL.md)
- [Assembly Research Note](../research-note.md)
- [Kepler connection](../knowledge.md#kepler-connection)
- [NTT DATA and Intesa Sanpaolo use-case summary](../use-cases.md#6-ntt-data-and-intesa-sanpaolo)
- [Kepler hardware-sensor working answer](kepler-hardware-sensors.md)
