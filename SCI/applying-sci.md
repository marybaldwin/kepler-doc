# Applying SCI: Worked Example and Interpretation Notes

This note incorporates the user-provided **Applying the SCI** module by Russ
Trow. It is practical teaching material, not an Assembly decision and not a
replacement for the published SCI specification or the Assembly Research Note.

## Review Status

- Project goal and guardrails reviewed: complete
- Glossary reviewed: complete
- Research Note reviewed: complete
- E, I, M, and R delta scan completed: complete
- Published SCI specification checked: 30 July 2026
- GSF self-certification page checked: 30 July 2026

## Plain-English Summary

Applying SCI means:

1. **Bound:** decide which significant parts of the system are included.
2. **Scale:** choose the useful-work unit, R.
3. **Define:** state how each component will be measured or modelled.
4. **Quantify:** calculate the emissions rate.
5. **Report:** disclose the score, boundary, and method.

The source teaches the first four steps and then discusses disclosure and
certification. The published SCI specification formally names **Report** as the
fifth step, so this repository retains the five-step procedure.

## Worked Payment-API Example

This is an educational example, not evidence of a measured production system.

| SCI choice | Example |
| --- | --- |
| Boundary | Application servers, database, and networking |
| Exclusion | End-user devices, with the stated rationale that they are outside the team's operational control |
| R | Transaction |
| E method | CPU-utilisation telemetry used in an energy model because the cloud provider does not expose energy data |
| I method | Location-based grid emissions factor for the deployment region |
| M method | Reference data for the server type, allocated to the software |
| Operational emissions | About 40,000 kgCO2e per year |
| Embodied emissions | About 10,000 kgCO2e per year |
| Total useful work | 50,000,000 transactions per year |
| Result | `(50,000,000 gCO2e) / (50,000,000 transactions) = 1 gCO2e/transaction` |

The example demonstrates the principle that **SCI is a rate, not a total**.
Transaction is the useful work, and the annual E, I, M, and transaction count
must cover the same boundary and period.

## Practical Evidence Preference

The module offers a useful implementation preference:

1. Use real-world measurement at the relevant scope when available.
2. Use a disclosed model when measurement is unavailable.
3. Treat cost-based estimation as a weaker model or proxy when better evidence
   is unavailable.

The published SCI specification formally defines two main quantification
approaches: real-world measurement and calculation through models. It encourages
granular real-world data and permits models when that data cannot be obtained.
The three-level ordering above is therefore practical guidance, not a new SCI
method or three formal categories.

Cloud-provider energy reporting is provider-supplied evidence. Whether it counts
as direct measurement for a particular calculation depends on what the provider
actually measured, the scope covered, and whether any allocation or modelling
was applied.

## Reusing a Published Component Score

The module says a credible published SCI score may be reused when an implementer
cannot realistically calculate a more accurate score. Before composing it into
another calculation, check that:

- its software boundary is known and does not create gaps or double counting;
- its functional unit is the same as the aggregate R, or a disclosed conversion
  is possible;
- its units are compatible;
- its measurement period and effective time align;
- its E, I, and M methods and sources are disclosed;
- its allocation assumptions fit the new calculation; and
- its version and conditions are still applicable.

A published score is transparent evidence, but publication or self-certification
does not by itself prove that the arithmetic, methodology, or score is accurate.

## Comparison and Cadence Guardrails

An SCI calculation may be produced hourly, daily, weekly, or over another useful
period. A faster cadence can help teams see changes earlier, but a shorter period
does not automatically make two scores comparable.

A change from `1.0` to `0.8 gCO2e/transaction` can be attributed to engineering
improvement only when the boundary, R, quantification methods, allocation rules,
and relevant operating conditions remain comparable. E, I, M, and R must refer
to the same time window; M must be allocated into that window consistently.

## Boundary Caution

The module says negligible components or components outside operational control
may be excluded when the rationale is documented. The published SCI
specification says the calculation must include all supporting infrastructure
and systems that significantly contribute to the software's operation and lists
end-user devices among possible supporting systems.

For this repository:

- significance is the controlling SCI test;
- lack of operational control may explain a data limitation or exclusion, but it
  is not treated as an automatic exemption; and
- every inclusion, exclusion, limitation, and assumption must be disclosed.

## Reporting and Self-Certification

As of 30 July 2026, the GSF programme is free and open to organisations with an
SCI score. It certifies that the required disclosure is present; it does **not**
validate the methodology, arithmetic, score accuracy, or ISO conformity.
Responsibility remains with the applicant through self-attestation. The full
submission is published, and certificates currently require annual renewal.

Claims about what a regulation such as the EU Corporate Sustainability Reporting
Directive requires for a specific organisation or its software should be checked
against current primary legal guidance. This training source is not legal advice
and should not be used as the sole authority for that claim.

## OpenTelemetry Relevance

The example shows why OTel needs more than a final `gCO2e/transaction` value. A
backend needs enough context to understand:

- which components belong to the calculation boundary;
- the R type and count;
- the time window shared by E, I, M, and R;
- whether each value was measured, provider-supplied, allocated, or modelled;
- the source, scope, assumptions, and conversions; and
- whether a component value or score was reused.

Existing OTel energy, resource, cloud, Kubernetes, and container conventions
should be reused where they preserve these meanings. Any remaining gaps are
representational questions for the Assembly; they do not change SCI.

## Sources

- User-provided **Applying the SCI**, Russ Trow, captured 30 July 2026
- [Published SCI specification](https://github.com/Green-Software-Foundation/sci/blob/main/SPEC.md)
- [SCI Guidance](https://sci-guide.greensoftware.foundation/)
- [SCI Self-Certification Programme](https://greensoftware.foundation/standards/certification/)
