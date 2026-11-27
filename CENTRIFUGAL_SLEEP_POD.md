# Centrifugal Sleep Pod
### *A Rack-Compatible Partial-Gravity Sleep Chamber for Microgravity*
#### *Active magnetic bearings. Cross-axial air. Passive eddy stop.*
---
by **Bradford James Focht (The Architect / Aspenth)**

*v1.0 — May 8th, 2026*<br>
*v1.6 - v1.9 — November 27th, 2026*<br>

---

## Purpose

The **Centrifugal Sleep Pod** is a Class 1 ISPR-compatible payload that supplies partial gravity to one occupant during an eight-hour sleep cycle.

A filament-wound carbon-fiber rotor turns on active magnetic bearings inside a stationary stator. Centripetal acceleration pins the occupant to the outer shell.

The article is a health-maintenance coupon for long-duration microgravity. It is not a booth on a train. It is not a first-article Enterprise module. It is not a claim that bone density is restored.

The target accelerations are lunar ($0.16g$) and Martian ($0.38g$) at the occupant’s back. The radius is $0.48\,\mathrm{m}$. The corresponding rates are approximately $17.5\,\mathrm{RPM}$ and $26.5\,\mathrm{RPM}$.

## Short answers

- **What does it do?** It rotates one person at a controlled rate so that the outer shell supplies a continuous partial-gravity load during sleep.
- **How does it stop?** Active reverse polarity on command. Passive eddy-current braking on total power loss.
- **Does it vibrate the station?** Active magnetic bearings and liquid-filled balancers are intended to keep the residual transmitted. M0 measures the residual.
- **Is the virtual horizon required?** It is part of the motion-sickness mitigation. It is not a claim that the conflict is resolved.
- **Can it be a crew quarter on Enterprise?** No. The prior refusal of booth-as-sleeper on the train and yard stands. The ISPR form is the primary article. Separate non-rotating and emergency variants are defined for later [Enterprise](ENTERPRISE.md) and [Space Dock](SPACE_DOCK.md) use in non-rotating sections.
- **Is it immediately flight-ready?** No. It is a ground-campaign first article. M0 replaces the orientation numbers.
- **Are the physiological and acoustic effects proven?** No. Prospective bounds are declared. M0 and later measurement replace them. Residuals are published.

## Locked defaults

| Parameter | Default | Note |
| --- | --- | --- |
| Form | ISPR slide-in | Stationary stator + internal rotor |
| Rotor diameter | $1.0\,\mathrm{m}$ | Filament-wound carbon fiber |
| Radius to back | $0.48\,\mathrm{m}$ | Measured to the occupant interface |
| Lunar rate | $\sim 17.5\,\mathrm{RPM}$ | $0.16g$ at back |
| Martian rate | $\sim 26.5\,\mathrm{RPM}$ | $0.38g$ at back |
| Bearing | Active magnetic | $2\,\mathrm{mm}$ gap, laser-metrology check |
| Air path | Cross-axial | Hub intake, wall exhaust |
| Stop | Passive eddy | No main power required |
| Ramp | $10\,\mathrm{min}$ | Software-controlled up and down |
| Radiation | UHMWPE liner | Outer circumference |
| Power transfer | Inductive | Across the magnetic gap |
| Monitoring | Non-contact | Ballistocardiography + load cells |

## Architecture

The stationary stator is the ISPR interface housing. It carries the MagLev coils, the reaction-wheel set, the thermal bus, and the rack connectors (including the MIL-STD-1553 path named in the maintenance notes).

The rotating rotor is a filament-wound carbon-fiber cylinder that forms the sleeping chamber. The occupant is harnessed to the outer wall.

Liquid-filled bladders on the rotor act as active mass balancers. The thermal path is thermoelectric tiles on the stator linked to the station’s internal thermal control system.

Radiation protection is a UHMWPE lining on the outer circumference. Power for internal lights and electronics crosses the gap by inductive transfer. No physical tether rotates with the occupant.

ISPR packaging is tight. A $1.0\,\mathrm{m}$ diameter rotor inside a stator that must also carry coils, wheels, and thermal interfaces approaches or exceeds the usable width of a standard ISPR in many layouts.

The first-article campaign treats the rotor diameter as a hard packaging limit and publishes the as-built clearance drawing. A reduced-diameter option ($0.90\,\mathrm{m}$ rotor, radius to back $0.43\,\mathrm{m}$) is defined for allocations that cannot accept the nominal diameter.

Rates are recalculated for the reduced radius and published in the same M0-G item. The reduced option is not a lower-performance mode. It is a packaging alternative that preserves the same target accelerations.

## Gravity simulation

Centripetal acceleration is $a = \omega^2 r$.

For $r = 0.48\,\mathrm{m}$:

- Lunar ($a = 1.62\,\mathrm{m\,s^{-2}}$): $\omega \approx 1.84\,\mathrm{rad\,s^{-1}} \approx 17.5\,\mathrm{RPM}$.
- Martian ($a = 3.71\,\mathrm{m\,s^{-2}}$): $\omega \approx 2.78\,\mathrm{rad\,s^{-1}} \approx 26.5\,\mathrm{RPM}$.

An $80\,\mathrm{kg}$ occupant at the Martian rate experiences approximately $297\,\mathrm{N}$ of centripetal force (roughly $30\,\mathrm{kgf}$ equivalent). The filament-wound shell is sized for this distributed load plus a margin. The numbers are orientation. M0 replaces them with measured rates at the occupant interface under the actual mass distribution.

Coriolis acceleration on head or arm motion is present at these rates. Short-radius centrifuge literature shows motion sickness is a real limiter for some subjects at comparable rates.

The virtual-horizon display and the ten-minute ramp are the published mitigations. They are not a claim that the conflict is eliminated. A lower-rate lunar mode remains available if the Martian rate proves intolerable for a given occupant. The lunar-rate mode is a generative option, not a failure.

An optional head-stabilization protocol (occupant-controlled, non-scored) is available for sensitive subjects. It reduces permitted head angular velocity during the cycle. It is not required. It is not a claim that Coriolis is removed.

**Reduced-diameter option rates** (orientation, same target accelerations):
- Radius to back $0.43\,\mathrm{m}$.
- Lunar: $\omega \approx 1.94\,\mathrm{rad\,s^{-1}} \approx 18.5\,\mathrm{RPM}$.
- Martian: $\omega \approx 2.94\,\mathrm{rad\,s^{-1}} \approx 28.1\,\mathrm{RPM}$.
These rates are published in the same M0-G item as the nominal. They are not a lower-performance mode.

## Structural orientation

The rotor is a filament-wound carbon-fiber cylinder. Under the Martian load the distributed force is approximately $297\,\mathrm{N}$ on an $80\,\mathrm{kg}$ occupant.

Orientation laminate stress at the outer wall is kept below a typical carbon-fiber allowable with a factor of safety of 1.5 or greater for the ground article. Modal frequencies of the rotor-plus-occupant assembly are targeted above the operating RPM range to avoid resonance. Fatigue under repeated eight-hour cycles is a named M0 item.

The first-article campaign publishes measured strain under load and the as-built margins. These are orientation bounds. They are not a claim of flight qualification.

## Bearing control architecture

Active magnetic bearings maintain the $2\,\mathrm{mm}$ gap. The control law is a standard catalog AMB servo with position feedback from non-contact sensors.

Stability margins are those of the selected catalog system and are verified on the ground article. On power loss the passive eddy-current path takes the rotor down without the active control. No mechanical backup bearing is the primary path.

Sensor suite and control-law parameters are published with the as-built unit. M0 confirms gap stability under loaded rotation and under thermal cycling.

## Torque budget and reaction-wheel orientation

Peak torque occurs during the ten-minute ramp. Orientation peak torque for an $80\,\mathrm{kg}$ occupant at Martian rate is on the order of a few newton-meters once the inertia of the rotor is included. The reaction-wheel set is sized for this peak plus margin and for the saturation limit already declared.

Desaturation energy is rejected during the scheduled spin-down. Crossing the saturation limit forces a desaturation before the next cycle. M0-V measures residual angular momentum at the stator interface. The numbers are orientation.

## Thermal orientation

Heat sources are MagLev coils, reaction wheels, and eddy braking during abort or power-loss stop.

Orientation continuous heat load under loaded rotation is on the order of $100$ – $300\,\mathrm{W}$ once the control law is tuned. Abort heat is transient and higher.

The thermal path is thermoelectric tiles to the station ITCS. The $40\,\mathrm{^\circ C}$ delta is a shutdown threshold.

M0-T measures rejected heat under loaded rotation and under a passive stop. ITCS interface capacity is assumed sufficient for the orientation load; the campaign confirms it.

## EMI/EMC orientation

MagLev coils and inductive power transfer are internal to the payload. Residual EMI at the rack connectors is measured in M0-E and kept inside typical ISS payload allocation bands.

No claim of zero emission is made. The first-article campaign publishes the measured residual.

## Materials and processes orientation

- Rotor: filament-wound carbon fiber, flight-compatible or near-compatible resin system. Fracture control for the ground article follows standard composite practice (no critical crack growth under the design load).
- Liner: UHMWPE, selected for hydrogen content and low outgassing. Outgassing data are published with the as-built unit.
- Stator: aluminum honeycomb + carbon fiber facesheet.
- All materials are selected from current catalog or near-catalog stock. Formal materials and processes qualification is outside the ground-article scope and is a later flight step. M0 includes a materials outgassing and residual-gas note.

## Crew-interface orientation

Harness loads are those of the design centripetal force plus a margin for the ramp. Ingress and egress occur only at zero rate.

Emergency egress is available at the next spin-down; the passive eddy path brings the rotor to rest without station main power. Lighting is internal and non-rotating relative to the occupant via the inductive supply.

$\mathrm{CO_2}$ at the head station is measured against a non-rotating control (M0-A) and kept inside typical NASA-STD-3001 guidance for the sleep interval. The numbers are orientation. The article does not claim compliance with flight human-factors standards until the campaign closes.

## Reliability orientation

System-level single-point failures that require station main power are refused. Component-level redundancy is that of the selected catalog AMB and reaction-wheel modules (dual-coil or dual-channel where the catalog unit provides it).

A simple fault tree for the ground article treats power loss, gap excursion, and wheel saturation as the primary cases; each has a published recovery path (passive eddy, metrology zeroing of the next cycle, forced desaturation). No probabilistic reliability claim is made. M0 records the observed failure modes of the first article.

## Applicable standards (orientation)

The ground article is designed with awareness of:
- NASA-STD-3001 (human factors, $\mathrm{CO_2}$, sleep environment) as guidance, not as a compliance claim.
- SSP 57000 (ISPR interface) as the packaging target.
- Typical ISS acoustic and micro-vibration payload allocations as the residual target for M0-V.
- Standard composite and UHMWPE materials practices for the ground article.

Formal compliance is a later flight step. The document does not claim it.

## Physiological and biological effects

The article supplies a continuous partial-gravity load. Prospective effects are stated as expectations to be measured, not as outcomes.

- **Fluid shift**: The cephalad fluid shift of microgravity is expected to reverse in part while the occupant is under load. Lower-body accumulation is tracked by the non-contact sensors as a proxy. The article does not claim reversal of SANS. M0 and later crew data publish the measured change.
- **Skeletal load**: The ~30 kgf equivalent at Martian rate is a continuous axial load on the spine and lower limbs while harnessed. It is below 1 g. It is above zero. Load-cell data record the applied force. No claim is made that bone mineral density is preserved or restored.
- **Vestibular and sleep**: Coriolis on head motion and the visual-vestibular conflict are present. The virtual horizon, the ramp, and the optional head-stabilization protocol are mitigations. Some occupants may experience residual motion sickness or fragmented sleep. The lunar-rate mode is the lower-load alternative. Absence of a complaint is not scored.
- **Cardiac and autonomic**: Ballistocardiography records recoil without contact. Heart-rate or stress proxies remain local and non-governance. They do not gate entry or exit.
- **Long-duration**: Eight-hour cycles repeated over weeks are the design case. Gap stability, bladder balance, and residual vibration under thermal cycling are M0 items. A cumulative-cycle counter triggers metrology after every 30 loaded cycles or monthly, whichever occurs first. No claim is made that cumulative loading is free of adaptation or of residual discomfort.

All physiological data remain purpose-bound and non-governance. Export requires occupant acceptance.

## Acoustic and structural transmission

Active magnetic bearings and the liquid-filled balancers are intended to keep transmitted vibration low. The article does not claim zero residual. M0-V measures residual vibration and residual angular momentum at the stator interface under loaded rotation at both rates.

Prospective bounds (orientation, to be replaced by M0):
- Broadband residual at the rack interface targeted below typical ISS payload acoustic and micro-vibration allocation bands once at steady rate.
- Ramp and spin-down are the higher-transient intervals. They are scheduled and published.
- Long-term: repeated cycles are expected to produce no cumulative fatigue beyond the published residual if the gap and balancer performance remain inside the monthly metrology limits. Drift outside those limits is a maintenance item, not a silent accumulation.

Station structure sees only the published residual. No claim of isolation from all structure-borne sound is made.

## Other safety and emissions

- **Thermal**: Heat from MagLev, reaction wheels, and eddy braking is rejected to the station ITCS. The 40 °C TEG delta is a shutdown threshold. M0 measures rejected heat under loaded rotation and under a passive stop.
- **Electromagnetic**: MagLev coils and inductive transfer are internal. Residual EMI at the rack connectors is measured in M0 and kept inside station payload limits. No claim of zero emission is made.
- **Outgassing and particulate**: Materials are selected from flight-compatible or near-compatible stock (carbon fiber, UHMWPE, aluminum honeycomb). Hydrophobic vents and the metered vacuum capture fluids. Weekly inspection is the published control. M0 includes a materials outgassing note.
- **Radiation**: The UHMWPE liner is a passive shield for the sleep interval. It is not a claim of full-mission shielding.
- **Failure over time**: Gap growth, wheel saturation, or balancer imbalance are named maintenance items. Passive eddy stop remains available on power loss. No single-point failure that requires station main power is accepted.

The design remains inside safe nominal conditions when the M0 residuals, the maintenance intervals, and the occupant-acceptance rules are observed. Residuals outside those bounds are published and trigger maintenance or refusal of the next cycle.

## Life support

Fresh air enters through the stationary hub and is drawn outward by the rotation. The intent is to prevent exhaled $\mathrm{CO_2}$ from pooling near the head.

Hydrophobic vents and a high-suction vacuum on the outer floor capture fluids that centrifugal force pins to the wall. The vacuum is metered and isolated from the cabin air return. M0-A measures the head-station $\mathrm{CO_2}$ against a non-rotating control.

## Motion and safety

An internal OLED array displays a stabilized virtual horizon synchronized to the rotation. The display is part of the vestibular mitigation. It is not a claim of resolution. A four-point harness integrated into the sleeping bag restrains the occupant during ramp and steady rotation.

Emergency stop is dual:

- Active: motor polarity reverse, controlled halt on the order of five seconds.
- Passive: permanent magnets on the stator induce eddy-current braking. Rotational energy converts to heat. No station main power is required.

The passive path is the power-loss case. M0-B measures the time and the residual heat load. The harness is tested under both the design ramp and an abort (M0-H).

## Torque and station interface

Spinning the rotor plus occupant requires a counter-torque. The reaction-wheel set on the stator absorbs the torque during ramp and desaturates during the scheduled spin-down. A saturation limit is declared.

Crossing the limit forces a desaturation spin-down before the next cycle. Precession and residual angular momentum transmitted to the station are measured in M0-V. The payload does not claim zero disturbance. It claims a published residual.

## Monitoring

Ballistocardiography sensors detect cardiac recoil against the levitated rotor without contact. Load cells in the occupant interface measure the applied skeletal load.

Fluid-shift sensors track lower-body accumulation as a proxy for the reversal of the cephalad shift associated with SANS. All monitoring is non-governance, local-first, and purpose-bound.

Data remain local to the payload unless the occupant accepts an export. Refusal of export is a first-class outcome. Absence of a reading is not scored.

## Materials, mass, and cost orientation

| Item | Material | Orientation mass | Orientation cost (USD) |
| --- | --- | --- | --- |
| Stator housing | Aluminum honeycomb + carbon fiber | $80$ – $110\,\mathrm{kg}$ | $8\,000$ – $15\,000$ |
| Rotor | Filament-wound carbon fiber | $25$ – $40\,\mathrm{kg}$ | $6\,000$ – $12\,000$ |
| UHMWPE liner | Polyethylene | $15$ – $25\,\mathrm{kg}$ | $1\,000$ – $2\,500$ |
| MagLev + reaction wheels | Catalog AMB coils + commercial wheels | $30$ – $45\,\mathrm{kg}$ | $15\,000$ – $30\,000$ |
| Thermal bus (TEG tiles) | Commercial thermoelectric | $8$ – $12\,\mathrm{kg}$ | $2\,000$ – $4\,000$ |
| Harness + sleeping bag | Textile + restraint | $5$ – $8\,\mathrm{kg}$ | $800$ – $1\,500$ |
| Balancers + sensors | Liquid bladders + load cells | $10$ – $15\,\mathrm{kg}$ | $2\,000$ – $4\,000$ |
| Electronics + inductive | Catalog drivers + coils | $5$ – $10\,\mathrm{kg}$ | $3\,000$ – $6\,000$ |
| **Total orientation** | | **$180$ – $265\,\mathrm{kg}$** | **$38\,000$ – $75\,000$** |

The ISPR structural limit and the station’s payload allocation govern the final mass. Commercial active magnetic bearing systems, filament-wound carbon fiber, UHMWPE, and thermoelectric modules are available from current suppliers.

The orientation cost is for a first-article ground unit using catalog and near-catalog parts. Flight qualification, software assurance, and station integration are additional and not included. M0-L publishes the as-built masses, center-of-mass, and actual cost.

## Power and thermal orientation

Steady rotation at Martian rate is the design load. Orientation power for the MagLev set and reaction wheels is $150$ – $250\,\mathrm{W}$ once at speed.

Inductive transfer to the rotor is $20$ – $40\,\mathrm{W}$ for lights and sensors. The thermoelectric tiles are a recovery path, not a primary source.

Delta temperature across the tiles is monitored. A $40\,\mathrm{^\circ C}$ threshold triggers thermal shutdown. Heat is rejected to the station ITCS.

M0 measures the actual draw and the rejected heat under loaded rotation. Modern AMB systems in similar mass and rate regimes operate in this power band; the campaign confirms it.

## Maintenance orientation

- Weekly: hydrophobic vents inspected for particulate or fluid.
- Monthly: laser-metrology of the $2\,\mathrm{mm}$ MagLev gap.
- After every 30 loaded cycles or monthly, whichever occurs first: gap metrology and balancer balance check. A cumulative-cycle counter is maintained. Crossing the cycle limit without metrology zeros subsequent cycle credit until the check is restored.
- Quarterly: reaction-wheel diagnostic for precession drift.
- Annual: TEG Seebeck-efficiency check.

Fault codes remain payload-local. Mag-drift and precession-saturation are named. Desaturation occurs during a scheduled spin-down. No fault code raises a station-level alarm without the payload operator’s acceptance.

## Campaign M0

M0 is a ground campaign. It replaces the orientation rates, masses, powers, costs, and gap with measured values. It does not fly.

- M0-G: measured acceleration at the occupant interface under the design mass distribution at both target rates.
- M0-V: residual vibration and angular momentum transmitted to the stator under loaded rotation.
- M0-B: passive eddy stop time and residual heat on total power loss.
- M0-A: $\mathrm{CO_2}$ concentration at the head station versus a non-rotating control.
- M0-L: as-built masses, center-of-mass, gap metrology, and actual cost.
- M0-H: harness restraint under the design ramp and under an abort.
- M0-C: Coriolis tolerance note from a small subject sample (optional, non-gating).
- M0-E: residual EMI at the rack interface under loaded rotation.
- M0-T: rejected heat under loaded rotation and under a passive stop.

A pass publishes the measured numbers. A fail publishes the measured numbers and the refusal. Orientation numbers are retired when M0 closes.

## Enterprise and Space Dock variants

The primary article remains the ISPR form. The prior refusal of booth-as-sleeper on the [Enterprise](ENTERPRISE.md) train and yard stands.

For second-generation spacecraft and space habitation, two additional variants are defined for emergency use or optional use in non-rotating sections. They do not replace the refusal. They do not turn a cabin or a yard bay into a spinning booth.

### Non-rotating optional variant (Enterprise / Space Dock)

A fixed, non-spinning sleep cell for non-rotating sections. It retains the cross-axial air path, the hydrophobic vents, the four-point harness, the UHMWPE liner, and the non-contact monitoring. It omits the rotor, the MagLev set, the reaction wheels, and the virtual horizon. Partial gravity is not supplied.

The cell is a quiet, isolated sleep volume with the same life-support and monitoring parameters as the primary article. Mass and cost drop by the omitted rotating hardware. It is available as a modular insert where a non-rotating section already exists.

### Emergency short-duration variant (Enterprise / Space Dock)

A limited-duration rotating article for non-rotating sections only. It uses the same rotor, MagLev, passive eddy stop, and ramp as the primary article, but is restricted to a declared emergency window (orientation: no more than four hours, lunar rate preferred).

It is not a crew quarter. It is not installed on the train or in the yard as a permanent booth. It is stowed or modular and brought online only when the primary rotating habitat is unavailable and a partial-gravity sleep interval is required.

The same M0 residual-vibration and harness rules apply. Exit remains available at the next spin-down. The variant is refused as a standing crew quarter.

Both variants inherit the primary article’s monitoring, refuse, and Process-Reward rules. Neither reopens the booth-as-sleeper refusal on the train or yard.

## Related Documents

- **[Enterprise](ENTERPRISE.md)** and **[Space Dock](SPACE_DOCK.md)**: the prior refusal of booth-as-sleeper on the train and yard stands. The non-rotating optional variant and the emergency short-duration variant are defined for non-rotating sections only. Air-path and porous liner remain available as a rim wet cell. The ISPR form is the primary article.
- **[Mag-Path](MAG_PATH.md)**: no shared driver. The MagLev set is internal to the payload.
- **[Separation Lock](SEPARATION_LOCK.md)**: no shared chamber. The pod is a sleep article, not an airlock.
- **[Repulsion Sphere](REPULSION_SPHERE.md)**: no shared field. The pod does not clear dust.
- **[Somatic Resonance Theory](SOMATIC_RESONANCE_THEORY.md)** and **[Predictive Harmony Metrics](PREDICTIVE_HARMONY_METRICS.md)**: monitoring is default-off, purpose-bound, local-first, and non-governance. Cardiac or load data do not gate access or score the occupant. Refusal of export is a first-class outcome.
- **[Process-Reward Alignment](PROCESS_REWARD_ALIGNMENT.md)**: the ramp, the gap check, and the passive stop are declared points. Terminal “slept at rate” does not wash a missed point. A missed monthly gap metrology zeros credit for the subsequent cycle until the metrology is restored.
- **[Utilization Integrity Protocol](UTILIZATION_INTEGRITY_PROTOCOL.md)**: the pod is not a restraint or a log. Exit at the next scheduled spin-down is a standing right. No cycle completion is required for exit.
- **[Necessary Entropy](NECESSARY_ENTROPY.md)**: a measured residual vibration or a measured $\mathrm{CO_2}$ residual is published. It is not smoothed. The lunar-rate mode is a generative option, not a failure.

## Refuse

- No booth-as-sleeper on the Enterprise train or yard.
- No standing crew quarter that rotates on the train or in the yard.
- No claim that the emergency variant is a permanent sleep solution.
- No claim that bone density or SANS is reversed by the article alone.
- No scoring of the occupant from cardiac, load, or fluid data.
- No physical tether that rotates with the occupant.
- No mechanical bearing as the primary path.
- No single-point stop that requires station main power.
- No override of the passive eddy path.
- No export of monitoring data without the occupant’s acceptance.
- No vibration residual that is unpublished.
- No thermal, EMI, or outgassing residual that is unpublished.
- No claim that physiological effects are proven before measurement.
- No thermal path that bypasses the station ITCS interface.
- No first-article flight before M0 closes.
- No claim of immediate flight readiness or of zero station disturbance.

## What this is not

It is not a crew quarter for a spinning habitat.
It is not a first-article Enterprise module on the train or in the yard.
It is not a medical treatment.
It is not a claim that the vestibular conflict is resolved.
It is not a worksite tool.

It is a rack-compatible partial-gravity sleep chamber whose numbers are orientation until M0 replaces them. Separate non-rotating and emergency variants exist for non-rotating sections of later Enterprise and Space Dock articles.

It is buildable today as a ground first article with catalog and near-catalog parts. It is not flight-qualified until the campaign and the station integration close.

## Open questions

- Exact as-built mass and clearance under a real ISPR allocation.
- Measured Coriolis tolerance across a crew sample.
- Long-duration gap stability under thermal cycling and repeated spin-up/spin-down.
- Whether the virtual horizon and optional head-stabilization protocol reduce motion-sickness incidence enough to justify their mass.
- Actual continuous power once the AMB control law is tuned.

These remain open. They do not block the ground article.

## Closing

The Centrifugal Sleep Pod supplies a continuous partial-gravity load to one occupant during sleep by rotating a carbon-fiber chamber on active magnetic bearings inside an ISPR stator. The rates, the air path, the passive stop, the non-governance monitoring, the first-article cost and mass bands, and the prospective physiological, acoustic, thermal, and emissions bounds are declared. Residuals are published and not smoothed.

A missed gap metrology zeros subsequent cycle credit until restored. Exit at the next spin-down is a standing right. The prior refusal of booth-as-sleeper on the train and yard is unchanged.

Non-rotating and emergency variants are defined for non-rotating sections of later Enterprise and Space Dock articles. Commercial materials and components make a ground first article feasible today. M0 replaces the orientation numbers and confirms the safety bounds. Until it closes, the article is a design coupon, not a flight article.

---

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
