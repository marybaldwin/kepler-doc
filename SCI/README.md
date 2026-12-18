# SCI for OpenTelemetry

Working knowledge base for participation in the Green Software Foundation's
Software Carbon Intensity for OpenTelemetry Assembly, with particular attention
to the Kepler and product-management perspective.

## Standing Charter

All work starts with [`GOAL.md`](GOAL.md):

> Represent the fixed Software Carbon Intensity specification faithfully within
> OpenTelemetry; do not amend SCI, reuse suitable existing OpenTelemetry
> conventions first, and keep ownership of hardware representation open for the
> Assembly to resolve.

Before answering an Assembly question, also review
[`glossary.md`](glossary.md) and use its SCI, OpenTelemetry, and Assembly terms
consistently. Every round file must record that the required references were
checked.

The detailed baseline for working analysis is
[`research-note.md`](research-note.md). Its definitions, OTel model, and prior-art
detail take precedence over local summaries. It remains subordinate to the fixed
SCI specification and ratified Assembly decisions.

This is a local synthesis and working area, not the Assembly's authoritative
record. The [upstream `sci-otel` repository](https://github.com/Green-Software-Foundation/sci-otel)
remains authoritative for official materials and decisions.

## Current Snapshot

- Upstream status: **Pre-Draft**
- Snapshot date: **30 July 2026**
- Current topic: What Every Value Declares. Topic 1 is complete; its consensus
  and the current Topic 2 working context are recorded below.
- Assembly output: an agreed blueprint for representing SCI in OpenTelemetry.
- Downstream path: render the blueprint as draft semantic conventions, review it
  for fidelity, and submit it to the OpenTelemetry Semantic Conventions SIG.

Nothing in this workspace should be treated as a settled convention unless it is
recorded as an approved Assembly decision and linked to the upstream record.

## Start Here

- [`GOAL.md`](GOAL.md) - core task, guardrails, and proposal review test
- [`knowledge.md`](knowledge.md) - consolidated project facts and boundaries
- [`research-note.md`](research-note.md) - local reference copy of the Assembly research note
- [`applying-sci.md`](applying-sci.md) - worked calculation, practical evidence preference, and interpretation cautions
- [`assembly.md`](assembly.md) - purpose, process, participation rules, and timeline
- [`technical-landscape.md`](technical-landscape.md) - SCI and OpenTelemetry design terrain
- [`deltas.md`](deltas.md) - SCI-to-OTel translation differences to check in every answer
- [`use-cases.md`](use-cases.md) - adoption evidence, user needs, and OTel implications
- [`grafana-carbon-reporting-case.md`](grafana-carbon-reporting-case.md) - private first-hand case synthesis for Scope and Use Cases
- [`colleague-power-monitoring-note.md`](colleague-power-monitoring-note.md) - climate-relevant extraction from colleague material, with verification and exclusions
- [`analogies.md`](analogies.md) - reusable plain-language explanations
- [`possible-solutions.md`](possible-solutions.md) - candidate ways to move Kepler and OTel closer to complete, disclosed SCI E
- [`kepler-roadmap-ideas.md`](kepler-roadmap-ideas.md) - living, prioritised Kepler roadmap hypotheses
- [`open-questions.md`](open-questions.md) - unresolved questions organised by topic
- [`glossary.md`](glossary.md) - shared SCI, OpenTelemetry, and Assembly vocabulary
- [`sources.md`](sources.md) - source register and provenance
- [`strategy.md`](strategy.md) - contributor perspective and working principles
- [`adoption-strategy.md`](adoption-strategy.md) - OTel-native case for adoption
- [`roadmap.md`](roadmap.md) - Assembly topics and downstream delivery path
- [`jtbd.md`](jtbd.md) - user and contributor jobs to be done
- [`tasks.md`](tasks.md) - active checklist
- Part 1: [`part-1-scope-and-use-cases.md`](part-1-scope-and-use-cases.md) - project introduction and final Scope and Use Cases answers
- [`topic-1-consensus-update.md`](topic-1-consensus-update.md) - Topic 1 consensus outcome and implications for later Topics
- [`topic-2-round-context.md`](topic-2-round-context.md) - Topic 2 Discover synthesis and Deliberate Round 1 working feedback
- [`topic-2-deliberate-r1-review-2026-11-25.md`](topic-2-deliberate-r1-review-2026-11-25.md) - Candidate A, B, and C review drafts and discussion notes from 25 November 2026
- [`questions/`](questions/) - checked working answers that are not Assembly decisions

## Knowledge Rules

1. Apply the core task and guardrails in [`GOAL.md`](GOAL.md).
2. Use [`research-note.md`](research-note.md) as the detailed working baseline.
3. Separate fixed SCI requirements from open OpenTelemetry design choices.
4. Label proposals as proposals and decisions as decisions.
5. Link decisions to their authoritative upstream record.
6. Record the source and snapshot date for facts that may change.
7. Preserve meaningful source conflicts until the project resolves them.
8. Use practical training material as explanatory guidance, never as a reason to
   change the fixed SCI method or erase a source delta.
