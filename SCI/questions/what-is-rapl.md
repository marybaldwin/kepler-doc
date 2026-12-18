# What Is RAPL?

Status: working explanation, not an Assembly decision.

## Plain-English Answer

**RAPL means Running Average Power Limit.** It is a processor feature that can
report accumulated energy for parts of a machine and can also support power
limits.

Despite the name, Kepler mainly uses RAPL's **energy counters**. On Linux, the
powercap interface exposes a cumulative `energy_uj` value in microjoules.
Available zones can represent a CPU package and, depending on the machine, cores,
DRAM, uncore components, or the broader PSys platform zone.

RAPL is not a physical meter plugged into the wall, and it does not directly
measure an individual pod or container. It reports energy for the hardware zone
the processor exposes.

## Concrete Example

Hypothetical example:

1. Kepler reads a RAPL package counter.
2. Ten seconds later, the counter has increased by 360 joules.
3. Kepler derives average power for that interval:
   `360 joules / 10 seconds = 36 watts`.
4. Kepler can then attribute part of the active energy to workloads using its
   workload-attribution method.

The 360 joules are the hardware-zone reading. The 36 watts are derived from that
energy change. A pod's share is attributed rather than directly sensed.

## SCI and OTel Connection

For SCI, RAPL can provide evidence for E, the energy used by software. It does
not automatically provide complete E:

- SCI uses kWh, while RAPL reports microjoules through Linux.
- RAPL coverage depends on the available hardware zones and may not include the
  whole software boundary.
- The hardware reading still has to be associated with the software and its
  reserved or provisioned capacity.
- RAPL does not provide I, M, or R.

For OTel, the quantity should reuse a source-neutral energy convention such as
`hw.energy` or `hw.host.energy` where the scope fits. `rapl` describes how the
value was obtained; it should not define the general metric name.

This follows the project principles: **measured or modelled, with the method
disclosed**, and **reuse existing OpenTelemetry conventions where suitable**.

## Sources

- [Linux powercap documentation](https://www.kernel.org/doc/html/latest/power/powercap/powercap.html)
- [Kepler hardware-sensor working answer](kepler-hardware-sensors.md)
