# Which Case Is Most Recent, and Which Shows Continual SCI Use?

Working analysis; not an Assembly decision.

## Review Status

- Project goal and guardrails reviewed: complete
- Relevant glossary terms reviewed: complete
- Research Note baseline reviewed: complete
- Use-case evidence reviewed: complete
- E, I, M, and R delta scan completed: complete
- Source dates and current pages checked: 30 July 2026

## Research Note Baseline

SCI is a rate per functional unit, not an absolute total. A score is meaningful
only with a consistent boundary, R, time window, quantification methods, and
disclosure. OpenTelemetry may carry runtime values, but a dashboard saying
"current SCI" does not by itself prove that E, I, M, and R are all continuously
recalculated and aligned.

## Plain-English Answer

There are three different answers:

- **Newest shared material:** SCI for Web, whose consensus design was published
  in February 2026 and whose specification entered active development in Q1
  2026. This is standards work, not an organisation continually calculating SCI.
- **Newest organisation-level implementation evidence in the shared SCI Guide
  index:** AFAS SB. It uses production monitoring data from 3–9 February 2025,
  an SCI calculation pipeline, and 150 controlled experimental runs. It is a
  recent and detailed study, but the published evidence covers a bounded
  assessment rather than proving long-term continual use.
- **Strongest evidence of operational or continual use:** NTT DATA and Intesa
  Sanpaolo. Their implementation is described as a real-time monitoring dashboard
  showing a current SCI score, historical periods, resource breakdowns, and
  filters by service, office, application, and environment.

Among the standalone organisation articles originally supplied, the NTT DATA
article from 25 July 2024 is also newer than CAST's 27 March 2024 article and
Accenture's 1 March 2023 article.

## Concrete Example

Accenture calculated a monthly baseline of `0.025 gCO2e/API` and intended to
track reductions. NTT DATA and Intesa Sanpaolo went a step further in operating
model: decision-makers could view a current SCI value and examine changes across
time and applications. That makes the latter the better story for showing SCI
as part of ongoing operations rather than a one-time report.

AFAS is the newer technical example. Its pipeline processes Azure production
monitoring data from 46 infrastructure instances and compares the production
baseline with controlled optimisation experiments. It is particularly useful
for explaining repeatable calculation and before/after engineering analysis.

## Principle Connection

Continual SCI is valuable because it lets engineers see whether a change reduces
carbon **per unit of useful work**, rather than waiting for an annual
organisation-wide total. Continual calculation still requires E, I, M, and R to
cover the same boundary and period.

## Delta or Open Decision

"Real time" is a dashboard claim, not a complete quantification-method
description. The public NTT DATA article does not provide enough detail to
confirm:

- whether E is measured or modelled at every displayed scope;
- whether I matches each energy interval and electricity-grid region;
- how M is allocated into each displayed period;
- how R is counted and aligned with the other components; or
- whether every filter preserves a valid SCI boundary.

Use NTT DATA as the strongest evidence of the **operational need and continual-use
pattern**, not as proof of an independently validated, continuously complete SCI
calculation.

## Sources

- [SCI for Web story](https://greensoftware.foundation/stories/sci-for-web/)
- [SCI Guide case-study index](https://sci-guide.greensoftware.foundation/CaseStudies/)
- [AFAS SB reproducibility repository](https://github.com/rutgerkool/msc-thesis-sci-2025)
- [NTT DATA / Intesa Sanpaolo story](https://greensoftware.foundation/articles/building-green-software-through-standards-and-collaboration/)
- [CAST case study](https://greensoftware.foundation/articles/decarbonizing-software-how-cast-applied-the-sci-metric/)
- [Accenture implementation](https://greensoftware.foundation/articles/how-accenture-implemented-the-sci-specification-score-to-track-software-emissions/)
