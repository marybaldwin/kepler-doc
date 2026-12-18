# SCI for OpenTelemetry Roadmap

The Assembly processes one topic at a time. Each topic moves through Discover,
Deliberate, and Decide before it closes.

## Topic 1 - Scope and Use Cases

- Identify users, decisions, and minimum viable use cases.
- Define what is in and out of the first blueprint.
- Clarify software, telemetry, and calculation boundaries.

## Topic 2 - Namespace and Reuse

- Choose the naming home for the conventions.
- Identify existing OTel conventions to reuse.
- Resolve units, including treatment of gCO2e under UCUM constraints.

## Topic 3 - Operational Emissions: E and I

- Define instruments and aggregation for energy.
- Define carbon-intensity value, location, time, and provenance.
- Record measurement or estimation method and boundary.

## Topic 4 - Embodied Carbon: M

- Represent total embodied emissions and allocation inputs.
- Decide whether M is a metric, resource/entity property, or another form.
- Treat sparse and modelled data honestly.

## Topic 5 - Functional Unit and Composition: R

- Represent the unit of useful work.
- Define how components share or convert to a consistent R.
- Decide whether a complete SCI score is emitted or derived.
- Validate all decisions with a worked end-to-end example.

## Post-Assembly

- Publish the ratified blueprint in the upstream Assembly report.
- Render it into draft semantic-convention definitions.
- Review the draft with Assembly participants for fidelity.
- Take the proposal through the OTel Semantic Conventions SIG.
- Prototype the conventions in instrumentation and backends.
- Iterate toward stability and adoption.
