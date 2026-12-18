# SCI for OpenTelemetry: Topic 2 Working Context

**Topic:** What Every Value Declares  
**Sources:** Participant emails pasted by Mary; the official [Topic 2 definition](https://github.com/Green-Software-Foundation/sci-otel/blob/assembly-topic-2/assembly/topics/2/topic-2-definition.md), [Discover Round 1 synthesis](https://github.com/Green-Software-Foundation/sci-otel/blob/assembly-topic-2/assembly/topics/2/discover/r1/discover-r1-synthesis.md), and [Deliberate Round 1 candidates](https://github.com/Green-Software-Foundation/sci-otel/tree/assembly-topic-2/assembly/topics/2/deliberate/r1).

This is a personal working note, not an Assembly decision or a submitted vote. Topic 1's approved frame is recorded separately in [`topic-1-consensus-update.md`](topic-1-consensus-update.md).

## Topic 2 scope

Topic 2 decides what every value declares about software identity, the functional unit (useful work), and provenance. The conventions record how a value was produced; they do not prescribe how anyone must produce it. Topic 1's first-ranked use case remains the priority: comparing the same software before and after a change for the same work, with enough attribution to identify which part of the system is responsible.

## Discover Round 1 record

The Discover invitation, sent 19 October 2026, requested experience with software identity and changes, externally observed energy or carbon values, useful-work counts, the distinction between measured/calculated/estimated/forecast values, production methods and inputs, and confidence indicators. Responses were due 25 October.

Discover closed with **15 responses from 37 invited participants**. The 11 November synthesis reported:

- **Input provenance:** 11 of 15 supported declaring the source of input data, such as a carbon-intensity source or power model, because a tool name and version alone do not show that two values were produced the same way.
- **Software identity:** six responses asked for an artifact-level identifier below the version number, such as an image digest or checksum. No response disagreed that version or commit alone can be insufficient.
- **Useful work:** six responses said counts should exclude non-work such as health checks, retries, failures, or warm-up traffic, and state what is included or excluded.
- **Nature labels:** nine responses aligned on keeping measured, calculated, estimated, and forecast as distinct labels, while mapping them onto SCI's two quantification methods, measurement and calculation.
- **Confidence:** views split 6–6 on producer/operator-assigned confidence versus no separate judgment (or a signal inferred only from declared facts). Concerns included uncalibrated scores and false certainty.

Open questions included whether observer-only values without software identity can support before/after comparison; whether work kind belongs in a metric's unit or a separate attribute; and whether request or transaction counts reward the right behavior when work varies greatly in cost. A key insight was that a unit can shape incentives: reducing unnecessary requests might look worse under a per-request measure even when users receive the same outcome.

These are synthesis findings, not settled requirements. The official Topic 2 definition also states that a fixed functional unit across SCI components and alignment of value and work-count periods are inherited from the SCI specification and Topic 1; the exact telemetry design remains for the appropriate Topic.

## Deliberate Round 1 and next round

The 19 November email invited ratings and comments on three Topic 2 candidates by **Thursday, 26 November 2026**. It says the next round will present one revised candidate reflecting the strongest feedback and addressing gaps. The candidates and their trade-offs are captured in the linked upstream materials.

### Personal draft feedback for the three candidates

These are working recommendations from our discussion, not submitted ratings:

- **Candidate A — 8/10.** Supports service/release identity, infrastructure context, appropriate reuse of work counts, source and method disclosure, and only substantiated uncertainty bounds. Ask how rebuilds or dependency changes without a `service.version` change are represented, how the “last nature” rule works for mixed inputs, and how declarations help consumers assess comparability without guaranteeing it.
- **Candidate B — 7/10.** Supports marking builds and excluding non-work from counts, and allows a method version to stand in for input details when it changes with them. Concern: nature is not the same as confidence; a measured partial value is not necessarily more trustworthy than a well-supported estimate. Keep those concepts distinct, and add a dedicated count only when existing metrics cannot capture the chosen work.
- **Candidate C — 5/10.** Recognizes observer-only data and time-anchored changes. Concerns: requiring an event for every release is burdensome, and comparisons without software identity are fragile when infrastructure changes. Treat such values as useful but explicitly limited evidence. Prefer an evidence-based uncertainty bound when available, while distinguishing it from nature.

The main principles to carry into the revised-candidate round are: preserve input-source provenance; keep nature separate from confidence; do not present an incomplete or estimated value as equivalent to a complete direct observation; make the useful-work definition interpretable; and keep comparison claims within what declared identity, boundary, method, unit, inputs, and time period actually support.

## Alignment with Mary’s Kepler SCI notes

The personal Kepler SCI work favors a measurement-first approach while allowing models where measurement is unavailable, with limitations and provenance kept visible. Kepler can provide workload-energy evidence, but attribution to software and the method behind an attributed value matter; no single sensor or tool should dictate the convention. Reuse suitable OpenTelemetry concepts and avoid making confidence claims that the producer cannot substantiate.

For the next round, compare any revised candidate against the official Topic 1 consensus and Topic 2 definition before treating wording as settled. Do not reopen Topic 1 or treat these personal draft ratings as Assembly votes.
