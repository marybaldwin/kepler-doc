# Grafana Labs Carbon Reporting: First-Hand Case Evidence

This is a private working synthesis of source material supplied by Mary on
30 July 2026. It supports the Scope and Use Cases round; it is not a published
Grafana Labs case study, an audited emissions statement, or legal advice.

The source archive remains excluded from version control. This document omits
raw emissions, employee and financial figures, personal data, credentials,
internal links, and customer-identifying interview detail.

## Plain-English Summary

At Grafana Labs, Legal needed a defensible view of the company's carbon emissions
for customer questions and future reporting. The available answer was spread
across separate cloud-provider carbon tools and a business-travel system. A small
group manually exported, reconciled, and visualised those numbers.

That work produced a useful organization-level baseline, but not a trustworthy
answer for the carbon of a particular product, customer, workload, or unit of
useful work. The provider totals were delayed, used different methods and scopes,
and did not map cleanly to software activity. More granular Kubernetes energy
work could help with engineering decisions, but it was incomplete and required
allocation models.

This exposes the central use case for SCI in OpenTelemetry:

> Preserve the fixed SCI calculation while giving teams a shared way to connect
> software activity to energy, location-based grid intensity, embodied
> emissions, and a declared unit of useful work—with the source and method kept
> visible.

It also establishes an important boundary: SCI telemetry can support a carbon
report, but an SCI rate is not a replacement for an organization's greenhouse-gas
inventory.

## What Mary and the Team Needed

The immediate need and later exploratory questions appeared at several levels:

- **Immediate organization need:** What is Grafana Labs' carbon footprint, and
  what sources contribute to it?
- **Immediate Legal and customer-response need:** Can the company provide a defensible,
  current answer when a customer asks whether emissions are tracked?
- **Later product exploration:** What is the footprint of running Grafana Cloud?
- **Later customer or tenant exploration:** Can a share of a multi-tenant
  service be attributed to one customer?
- **Later engineering exploration:** Which service, cluster, region, release,
  or operational change is responsible for an increase or decrease?

Mary has clarified that the first two were her concrete use case. The last three
appeared in notes and roadmap discussions, but should not be presented as the
problem she personally set out to solve. One number could not answer both
categories: the immediate need was an absolute organization-level total; the
later questions need software identity, allocation, time, and useful work—the
territory where SCI and OpenTelemetry can help.

## Evidence Timeline

- **December 2024:** the design work documented the need to replace a manual,
  error-prone dashboard workflow and separated organization-level reporting from
  a future software- or cluster-level SCI proof of concept.
- **March 2025:** a hackathon team performed a major manual refresh from cloud
  and travel sources and investigated provider access, scope, location-based and
  market-based data, and missing periods.
- **27 March 2025:** the upstream Kepler repository records the first
  from-scratch “Kepler reboot” commit, focused on correctness and
  maintainability. This means the rewrite did not span the entire Grafana
  project from its December 2024 start, but it overlapped most of the later
  dashboard and automation work.
- **9 July 2025:** upstream Kepler released version 0.10.0 from the reboot work.
  Later Grafana project notes say the team was upgrading to version 0.10.0 or
  later to test whether it removed a memory leak that “blocks us from using it.”
  Separate interview notes also record that VM modelling was not ready.
- **Later in 2025:** research with Legal and external users reinforced the need
  for one multi-cloud view, self-service access, provenance, drilldowns, and
  customer- or tenant-level attribution.
- **4 March 2026:** the public Grafana `sustainability-o11y` repository began
  with provider carbon-data pipeline work.
- **9 March 2026:** the repository tagged the open-source Carbon Emissions Report
  dashboard as `dashboard/v0.1.0`. The public release therefore predates April.
- **14 April 2026:** the supplied screenshot confirms the internal Carbon
  Emissions Report in operation on that date. It should be described as evidence
  that the dashboard existed by April, not as proof of an April release date.
- **30 June 2026:** the CNCF article publicly described the Kepler rewrite and
  its accuracy improvements. It also said that VM power modelling and further
  validation remained next steps.

## Direct Evidence from the Carbon Monitoring Dashboard Notes

The 25 March and 12 May 2025 entries in *Notes - Grafana Carbon Monitoring
Dashboard* make several parts of the case more concrete:

- The immediate Legal use was answering the vendor-questionnaire question,
  “Do we monitor our carbon footprint?”
- The first refresh took three people a hackathon week and needed help from two
  additional people.
- Users wanted fresher reporting, while the dashboard was months behind and
  some provider data arrived even later.
- Important AWS data was missing. The team considered a cloud-spend-based
  estimate as a temporary approximation, rather than mistaking it for measured
  energy or complete provider data.
- The team explicitly asked how to avoid double counting when composing cloud
  and travel/vendor sources.
- The full dashboard contained private information; the recorded sharing
  approach was to expose only selected, less-sensitive panels.
- The notes treated “SCI of Kubernetes clusters” as a link to an additional
  dashboard, directly separating that future software-level view from the main
  organization-level carbon report.
- The notes connect the broad report to software questions: which product uses
  the most energy, whether the product is becoming more energy-efficient, and
  whether a customer-facing offering could be created.

These points strengthen the user, provenance, composition, and access-control
requirements. Kepler development experiments were not an input to the Legal
dashboard. The evidence does support saying that a memory leak blocked Grafana's
planned use of the older Kepler and that the rewritten version still required
validation and VM support. This helps explain why Kepler was not available as a
dependable production E input for a separate software-level SCI path. It does
not make Kepler a missing component of the top-down Legal report itself.

## Confirmed Delivered Outcome

Mary confirmed on 30 July 2026 that the supplied Carbon Emissions Report
screenshot represents what the project reached. The dashboard consolidated:

- total carbon emissions and changes over time;
- AWS, Google Cloud, Azure, and business-travel sources;
- Scope 1, Scope 2, and Scope 3 reporting views;
- location-based and market-based provider values where available;
- cloud-region and cloud-service breakdowns; and
- a human-readable travel equivalency.

This was a meaningful result: the team moved from scattered provider consoles and
manual joining toward one understandable report for Legal and other internal
users.

The screenshot also provides direct evidence that the delivered result was a
top-down GHG report rather than an SCI calculation:

- the headline is an absolute total in metric tonnes of CO2-equivalent, with no
  useful-work denominator;
- it groups values by GHG reporting scope and supplier rather than presenting
  compatible E, I, M, and R inputs;
- the travel equivalency explains the size of the total but is not R, because it
  is not useful work performed by Grafana software; and
- location-based and market-based values are both useful reporting views, while
  only location-based grid intensity can supply SCI I.

The development Kepler work was a separate experiment, not an input to the Legal
dashboard or company-footprint calculation. A future software-level SCI result
would have required a defensible bridge from compatible energy, grid-intensity,
embodied-emissions, and useful-work data to a declared Grafana software boundary.
That was a different use case from the immediate Legal report.

## What Was Available Instead

The team used top-down provider and supplier data:

- carbon reports from AWS, Google Cloud, and Azure;
- travel-emissions data from the travel supplier;
- manual normalization into one historical data source; and
- a Grafana dashboard showing totals, sources, greenhouse-gas scopes, regions,
  cloud services, and changes over time.

This approach was valuable because it began with the providers' view of the
whole account. It was also constrained:

- each provider had a separate access path, schema, methodology, and release
  schedule;
- cloud-console permissions meant Legal could not independently retrieve all
  inputs;
- some data was missing or arrived months after the activity;
- market-based and location-based values could both appear and were not
  interchangeable;
- older values and estimates had uncertain accuracy;
- missing AWS data led the team to consider a spend-based approximation, whose
  assumptions and overlap with later provider data would need to remain visible;
- provider data was too coarse to assign shared infrastructure to a product,
  tenant, or unit of useful work; and
- manual joining created opportunities for stale data, conversion mistakes,
  double counting, and undocumented assumptions.

The initial 2025 refresh took three people a hackathon week and required help
from two more people. Later notes described the dashboard as months out of date
even though users wanted a monthly view.

The later automation work is part of the outcome, not evidence that the original
problem disappeared. Automated retrieval can remove spreadsheet labour while
still carrying provider delay, incompatible methodology, and coarse allocation
into the resulting dashboard.

## What Happened Because of the Gaps

- Legal and go-to-market users depended on technical teams for access and
  interpretation.
- The report could become stale because a refresh was a project rather than a
  routine data flow.
- The consolidated dashboard could answer broad company-level questions, but
  the underlying data could not support a precise customer-specific Grafana
  Cloud footprint.
- Estimates and caveats had to be carried separately from the headline number.
- The full internal view was not itself a customer-facing artifact because it
  contained sensitive information; selected panels were the safer sharing unit.
- A historical dashboard source was accidentally public, and a broad supplier
  token raised a separate personal-data access concern. This demonstrates that
  sustainability telemetry needs normal security, least-privilege, and privacy
  treatment.
- A software-level SCI proof of concept remained future work rather than the
  basis of the organization-level Legal report.

## The Top-Down and Bottom-Up Gap

| Approach | What it answers well | What it loses |
| --- | --- | --- |
| Provider or supplier total | “What did this account or supplier report for the period?” | Fine-grained product, tenant, workload, and useful-work attribution |
| Runtime energy telemetry and allocation | “Where did measured or modelled workload energy go?” | Complete cloud boundary, managed services, embodied emissions, and accounting-grade totals |
| SCI calculation | “How much carbon was emitted per declared unit of useful work?” | It does not by itself create an organization-wide GHG inventory |

The goal is not to choose one row and discard the others. The useful design
keeps the rows distinguishable and composable where their boundaries, times,
units, and methods are compatible.

## SCI Component Scan

### E: energy

The provider reports offered carbon totals but did not consistently expose the
underlying energy in a portable software-level form. Separate Kepler development
work showed that granular Kubernetes energy evidence was possible, but it was
not used in the Legal report. A Kepler workload value may also combine a
measured Node foundation with modelled attribution and may omit managed
databases, storage, networking, cooling, or other supporting systems.

**Delta:** account-level carbon and workload-level energy describe different
boundaries. OpenTelemetry needs to retain source, physical scope, allocation
method, and software identity when they are connected.

### I: carbon intensity

Provider tools exposed both market-based and location-based views. SCI requires
location-based grid carbon intensity and excludes market-based measures from I.
Time and region also matter: identical work can have different operational
emissions in another place or hour.

**Delta:** a generic “carbon” value or a cloud region is not enough. The allowed
grid-intensity method, effective time, electricity-grid region, and source must
remain visible.

### M: embodied emissions

The organization-level sources grouped emissions by greenhouse-gas reporting
scope, but did not provide a portable software-level `TE × TS × RS` allocation
for the hardware behind shared cloud services.

**Delta:** provider Scope 3 data is not automatically SCI M. The lifecycle
boundary and time-share and resource-share allocation must be compatible with
the declared software boundary.

### R: useful work

The Legal report used absolute totals and organizational normalization. It did
not define one unit of useful software work across Grafana Cloud. A
customer-specific or product-specific result would require a declared unit—such
as a request, active tenant, hosted metric, or another scaling measure—and a
defensible conversion across services.

**Delta:** business ratios and GHG totals are not automatically SCI's functional
unit. R is a modelling decision tied to how the application scales.

## Implications for OpenTelemetry

The case supports these first-use requirements:

1. Reuse existing cloud, service, Kubernetes, container, system, and hardware
   identity conventions to connect a value to the software and infrastructure it
   describes.
2. Represent or accompany values with provenance: measured, provider-supplied,
   attributed, modelled, estimated, or defaulted.
3. Preserve the unit, time window, boundary, method, dataset or model version,
   and known omissions.
4. Preserve source membership and overlap well enough to prevent the same
   activity or emissions from being counted twice.
5. Keep location-based and market-based values distinguishable; only the former
   can supply SCI I.
6. Let backends combine low-level telemetry with external grid and lifecycle
   data rather than requiring every application to know I and M.
7. Support a declared R and calculation boundary without attaching sensitive or
   uncontrolled high-cardinality customer identity to every metric.
8. Keep collection and query overhead proportionate. Carbon telemetry that
   requires costly, duplicated export infrastructure will not become a useful
   default.
9. Do not imply that OpenTelemetry owns organizational GHG accounting, legal
   compliance, provider methodology, or the SCI formula.

## Safe Claims for the Assembly Response

These points are supported by several documents, notes, presentations, workbook
structure, and screenshots in Mary's source bundle:

- The carbon-reporting workflow depended on several providers and a travel
  supplier.
- Access, data freshness, methodology, missing data, and manual reconciliation
  were recurring problems.
- A missing provider source led the team to consider a clearly labelled
  cost-based estimate, and source composition raised an explicit double-counting
  concern.
- Legal and customer-response users needed an understandable, current result,
  while engineers needed more granular and actionable attribution.
- A top-down account total did not answer product- or customer-level software
  questions.
- More granular energy telemetry still required modelling and did not cover the
  complete cloud software boundary.
- SCI was considered as a software- or cluster-level next step; it was not the
  calculation used for the main organization-level report.

## Points for Mary to Confirm

Before sending the first-person response, confirm:

1. Is it accurate in Mary's own experience to say Legal used selected dashboard
   screenshots when responding to customers, rather than only that this was the
   agreed sharing approach in the meeting?
2. Should the response name Grafana Labs, or describe it as “a previous
   observability company”?
3. Which product-level useful-work example feels most authentic: request,
   active tenant, hosted metric, or something else?

## Review Scope

Reviewed:

- the combined project-channel and notes archive;
- seven focused Word documents;
- three presentations, including speaker notes;
- the historical carbon-data workbook structure and comments;
- the Grafana dashboard and public repository captures;
- the provider location-based and market-based captures;
- the external dashboard examples; and
- the customer-research dashboard screenshots.

Excluded as unrelated or unnecessarily sensitive:

- employee/headcount and bookings/ARR workbooks;
- duplicate AI-assisted-development PDFs; and
- raw figures or personal data not needed to establish the use case.

The raw archive and extracted material are intentionally ignored by Git.
