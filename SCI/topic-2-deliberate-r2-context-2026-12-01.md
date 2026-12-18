# SCI for OpenTelemetry: Topic 2 Deliberate Round 2 Context

**Date:** 1 December 2026  
**Topic:** What Every Value Declares  
**Status:** Personal working context from the GSF email thread pasted by Mary. The round's candidate text and Mary's rating or response were not included in the pasted material. This note summarizes the round invitation and the Round 1 synthesis; it is not an Assembly decision or a submitted vote.

**Source:** GSF Assemblies email thread “SCI for OpenTelemetry | What Every Value Declares | Deliberate,” including the 30 November Round 1 closeout and 1 December Round 2 invitation. Thread ID: `mvfe2cxsbn1ndwf`. The invitation links to the candidate in the [SCI for OpenTelemetry repository](https://github.com/Green-Software-Foundation/sci-otel/tree/assembly-topic-2/assembly/topics/2).

## Round 2 request

GSF shared one revised candidate after Deliberate Round 1 and asked participants to rate it out of 10 and comment by **Sunday, 6 December 2026**. Participants could identify any specific concern that remained unresolved. The requested reply format included a rating, comments, whether there was a blocking objection, and—if so—a one-sentence explanation of the methodological or factual issue and the change needed to resolve it. GSF said the candidate would move directly to Decide if the specific concerns were resolved; another full Deliberate round was not planned unless a genuine unresolved problem emerged.

## Round 1 group synthesis

The 30 November closeout reported convergence on explicit provenance, visible build identity distinct from release version, useful-work counts that exclude health checks/retries/failures, and uncertainty only when substantiated. It summarized ratings from 18 participants:

- **Candidate A — Declare Everything That Moves the Number:** 7.4/10 overall; 14/18 rated it 7 or higher. Strengths included always stating method and input-source versions, uncertainty bounds only when substantiated, and marking releases or stated configuration changes. Concerns included unmarked rebuilds, per-value provenance cardinality/storage overhead, and work counts that could include non-work.
- **Candidate B — Every Build Marked, Confidence From Nature:** 6.8/10 overall; 10/18 rated it 7 or higher. Strengths included marking every build and excluding non-work from a dedicated count. Concerns included treating nature as confidence, putting build identity into `service.version`, and implying inputs from a method version.
- **Candidate C — Changes Anchored in Time:** 4.9/10 overall; 5/18 rated it 7 or higher. Some valued change-event timing and node-level observers without software identity. Objections focused on mandatory events duplicating release identity, inability to attribute shared-node energy through temporal correlation, and one timestamp failing to represent rolling/canary deployment.

Reported common ground:

- Compare `service.name` within the same namespace and deployment environment.
- Keep release identity in `service.version`; use stated change events as a complement for configuration and feature-flag changes.
- Make rebuilds visible through build identity distinct from release version.
- Declare the infrastructure on which the software ran.
- Always state input sources and versions, directly or through an explicit reference, rather than implying them through a method version.
- Keep provenance separate from confidence; include an uncertainty bound only when substantiated.
- Start from existing work metrics, declare exclusions, and add a dedicated count when needed to exclude non-work.
- Define nature labels and use a weakest-input rule for mixed values.

The group moved away from using nature as confidence, requiring a change event for every release, crediting a release from node-only values on shared infrastructure, folding build identity into `service.version`, or allowing a method version to stand in for its inputs. Remaining blockers were the node-level path without software identity, whether an always-present filterable rank should accompany an uncertainty bound, and to a lesser degree forecast classification.

## Round 2 changes described in the invitation

The invitation says the revised candidate addresses these points:

1. **Nature and confidence:** Nature describes how directly a value was observed. Confidence is represented only by a substantiated uncertainty bound and its origin.
2. **Build and release identity:** Each build has its own identity alongside the release in `service.version`; `service.version` is not repurposed for builds.
3. **Input provenance:** Inputs remain declared, either directly or through a versioned published reference. Method version no longer substitutes for inputs. Each value states output-affecting method settings and each input's source, version, and whether it is sensed or modeled.
4. **Useful work:** A dedicated count is required when existing metrics cannot distinguish chosen work from health checks, retries, or failures. Inclusions and exclusions are declared.
5. **Identity-less node observations:** Such values can support release comparison only on infrastructure stated to run no other workload, with a stated change event between periods and a description of what the observer saw. On shared infrastructure, these values cannot attribute changes to one service.
6. **Change events:** Releases are marked in `service.version`; stated change events mark configuration or flag changes only.
7. **Uncertainty bounds:** Carry a bound and its origin when supported by a meter specification, published range, or validation.
8. **Mixed nature:** For mixed inputs, use the latest nature listed. A share split from a wider reading is classified as estimated.
9. **Forecasts:** A forecast is a prediction for a future period and falls under neither SCI quantification method, which covers observed periods.
10. **Infrastructure detail:** Include hardware model, accelerators used, and operating system; treat software and hardware as a pair.

## Points to check against the actual candidate

The pasted email describes changes but does not include the full revised candidate wording. Before evaluating or drafting feedback, check the candidate itself for how it defines directness/nature, the “latest nature listed” ordering, versioned references and method settings, what counts as dedicated infrastructure, and the evidence required for uncertainty bounds. These summaries are the invitation's account of the revisions, not a substitute for the authoritative candidate text.

No Round 2 rating or response from Mary is present in the pasted thread. Do not treat the requested rating as submitted.

## Related notes

- [Topic 2 working context](topic-2-round-context.md) records the Discover findings and personal Round 1 draft feedback.
- [Topic 2 Deliberate Round 1 review](topic-2-deliberate-r1-review-2026-11-25.md) contains the personal candidate ratings and comments, explicitly marked as drafts.
- [Topic 1 consensus update](topic-1-consensus-update.md) remains the upstream frame for Topic 2; Round 2 does not reopen Topic 1.
