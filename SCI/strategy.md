# SCI Contributor Strategy

This strategy is subordinate to the standing
[core task and guardrails](GOAL.md) and uses the shared terminology in
[`glossary.md`](glossary.md). Both must be reviewed before answering an Assembly
question.

Responses default to plain language. Technical terminology is used only when it
adds needed precision and is explained on first use.

Every answer should use a concrete example and name the principle that example
demonstrates. Prefer evidence in [`use-cases.md`](use-cases.md); label invented
examples as hypothetical.

The Assembly Research Note is the detailed working baseline. Preserve its
component definitions, OTel distinctions, constraints, and prior-art detail before
reducing the answer to plain language.

## Objective

Help the Assembly produce a blueprint that is faithful to SCI, native to
OpenTelemetry, implementable by real tooling, and useful to the engineers who can
reduce software carbon intensity.

The desired downstream outcome is adoption by the OpenTelemetry community. The
adoption approach is defined in [`adoption-strategy.md`](adoption-strategy.md):
make an OTel-native, minimal, evidence-backed case through the Assembly's
consensus process.

## Contribution Lens

Bring three perspectives into the work:

- **User and product:** start with decisions users need to make, then define the
  minimum telemetry that supports them.
- **Observability:** favour conventions that compose with existing signals and
  work across collectors and backends.
- **Kepler and implementation:** test abstractions against workload-level energy
  data, real attribution boundaries, and operational constraints.

## Current Focus: Scope

The first topic should clarify:

- Primary users and the decisions the telemetry enables
- The minimum viable use cases for the first convention
- The software and telemetry boundaries
- What must remain derivable versus what must be emitted
- Explicit exclusions that prevent the first proposal becoming unbounded
- The role of Kepler and other prototypes as evidence, not privileged designs

## Core Adoption Position

Ask OTel to standardise the vocabulary and relationships needed to represent SCI
faithfully. Do not ask OTel to become a carbon-accounting system or to amend the
SCI calculation.

## Working Principles

- Treat ISO/IEC 21031:2024 as fixed input.
- Represent SCI faithfully without amending its methodology.
- Reuse existing OpenTelemetry concepts before introducing new ones.
- Document the specific gap before proposing a new convention.
- Separate measurement from estimation and disclose the method.
- Preserve provenance and boundary information needed to interpret a number.
- Keep high-cardinality or sensitive metadata controlled.
- Optimise for interoperability and end-user decisions, not one implementation.
- Prefer a small convention that can be prototyped and extended.
- Use Kepler and other tools as evidence, not as normative designs.
- Do not pre-empt the Assembly's decision about whether hardware representation
  belongs here or with the GSF hardware group.
- Record objections with a concrete condition or wording that would resolve them.
- Do not turn local working positions into project decisions without an upstream
  consensus record.
- Lead with the plain-English meaning before introducing implementation detail.
- Move from example to principle, then identify the OTel delta or open decision.
- Derive deltas by comparing the Research Note's SCI and OTel sections directly.

## Evidence Standard

A strong proposal should show:

- The user decision it enables
- The SCI requirement it satisfies
- The OTel convention it reuses or the gap that requires a new one
- How a backend would aggregate or derive the result
- At least one realistic data path
- Known accuracy, overhead, privacy, and cardinality trade-offs
