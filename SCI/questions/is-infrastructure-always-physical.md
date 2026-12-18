# Does Infrastructure Always Mean Physical Equipment?

Status: working explanation, not an Assembly decision.

## Plain-English Answer

**No. Infrastructure can be physical, logical, or a supporting service.**

| Type | Examples | Why it matters |
| --- | --- | --- |
| Physical infrastructure | Servers, CPUs, GPUs, storage devices, network switches, racks, power systems, cooling | This is where operational energy and embodied hardware emissions physically originate. |
| Logical or virtual infrastructure | VMs, containers, Kubernetes resources, serverless functions, virtual networks | These describe how physical capacity is reserved, divided, and used by software. |
| Supporting infrastructure or services | Managed databases, monitoring, logging, CI/CD, backup, failover, content delivery | These may be significant parts of the software boundary even when another team or provider operates them. |

Hardware always means something physical. Infrastructure is the broader term.

## Concrete Example

A web application may use:

- three containers;
- a managed database;
- a cloud load balancer;
- monitoring and logging; and
- two VMs.

Those are useful logical descriptions of the software boundary. They ultimately
run on physical hosts, storage, networking, and data-centre facilities.

The calculation should connect the logical resources to their shares of the
physical energy and hardware. It should not add a whole-host energy measurement
and the attributed energy of its containers as if they were independent totals.
That would count the same joules twice.

## Kepler Connection

Kepler sits between the layers:

1. it reads energy or power from an accessible physical or operating-system
   source at Node or hardware-zone scope; and
2. it attributes part of that physical energy to logical processes, containers,
   Pods, and VMs.

The logical workload metrics explain where the measured energy is assigned. They
do not represent additional physical energy on top of the Node total.

## SCI and OTel Connection

SCI E and M ultimately refer to physical energy and hardware, but the software
boundary often uses logical and managed-service identities.

OTel resources and attributes can describe both layers. The design challenge is
to preserve the relationship between:

- the physical source of energy;
- the logical software resource receiving an allocation;
- the software boundary;
- the time window; and
- the allocation method.

This follows the same principle as the rest of the project: use physical
measurement where available, then disclose how it is mapped to the logical
software boundary.

## E, I, M, and R Check

- **E:** originates in physical energy but may be allocated to logical
  infrastructure and services.
- **I:** applies to the location and time of the physical electricity
  consumption, not merely the label of a virtual cloud resource.
- **M:** originates in physical hardware and is allocated to logical software
  using time-share and resource-share.
- **R:** describes useful work and can span several physical and logical
  infrastructure components.

## Sources

- [Assembly Research Note](../research-note.md)
- [SCI software boundary](https://github.com/Green-Software-Foundation/sci/blob/main/SPEC.md#software-boundary)
- [Shared-kitchen analogy](../analogies.md#does-infrastructure-always-mean-physical-equipment)
