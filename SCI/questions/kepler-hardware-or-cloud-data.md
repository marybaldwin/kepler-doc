# Does Kepler Need Hardware Sensors or Read Cloud Data?

Status: working analysis based on current Kepler 0.10 and later, not an Assembly
decision.

## Plain-English Answer

**Kepler needs access to a usable power source. Current Kepler normally reads
hardware or operating-system interfaces; it does not automatically read a cloud
provider's billing, carbon, or energy-estimate API.**

Kepler's current golden path is:

`accessible hardware/OS source → Node energy → workload attribution → Prometheus metrics`

Current real CPU power-source backends are:

- RAPL/powercap energy counters exposed through Linux; and
- HWMon hardware-monitoring sensors, which current Kepler documents as
  experimental.

Kepler also has experimental NVIDIA GPU and Redfish BMC support. Redfish is
accessed through an API, but its underlying reading comes from the physical
server's management hardware. It is not generic cloud-provider energy data.

The synthetic `fake` meter is for development and testing, not a production
fallback. Current Kepler tries its configured CPU meter backends and exits if
none can provide zones.

## What Happens in the Cloud?

It depends on what the cloud environment exposes:

- **Bare-metal or suitable dedicated host:** Kepler may be able to access RAPL,
  HWMon, GPU, or management-controller telemetry.
- **Typical public-cloud VM:** the hypervisor may hide the physical host's
  counters, so Kepler may have no production meter to read.
- **Cloud-provider report or estimate:** this can still be an input to an SCI
  calculation, but current Kepler does not automatically ingest it as a power
  source.
- **Provider-exposed supported meter:** if the cloud environment exposes an
  interface that a configured Kepler backend can read, Kepler can use it. That is
  different from Kepler consuming a generic provider energy API.
- **Future Kepler source:** Kepler's power-source design may be extended beyond
  RAPL and HWMon, so a provider-backed or modelled source is architecturally
  possible if implemented and its method is disclosed.

## Concrete Analogy

A cloud VM is like renting a station in somebody else's commercial kitchen.
Kepler is the tenant's energy manager:

- If the landlord exposes an equipment meter, Kepler can read it.
- If the landlord hides the meter, Kepler cannot see through the wall.
- If the landlord sends an estimated bill, that is provider-supplied data, not a
  direct Kepler hardware reading.
- Redfish is like querying the building-management system for its physical meter
  reading.

## SCI and OTel Connection

SCI allows E to be measured or modelled when the quantification method and
boundary are disclosed. Therefore cloud-provider data is not automatically
invalid or necessarily inferior, but it must not be presented as a direct
hardware reading if it was supplied or estimated. Its fitness depends on its
boundary, time resolution, allocation method, provenance, and coverage.

OTel should use source-neutral energy conventions and carry enough context to
distinguish:

- host hardware measurement;
- BMC hardware measurement;
- cloud-provider supplied data;
- a modelled estimate; and
- workload attribution derived from one of those sources.

Kepler helps provide E evidence. It still does not supply location-based I,
embodied M, or useful-work R by itself.

## Sources

- [Current Kepler configuration guide](https://github.com/sustainable-computing-io/kepler/blob/main/docs/user/configuration.md)
- [Current Kepler README](https://github.com/sustainable-computing-io/kepler/blob/main/README.md)
- [Kepler hardware-sensor working answer](kepler-hardware-sensors.md)
