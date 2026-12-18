# Topic 2 Deliberate Round 1 Review

**Date:** 25 November 2026  
**Topic:** What Every Value Declares  
**Status:** Personal working review. These ratings and comments are drafts, not submitted Assembly votes.

This records Mary's review of the three Topic 2 Deliberate Round 1 candidates, including the plain-language explanations and questions discussed while preparing feedback. Topic 1's consensus remains the frame: first priority is to determine whether a change reduced energy or emissions for the same work in the same software system; comparisons across providers are limited; automated adaptation comes third. The Assembly records how values were produced, not how anyone must produce them.

## Candidate A — Declare Everything That Moves the Number

**Suggested rating: 8/10**

**Plain-language meaning:** To judge whether a software change caused an energy or carbon change, declare the other factors that could move the number too: which service and release, what hardware and region, what work was counted, how the value was produced, and where its inputs came from. Include an uncertainty range only if the producer has evidence to support it.

**Suggested feedback:**

> Strong approach to declaring input sources and reporting uncertainty only when it can be supported. Please clarify how to mark builds that don’t change `service.version`, and how to classify values with inputs of different natures.

**Discussion notes:** The principal grey areas are how to represent rebuilds or dependency changes that leave the version unchanged; what qualifies as a stated change event; how to classify a result that combines measured and estimated inputs; what evidence makes an uncertainty bound substantiated; and the cardinality cost of putting changing source versions on every value. `service.name` plus namespace and environment may not uniquely distinguish builds. An observer without service identity may still have useful node-level evidence, although it cannot by itself establish a release effect. These are candidate-review questions, not additional settled requirements.

## Candidate B — Every Build Marked, Confidence From Nature

**Suggested rating: 7/10**

**Plain-language meaning:** Mark every new build so changes can be noticed, count only completed useful work, and record data sources. Use the value's type—measured, calculated, estimated, or forecast—as its confidence rank instead of asking the producer for a separate score.

**Suggested feedback:**

> Counting completed work and marking each build are useful. Please clarify how to label a result when some inputs are measured and others estimated. These labels describe how a value was produced; they don’t necessarily show how trustworthy it is. Explain what should indicate reliability.

**Discussion notes:** “Measured” and “estimated” describe how a value was produced; they do not necessarily tell a consumer how accurate or complete it is. A meter can measure only part of a system, while an estimate may use a well-supported model. For combined inputs, the candidate should explain how the final label is assigned. The concern about nature being treated as confidence applies to B, not A, which proposes a separate uncertainty bound.

## Candidate C — Changes Anchored in Time

**Suggested rating: 5/10**

**Plain-language meaning:** Record the time of every change, including releases, so values can be compared across that point even when the observer cannot identify the software. Do not report a confidence indicator; let consumers judge from the declared nature and inputs.

**Suggested feedback:**

> It’s useful to include node energy data when the software can’t be identified. But a recorded change time can’t prove the energy change came from that software. Please state this limitation, and include an uncertainty range when there’s evidence to support one.

**Discussion notes:** The change time can help interpret node-level observations, but it does not independently prove that the same software was observed before and after or isolate the release as the cause. The proposed uncertainty range means a plausible low-to-high interval around a result, such as an estimate of about 100 kWh with a defensible range of 90–110 kWh. It is not a generic confidence score. No person should have to guess or manually invent such a range: the method or model may provide it when evidence supports it; otherwise omit it.

## Reference frame and source

This review follows the personal SCI notes' measurement-first approach: prefer real-world measurement where available, use disclosed models where necessary, and keep coverage, method, sources, and limitations with the value. The upstream [Topic 2 definition](https://github.com/Green-Software-Foundation/sci-otel/blob/assembly-topic-2/assembly/topics/2/topic-2-definition.md) and [Round 1 candidates](https://github.com/Green-Software-Foundation/sci-otel/tree/assembly-topic-2/assembly/topics/2/deliberate/r1) are the authoritative Assembly materials.
