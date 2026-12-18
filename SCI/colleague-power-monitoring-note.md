# Colleague Note: Power Monitoring Evidence

This note extracts climate, carbon, energy, and Kepler material from three
overlapping texts supplied by Mary on 30 July 2026. The source appears to have
been written for an advocacy or professional-purpose context. It mixes technical
explanation, personal claims, policy arguments, adoption examples, and cloud-cost
work.

Only material relevant to the SCI for OpenTelemetry Assembly is retained here.
Cost savings, immigration and national-policy arguments, company financial and
customer figures, awards, professional biography, and unrelated organizational
claims are excluded.

## Strong, Relevant Findings

### Why energy telemetry matters

The International Energy Agency reports that data centres consumed about 415 TWh,
or 1.5% of global electricity, in 2024 and projects that consumption will more
than double to about 945 TWh by 2030. This is useful context for why software
energy should become an ordinary observability concern, but it does not determine
the Assembly's semantic design.

Primary source:
[IEA, Energy and AI executive summary](https://www.iea.org/reports/energy-and-ai/executive-summary).

### The cloud power-visibility gap

The colleague material explains the problem clearly:

- Cloud users can see software and resource activity such as CPU and memory, but
  those signals are not themselves measurements of electricity.
- Physical servers can expose hardware energy or power meters, but public-cloud
  virtualization often hides those meters from tenants.
- Even when a Node-level measurement is available, many applications can share
  the hardware. The measured total must therefore be attributed to processes,
  containers, Pods, VMs, or another software boundary.

This produces a two-stage evidence chain:

1. **Measure or model the hardware total.**
2. **Attribute a share of that total to the workload.**

The final workload value may therefore have a measured foundation and a modelled
allocation. OpenTelemetry must preserve that lineage so the attributed value is
not mistaken for a dedicated workload meter.

### What Kepler contributes

Current Kepler documentation supports this description:

- Kepler collects hardware energy where an accessible source such as Intel RAPL
  exists.
- It analyses system and process activity.
- It attributes active energy to workloads in proportion to CPU time.
- It associates processes with containers, Pods, and other workload entities.
- It exports metrics that observability systems can store, query, and display.

Primary sources:

- [Kepler power-attribution guide](https://sustainable-computing.io/kepler/usage/power-attribution/)
- [CNCF article on the re-architected Kepler](https://www.cncf.io/blog/2026/06/30/kepler-re-architected-improved-power-accuracy-and-a-community-call-to-action/)

Plain-language version:

> Kepler reads the electricity information available for a shared machine, then
> uses workload activity to calculate how much of the active energy should be
> assigned to each workload.

This is useful evidence for SCI E. It is not a complete SCI calculation and does
not by itself provide location-based I, allocated M, or R.

### Evidence of adoption

Red Hat's OpenShift documentation confirms a productized power-monitoring path
that uses Kepler metrics to show cluster energy and identify high-consuming
namespaces and Pods. It also distinguishes a hardware source such as RAPL from
an estimator, reinforcing the need to disclose method and source.

Primary source:
[Red Hat OpenShift power-monitoring documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.15/observability/power_monitoring/power-monitoring-monitoring-kepler-status_configuring-power-monitoring).

Red Hat Research also documents controlled experiments using Kepler and a
power-aware scheduler. One published article reports a 14% power saving in the
described experiment. This supports the engineering-comparison use case, but the
result should not be generalized beyond that experiment.

Primary source:
[Red Hat Research, Scaling the PEAKS of sustainability](https://research.redhat.com/blog/article/scaling-the-peaks-of-sustainability-with-insights-from-kepler-and-machine-learning/).

## Grafana Evidence and Reconciliation

The colleague text says Kepler adoption and bare-metal power monitoring were
being advanced at Grafana Labs. That may describe a later or separate engineering
workstream. It does not establish that Kepler supplied data to the Carbon
Emissions Report used by Legal.

The stronger first-hand project record remains:

- Kepler had development-only use during the relevant period.
- A memory leak blocked the intended Grafana use of the older version.
- The rewritten version still needed validation and VM support.
- The Legal MVP used provider-reported AWS, Google Cloud, Azure, and
  business-travel carbon data.
- Kepler did not feed the company-footprint dashboard.

The colleague material can therefore support the strategic relevance of Kepler
to a later software-energy path, but it must not be used to rewrite the Legal
dashboard as a Kepler implementation.

## Claims Not Yet Safe to Use

The supplied texts contain quantitative or adoption claims that were not
adequately supported by the primary sources reviewed for this note:

- 76% energy savings for an IBM LinuxONE migration;
- 45% power reduction from a Red Hat power-aware scheduler;
- 20% to 30% energy reduction in a CERN simulation;
- Kepler deployment across particular numbers of servers, data centres, or
  countries;
- detailed Project Sylva, EXIGENCE, and future-6G impact claims.

These may become useful implementation examples, but each needs its original
paper, product documentation, project report, or presentation before being used
in an Assembly answer. The reviewed Red Hat Research article reports 14%, not
45%, for the experiment it describes, so the two figures must not be treated as
interchangeable.

The texts also incorrectly say in one version that Google donated Kubernetes to
the CNCF in 2026. Kubernetes was donated to the newly formed CNCF in 2015. This
confirms that the colleague material should be treated as a lead source, not as
an authoritative factual record.

## Assembly Implications

The extracted evidence strengthens these positions:

1. Reuse existing OTel hardware, system, Kubernetes, container, process, and VM
   identity where suitable.
2. Distinguish a hardware measurement from a workload attribution.
3. Record the power source, hardware scope, allocation method, effective time,
   and known omissions.
4. Do not infer energy directly from CPU or memory without labelling the result
   as a model or allocation.
5. Let an implementation use hardware measurement where available and a
   disclosed model where virtualization hides the meter.
6. Treat Kepler as implementation and adoption evidence, not as a normative
   dependency.
7. Keep SCI fixed: Kepler can help produce E, but the calculation still requires
   location-based I, allocated M, and a consistent R.
