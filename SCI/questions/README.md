# Working Answers

This directory records answers to project questions before they become formal
Assembly positions or decisions.

Each answer must:

1. Review [`../GOAL.md`](../GOAL.md).
2. Review relevant terms in [`../glossary.md`](../glossary.md).
3. Review relevant sections of [`../research-note.md`](../research-note.md).
4. Identify the exact Research Note detail that establishes the baseline.
5. Preserve that detail while translating it into plain language.
6. Compare the Research Note's SCI and OTel sides to find deltas.
7. Check and update [`../deltas.md`](../deltas.md).
8. Lead with a plain-language answer.
9. Use a concrete example from [`../use-cases.md`](../use-cases.md), or label the
   example as hypothetical.
10. Explain which SCI or OTel principle the example demonstrates.
11. State the relevant delta or open decision.
12. Use the shared project language consistently.
13. Mark conclusions as working analysis unless the Assembly has decided them.

## Answer Pattern

- **Research Note baseline**
- **Plain-English answer**
- **Concrete example**
- **Principle connection**
- **Delta or open decision**

## Recorded Questions

- [`i-location-and-time.md`](i-location-and-time.md) - Does the location- and
  time-based nature of I matter in OpenTelemetry?
- [`kepler-hardware-sensors.md`](kepler-hardware-sensors.md) - Does Kepler
  measure power from hardware sensors?
- [`what-is-rapl.md`](what-is-rapl.md) - What is RAPL, and what does it measure
  for Kepler?
- [`is-kepler-core-to-sci.md`](is-kepler-core-to-sci.md) - Is Kepler core to the
  SCI mission, and how does it help?
- [`kepler-hardware-or-cloud-data.md`](kepler-hardware-or-cloud-data.md) - Does
  Kepler need hardware sensors, or can it read cloud data?
- [`what-is-node-cpu-activity.md`](what-is-node-cpu-activity.md) - What does Node
  CPU activity mean in Kepler's attribution calculation?
- [`is-kepler-direct-measurement.md`](is-kepler-direct-measurement.md) - Does
  Kepler provide direct measurement of SCI E, or a modelled value?
- [`is-complete-direct-e-possible.md`](is-complete-direct-e-possible.md) - Is
  Kepler's incomplete SCI E coverage a blind spot, and is fully direct
  measurement possible?
- [`is-infrastructure-always-physical.md`](is-infrastructure-always-physical.md) -
  whether infrastructure always means physical equipment in SCI and Kepler
- [`most-recent-and-continual-use.md`](most-recent-and-continual-use.md) - which
  shared case is newest and which provides the strongest evidence of continual
  SCI use
