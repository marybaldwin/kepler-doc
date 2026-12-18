# Open Questions

These are unresolved design questions gathered from the orientation materials and
research note. They are not local recommendations or Assembly decisions.

Candidate responses to several operational-energy questions are catalogued in
[`possible-solutions.md`](possible-solutions.md); they remain options rather than
decisions.

## Topic 1: Scope and Use Cases

- Who are the primary users of SCI telemetry?
- Which concrete decisions must the first conventions enable?
- Is the first goal calculation, comparison, optimisation, reporting support, or
  some explicit combination?
- What is the minimum viable end-to-end use case?
- Which parts of the SCI software boundary belong in telemetry?
- What is explicitly out of scope?
- Should adoption or prototyping by Kepler and similar tooling be an Assembly
  objective or a downstream implementation activity?
- Where are the user journeys referenced during orientation?

## Topic 2: Namespace and Reuse

- Which existing OTel namespaces and attributes should be reused?
- Should new concepts live under `carbon.*`, `sustainability.*`, `sci.*`, a
  federated registry, or another structure?
- How should gCO2e be expressed under OTel's UCUM unit rules?
- What is the governance and codeowner model?

## Topic 3: Operational Emissions

- How should energy counters be attributed from hardware to software boundaries?
- How should reserved or provisioned capacity be represented?
- What timestamps and windows allow E and I to compose correctly?
- Which carbon-intensity methods and provenance fields are necessary?
- How should measured, provider-supplied, and modelled values be distinguished?
- Where does operational energy end and embodied hardware allocation begin?

## Topic 4: Embodied Carbon

- Is M best represented as a metric, resource/entity property, calculation input,
  event field, or a combination?
- How should TE, TS, and RS be represented and disclosed?
- How should missing, estimated, or modelled embodied data be expressed?
- Does any hardware representation belong with the GSF hardware group instead?

## Topic 5: Functional Unit and Composition

- How should R be named and associated with the relevant work?
- How are conversion factors represented when components use different units?
- How does a backend know that E, I, M, and R share a boundary and time window?
- Is the SCI score emitted, derived, or both?
- If a completed calculation is emitted, is it a metric, event/log, or other
  representation?
- What baseline comparison belongs in a completed calculation?

## OpenTelemetry Engagement

- How will the wider OTel community be engaged during the Assembly?
- Should the result use a federated semantic-convention registry?
- What prototype evidence will the SIG expect?
- How are stability updates and cross-repository changes maintained?
