# Plain-Language Analogies

Reusable explanations for people who do not work in software or observability.
These are teaching aids, not technical definitions or Assembly decisions.

## Kepler as the Energy Manager for a Shared Kitchen

Imagine a large commercial kitchen shared by several catering teams.

The kitchen has ovens, refrigerators, mixers, lights, and ventilation. The
building can measure how much energy some of that equipment uses, but there is
not a separate electricity meter attached to every cook or every meal.

Kepler is like an energy manager standing between the kitchen's meters and the
teams using the kitchen.

| Software term | Shared-kitchen analogy |
| --- | --- |
| Node | The shared kitchen and its equipment |
| Pod | A catering team working together |
| Container | An individual cook or role within the team |
| Workload | The cooking activity being performed repeatedly |
| Hardware sensor | A meter built into an oven or electrical panel |
| RAPL | One kind of built-in energy counter for part of the equipment |
| Kepler | The energy manager who reads meters and assigns energy to teams |
| Prometheus | The logbook that stores the readings over time |
| OpenTelemetry | The shared labelling rules that make every kitchen's logbook understandable |
| R | The useful work, such as meals or orders completed |

### What Kepler Does

Suppose the kitchen equipment used 10 kWh during lunch.

The meters provide the kitchen-level evidence. Kepler then looks at how active
each catering team was and assigns a share of the active energy to them. If the
pizza team accounted for 60% of the relevant activity, Kepler might attribute
60% of that active energy to the pizza workload.

This gives the kitchen manager per-team visibility:

- Which team appears to use the most energy?
- Did a new recipe or process use more energy than the old one?
- When is the kitchen's energy demand highest?
- Where might an efficiency change make a difference?

### What "Attributed to a Workload" Means

Yes: Kepler reads a shared hardware value and then performs an allocation
calculation. It does not change or replace the original Node reading. It creates
additional workload-level values derived from it.

#### What Node CPU Activity Means

Node CPU activity means **how busy all the machine's processors were during the
measurement interval**.

Imagine a kitchen with four burners observed for 10 minutes. Together, the
burners provide 40 burner-minutes of possible cooking time. If they were actively
used for a combined 10 burner-minutes, kitchen activity was 25%.

A four-core computer works similarly:

- Four CPU cores observed for 10 seconds provide 40 CPU-seconds of capacity.
- If 10 CPU-seconds were busy and 30 were idle or waiting, Node CPU activity was
  25%.
- This could mean one core was busy for the full interval while three were idle,
  or many other combinations with the same total.

Kepler reads this busy-versus-idle information from the Linux operating system,
not from the energy sensor. The energy sensor says **how much energy the Node
used**; Node CPU activity says **how busy its processors were**. Kepler combines
the two.

Node CPU activity does not identify which workload was busy. Kepler separately
reads each workload's CPU time to perform that next allocation step. It also does
not represent useful work such as requests, users, jobs, or meals, so it is not
SCI's R.

For current CPU-energy attribution, the simplified flow is:

1. **Read the hardware counter.** Kepler reads the Node's energy counter at two
   points in time.
2. **Find the energy used.** It subtracts the earlier reading from the later one
   to calculate energy consumed during the interval.
3. **Separate active and idle energy.** It uses Node CPU activity to estimate how
   much of the interval's energy was associated with active computing and how
   much was idle baseline energy.
4. **Observe workload activity.** It reads how much CPU time each process,
   container, Pod, or VM used during the same interval.
5. **Allocate active energy.** It gives each workload a share of active energy
   proportional to its share of CPU time.
6. **Export both views.** Kepler reports Node energy and the derived
   workload-level energy and power metrics.

In simplified form:

`workload power = workload CPU-time share × Node active power`

For example:

- The hardware-derived Node power is 40 watts.
- Kepler calculates that 10 watts are active and 30 watts are idle.
- A catering team used 20% of the relevant CPU time.
- Kepler attributes `20% × 10 watts = 2 watts` to that team.

The 40-watt Node value is hardware-backed. The 2-watt workload value is an
allocation calculated by Kepler. It is a reasoned attribution, not a separate
physical meter reading for that workload.

#### Is Kepler Measurement or a Model?

It depends on which value is being discussed:

- **Whole-kitchen meter reading:** measurement for the equipment that meter
  covers.
- **Active versus idle split:** a modelled split using kitchen activity.
- **Pizza team's share:** an attributed value based on the team's activity.
- **Estimate from the electricity bill:** a cost-based proxy; current Kepler does
  not use spending to calculate energy.

Kepler is therefore best described as **measurement-led with modelled workload
attribution**, not as purely direct measurement of workload E.

##### What "Modelled Allocation" Means

An allocation means dividing a shared total among several users. It is modelled
when the division uses an agreed calculation rather than separate physical
meters.

Suppose the kitchen meter reports 400 joules:

- **Known from the meter:** the covered equipment used 400 J in total.
- **Calculated by a model:** 25% CPU activity means Kepler assigns 100 J to the
  active share and 300 J to the idle share.

The 100/300 split is a modelled allocation. The total is measured, but the meter
did not label individual joules as "active" or "idle." Kepler created that split
using its activity rule.

##### What "Measured Foundation Plus Modelled Attribution" Means

The measured foundation is the real shared total: 400 J.

Attribution means assigning responsibility for part of that total to a specific
workload. If one container accounted for 20% of the relevant CPU time, Kepler
calculates:

`20% × 100 J active energy = 20 J attributed to the container`

So the container's 20 J is:

- **measurement-founded**, because it ultimately comes from the measured 400 J;
  and
- **model-attributed**, because a CPU-time rule—not a container meter—selected
  the container's share.

"Modelled" does not mean random or invented. It means the result depends on a
transparent rule and an assumption: CPU activity is being used as a proxy for
how shared energy should be divided. That assumption may not fully reflect
memory-, storage-, network-, or accelerator-heavy work, which is why the method
and hardware scope must be disclosed.

If one dedicated kitchen and its meter covered the complete SCI boundary, the
meter could provide direct measurement for E at that boundary. If the meter
covered only the oven, or several teams shared the kitchen, measurement plus
boundary and allocation work would still be required.

#### Is Incomplete Coverage a Kepler Blind Spot?

It is partly a tool limitation and partly a limit of what any meter can know.

The addressable part is meter coverage. Kepler can improve its view by supporting
more CPU power sources, GPUs, broader platform meters, and management systems
such as Redfish. A rack or facility meter can cover equipment that a CPU-package
counter misses.

The unavoidable part is ownership. A physical meter can say, "this shared
kitchen used 10 kWh," but it cannot say, "these exact joules belonged to the
pizza orders." The teams are logical users of shared physical equipment, so an
allocation rule is still required.

Nearly direct E is possible when the physical and software boundaries align. For
example, one catering team could have a dedicated kitchen whose whole electrical
supply is metered. The meter would include active and idle equipment. If the SCI
boundary also included a shared warehouse, delivery fleet, or central office,
those systems would still need separate measurements and allocation.

The goal is therefore **measurement-first, not measurement-only**:

1. Measure as much of the real boundary as practical.
2. State exactly what each meter covers.
3. Use a disclosed allocation or model where shared ownership cannot be directly
   observed.
4. Do not present an attributed workload value as if it came from its own meter.

This also explains a current SCI delta: current Kepler workload attribution
distributes active energy, while SCI E includes hardware reserved or provisioned
for the software. The treatment of the 30 idle watts must therefore be made
explicit before treating the workload value as complete SCI energy.

### What Kepler Does Not Know by Itself

The analogy also shows the limits:

- A meter on the oven may not include refrigerators, lights, or ventilation.
- The pizza team does not have its own physical meter; its share is attributed
  using an agreed rule.
- The oven consumes energy while it waits between orders. Deciding which team
  receives that idle or reserved energy is a boundary and allocation question.
- The energy manager does not know how carbon-intensive the local electricity
  was.
- It does not know the carbon emitted when the ovens were manufactured.
- It does not decide whether useful work means a meal, an order, or a customer
  served.

Those limitations correspond directly to the SCI components and deltas.

### The Rented-Kitchen Version

A cloud VM is like renting space in somebody else's commercial kitchen.

Kepler still needs access to a usable meter. The building owner may expose a
meter to the tenant, in which case Kepler can read it. But the owner may hide the
physical equipment and provide only a bill, estimate, or sustainability report.
Current Kepler does not automatically treat that landlord-supplied information
as its hardware meter.

Redfish is a slight variation: it is like asking the kitchen's building-
management system for the physical meter reading through an API. The reading
travels over a network, but it still originates from the building equipment; it
is not the same as a utility bill or provider estimate.

### Kepler's Current Golden Path

Kepler's clearest current path is:

1. Read an accessible hardware or operating-system energy/power source.
2. Establish the energy used at Node or hardware-zone level.
3. Attribute the relevant active energy to Pods, containers, and workloads.
4. Export the results as Prometheus metrics.

In the kitchen, this means reading a real meter that the tenant can access and
then assigning the shared reading to catering teams.

Current Kepler does **not** automatically ingest generic provider-shared energy
data from a public-cloud VM. That becomes possible only if:

- the provider exposes the data through a power source Kepler already supports;
  or
- Kepler gains a new power-source backend for that provider data.

Provider data is not automatically "bad" or invalid for SCI. It may be useful
when direct hardware access is impossible and may even cover more of the physical
host. Its limitations are often coarse granularity, unclear allocation, delayed
reporting, or limited method disclosure. It should therefore be described as
provider-supplied or modelled rather than direct Kepler hardware measurement.

### Where SCI Fits

SCI is like calculating the carbon footprint per meal:

- **E:** kitchen energy associated with the meals.
- **I:** the carbon intensity of the electricity supplying that kitchen at that
  location and time.
- **M:** the catering team's allocated share of manufacturing and disposing of
  the ovens and other equipment.
- **R:** the number of meals or orders—the useful work.

Kepler mainly helps provide evidence for E. SCI combines E with I and M, then
divides by R:

`SCI = (E × I + M) / R`

### Does Infrastructure Always Mean Physical Equipment?

No. In the kitchen analogy:

- **Physical infrastructure:** ovens, refrigerators, ventilation, wiring, and the
  building.
- **Logical or virtual infrastructure:** the booking plan that assigns teams to
  stations and decides how shared capacity is divided.
- **Supporting services:** ordering, delivery, refrigeration, cleaning, and
  monitoring services that the catering operation depends on.

The booking plan is not an oven, but it determines which team reserves and uses
the ovens. A delivery service is not part of the kitchen equipment, but it may be
significant to the complete meal service.

Software works the same way. A VM, container, Kubernetes cluster, managed
database, or serverless function is not itself a separate physical machine. It
is a logical service that ultimately uses physical servers, storage, networks,
power, and cooling.

For SCI:

- the software boundary may be described using these logical services;
- E ultimately comes from physical energy;
- M ultimately comes from physical hardware; and
- allocation connects the logical service to its share of the physical totals.

This is why a calculation must not count both the whole physical host and all its
virtual workloads as separate energy totals. The virtual layer explains
ownership or allocation; it does not create a second set of physical joules.

### One-Sentence Version

**Kepler tells you where the kitchen's energy likely went; SCI turns that energy,
along with electricity and equipment emissions, into carbon per meal.**

### Principle and Delta Connection

This analogy demonstrates:

- **Measured or modelled, with the method disclosed:** kitchen energy may be
  measured, while a team's share is attributed.
- **SCI is a rate, not a total:** the result is carbon per meal, not only the
  kitchen's total carbon.
- **Reuse existing OTel conventions where suitable:** use shared energy and
  workload labels rather than inventing a meter vocabulary for one kitchen.
- **Source-neutral design:** RAPL is one possible meter, not the definition of
  Kepler or energy.
