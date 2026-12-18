# Part 1: SCI for OpenTelemetry, Scope and Use Cases

## Project Introduction

### Participant

Mary Baldwin is a product leader with more than 20 years of experience. She is
currently a freelance CPO, Kepler contributor, and `#TCG-env` contributor. Her
previous roles include product management at Grafana Labs and Director of
Product at Pivotal Labs.

[Mary Baldwin on LinkedIn](https://www.linkedin.com/in/marymbaldwin/)

### The SCI for OpenTelemetry Assembly

The Software Carbon Intensity specification gives software designers,
developers, and operators an actionable way to measure the carbon impact of
software systems. SCI is an ISO standard that expresses emissions as a rate per
unit of useful work:

**SCI = ((E × I) + M) per R**

- **E** is the energy used by the software.
- **I** is the location-based carbon intensity of the electricity.
- **M** is the embodied emissions of the hardware allocated to the software.
- **R** is the unit of useful work.

The SCI formula exists, but the shared language needed to express it in
observability tooling does not. Without common conventions, teams use different
names, units, boundaries, and assumptions. Their tools cannot exchange or
compare the data consistently, and software carbon information remains separate
from the engineers and operators who can act on it.

The Green Software Foundation's SCI for OpenTelemetry Assembly brings together
about 40 practitioners, maintainers, and researchers from the OpenTelemetry and
green-software communities. Its purpose is to agree a blueprint for representing
SCI within OpenTelemetry's semantic conventions. The intended downstream work
includes proposed attributes, metrics, and event conventions for submission to
the OpenTelemetry Semantic Conventions SIG.

### Plain-English project pitch

I’m part of the Green Software Foundation’s SCI for OpenTelemetry Assembly.
We’re developing proposed semantic conventions for how OpenTelemetry should
represent energy data, carbon intensity, embodied emissions, and useful work
(the output software delivers, such as requests, transactions, or jobs).

These conventions would establish common names, units, definitions, and
attributes that explain which application a measurement is attributed to, where
and when it applies, where it came from, and how it was produced.

This gives monitoring tools a consistent way to exchange energy data and
understand what each measurement covers.

The main goal is to show engineers how much energy and carbon are attributed to
each application or component for the useful work it delivers.

They could set alerts when energy per request rises, prioritize inefficient
services, run the same work with fewer computing resources, choose more
efficient configurations or workload locations, and verify that their actions
worked.

Existing tools can measure or estimate parts of software energy use, but sensors
measure shared machines rather than individual applications, cloud services
rarely expose the energy use of their underlying hardware, and every tool uses
different scopes, methods, units, and assumptions.

OpenTelemetry is the open standard connecting many of these monitoring tools.
If our proposal is adopted, monitoring systems could ingest, query, and display
energy measurements using the same definitions while preserving each
measurement’s source, coverage, method, gaps, and limitations.

Engineers could then see energy beside latency, errors, and CPU usage in their
existing dashboards without manually translating data from every tool or
provider. Alongside each energy metric, they could see what it covers, where it
came from, and whether it was measured or estimated. Better efficiency could
lower infrastructure costs, power demand, capacity needs, and emissions.
Monitoring vendors could support the shared conventions once instead of
inventing their own interpretation.

SCI is fixed input. The Assembly is deciding how to represent it in
OpenTelemetry, not changing the specification. Existing OpenTelemetry
conventions should be reused where suitable. Tools such as Kepler provide
implementation evidence, but no single tool is a required dependency. Whether
new hardware representation belongs in this work or with the GSF hardware group
remains an open question.

The Assembly runs asynchronously through three phases:

1. **Discover:** Participants answer open questions from their experience.
2. **Deliberate:** Participants independently rate and review candidate
   statements created from the anonymised Discover synthesis.
3. **Decide:** Participants Endorse, Consent to, or Object to a proposed final
   position.

Harmony, the Green Software Foundation's AI-assisted consensus system,
synthesises participant input. Raw replies remain private and a human reviews
the anonymised synthesis. Consensus means there are no unresolved objections,
not that every participant ranks every option the same way.

- Assembly start: 6 July 2026
- Publicly listed end: 30 September 2026
- Expected duration at orientation: approximately 10 to 12 weeks
- [Orientation presentation](https://github.com/Green-Software-Foundation/sci-otel/blob/main/assembly/orientation/orientation-presentation.pdf)
- [Participant handbook](https://github.com/Green-Software-Foundation/sci-otel/blob/main/assembly/resources/participant-handbook.md)
- [Assembly Research Note](https://github.com/Green-Software-Foundation/sci-otel/blob/main/assembly/resources/research-note.md)

## Round 1

- **Topic:** Scope and Use Cases
- **Phase:** Discover
- **Round:** 1
- **Deadline:** Friday, 31 July 2026

This round asked what the conventions need to cover and the situations they need
to work in: the carbon emissions of software systems and how those emissions are
observed in OpenTelemetry. Participants were asked to draw on their own
experience and use concrete examples.

### 1. What have you wanted to know about a software system's carbon or energy, and not been able to find out?

*Describe a time it came up, either in your own work or in work you saw
first-hand, and for what part of the software. What did you need the answer for?
What got used instead, and what happened because of that?*

When I worked at Grafana Labs with Niki Manoledaki, we wanted to know the carbon
emissions of Grafana Cloud per unit of useful work, covering its Kubernetes
workloads and managed cloud services. We needed that rate to distinguish changes
in software efficiency from changes in usage and to identify what engineering
teams could improve.

At the same time, Legal needed to answer a question appearing in customer RFPs
and vendor questionnaires: “Do we monitor our carbon footprint?” Because that
company-level answer was more urgent, we prioritized it as the first deliverable.
A defensible SCI required data and allocation methods we did not yet have:

- **E:** We deployed Kepler in development for Kubernetes energy data, but a
  memory leak blocked further use. We were testing the rewritten Kepler version
  while its public-cloud VM power model was not ready. Our data covered only
  Kubernetes resources, not blob storage, managed databases, or load balancers.
- **I:** The report included some provider-reported location-based carbon totals,
  particularly for AWS, but it did not expose a regional grid-intensity factor
  connected to Kepler energy. Combining Kepler with `grid-intensity-go` was still
  development work. We had no production E × I pipeline.
- **M:** Provider Scope 3 totals could include hardware lifecycle emissions, but
  we had not isolated those emissions or allocated them to Grafana Cloud by time
  share and resource share. We therefore had no SCI-specific M value.
- **R:** We had considered units such as per tenant or per product, but had not
  selected one as the consistent SCI unit or implemented the counting and
  allocation needed to use it.

Instead of an SCI calculation, we built the Carbon Emissions Report as our MVP
using provider-reported carbon totals. It separated cloud emissions from
business travel and showed changes over time, greenhouse-gas scopes, and cloud
emissions by provider, region, service, and resource type.

The report allowed Legal to answer whether Grafana Labs monitored its company
carbon footprint. It also showed where provider-reported emissions changed, but
not whether Grafana Cloud became more or less carbon-efficient per tenant or per
product. It did not contain production energy attributed to Grafana Cloud
workloads or an agreed count of useful work. It therefore could not connect a
change in emissions to a software release, configuration, or engineering
decision.

Producing the initial report was time-consuming. Legal did not have access to the
AWS, Google Cloud, or Azure consoles, so Platform Engineering had to obtain and
normalize separate provider exports. AWS data described activity from three
months earlier, and some AWS coverage was unavailable. Understanding the
differences between sources depended on Platform Engineering and notes written
by the people who built the dashboard.

OpenTelemetry could have given the Kepler and AWS data pipelines a shared way to
describe what each value measured, where it came from, which period and systems
it covered, and how it was calculated.

The Kepler integration could have identified a value as energy attributed to a
Kubernetes workload in development, making clear that it covered only part of E,
not complete production energy. The pipeline importing AWS data could have
identified a value as a provider-calculated monthly carbon total for an AWS
account, reported in metric tonnes of CO2e and available three months after the
activity occurred. This would have shown that the AWS value was useful for
company reporting but was not workload energy or the regional grid-intensity
factor needed for SCI.

This shared description would have allowed our tools to compare the values
without treating them as interchangeable and to warn when they covered different
units, periods, systems, or methods. It would not have filled the missing SCI
inputs, fixed Kepler, or removed the AWS delay. It would have reduced the manual
interpretation required and kept each value's limitations with the data instead
of in dashboard notes or with the original team.

### 2. Who else would use this data, in the systems or organisations you know?

*Name at least two. For each, what question are they trying to answer, and what
would they do differently once they had it?*

- **Grafana Legal, GTM, and sustainability-reporting teams:** They would ask,
  “Can we answer a customer's carbon question with current, defensible data
  without asking Platform Engineering to rebuild the report?” They could use an
  approved report that included its source, time period, method, boundary, and
  limitations, reducing repeated requests to SREs.
- **Grafana Cloud platform engineers and SREs:** They would ask, “For the same
  useful work, did a release, configuration, cluster, or service increase SCI?”
  They could identify a regression, change the software or capacity, and verify
  whether the change reduced SCI.

### 3. What uses should the conventions be designed for first?

*List your top two or three in priority order. For the top-ranked use, what does
it require of the telemetry? For the bottom-ranked use, what would it have to
accept losing?*

1. **Compare engineering changes using SCI calculated from different data
   sources, while showing what is missing:** Grafana engineers could compare SCI
   before and after a release, configuration, or capacity change. This would
   show whether the software became more efficient or emissions fell only
   because customer activity fell. The telemetry must state whether each value
   represents E, I, M, R, or a separate carbon result. It must also state which
   systems and period it covers, where it came from, how it was calculated,
   whether it was measured or modelled, and its coverage and exclusions. This
   would allow a tool to identify an incomplete calculation instead of producing
   a misleading SCI result.
2. **Support product-level reporting with lower-resolution data:** Grafana Legal
   could use a Grafana Cloud SCI result to answer product-specific customer
   questions while keeping it separate from the company carbon report. This use
   could accept monthly, delayed, and aggregated data without workload, Pod,
   cluster, trace, release, or real-time detail. However, the result would still
   need to identify the Grafana Cloud boundary, unit of useful work, data source,
   calculation method, exclusions, limitations, and whether it was an SCI rate
   or an absolute emissions total.

### 4. Should these conventions cover carbon and energy values that are modelled, estimated, or defaulted, not only directly measured?

*If yes, what would you need to know about a number, beyond the number itself,
before you trusted it? If no, what does that rule out?*

Yes. If the conventions covered only directly measured values, they would rule
out much of the public cloud, where software teams cannot access hardware energy
meters. At Grafana, this would have excluded Kepler estimates for public-cloud
VMs, energy estimates for managed databases, storage and load balancers, and
allocated embodied emissions.

Before trusting a value, I would need to know:

- Whether it was measured, modelled, estimated, or defaulted.
- Whether it represents E, I, M, R, or a calculated carbon result.
- Its source, unit, time period, location, and software boundary.
- For a model, its name and version, inputs, assumptions, and validation.
- How shared, idle, and reserved energy was allocated to the workload.
- What systems were included or excluded.
- When the underlying data was collected and when the value became available.
- Its uncertainty or expected accuracy, if known.

For example, a Kepler value could identify itself as modelled energy for a
public-cloud VM, explain which activity data the model used, and state how Node
energy was attributed to a Kubernetes workload. It could also state that managed
databases, storage, and load balancers were excluded.

### 5. What should these conventions not cover?

*Name anything you would put outside them and explain why. If there is a class
of software or kind of measurement you are unsure about, describe the argument
for including it and the argument for leaving it out.*

Nothing to add here.

### 6. What carbon or energy data should every piece of software produce by default?

*What should be produced without anyone switching it on? What should only be
produced when someone specifically needs it?*

I do not think every application needs to produce its own energy or carbon
number by default. Energy is often shared. If a Node uses 100 joules, five
applications running on it should not each claim the same 100 joules.

Where a reliable source exists, a useful default would be low-overhead energy
telemetry from the infrastructure agent or provider. It should report energy in
joules and identify:

- When the energy was consumed and when the value became available.
- The device, host, Node, or cloud resource it covers.
- Whether it came from a hardware meter, provider, or model.
- Its location, coverage, and exclusions.
- How idle and reserved energy are handled.

If energy is estimated, the model should be identified. If shared energy is
attributed to a workload, that should be identified separately, together with
the allocation method. Applications could contribute their existing
OpenTelemetry identity and operational counters, but no counter should
automatically be treated as R.

At Grafana, this would have allowed us to represent Kepler data, once reliably
available, as partial Kubernetes energy from development. It would have been
clear that this was not complete production energy and did not include managed
databases, storage, or load balancers.

When someone needs SCI, they could then choose the software boundary and R,
allocate shared energy, connect it to regional I for the same time and location,
and allocate M. If the required data is missing for the declared boundary, the
result should be shown as incomplete rather than presented as a complete SCI
score.

## Deliberate Round 1

- **Topic:** Scope and Use Cases
- **Phase:** Deliberate
- **Harmony round:** 1
- **Time remaining when captured:** 1 day and 7 hours
- **Answer status:** Final

The group's Discover responses were shaped into three candidate statements. Each
candidate presents a different perspective on who the semantic conventions are
for and what they should enable those people to do. The candidates are not
finished answers. Participants rate and review each one independently to show
what the final statement should keep or change.

| Rating | Meaning |
| --- | --- |
| 10 | Adopt as it stands |
| 7-9 | Strong definition, with minor concerns |
| 5-6 | Workable definition, with issues to resolve |
| 3-4 | Significant concerns, requiring substantial rework |
| 0-2 | Fundamentally the wrong direction |

### Candidate A: Improve What You Run

This candidate prioritizes the engineer improving their own systems first, and
every consumer it names sits inside the organisation running the software.
Nothing here gives up knowing where a number came from.

#### 1st: Did this release, configuration, or workload change reduce energy or emissions per unit of useful work?

- Asked by an application or platform engineer.
- Acts by shipping the change, rolling it back, or continuing to optimize.
- Needs telemetry attributable to a stable software entity, aligned in time with
  the activity it covers, and marked with the method that produced it, so a real
  improvement can be told apart from noise or a shift in usage.

#### 2nd: Which workloads or nodes drive the largest hotspots?

- Asked by platform and SRE teams.
- Acts by ranking them to decide where to invest and how to place work.
- Needs the same telemetry at a coarser grain.

#### 3rd: Is our fleet's or product's footprint falling?

- Asked by sustainability and reporting teams.
- Acts by answering customer and regulatory questions.
- Accepts monthly or regional aggregation, modelled values, and delayed data,
  but not the loss of provenance. An aggregated figure must still state its
  source, boundary, and time resolution rather than presenting itself as
  equivalent to a finer measurement.

#### Where these conflict

The engineer's need for attribution prevails, since numbers that cannot be
traced to what produced them cannot be trusted enough to act on.

#### What falls outside

These conventions describe what a value represents rather than how it must be
calculated or what an organisation must report. They cover measured, modelled,
estimated, and defaulted values alike, since restricting them to direct
measurement would exclude most cloud and shared infrastructure.

Every use above turns on attribution: whether a value can be tied to a stable
software entity over a defined window so someone can act on it.

#### Rating and feedback

**Rating: 8**

This is the strongest candidate. Reporting should use the freshest practical
data, including near-real-time data where the required inputs are available.
Monthly or delayed data should remain supported as a documented fallback, not
the expected standard, and should be clearly identified as a limitation. Every
value should retain the period it describes, when it became available, its
source, boundary, and method. A current estimate should not be presented as
equivalent to a later, more complete result.

### Candidate B: Compare What You Buy

This candidate prioritizes the same engineer first, then raises someone
comparing across providers to second place, which neither of the others does.
That asks more of every figure because a number has to hold up against one
produced by a different organisation.

#### 1st: Did this release, configuration, or architectural change reduce energy or carbon for the same unit of work?

- Asked by engineering teams maintaining a service. Ranked first.
- Acts by deciding whether to ship, roll back, or keep optimizing.
- Needs telemetry attributable to a stable software entity, aligned to a defined
  observation window, with energy and activity reported over that same period
  and the calculation method and provenance stated alongside the number.

#### 2nd: Which option delivers equivalent work for less impact?

- Asked by teams choosing between vendors, hardware, regions, or service tiers,
  including procurement teams comparing suppliers in a tender and finance teams
  weighing cost against footprint. Ranked second.
- Acts by selecting a provider or migrating to one.
- Does not need the fine-grained attribution the first case demands, but every
  figure must declare its boundary and method clearly enough that two numbers
  from different systems or providers are never read as equivalent when they
  are not. It must state whether embodied emissions are included or reported
  separately and mark where the comparison relies on infrastructure the
  reporting party cannot directly observe.

#### 3rd: Is our product's or fleet's footprint falling?

- Asked by organisational and sustainability reporting functions. Ranked last.
- Acts by answering customer, investor, and regulatory questions.
- Accepts monthly or slower cadence, regional rather than local grid data, and
  aggregation across workloads that erases which release or component drove a
  change, provided the report still states its boundary, sources, and method.

#### Where these conflict

The engineering case prevails on granularity, and the comparison case prevails
on what a figure must declare about itself.

#### What falls outside

These conventions describe how an observed or estimated value identifies
itself, including the entity, window, method, and boundary it carries, rather
than how the value must be calculated or which instrument produces it.

#### Rating and feedback

**Rating: 7**

I like that this helps tell the story behind each number: where it came from,
what it covers, why the impact changed, and whether an action helped. Ideally,
the final statement would combine Candidate A's focus on improving systems with
Candidate B's safeguards for fair comparisons across providers. Same as A, we
should call out that reporting should use the freshest practical data and the
grid region that matches the energy use. Monthly or broader data can be a
documented fallback, but should not be treated as equivalent to finer data.

### Candidate C: Act While It Runs

This candidate prioritizes an automated system first: a scheduler choosing where
to run work while the workload is still running, ahead of any person reading a
dashboard. It is the only one that trades away knowing where a number came from.

#### 1st: Which of several currently available options runs the same work for less carbon right now?

- Asked by the automated system that decides, while a workload is still running,
  where to place it or which configuration to use, such as a scheduler,
  self-adaptation manager, or model-routing layer.
- Acts by shifting the workload, switching an implementation, or throttling
  immediately.
- Needs energy or carbon signals refreshed at operational speed, tied to the
  specific location and time the candidates would run in, and identified
  consistently enough across options that a ranking is not an artefact of
  mismatched methods.
- Accepts that the number driving the decision need not carry the audit-grade
  provenance a human reviewer would demand, only enough consistency between
  candidate options to rank them correctly, delivered fast enough to act before
  the decision window closes.

#### 2nd: Did this version use less than the one before it?

- Asked by engineers comparing a change against its predecessor.
- Acts by keeping the change or reverting it.
- Accepts a batch of data rather than a live feed, provided the same entity and
  window are aligned across both versions.

#### 3rd: What was our footprint over the period?

- Asked by teams reporting to customers, auditors, or procurement.
- Acts by answering a question rather than changing a system.
- Accepts losing timeliness and granularity entirely, working from monthly,
  regional, aggregated figures instead.

#### Where these conflict

Speed prevails over provenance, since a decision that arrives after the workload
has run is not a decision.

#### What falls outside

These conventions describe values in a form an automated consumer can compare
and rank without a human interpreting the method or caveats first. They do not
prescribe the scheduling policy, the adaptation logic, or which option a system
should choose once it can compare them.

#### Rating and feedback

**Rating: 3**

Carbon-aware scheduling is useful, and I support moving toward automation. I
rate this candidate 3 because speed should not mean losing the ability to
understand where a number came from. I would rate it more highly if the automated
decision preserved enough context to explain why one option ranked lower and
reduced the risk of acting on incomplete or incompatible data.

## Deliberate Round 2

- **Topic:** Scope and Use Cases
- **Phase:** Deliberate
- **Round:** 2
- **Time remaining when captured:** 3 days and 23 hours
- **Answer status:** Final
- **Round status:** Closed
- **Summary received:** 8 September 2026
- **Responses:** 22 participants

The three positions from the previous Deliberate round were synthesised into one
candidate statement. Participants are asked to rate how effectively it defines
the scope and use cases of the semantic conventions and identify what is present,
missing, unclear, too broad, or too narrow.

| Rating | Meaning |
| ---: | --- |
| 10 | Adopt as it stands |
| 7-9 | Strong definition, with minor concerns |
| 5-6 | Workable definition, with issues to resolve |
| 3-4 | Significant concerns, requiring substantial rework |
| 0-2 | Fundamentally the wrong direction |

### Candidate D: Attribute First, Compare Fairly, Prepare for Real Time

This candidate keeps the engineer improving their own system as the first,
unconditional priority, and folds in what the other two candidates got right:
comparing across providers, and reacting while a workload runs. Provenance is
never traded away for speed or breadth.

#### 1st: Did this release, configuration, architectural, or dependency change reduce energy or emissions per unit of useful work?

- Asked by an application or platform engineer.
- Acts by shipping, continuing to optimize, or rolling back where feasible,
  since many organizations can only fix forward. Covers architectural and
  dependency changes, not only version and configuration.
- Needs telemetry attributable to a stable software entity, aligned in time with
  an explicit measure of useful work, and marked with the method and source that
  produced it. Idle or unattributed energy is reported openly rather than
  hidden.

#### 2nd: Which workloads or components drive the largest hotspots, at whatever boundary the actor chooses?

- Asked by whoever is responsible for ranking work at that boundary, a platform
  or SRE team where one exists, or the same engineers where it does not.
- Acts by ranking, to decide where to invest; the convention does not dictate the
  ranking method.
- Needs the same telemetry as the 1st use case, aggregated to the chosen boundary.

#### 3rd: Did this change reduce energy or carbon for the same unit of work well enough to hold up against a number produced by a different organization or provider?

- Asked by a team comparing options before selecting or migrating a provider.
- Acts by selecting or migrating, recognizing that switching costs and embodied
  emissions can outweigh short-term savings.
- Needs a value that declares its own boundary and method clearly enough that two
  numbers are never read as equivalent when they are not. Undeclared values are
  non-comparable, not approximately equal.

#### 4th: Which of several currently available options runs the same work for less carbon right now?

- Asked by an automated system, such as a scheduler or model-routing layer,
  deciding while a workload is still running where to place it.
- Acts by placing or shifting the workload, or leaving it as-is.
- Accepts that this is the direction to grow into, not a first-wave requirement,
  since live signals and cross-option methods are not yet reliable enough. A
  lightweight method and confidence marker still travels with the number.

#### Conflict resolution

When the use cases require different levels of speed, detail, or comparability,
attribution and provenance set the minimum requirement. Every value must remain
traceable to a stable software entity and identify its source and method.
Automated consumers may use faster, lighter-weight signals within that
requirement.

#### How we got here

- From the engineer-focused candidate: the synthesis keeps entity-level
  attribution, the shipping/optimizing decision loop, and the hotspot-ranking
  use case. It incorporates the suggestion to broaden the first use case to
  architectural and dependency changes, and to soften “rolling back” to
  acknowledge that many organizations can only fix forward. It also drops the
  platform/SRE-specific framing in favor of “whoever is responsible for
  ranking.”
- From the comparison-focused candidate: the synthesis keeps the requirement
  that energy and activity be reported over the same window, the denominator or
  unit-of-work fix requested independently by two participants, and the
  requirement that a value declare its own boundary and method. It adds an
  explicit rule that undeclared or mismatched values are treated as
  non-comparable rather than approximately equal.
- From the automation-focused candidate: the synthesis keeps the recognition of
  an automated consumer and the value of real-time placement, but demotes it to
  a fourth, forward-looking priority. It reattaches a lightweight method and
  confidence marker rather than dropping provenance, per the strong and broad
  pushback against trading away traceability, and reframes “revert” as “place,
  shift, or leave as-is.”

### Rating and feedback

**Rating: 7**

I support it overall, but product and fleet reporting should remain an explicit
use case because enterprise reporting, procurement, and compliance are important
drivers of measurement adoption. Delayed or incomplete data should be clearly
labelled.

### Deliberate Round 2 summary

The merged candidate received broader support than any of the three candidates
from Deliberate Round 1. Almost all participants found it acceptable, and most
considered it strong. The remaining work is mainly language clarification, with
one substantive disagreement about whether cross-provider comparison belongs in
scope.

#### Early agreement

- Engineer- and team-level attribution and optimisation remain the unconditional
  first priority.
- Provenance is a minimum requirement. Undeclared or mismatched values must not
  be treated as approximately comparable.
- Real-time reaction belongs last as a capability to develop toward rather than
  a current requirement.
- Declaring a boundary and method is necessary for comparison, but does not by
  itself make two values comparable.

#### Remaining scope disagreement

Most participants accept carefully framed cross-provider comparison as a valid
second-priority use case. One participant considers it outside the scope of
OpenTelemetry-derived data because workload, system, runtime environment, and
load intensity may prevent a sound comparison. This is the main unresolved issue
before a decision.

Most participants also preferred keeping real-time reaction below provider
comparison because its supporting signals are less mature. A smaller group would
rank real-time reaction higher because it more directly supports the engineer's
own improvement loop.

#### Still open

- Define a “consistently identified software entity,” potentially through
  existing OpenTelemetry resource-identity concepts.
- Decide which metadata must travel with every value.
- Establish a consistent, named method for allocating idle and unattributed
  energy.
- Define how a result represents missing embodied-carbon data.
- Provide concrete example metrics for the real-time use case.

#### Insight and next step

The comparison objection led the group to distinguish a precondition from a
guarantee: declared boundaries and methods make evaluation possible, but do not
guarantee that values from different organisations are comparable. Another round
is likely to test whether wording can resolve the remaining scope objection.

## Deliberate Round 3

- **Topic:** Scope and Use Cases
- **Phase:** Deliberate
- **Round:** 3
- **Answer status:** Final

### Candidate E: Improve, Then Compare, Then Adapt

This candidate keeps the engineer or team able to act on their own system as the
unconditional top priority, treating change verification and hotspot
identification as one continuous use case rather than two. Cross-provider and
cross-service comparison ranks second, and automated real-time adaptation ranks
third as a capability worth building toward rather than a requirement met today.
No ranked use case can be served by a value that fails to declare its own
boundary, method, and unit of work, and that declaration is the floor beneath
all three.

#### 1st: Did this release, configuration, architectural, or dependency change reduce energy or emissions for the same work, and if not, which part of my system is responsible?

- Asked by an **application, platform, or SRE engineer** who can change the code,
  configuration, architecture, or dependencies of the system they run.
- Acts by shipping, continuing to optimize, rolling back, or fixing forward, and
  by directing attention to whichever component the answer implicates.
- Needs energy and emissions attributable to a consistently identified software
  entity, aligned to the same measurement window as an explicit unit of useful
  work that the value itself declares, resolved finely enough to distinguish
  contributing components, and explicit about whether embodied emissions fall
  inside the measurement boundary.

#### 2nd: Which of these providers, services, or migration options actually produces less carbon for equivalent work?

- Asked by a **platform, procurement, or migration decision-maker** choosing
  between providers, services, or architectures they do not directly control.
- Acts by selecting, migrating to, or continuing to negotiate with whichever
  option's declared numbers hold up under scrutiny.
- Needs each compared value to declare its boundary and method clearly enough
  that a consumer can judge whether two numbers measure the same thing. The
  declaration is a precondition for comparison, not a guarantee that any two
  providers' figures are actually comparable.

#### 3rd: Which of the options available to my system right now would cost less carbon if I used it instead?

- Asked by an **automated scheduler, autoscaler, or workload-placement system**
  acting without a human in the loop.
- Acts by shifting, delaying, or placing the workload toward the lower-carbon
  option before the decision window closes.
- Needs a signal fast enough to arrive before the decision is made, even where
  that means accepting lower resolution, delayed confirmation, or a modelled
  rather than directly measured value.

#### Conflict resolution

- Where the top-ranked use case's need for a fully attributed,
  declared-boundary value conflicts with the third-ranked use case's need for
  speed, the first use case's completeness requirement prevails. A fast,
  modelled, or partial value must be labelled as such rather than presented as
  equivalent to a fully attributed one.
- Where the second- and third-ranked use cases compete for which gets a stable,
  audited value first, the second prevails, since its consumer acts less often
  but with more consequence per decision.

### Rating and feedback

**Rating: 8**

We should clarify that an SCI result missing a required component, including
required embodied emissions, must be labelled incomplete rather than presented
as a complete SCI result.

## Decide Round 1

- **Topic:** Scope and Use Cases
- **Phase:** Decide
- **Round:** 1
- **Candidate:** Candidate F, Improve, Then Compare, Then Adapt
- **Vote:** Endorse

Candidate F keeps improvement of the engineer's own system as the first use
case, provider and service comparison as the second, and automated adaptation as
the third. Every value must declare its boundary, method, unit of work, and
nature, including whether it is measured, calculated, estimated, or forecast.
It must also say whether it covers operational emissions, embodied emissions,
or both, and whether it is complete for what it claims to represent.

The candidate also makes the limits of provider comparison explicit. Declaring
a boundary, method, and unit of work makes comparison possible but does not make
different providers' workloads equivalent. That would require a standard
workload and test procedure outside the scope of these conventions. A figure
from infrastructure the user does not operate is the provider's declared or
advertised value, not the user's direct measurement.

### Reasoning

I support this because it makes clear that when an SCI result is missing a
required component, including required embodied emissions, it must identify
what is missing and be presented as a partial result rather than a complete SCI
result.

### Concerns resolved

- Partial, modelled, and operational-only data can still be used, but it cannot
  be presented as a complete SCI result.
- Missing operational or embodied emissions must be disclosed.
- Measured, calculated, estimated, and forecast values are distinguished.
- Provider comparisons acknowledge that declared metadata does not guarantee
  equivalent work or a fair comparison.
- OpenTelemetry does not need to define an organisation's internal product
  identity or internal calculation rules.
- Product or fleet reporting does not need to be a separate use case.
