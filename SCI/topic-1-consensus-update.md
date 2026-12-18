# SCI for OpenTelemetry: Topic 1 Consensus Update

**Source:** Green Software Foundation consensus email to Mary Baldwin, 9 October 2026, and the [official Topic 1 consensus candidate](https://github.com/Green-Software-Foundation/sci-otel/blob/assembly-topic-1/assembly/topics/1/topic-1-consensus-candidate.md).

This note records the Topic 1 outcome and its implications for later SCI Assembly work. The email is a participant update; the linked consensus candidate is the authoritative decision text.

## Outcome

The Assembly reached consensus on **Candidate F, “Improve, Then Compare, Then Adapt”** with **10 Endorse, 5 Consent, and 0 Object**. The email reports that 28 people helped shape the candidate and 13 participated in every round.

The agreed use-case priority is:

1. Help an engineer or team determine whether a release, configuration, architectural, or dependency change reduced energy or emissions for the same work, and identify which part of the system is responsible when they rise.
2. Support comparisons across providers, services, and migration options, while making clear that declaring a boundary, method, and unit of work does not guarantee equivalent work or a fair comparison.
3. Build toward automated, real-time workload placement. This is a lower priority and not a requirement that current signals already satisfy.

When these use cases conflict, the first use case's need for a complete, attributable, declared value takes priority. The consensus candidate requires every covered value to declare its boundary, method, unit of work, and nature, including whether operational emissions, embodied emissions, or both are covered and whether the value is complete for what it claims to represent.

## Context from the consensus email

- In Discover, **22 of 23 responses** supported including estimated values when they are labelled.
- The conventions describe quantities; they do not define how to calculate them. The SCI method itself remains fixed.
- The provider-comparison discussion clarified that a figure from infrastructure the user does not operate is the provider's declared or advertised figure, rather than the user's direct measurement. A declaration enables scrutiny but does not establish comparability.
- Five questions were carried forward. The email specifically mentions whether estimated values need a confidence level and whether the conventions reach browser, device, or build-time software. These remain open questions, not Topic 1 decisions.

## Relevance to Topic 2

Use the Topic 1 ranking to assess Topic 2 candidates: support release-over-release investigation first; make cross-provider comparison cautious and explicit about limits; do not let automation needs weaken the first use case's completeness requirements. Estimated values remain in scope when labelled, but Topic 1 does not settle a confidence indicator. Keep source, method, boundary, unit of work, nature, and completeness clear enough that consumers can judge what a value supports.

This note supplements the working SCI knowledge base. It does not replace the upstream consensus text or turn carried-forward questions into settled decisions.
