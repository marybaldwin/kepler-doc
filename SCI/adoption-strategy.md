# OpenTelemetry Adoption Strategy

## Strategic Outcome

Gain OpenTelemetry community support for semantic conventions that let any
instrumentation, collector, or backend represent the fixed SCI components and
compute SCI consistently.

## The Ask in Plain Language

Give OpenTelemetry one shared vocabulary for the information needed to calculate
software carbon intensity.

The ask is not for OpenTelemetry to become a carbon-accounting system or to amend
SCI. OTel standardises telemetry structures. SCI supplies the fixed calculation.
The proposed conventions should connect those two worlds.

## Concrete Example

Kepler can measure Pod and Node energy from hardware sensors, attribute it to
containers, and provide per-workload visibility. Its CPU power-source design can
extend beyond RAPL. A grid-data provider can report location- and time-specific
carbon intensity. Hardware data can provide embodied emissions. An application
can report completed requests as its useful-work unit.

Today, each tool may name and structure those values differently. A backend cannot
reliably know that they share the same software boundary, time window, or R.

With shared semantic conventions:

1. Kepler's energy can reuse OTel hardware and Kubernetes conventions.
   Those conventions should remain neutral to RAPL or any other power-source
   implementation.
2. I can carry its grid region, effective time, method, and provenance.
3. M can carry its hardware identity and disclosed allocation method.
4. R can identify and count the useful work.
5. A backend can combine compatible E, I, M, and R into SCI.

This demonstrates the core principle: reuse existing OTel conventions where they
fit and introduce only the missing relationships needed to represent SCI
faithfully.

## Why OTel Should Care

### It Solves an Existing Interoperability Problem

Software carbon data already exists, but tools use different names, units,
boundaries, and assumptions. Shared conventions let instrumentation and backends
interoperate instead of requiring a custom schema for every tool.

### It Fits the Observability Workflow

Engineers already use metrics, resources, events, and attributes to understand
performance and reliability. Carbon intensity becomes actionable when it can be
analysed alongside those signals rather than reported later in a separate system.

### It Reuses OTel's Model

- Metrics fit numeric SCI components.
- Resources and entities describe the hardware and software involved.
- Attributes can carry method and provenance.
- Events or logs may fit completed SCI calculation records.
- Existing `hw.*`, `system.*`, `k8s.*`, `container.*`, and `cloud.region`
  conventions provide a starting point.

### It Has Implementation Evidence

- OTel already defines hardware energy and power.
- Kepler demonstrates production workload-energy attribution.
- Aether demonstrates carbon export through OTel.
- RETIT demonstrates a complete SCI calculation over OTel, including R.
- Published SCI cases show demand across cloud applications, finance, AI, web,
  on-premises software, and CI/CD.

Prior art demonstrates feasibility. It does not dictate the convention.

### It Can Start Small

The first proposal can standardise the smallest set a backend needs to perform a
useful, disclosed calculation. Detail can grow through prototypes and feedback
rather than arriving as one large, rigid schema.

## OTel-Native Design Commitments

To earn adoption, the proposal should:

1. Reuse existing conventions before defining new ones.
2. Frame every field around clear end-user value.
3. Use correct metric instruments and aggregation behaviour.
4. Follow UCUM unit rules and address carbon-unit gaps openly.
5. Prefer flat, queryable attributes.
6. Control sensitive, expensive, verbose, or high-cardinality attributes.
7. Keep Required fields to information that implementations can reliably supply.
8. Distinguish measured, modelled, supplied, and estimated values.
9. Preserve boundary, time, R, and provenance needed for valid composition.
10. Remain vendor-neutral and avoid designing around Kepler or one backend.
11. Begin at `development` stability.
12. Include codeowners, YAML definitions, and prototype evidence.

## Audience-Specific Value

| OTel audience | What matters to them | Adoption case |
| --- | --- | --- |
| Semantic-convention maintainers | Scope, reuse, naming, units, stability, ownership | A minimal extension that fills documented gaps without duplicating `hw.*` or workload conventions |
| Instrumentation authors | Feasibility, overhead, availability of fields | A staged convention with realistic requirement levels and working prototypes |
| Collector maintainers | Transformation and enrichment | A portable way to combine workload energy with external grid and hardware data |
| Backend vendors | Queryability, aggregation, dashboards, customer value | Standard calculations and views without vendor-specific ingestion mappings |
| SREs and platform engineers | Actionable operational signals | Compare services, releases, regions, and schedules using existing observability workflows |
| Sustainability practitioners | Fidelity and disclosure | SCI components that preserve boundary, method, provenance, and R |
| Kepler and energy-tool maintainers | Interoperability | A shared target schema rather than a privileged tool-specific design |

## Likely Objections and Evidence-Based Responses

### "Carbon Accounting Is Outside OTel's Scope"

Agree with the boundary. The proposal is not organisational carbon accounting.
It standardises observable inputs, context, and possibly completed calculation
records. SCI remains the external fixed method.

### "The Composite SCI Score Is Not Raw Telemetry"

That is a real design question. The Assembly can standardise components and let
backends derive SCI, represent a completed calculation as an event, or support
both. The convention should not assume the answer before deliberation.

### "This Creates Too Many New Attributes"

Start with the smallest set required for a valid user decision. Reuse existing
resource and workload attributes, keep structured detail out of hot paths, and
make costly or high-cardinality fields Opt-In where appropriate.

### "The Data Is Too Approximate"

Published use cases show that measured and modelled data often coexist. The
answer is not to hide the difference; it is to make method and provenance clear
so users can judge fitness for purpose.

### "There Is No Common Unit for Carbon"

This is a known delta, not a reason to ignore the problem. Energy already maps
from SCI's kWh to OTel joules. Carbon-equivalent units need explicit UCUM-aware
design and community agreement.

### "One Convention Cannot Cover Every Functional Unit"

R is deliberately domain-specific: a request, user, job, device, or other useful
work. The shared need is a way to identify, count, convert, and disclose R—not a
single universal functional unit.

### "There Is Not Enough Implementation Evidence"

Use Kepler, Aether, RETIT, hardware conventions, SCI case studies, and a worked
end-to-end prototype. Evidence should test overhead, aggregation, queryability,
and cross-tool terminology.

## Using the Assembly Process to Build Support

The goal is durable consensus, not a sales pitch.

### Discover

- Surface OTel maintainers' actual concerns in their language.
- Ask which user decisions justify standardisation.
- Identify conventions to reuse and gaps that cannot be solved through reuse.
- Invite objections early, especially on scope, cardinality, units, and ownership.
- Bring concrete examples without presenting them as decisions.

### Deliberate

- Compare candidates against OTel-native criteria.
- Rate honestly and explain what would make a candidate implementable.
- Prefer proposals that the least-satisfied participant can accept.
- Use deltas to clarify trade-offs rather than obscure them.
- Revise positions when OTel expertise exposes a stronger approach.

### Decide

- Endorse only language that represents SCI faithfully and can survive OTel
  review.
- Consent when a position is workable even if it is not the preferred design.
- Object when a proposal breaks SCI, duplicates existing OTel concepts, cannot be
  implemented, or hides a material delta.
- State the exact wording or condition that would resolve an objection.

### After the Assembly

- Render the blueprint into OTel-native YAML.
- Validate it with at least one energy producer, collector path, and backend.
- Review the draft for fidelity with Assembly participants.
- Engage the OTel Semantic Conventions SIG before submission surprises arise.
- Secure codeowners and a maintenance plan.

## Persuasion Principles

- Start with the OTel problem, not the sustainability solution.
- Show how the proposal helps OTel users and maintainers.
- Use OTel's terms and design rules.
- State deltas plainly instead of minimising them.
- Connect every principle to a concrete implementation or use case.
- Make the smallest credible ask.
- Treat disagreement as design evidence.
- Never imply Assembly consensus before it exists.
- Never describe Kepler, SCI tooling, or GSF prior art as having special standing.

## Success Criteria

The strategy is working when:

- OTel participants can explain the user problem in their own words.
- The blueprint reuses existing conventions wherever suitable.
- A general-purpose backend can compute SCI from compatible components.
- At least one prototype demonstrates reasonable overhead and useful queries.
- Boundary, method, provenance, time, and R remain visible.
- OTel maintainers see a clear ownership and maintenance path.
- Assembly participants reach consensus without weakening fixed SCI requirements.
- The resulting draft is credible enough for formal OTel SIG review.

## Baseline References

- [`GOAL.md`](GOAL.md)
- [`research-note.md`](research-note.md), especially Track B
- [`glossary.md`](glossary.md)
- [`deltas.md`](deltas.md)
- [`use-cases.md`](use-cases.md)
