# Kepler Roadmap Ideas

Status: living product backlog of roadmap hypotheses. Nothing here is a Kepler
commitment, maintainer decision, or Assembly outcome.

The broader option inventory lives in
[`possible-solutions.md`](possible-solutions.md). This document keeps a shorter,
prioritised list that can change as user, technical, and maintainer evidence
arrives.

## Product Direction

Help Kepler provide trustworthy, actionable workload-energy evidence that can
participate in SCI without claiming more measurement coverage or precision than
the underlying data supports.

North-star statement:

> **For every Kepler energy value, a user can tell what was measured, what was
> calculated, what hardware and time it covers, and what remains missing.**

## Priority Meanings

- **Now:** validate, design, or prototype now because it unlocks several other
  ideas or addresses a material trust gap.
- **Next:** strong candidate after the foundations are clearer; dependencies or
  engineering evidence are still needed.
- **Explore:** strategically relevant but uncertain, externally dependent, or
  outside Kepler's likely core ownership.
- **Parked:** retained for context but not actively investigated.

Priority is a working product hypothesis, not an engineering estimate.

## Initial Prioritised List

| ID | Priority | Roadmap idea | User outcome | Why it is here | Current status |
| --- | --- | --- | --- | --- | --- |
| K-01 | Now | Energy evidence and coverage report | Users know the selected meter, hardware scope, method, included components, and missing coverage. | Trust and correct interpretation are prerequisites for every SCI use. | Proposed |
| K-02 | Now | Make idle, reserved, and unattributed energy explicit | Users can see measured energy that has not been assigned and evaluate an SCI-consistent reservation policy. | Current active-only workload attribution is a material SCI E gap. | Proposed |
| K-03 | Now | Kepler-to-OTel reference mapping | Kepler energy can flow through a source-neutral OTel schema using existing hardware and workload conventions where suitable. | Directly supports interoperability and the Assembly's reuse-first mission. | Proposed |
| K-04 | Next | Expand and formalise CPU power-source extensibility | More machines and architectures can provide hardware-backed CPU energy without tying Kepler to RAPL. | Broadens reach; depends on source availability, maintainers, and test hardware. | Proposed |
| K-05 | Next | Broader whole-host measurement | Operators can use platform, Redfish, external, or other whole-machine data when CPU-package energy is incomplete. | Improves physical coverage; requires overlap, refresh, access, and double-counting rules. | Proposed |
| K-06 | Next | External-meter validation and reconciliation suite | Users understand how Kepler component and workload values compare with trusted whole-device measurements. | Builds accuracy evidence and tests allocation behaviour rather than assuming it. | Proposed |
| K-07 | Next | Resource-specific workload attribution | GPU, memory, storage, and network energy use evidence appropriate to each resource rather than CPU time as a universal proxy. | Improves fidelity; each domain has different data availability and ownership. | Proposed |
| K-08 | Explore | Cloud-provider power-source backends | Public-cloud users can use provider-supplied data when host sensors are hidden. | High reach but provider methods, APIs, granularity, and licensing vary. | Proposed |
| K-09 | Explore | Multi-Node boundary and supporting-system composition | Users can combine Nodes, shared services, storage, networking, and facility overhead into a declared software boundary. | Important for complete E but may belong partly in an OTel backend or SCI layer rather than Kepler core. | Proposed |
| K-10 | Explore | End-to-end SCI reference pipeline | A prototype combines Kepler E with I, M, and R through OTel and computes a disclosed SCI rate. | High strategic evidence; Kepler should provide E without becoming the owner of the full SCI method. | Proposed |

## What the First Three Could Mean

### K-01: Energy Evidence and Coverage Report

Candidate first slice:

- report the active CPU power-source backend;
- list energy zones and their physical scope;
- distinguish measured, derived, active/idle, and workload-attributed values;
- report available GPU, platform, and other sources;
- list known missing component classes;
- record Kepler version and relevant attribution configuration; and
- expose a clear no-production-meter status.

Questions to answer:

- Which information belongs in metrics, an info metric, logs, configuration, or
  a separate status endpoint?
- Which fields can reuse OTel conventions?
- How can the report remain useful without a misleading completeness percentage?

### K-02: Idle, Reserved, and Unattributed Energy

Candidate discovery work:

- preserve measured idle energy at Node scope;
- expose an unattributed-energy bucket;
- test allocation evidence such as exclusive ownership, dedicated node pools,
  Kubernetes resource requests, or declared capacity reservations;
- ensure attributed plus unattributed energy reconciles to the measured total;
  and
- compare policies against the fixed SCI reserved/provisioned requirement.

Questions to answer:

- Is idle energy assigned by reservation, ownership, capacity, or another rule?
- Can the policy work for both dedicated and shared Nodes?
- How do we prevent double allocation across namespaces or software boundaries?
- Does part of this logic belong outside Kepler?

### K-03: Kepler-to-OTel Reference Mapping

Candidate prototype:

- map physical energy to suitable `hw.energy` or `hw.host.energy` conventions;
- reuse `system.*`, `k8s.*`, and `container.*` identity where suitable;
- keep meter technology such as RAPL or Redfish out of the general metric name;
- preserve source, physical scope, derivation, and attribution lineage;
- demonstrate joule-to-kWh conversion in the SCI calculation layer; and
- send the result through a general-purpose OTel pipeline and backend.

Questions to answer:

- Which current Kepler metrics map without loss?
- Which documented gaps require new attributes or conventions?
- Should Kepler export OTel directly, use an adapter, or rely on a Collector
  transformation?
- What is the smallest prototype that would persuade OTel maintainers?

## Prioritisation Criteria

Evaluate each idea using evidence rather than assigning precise scores too early.

### User Value

- What user decision becomes possible?
- Who experiences the problem today?
- How often and in which environments?
- Does it reduce misuse or unlock action?

### SCI Impact

- Does it improve E coverage, boundary fidelity, reservation, allocation, or
  disclosure?
- Does it preserve `SCI = (E × I + M) / R`?
- Does it help E compose with I, M, and R?

### Kepler Strategic Fit

- Is this central to measuring and attributing cloud-native energy?
- Does it improve Kepler for users who are not calculating SCI?
- Would solving it in Kepler create shared ecosystem value?
- Is Kepler the right owner?

### Technical Feasibility

- Is the necessary hardware or provider data available?
- Can it work across architectures and environments?
- What privileges, performance, cardinality, and maintenance costs arise?
- Can measured totals reconcile without double counting?

### Evidence and Confidence

- Is the problem supported by user reports, current code, tests, or published
  cases?
- Can a prototype validate the assumption?
- What external dependencies could block it?
- What would cause us to lower or raise its priority?

### Effort and Risk

Use relative sizing only after engineering discovery:

- **Small:** bounded change using existing data and architecture.
- **Medium:** new data flow, configuration, or cross-component work.
- **Large:** new hardware/provider integration, allocation model, or ecosystem
  dependency.

Track privacy, security, credentials, portability, and false-precision risks
separately from implementation effort.

## Idea Intake Template

Copy this section for each new roadmap idea:

### K-XX: Idea Name

- **Problem:** What is difficult or misleading today?
- **User:** Who has this problem?
- **Decision or outcome:** What can they do if it is solved?
- **SCI connection:** Which E boundary, method, allocation, or composition issue
  does it improve?
- **Proposed solution:** What is the smallest useful version?
- **Measurement lineage:** What is measured, derived, attributed, supplied, or
  modelled?
- **Dependencies:** Hardware, providers, OTel, GSF, maintainers, or other teams.
- **Evidence:** What supports the idea today?
- **Validation:** What prototype, interview, test, or metric would reduce
  uncertainty?
- **Effort hypothesis:** Small, Medium, Large, or Unknown.
- **Risks:** Accuracy, double counting, permissions, overhead, maintenance,
  vendor lock-in, or false precision.
- **Suggested priority:** Now, Next, Explore, or Parked.
- **Status:** Proposed, Discovery, Validated, Planned, In Progress, Shipped, or
  Parked.

## Priority-Change Log

Record changes so the list explains how learning affected the roadmap.

| Date | Idea | Change | Evidence or reason | Decision owner |
| --- | --- | --- | --- | --- |
| 29 July 2026 | K-01 to K-10 | Initial priority hypotheses created | SCI delta analysis and current Kepler capability review | Working draft; no maintainer decision |

## Guardrails

- Treat the SCI formula and method as fixed.
- Prefer real-world measurement where available, with disclosed models where
  physical measurement cannot identify logical ownership.
- Do not label all Kepler workload energy as directly measured.
- Reuse existing OTel conventions before proposing new ones.
- Keep source names out of general energy metric names.
- Preserve measured totals and expose missing or unattributed energy.
- Do not make Kepler a requirement for SCI.
- Keep hardware-representation ownership open between Kepler, OTel, the
  Assembly, providers, and the GSF hardware group.
