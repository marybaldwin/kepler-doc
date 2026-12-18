# Source Register

Snapshot date: 30 July 2026.

## Incorporated Primary Sources

| Source | What was incorporated | Snapshot |
| --- | --- | --- |
| [SCI for OpenTelemetry upstream repository](https://github.com/Green-Software-Foundation/sci-otel) | Status, project framing, deliverable path, governance, related resources | Commit `39784ee042e1cfc3f35be7c7717b462d0b608198` from 26 July 2026 |
| [Participant handbook](https://github.com/Green-Software-Foundation/sci-otel/blob/main/assembly/resources/participant-handbook.md) | Process, participation rules, topic sequence, time commitment, consensus mechanics, connection, and recognition | Upstream snapshot independently matched against the user-provided copy on 28 July 2026 |
| [Assembly research note](https://github.com/Green-Software-Foundation/sci-otel/blob/main/assembly/resources/research-note.md) | Fixed SCI input, OTel constraints, design terrain, and prior art; retained locally in [`research-note.md`](research-note.md) | Upstream snapshot independently matched against the user-provided full copy and Track B excerpt on 28 July 2026 |
| [Assembly glossary](https://github.com/Green-Software-Foundation/sci-otel/blob/main/assembly/GLOSSARY.md) | Complete SCI, OpenTelemetry, and Assembly terminology | Upstream snapshot independently matched against the user-provided copy on 28 July 2026 |
| [Assembly FAQ](https://github.com/Green-Software-Foundation/sci-otel/blob/main/assembly/FAQ.md) | Schedule estimate, participation, AI, objection, and output clarifications | Same upstream snapshot |
| [Orientation minutes](https://github.com/Green-Software-Foundation/sci-otel/blob/main/assembly/orientation/orientation-minutes.md) | Dates, decisions, open questions, and current deliverable interpretation | Same upstream snapshot |
| [Orientation presentation](https://github.com/Green-Software-Foundation/sci-otel/blob/main/assembly/orientation/orientation-presentation.pdf) | Formula overview, illustrative `sci.*` concepts, consensus mechanics, and participation reminder | User-provided PDF and upstream copy |
| GSF Assembly application/onboarding copy | Public purpose, planned dates, candidate deliverables, target expertise, and Harmony overview | User-provided text, captured 28 July 2026 |
| Assembly welcome email and personal notes | Acceptance context, participant estimate, pre-reading links, Kepler relevance, and contributor background | User-provided text, captured 28 July 2026 |
| Current Kepler project description and CPU power-source note | Pod and Node hardware-sensor measurement, container attribution, per-workload visibility, and the intent not to limit CPU power sources to RAPL | User-provided text, captured 29 July 2026 |
| **Applying the SCI**, [Russ Trow](https://movement.greensoftware.foundation/members/33880302) | Worked payment-API calculation, practical evidence preference, reporting and certification use; synthesised with cautions in [`applying-sci.md`](applying-sci.md) | User-provided training text, captured 30 July 2026; current certification details independently checked |

The slide names `sci.energy`, `sci.carbon.intensity`, and
`sci.embodied.emissions` are explicitly labelled illustrative. They are not
settled convention names.

## Private First-Hand Evidence

| Source | What was incorporated | Handling |
| --- | --- | --- |
| Grafana Labs carbon-monitoring project archive | Legal and customer-reporting need, manual multi-provider workflow, access and freshness problems, top-down and bottom-up approaches, customer research, dashboard design, and SCI/OTel deltas | User-provided ZIP captured 30 July 2026; synthesised in [`grafana-carbon-reporting-case.md`](grafana-carbon-reporting-case.md) |
| Colleague power-monitoring texts | Cloud power-visibility gap, hardware measurement and workload attribution, Kepler role, adoption leads, and Grafana reconciliation | Three user-provided overlapping texts captured 30 July 2026; cost, policy, biography, and company-scale material excluded; verified extraction in [`colleague-power-monitoring-note.md`](colleague-power-monitoring-note.md) |

The archive contained a combined project-channel document, seven focused Word
documents, three presentations with speaker notes, a historical carbon-data
workbook, provider and dashboard captures, and external dashboard examples. Raw
emissions, internal links, customer-identifying interview detail, personal data,
and unrelated employee and financial workbooks were excluded from the
synthesis. The ZIP and extracted files are ignored by Git.

## Normative and Ecosystem References

- [SCI specification site](https://sci.greensoftware.foundation/)
- [SCI specification source](https://github.com/Green-Software-Foundation/sci)
- [OpenTelemetry semantic conventions](https://github.com/open-telemetry/semantic-conventions)
- [Grafana sustainability-o11y repository](https://github.com/grafana/sustainability-o11y),
  including its provider pipelines and the `dashboard/v0.1.0` history
- [CNCF: Kepler, re-architected](https://www.cncf.io/blog/2026/06/30/kepler-re-architected-improved-power-accuracy-and-a-community-call-to-action/),
  checked against upstream Kepler commit and release history
- [GSF SCI fundamentals](https://movement.greensoftware.foundation/spaces/23280752/page)
- [SCI Guidance](https://sci-guide.greensoftware.foundation/)
- [SCI Self-Certification Programme](https://greensoftware.foundation/standards/certification/)

## Assembly Pre-Reads

- [Assembly goal/application document](https://docs.google.com/document/d/1fXfSUTUtSH44vp5iHRkpUuTBC7drhDsHyVinShAkKH0/edit?tab=t.0)
- [Planeteers Unite hackathon notes](https://docs.google.com/document/d/186rr2I0jnn7LwJy7Z8qPSHdGznS7p90u/edit)

These Google documents are registered but were not used for factual synthesis in
this snapshot because their contents were not included in the provided material.

## SCI Adoption and Case Studies

- [SCI standard origin](https://greensoftware.foundation/stories/sci-measurement/)
- [SCI for AI](https://greensoftware.foundation/stories/sci-for-ai/)
- [SCI for Web](https://greensoftware.foundation/stories/sci-for-web/)
- [Accenture implementation](https://greensoftware.foundation/articles/how-accenture-implemented-the-sci-specification-score-to-track-software-emissions/)
- [CAST case study](https://greensoftware.foundation/articles/decarbonizing-software-how-cast-applied-the-sci-metric/)
- [NTT DATA / ISP case study](https://greensoftware.foundation/articles/building-green-software-through-standards-and-collaboration/)
- [SCI Guide case-study index](https://sci-guide.greensoftware.foundation/CaseStudies/)
- [AVEVA case study](https://github.com/Green-Software-Foundation/sci-guide/blob/dev/use-case-submissions/AVEVA_case_study.md)

These sources were reviewed on 28 July 2026 and synthesised in
[`use-cases.md`](use-cases.md). The synthesis separates implementation evidence,
domain adaptations, adoption stories, and the draft case-study catalog. It does
not convert reported or estimated outcomes into Assembly decisions.

## Source Precedence

For this workspace:

1. ISO/IEC 21031:2024 and the published SCI specification control SCI method.
2. Ratified Assembly decisions and the final upstream report control Assembly
   outcomes once they exist.
3. The current Assembly Research Note is the detailed baseline for working
   definitions, OTel constraints, reuse opportunities, and prior art.
4. Current upstream repository materials control current process and scope.
5. The official Assembly glossary controls shared terminology.
6. Orientation and onboarding material provide context.
7. Use cases provide implementation evidence, not normative definitions.
8. Training material provides explanatory and practical guidance, not normative
   definitions.
9. Local documents are working synthesis and never override an official source.
