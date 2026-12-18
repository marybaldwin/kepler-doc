# SCI for OpenTelemetry: Topic 2 Deliberate Round 3 Review

**Date prepared:** 18 December 2026  
**Candidate:** E — “Declared Changes, Open to Shared Infrastructure”  
**Status:** Mary submitted a rating of **6/10**. The saved feedback below remains a draft of the rationale and suggested comments; the exact text submitted and whether a blocking objection was selected are not known. The source pasted by Mary contains the complete candidate and response form.

**Source:** GSF Assemblies Topic 2 page, “Deliberate: Round 3,” pasted by Mary on 18 December 2026. Round 3 asks for a rating and feedback. No deadline was visible in the pasted page.

## Submitted rating: 6/10

Candidate E resolves several material Round 2 concerns: it separates SCI method from nature, keeps build identity distinct from `service.version`, asks for immutable input references, makes infrastructure details conditional on producer visibility, lets counts declare inclusions, and allows shared-node observations while disclosing identity limits. The declared-value model is useful for data collection across real environments.

I would hold it at 6 because the example makes a stronger causal claim than the candidate's own comparison caveat supports, and the shared-infrastructure path risks being read as service-level evidence when it is only node-level evidence without attribution. Build identity and deployment changes also need clearer treatment in the comparison example.

## Draft feedback for the form

The candidate is substantially stronger. I support separating the SCI method from nature, keeping build identity separate from `service.version`, requiring immutable input references, declaring count inclusions, and allowing values from environments where the producer cannot see every infrastructure detail. The uncertainty bound is appropriately informational and carries an origin rather than acting as a confidence score.

One point remains internally inconsistent: the text says matching declarations make a comparison fair but do not prove cause, then says that if all else matches, lower energy per order “is attributable to the release.” Please change that example to say the decrease is consistent with the release or supports investigating a release effect; declarations alone cannot establish causation, especially given run-to-run variation.

Please also distinguish shared-node observations from values attributable to a named service. Declaring that infrastructure is shared, who says so, partial identity, and a change event improves interpretation, but does not allocate node energy to one service. Such values should support node-level comparison and be explicitly unsuitable for a release-level attribution unless an independent allocation method identifies the service's share.

Finally, the example says a rebuild within release 2.4 does not reset the baseline, while a reading spanning it credits the release and rebuild together. Please state that a period spanning a build or rollout change cannot isolate the release effect; either compare periods tied to a single build or report the combined change without assigning it to the release alone. Also clarify whether an infrastructure change event makes a comparison interpretable or actually permits a comparison across different infrastructure; the current “blocks the reading unless a stated change event records it” could be read both ways.

## Blocking objection draft

**Blocking objection:** Yes, unless the release example's causal wording is corrected. The candidate itself says matching declarations do not prove cause, yet then claims the reduction is attributable to the release; change this to a qualified comparison claim that allows for run-to-run variation and other uncontrolled causes.

The saved draft proposes a blocking objection to the causal wording. The actual blocking-objection selection and submitted comment are unknown; do not assume they matched this draft.

## Review notes

- The candidate's “estimated” definition distinguishes nature from SCI method: estimated values for a real period use SCI measurement, while a modeled unit uses SCI calculation. This is broadly consistent with the SCI specification's distinction between real-world measurement over a period and calculation for a modeled functional unit in a controlled setting. The producer should still state which method applies to the reported value, as the candidate requires. See the [SCI specification's quantification methods](https://sci.greensoftware.foundation/).
- The key conceptual distinction is between declared comparability and causal attribution. Candidate E's explanatory text recognizes the distinction, but its final example crosses it.
- Allowing shared infrastructure values is useful for node observers, provided downstream users do not mistake a temporal change event or declaration for software-level allocation.
- A confidence bound with a vendor statement as origin is transparent about provenance, but “vendor-stated” should not be mistaken for independently validated uncertainty. The trade-off section already acknowledges this limitation.
- The “latest nature listed” rule remains difficult to interpret without the ordered list and a worked mixed-input example. Consider specifying the sequence directly and explaining why it reflects the least direct input.
- The functional-unit row says its declaration is fixed for the software, while its count kind and inclusion attributes are stated per value. Clarify whether the work definition must remain stable across a comparison and how an intentional change in work definition is represented.

## Related context

- [Topic 2 Round 2 context](topic-2-deliberate-r2-context-2026-12-01.md) summarizes the changes Round 2 described.
- [Topic 2 working context](topic-2-round-context.md) records the Discover findings and earlier personal principles.
- [Topic 1 consensus update](topic-1-consensus-update.md) remains the upstream use-case frame: release-over-release evaluation for the same work is the priority, while cross-provider comparison remains limited.
