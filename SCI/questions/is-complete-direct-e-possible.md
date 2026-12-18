# Is Fully Direct Measurement of SCI E Possible?

Status: working analysis, not an Assembly decision.

## Research Note and SCI Baseline

SCI E includes energy consumed by all hardware reserved or provisioned inside the
software boundary, including significant supporting systems. The published SCI
specification encourages granular real-world data and permits models when the
necessary real-world data cannot be obtained. Boundary and method disclosure are
mandatory.

The objective is not to redefine E around what Kepler can currently observe.

## Plain-English Answer

**Kepler's incomplete coverage is partly an addressable product gap and partly a
fundamental measurement limit. Fully direct E is possible only when the physical
meter boundary and the software boundary align.**

Current Kepler can improve coverage through more CPU power sources, HWMon, GPU
telemetry, Redfish platform power, and future hardware backends. Those are
addressable coverage questions.

However, no physical sensor can directly identify which logical workload owns
each joule on a shared machine. The sensor sees hardware; SCI describes software.
Mapping between them requires an allocation rule even when the hardware total is
measured perfectly.

## Three Different Questions

| Question | Answer |
| --- | --- |
| Can the physical machine's energy be measured directly? | Often yes, if a suitable whole-machine, rack-level, server-management, or external meter is available. |
| Can every component in the SCI software boundary be measured? | Sometimes, but distributed infrastructure, networks, cooling, managed services, and supporting systems make this difficult and expensive. |
| Can a shared workload's exact energy be directly sensed? | Usually no. Workloads do not have separate physical meters, so allocation is needed. |

## Concrete Examples

### Dedicated Device

Suppose one application runs on a dedicated kiosk connected to an external
electricity meter. If the declared boundary is the kiosk:

- the meter can include CPU, memory, storage, display, and idle consumption;
- no other workload shares the device; and
- E can be close to directly measured for that boundary.

If the application also depends on a remote API, network equipment, monitoring,
or a data centre, those supporting systems expand the boundary and require
additional measurement or modelling.

### Shared Kubernetes Node

Suppose a whole-Node meter reports 10 kWh and several workloads share the Node.
The 10 kWh can be directly measured at Node scope. No meter identifies the exact
share for each Pod. Kepler must use workload activity to attribute part of the
measured total.

This is not merely a Kepler defect; it is the physical-versus-logical boundary
problem.

## Is Totally Direct Measurement the Goal?

No. The goal is the most faithful, granular, actionable SCI calculation
practical for the declared boundary—not measurement purity.

A useful working principle is:

> **Measurement-first, not measurement-only.**

This means:

1. use the best real-world data available;
2. maximise sensor coverage where the value justifies the effort;
3. preserve the measured hardware total;
4. use disclosed models only where direct observation cannot answer the software
   allocation question; and
5. report uncertainty, exclusions, boundary, and method honestly.

This is a practical evidence ladder, not a formal SCI hierarchy:

1. direct measurement whose physical scope matches the SCI boundary;
2. measured hardware totals with disclosed allocation, as with current Kepler
   workload energy;
3. provider-supplied telemetry with known provenance and method; and
4. models or proxies where measurement is unavailable.

Cost-based data, if used, belongs in the model/proxy category rather than a
separate formal SCI method.

## Kepler's Role

Kepler is valuable because it moves cloud-native E much closer to real-world
measurement:

- it anchors workload estimates to hardware-backed data when accessible;
- it preserves Node-level energy visibility;
- it makes the allocation method testable; and
- it exposes gaps that OTel needs to represent, including source, scope,
  attribution, idle/reserved energy, and supporting-system coverage.

Kepler should not claim that one component meter or attributed workload metric is
automatically complete SCI E. That would be a blind spot. Explicitly reporting
the measured scope and allocation lineage turns the limitation into disclosed,
useful evidence.

## E, I, M, and R Check

- **E:** direct measurement is possible only where physical and software
  boundaries align; shared and distributed E requires composition or allocation.
- **I:** comes from a separate location- and time-specific grid source and must
  align with the E interval.
- **M:** requires lifecycle data and `TE × TS × RS`; it is normally not directly
  measured at runtime.
- **R:** useful work must be defined and counted by the application; CPU activity
  is not R.

## OTel Implication

OTel should support a chain of evidence rather than a single
`measured/modelled` label:

- measurement source;
- physical hardware scope;
- software boundary;
- derivation and allocation method;
- included and excluded components;
- time window; and
- provenance.

The conventions should let a backend tell which parts of E were measured,
derived, attributed, provider-supplied, or modelled.

## Sources

- [Published SCI specification](https://github.com/Green-Software-Foundation/sci/blob/main/SPEC.md)
- [Assembly Research Note](../research-note.md)
- [Current Kepler README](https://github.com/sustainable-computing-io/kepler/blob/main/README.md)
- [Current Kepler power-attribution guide](https://github.com/sustainable-computing-io/kepler/blob/main/docs/developer/power-attribution-guide.md)
- [Kepler direct-measurement working answer](is-kepler-direct-measurement.md)
- [Possible solution inventory](../possible-solutions.md)
