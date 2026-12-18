# Is Kepler Direct Measurement of SCI E?

Status: working analysis of current Kepler and the published SCI specification,
not an Assembly decision.

## SCI Baseline

The published SCI specification formally describes two main quantification
approaches:

1. measurement using real-world data; and
2. calculation using models.

It encourages granular real-world data and permits best-estimate models when
that data is unavailable. It does not define cost basis as a separate third
quantification category. A spend-based estimate is better described as a model
or proxy, with assumptions disclosed.

## Plain-English Answer

**Kepler is measurement-led, but its workload E is usually a hybrid of
measurement and modelled attribution.**

The correct classification depends on the scope:

| Kepler value | Classification | Why |
| --- | --- | --- |
| Total energy reported for an accessible hardware zone | Real-world telemetry at that hardware scope | It comes from a hardware/OS power source such as RAPL or HWMon. |
| Power derived from a cumulative energy counter | Measurement-derived calculation | Kepler calculates `change in energy / time`; it does not invent the underlying energy. |
| Node active and idle energy | Modelled split of hardware energy | Kepler applies the Node CPU activity ratio. |
| Pod, container, process, or VM energy | Hybrid: measured base plus modelled attribution | Kepler assigns active energy using CPU-time shares rather than a dedicated workload sensor. |
| Cost-based energy estimate | Not a current Kepler path | Kepler does not infer energy from cloud spend or an electricity bill. |

Therefore it is too broad to say "Kepler directly measures E" without naming the
scope. A more accurate statement is:

> Kepler can directly read hardware-reported energy at Node or component scope,
> then uses a model to attribute part of that energy to workloads.

## Concrete Example

Suppose a RAPL hardware zone reports that a Node consumed 400 joules during an
interval:

1. **400 J total Node-zone energy:** hardware-reported measurement for that zone.
2. **100 J active and 300 J idle:** modelled split if CPU activity was 25%.
3. **20 J assigned to one container:** modelled attribution if it represented
   20% of the relevant CPU time.

The container's 20 J has a measured foundation, but no sensor directly measured
20 J at that container.

In this example:

- **Modelled allocation** is the rule that divides 400 J into 100 J active and
  300 J idle.
- **Measured foundation plus modelled attribution** means the container's 20 J
  is anchored to the real 400 J total, but its individual share was selected by
  the CPU-time rule rather than measured by a container meter.

"Modelled" means rule-based, not invented. The rule and its limitations must be
disclosed.

## Does This Equal Complete SCI E?

Not automatically. SCI E includes all hardware reserved or provisioned inside
the software boundary. A Kepler hardware zone may omit other CPU zones, GPUs,
storage, networking, cooling, or supporting systems. Current Kepler workload
attribution also assigns active energy while leaving the treatment of idle or
reserved energy open for SCI.

Kepler is closest to direct measurement of E when:

- the hardware source covers the full declared boundary;
- the resource is dedicated or shared energy has an SCI-consistent allocation;
- idle and reserved capacity are included;
- the time window matches I and R; and
- joules are converted to SCI's kWh.

## OTel Implication

OTel should not attach one blanket method label to all Kepler output. It needs
enough provenance to distinguish:

- measured hardware energy;
- power derived from measured energy;
- active/idle allocation;
- workload attribution; and
- any provider-supplied or modelled source.

This preserves the project principle: **measured or modelled, with the method
disclosed.**

## E, I, M, and R Check

- **E:** Kepler provides strong measurement-led evidence, but scope and
  attribution determine whether a particular value is measured, derived, or
  modelled.
- **I:** not supplied by Kepler; it must be location-based and time-aligned with
  E.
- **M:** not supplied by Kepler; embodied allocation remains `TE × TS × RS`.
- **R:** workload CPU activity is not useful work and does not define R.

## Sources

- [Published SCI specification](https://github.com/Green-Software-Foundation/sci/blob/main/SPEC.md)
- [Assembly Research Note](../research-note.md)
- [Kepler power-attribution guide](https://github.com/sustainable-computing-io/kepler/blob/main/docs/developer/power-attribution-guide.md)
- [What Node CPU activity means](what-is-node-cpu-activity.md)
