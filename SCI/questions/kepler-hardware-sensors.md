# Does Kepler Measure Power from Hardware Sensors?

Status: working analysis, not an Assembly decision.

Checked on 29 July 2026 against current Kepler `main` at commit
`c96a40cc7f590ec791a931f82d0a5c962daf1de1`, the Assembly goal, glossary,
Research Note, and delta register.

## Research Note Baseline

The fixed SCI definition requires E to include energy consumed by all hardware
reserved or provisioned for the software boundary. E may be measured with
real-world data or calculated with a model, but the quantification method and
boundary must be disclosed.

The OTel landscape already provides energy Counters in joules through
`hw.energy` and `hw.host.energy`, and power Gauges in watts through `hw.power`
and `hw.host.power`. The Research Note recommends reporting energy in preference
to power where it is available.

Kepler is implementation evidence for how cloud-native energy tooling works. It
is not a privileged or normative design for the Assembly.

## Plain-English Answer

**Yes, at the hardware or node level—but not directly for each pod or
container.**

Kepler's project-level description is that it measures energy consumption at Pod
and Node level by reading hardware sensors, attributes it to containers, and
provides per-workload visibility into where energy goes.

RAPL/powercap is one current CPU power source, not the limit of Kepler's design.
The project may extend CPU power sources beyond RAPL. With RAPL, available
hardware zones may include CPU package, cores, DRAM, uncore, or PSys. Kepler
calculates power from the change in energy over time:

`power = change in energy / elapsed time`

Kepler also has experimental support for:

- HWMon sensors that expose energy, power, or voltage and current;
- NVIDIA GPU measurement; and
- whole-platform power through a Redfish BMC.

Pods, containers, processes, and VMs normally do not have their own hardware
sensors. Kepler assigns them a share of the node's active energy based on their
share of CPU time. Those workload values are attributed values, not direct
per-workload sensor readings.

## Concrete Example

Hypothetical RAPL example:

1. A node's RAPL counter increases by 400 joules over 10 seconds.
2. Kepler derives an average 40 watts for the hardware zone during that interval.
3. If node CPU utilisation makes 10 watts of that active power, and a pod used
   20% of node CPU time, Kepler attributes 2 watts to the pod.

The 400-joule node-zone reading came from hardware. The pod's 2-watt value came
from an allocation rule.

## Principle Connection

This demonstrates the principle **"measured or modelled, with the method
disclosed."** A direct hardware reading and a workload attribution are both
useful, but they are not the same kind of evidence.

It also supports the reuse-first principle. Kepler's hardware energy is a strong
implementation example for reusing OTel `hw.energy` or `hw.host.energy`, with
existing Kubernetes, container, and system context where suitable.

## Delta or Open Decision

Six deltas matter:

1. **Direct versus attributed:** OTel needs enough method information to show
   whether a value came directly from a sensor or was assigned to a workload.
2. **Energy versus power:** RAPL exposes cumulative energy and Kepler derives
   watts; some HWMon or Redfish sources expose watts and Kepler derives energy.
   The metric unit alone does not reveal the source direction.
3. **Hardware coverage:** a RAPL CPU zone is not automatically the whole machine.
   A full SCI boundary may also include GPUs, memory, storage, networking, or
   supporting systems.
4. **Active versus reserved:** current Kepler attributes active energy to
   workloads using CPU time. SCI E includes hardware reserved or provisioned for
   the software, so a Kepler pod-energy metric cannot automatically be treated as
   complete E without an SCI-consistent rule for idle or reserved energy.
5. **Current versus legacy Kepler:** version 0.10 and later is a ground-up
   rewrite. Claims about eBPF, model-server estimation, or older meter coverage
   from 0.9-era documentation must not be assumed to describe current Kepler.
6. **Source-neutral conventions:** RAPL is an example, not Kepler's definition.
   OTel names should describe energy, power, hardware scope, and workload—not
   encode `rapl` or another power-source implementation into the metric name.

## E, I, M, and R Check

- **E:** directly relevant. Kepler supplies useful measured and attributed
  energy evidence, but unit, source, scope, allocation, and idle/reserved-energy
  deltas remain.
- **I:** Kepler's hardware reading does not supply location- and time-specific
  grid carbon intensity.
- **M:** it does not by itself supply total embodied emissions or the
  `TE × TS × RS` allocation.
- **R:** CPU time is an attribution input, not necessarily useful work. A pod's
  CPU share does not define a functional unit such as a request, user, job, or
  device.

## Sources

- [Current Kepler README](https://github.com/sustainable-computing-io/kepler/blob/main/README.md)
- [Current Kepler power-attribution guide](https://github.com/sustainable-computing-io/kepler/blob/main/docs/developer/power-attribution-guide.md)
- [Current Kepler metrics reference](https://github.com/sustainable-computing-io/kepler/blob/main/docs/user/metrics.md)
- [Current Kepler node calculation](https://github.com/sustainable-computing-io/kepler/blob/main/internal/monitor/node.go)
- Kepler project description and CPU power-source extensibility note supplied by
  Mary on 29 July 2026
