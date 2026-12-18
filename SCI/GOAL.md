# Core Task and Guardrails

This is the standing charter for all work in this repository.

## Baseline for Working Analysis

The official Assembly Research Note, retained in
[`research-note.md`](research-note.md), is the detailed baseline for understanding
what this Assembly is doing.

Use it to:

- Preserve the fixed meanings of E, I, M, and R.
- Use the Assembly's definitions and language consistently.
- Understand the existing OpenTelemetry model and reuse opportunities.
- Separate what SCI fixes from what the Assembly may decide.
- Compare the SCI and OTel sides directly to discover deltas.
- Ground examples and positions in the prior-art register.

Do not replace Research Note detail with a looser local summary. When an answer
depends on a definition, boundary, instrument, unit, method, or prior-art claim,
check the relevant Research Note section directly.

The Research Note does not override the SCI specification or a ratified Assembly
decision. It is reference material rather than a deliberation outcome.

## Mandatory Starting Point

Before answering any Assembly question or drafting a working position:

1. Read this project goal and its guardrails.
2. Review the relevant definitions in [`glossary.md`](glossary.md).
3. Consult the relevant technical background in
   [`research-note.md`](research-note.md).
4. Identify the exact Research Note definitions or constraints that establish the
   baseline for the question.
5. Check [`deltas.md`](deltas.md) for known SCI-to-OTel differences and look for
   new ones raised by the question.
6. Run the E, I, M, and R component scan, recording both applicable and newly
   discovered deltas.
7. Default to the glossary's plain-English meanings.
8. Use a technical term only when it adds necessary precision, and explain it in
   plain language when first used.
9. Use a concrete example from [`use-cases.md`](use-cases.md) or a clearly
   labelled hypothetical example.
10. For calculation and reporting questions, consult the worked example and
    interpretation cautions in [`applying-sci.md`](applying-sci.md).
11. Connect the example back to the applicable SCI and OTel principles.
12. Explicitly note that these baseline, reference, example, delta, and language
   checks were
   completed.

## Core Task

Represent the Software Carbon Intensity specification faithfully within
OpenTelemetry. The Assembly is not amending the SCI specification.

## Desired Downstream Outcome

Build sufficient OpenTelemetry community confidence to adopt semantic conventions
that allow SCI to be represented and computed consistently across tools.

This desired outcome does not change the Assembly's consensus rules or OTel's
governance authority. We persuade through OTel-native design, clear user value,
reuse, honest delta analysis, and prototype evidence.

## The SCI as Fixed Input

> The Software Carbon Intensity specification and its formula are the fixed
> starting point for the Assembly. The formula covers operational emissions
> (energy multiplied by carbon intensity), embodied emissions, and a functional
> unit against which intensity is expressed. The Assembly's task is to represent
> these faithfully within OpenTelemetry, not to amend the specification.

## Guardrails

> Reuse of existing OpenTelemetry conventions is a core principle. Where a
> suitable convention already exists, the Assembly builds on it rather than
> creating something new. The reuse of existing cloud-native energy tooling was
> discussed, including work such as Kepler, with maintainers of relevant tooling
> present in the group. Whether hardware representation is handled within this
> Assembly or routed to the GSF hardware group was noted as an open question to be
> resolved during the work.

Every proposal, response, and decision analysis in this repository must therefore:

1. Treat the SCI specification and formula as fixed.
2. Evaluate representational choices without changing SCI methodology.
3. Identify and reuse suitable existing OpenTelemetry conventions first.
4. Introduce a new convention only when a documented gap remains.
5. Treat Kepler and other cloud-native energy tools as implementation evidence,
   not as privileged or normative designs.
6. Keep the ownership of hardware representation open until the Assembly resolves
   whether it belongs here or with the GSF hardware group.
7. Clearly distinguish fixed SCI requirements, existing OTel precedent, open
   questions, proposals, and settled Assembly decisions.

## Review Test

Before advancing any position, ask:

- Have the project goal and glossary been reviewed for this response?
- Which Research Note section establishes the baseline?
- Has its detailed definition been preserved rather than paraphrased away?
- Does the answer lead with plain language and explain necessary technical terms?
- Does it use a concrete example?
- Does it explain which principle the example demonstrates?
- Which known or newly discovered SCI-to-OTel deltas affect the answer?
- Were E, I, M, and R each checked for unit, boundary, timing, allocation,
  provenance, and composition differences?
- Does it faithfully represent `SCI = ((E × I) + M) per R`?
- Does it preserve operational emissions, embodied emissions, and the functional
  unit without redefining them?
- Which existing OTel convention does it reuse?
- If it creates something new, what specific gap makes that necessary?
- Is a tool such as Kepler being used as evidence rather than as the standard?
- Does it prematurely settle ownership of hardware representation?

If a position fails one of these tests, revise it or explicitly raise the conflict
for Assembly resolution.

## Default Answer Shape

Use this structure unless the question needs something different:

1. **Plain-English answer:** give the conclusion directly.
2. **Concrete example:** show what it means in a real system.
3. **Principle connection:** connect the example to fixed SCI, reuse-first OTel,
   boundary, R, disclosure, or another relevant shared principle.
4. **Delta or open decision:** state what OTel already provides and what remains
   unresolved.

Prefer the language established in this repository, including:

- "SCI is a rate, not a total."
- "Useful work" when explaining R.
- "Location-based rather than market-based" when explaining I.
- "Measured or modelled, with the method disclosed."
- "Reuse existing OpenTelemetry conventions where suitable."
- "Implementation evidence, not a privileged or normative design."
