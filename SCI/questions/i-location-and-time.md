# Does I's Location and Time Basis Matter in OpenTelemetry?

## Status

Working analysis, not an Assembly decision.

## Required Checks

- Project goal reviewed: complete
- Relevant glossary terms reviewed: complete
- Relevant research-note sections reviewed: complete
- Exact Research Note baseline definitions identified: complete
- Research Note detail preserved in the analysis: complete
- Known deltas reviewed: complete
- New deltas added to the register: complete
- Plain-language check: complete
- Concrete example included: complete
- Example connected to an explicit principle: complete
- Shared project language used consistently: complete

## Research Note Baseline

- I is region-specific grid carbon intensity in gCO2eq/kWh.
- SCI permits average, short-run marginal, or long-run marginal grid intensity
  and excludes market-based measures.
- I is location-based, and identical work in different regions or times can
  produce different SCI scores.
- OTel metrics can carry numeric values and time information, while existing
  `cloud.region` context identifies a cloud-provider region rather than defining
  the applicable electricity grid.

## Plain-Language Answer

Yes. Carbon intensity can change when the same software runs in another place or
at another time. OTel therefore needs to preserve which electricity-grid region,
time period, and permitted calculation method apply to I. A cloud-region label
alone is not enough.

## Concrete Example and Principle

[NTT DATA Japan](../use-cases.md#6-ntt-data-and-intesa-sanpaolo) combined Kepler
monitoring with carbon-aware scheduling so workloads could run in lower-carbon
locations. The same workload can use the same amount of energy but receive a
different SCI score because I changes by region and time.

This demonstrates the fixed SCI principle that I is location-based rather than
market-based. It also demonstrates the OTel reuse principle: `cloud.region` is
useful existing context, but it cannot replace the electricity-grid region,
effective time, and method needed to interpret I.

## Why It Matters

1. **Cloud region is not necessarily grid region.** OTel defines `cloud.region`
   as a geographic region within a cloud provider. SCI needs the region of the
   electricity grid supplying the energy.
2. **I changes while the workload stays put.** The resource may remain in one
   cloud region while the grid mix and its carbon intensity change over time.
3. **E and I must cover compatible periods.** A cumulative energy total cannot be
   multiplied safely by only the latest I sample when I changed during that
   period.
4. **The method changes the meaning.** Average, short-run marginal, and long-run
   marginal intensities are allowed by SCI but are not interchangeable.
   Market-based values are excluded.
5. **Different scores can be correct.** Identical work can have a different SCI
   score in another region or time. That is expected if the software boundary, R,
   and calculation method remain comparable.

## OTel Implications to Resolve

- Reuse `cloud.region` where it accurately describes workload location, but do
  not assume it identifies the electricity grid.
- Represent I with an effective timestamp or time window.
- Align I with the energy interval used for E.
- Carry enough provenance to identify provider, dataset, grid region, and method.
- Prevent an SCI calculation from silently accepting a market-based value.
- Test variable-I examples, including energy-weighted composition across time.
- Decide whether I is a Gauge or another representation; do not treat that as
  settled yet.

## Primary References

- [OTel `cloud.region` definition](https://opentelemetry.io/docs/specs/semconv/registry/attributes/cloud/)
- [OTel metrics data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/)
- [`../research-note.md`](../research-note.md)
- [`../deltas.md`](../deltas.md)
