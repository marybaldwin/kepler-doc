# SCI for OpenTelemetry Jobs to Be Done

These are working user hypotheses, not Assembly decisions.

## Software Engineer or SRE

When I operate a software system, I want carbon-relevant signals in the same
observability workflow as performance and reliability data, so I can identify and
verify changes that reduce carbon intensity.

## Sustainability Practitioner

When I calculate SCI, I want energy, carbon intensity, embodied emissions,
functional unit, boundary, and method data to have consistent meanings, so I can
compare calculations without reverse-engineering each tool's schema.

## Platform or Tooling Maintainer

When I instrument or export sustainability data, I want a vendor-neutral
OpenTelemetry contract, so my data can move between collectors and backends
without custom mappings.

## Observability Backend Vendor

When I receive SCI component telemetry, I want stable names, units, provenance,
and aggregation semantics, so I can build standard queries, calculations,
dashboards, and alerts.

## Kepler Contributor

When Kepler emits workload energy data, I want it to align with the shared SCI
telemetry model, so it can participate in complete and portable SCI calculations.

## Assembly Participant

When I respond to a round, I want a traceable separation between ISO constraints,
OTel constraints, evidence, proposals, and settled decisions, so I can take a
clear position without reopening questions outside the Assembly's remit.

## Main Friction to Resolve

- No shared SCI vocabulary exists in OpenTelemetry today.
- Current tools use different names, units, boundaries, and assumptions.
- SCI components may belong to different OTel signal or entity types.
- Carbon and embodied-emissions data can be modelled, sparse, or provenance-heavy.
- Functional units and software boundaries are contextual and can create
  cardinality or comparability problems.
- A technically correct convention may still fail if it does not support a clear
  user decision or practical implementation path.
