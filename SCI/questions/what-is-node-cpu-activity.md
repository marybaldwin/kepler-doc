# What Is Node CPU Activity?

Status: working explanation of current Kepler behaviour, not an Assembly
decision.

## Plain-English Answer

**Node CPU activity is the share of the machine's total processor time that was
busy rather than idle during a measurement interval.**

A Node is one machine running workloads. It can have several processor cores, so
Kepler considers their combined available time.

For example, four CPU cores observed for 10 seconds provide 40 CPU-seconds of
capacity. If the cores were busy for a combined 10 CPU-seconds, the Node CPU
activity ratio is:

`10 busy CPU-seconds / 40 available CPU-seconds = 25%`

Kepler reads the relevant CPU-time counters from Linux `/proc/stat`. In the
current calculation, idle and I/O-waiting time are treated as not active.

## How Kepler Uses It

Node CPU activity is separate from the hardware energy reading:

- The hardware power source says how much energy the Node used.
- Linux CPU activity says how busy the processors were.
- Kepler uses the activity ratio to divide Node energy into active and idle
  shares.

If Node energy during an interval corresponds to 40 watts of average power and
CPU activity is 25%, current Kepler calculates:

- Active power: `40 W × 25% = 10 W`
- Idle power: `40 W − 10 W = 30 W`

Kepler then uses each workload's separate CPU-time share to attribute part of the
10 active watts to that workload.

## What It Is Not

Node CPU activity is:

- not an energy measurement;
- not the activity of one Pod or container;
- not a count of completed requests or jobs; and
- not SCI's R, the useful-work unit.

It is an allocation proxy used by current Kepler. Because SCI E is energy rather
than utilisation, the attribution method and treatment of idle or reserved
energy must be disclosed.

## Sources

- [Current Kepler CPU-usage calculation](https://github.com/sustainable-computing-io/kepler/blob/main/internal/resource/procfs_reader.go)
- [Current Kepler data-flow documentation](https://github.com/sustainable-computing-io/kepler/blob/main/docs/developer/design/architecture/data-flow.md)
- [Shared-kitchen analogy](../analogies.md#what-node-cpu-activity-means)
