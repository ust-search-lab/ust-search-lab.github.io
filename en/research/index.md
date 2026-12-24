---
title: Research
ref: research
nav:
  order: 2
  tooltip: Research areas
---

# {% include icon.html icon="fa-solid fa-rocket" %}Research
{: .page-title }

Building on astrodynamics and space exploration mission design, SEARCH Lab studies the **architecture** of exploration missions to the Moon, Mars, and deep space. We analyze how trajectories and systems interact from the perspective of the whole mission, assess feasibility, and seek better designs and operations.
{: .page-intro }

<nav class="research-nav" aria-label="Research areas">
  <div class="research-nav-group">
    <span class="research-nav-label">Main research areas</span>
    <div class="research-nav-links">
      {% for area in site.data.research-topics.areas %}<a href="#{{ area.id }}">{{ area.en.title }}</a>
      {% endfor %}
    </div>
  </div>
  {% assign nav_topics = site.data.research-topics.applications | where: "tier", "expansion" %}
  <div class="research-nav-group">
    <span class="research-nav-label">Expanding research</span>
    <div class="research-nav-links">
      {% for topic in nav_topics %}<a href="#{{ topic.id }}">{{ topic.en.title }}</a>
      {% endfor %}
    </div>
  </div>
  {% assign nav_topics = site.data.research-topics.applications | where: "tier", "related" %}
  <div class="research-nav-group">
    <span class="research-nav-label">Related research</span>
    <div class="research-nav-links">
      {% for topic in nav_topics %}<a href="#{{ topic.id }}">{{ topic.en.title }}</a>
      {% endfor %}
    </div>
  </div>
</nav>

{% include section.html %}

## Main research areas {#areas}

<div id="methods" aria-hidden="true"></div>
<div id="applications" aria-hidden="true"></div>

### <span class="research-area-number" id="planetary" aria-hidden="true">01</span>{% include research-title.html group="areas" id="area-architecture" %} {#area-architecture}

{% include research-summary.html group="areas" id="area-architecture" %}

We design missions to explore the Moon, Mars, and other solar system bodies. Our work covers the whole mission, from Earth departure and the transfer trajectory to operations after arrival.

- Conceptual design of lunar exploration and landing missions and Mars orbiter and lander missions
- Orbit and landing site assessment against exploration objectives
- Observation and communications geometry between spacecraft, surface targets, and Earth
- Spacecraft operations scenarios based on observation and contact opportunities

#### {% include research-title.html group="methods" id="architecture" %} {#architecture}

{% include research-summary.html id="architecture" %}

{% include research-figure.html topic="architecture" caption="Starting from mission objectives and constraints, we analyze and optimize a coupled model of trajectories, systems, and communications operations, then assess feasibility to refine the design." alt="Mission objectives and constraints feed a coupled model of trajectories and maneuvers, spacecraft and payload, and links and operations. Performance, feasibility, sensitivity, and risk assessments feed back into the design." %}

{% include section.html %}

### <span class="research-area-number" aria-hidden="true">02</span>{% include research-title.html group="areas" id="area-mission-analysis" %} {#area-mission-analysis}

{% include research-summary.html group="areas" id="area-mission-analysis" %}

#### {% include research-title.html group="methods" id="astrodynamics" %} {#astrodynamics}

{% include research-summary.html id="astrodynamics" %}

#### Interplanetary mission design {#interplanetary}

We design transfer trajectories from the Earth to other planets such as Mars. We analyze launch energy by departure date and time of flight together with arrival conditions and launch-site constraints to identify launch opportunities and plan trajectory correction maneuvers.

{% include research-figure.html image="mars-transfer-porkchop-trajectory.jpg" width="2600" height="1167" caption="Example of 2035 Earth–Mars transfer design. (a) Porkchop plot of launch energy (C3) by departure date and time of flight, with the Naro Space Center launch envelope. (b) Transfer trajectory departing in May 2035 and entering the Martian atmosphere in December, with trajectory correction maneuvers (TCMs)." alt="(a) Contours of launch energy C3 against 2035 departure date and time of flight, marking the baseline solution, the minimum-C3 alternative, the Naro Space Center launch envelope, and solutions meeting the entry-speed condition. (b) Heliocentric view of the Earth and Mars orbits and the 200-day transfer from Earth departure on May 26, 2035 to Mars entry on December 12, with four trajectory correction maneuvers." credit="KARI, KASA Space Challenge Program Mars EDL core technology project" %}

{% include section.html %}

### <span class="research-area-number" aria-hidden="true">03</span>{% include research-title.html group="areas" id="area-trajectory" %} {#area-trajectory}

{% include research-summary.html group="areas" id="area-trajectory" %}

<div id="multi-body-dynamics" aria-hidden="true"></div>

#### {% include research-title.html group="methods" id="dynamical-systems" %} {#dynamical-systems}

{% include research-summary.html id="dynamical-systems" %}

We use dynamical structures of the three-body problem, such as Lagrange points, periodic orbits, and invariant manifolds, in trajectory design for lunar and planetary exploration.

{% include research-figure.html image="cr3bp-manifolds.png" width="2400" height="990" caption="Dynamical structure of the Earth–Moon circular restricted three-body problem. (a) The five Lagrange points (L1–L5) in the rotating frame and the forbidden region (gray) that a spacecraft cannot enter at the given energy. The large dot is the Earth and the small dot is the Moon. (b) Close-up near the Moon. Stable manifolds (blue) approaching the periodic orbits around L1 and L2 (black) and unstable manifolds (orange) departing from them form a passage from the Earth region through the Moon region to the exterior. Structures like these underpin low-energy transfer design." alt="(a) The Earth, the Moon, the Lagrange points L1 to L5, and a ring-shaped gray forbidden region in the Earth–Moon rotating frame, with a dashed box marking the close-up region near the Moon. (b) Close-up near the Moon showing black periodic orbits around L1 and L2, a blue tube entering the L1 orbit from the Earth side, an orange tube leaving the L1 orbit toward the Moon, a blue tube entering the L2 orbit from the Moon side, and an orange tube leaving the L2 orbit to the exterior." credit="SEARCH Lab" %}

#### Earth–Moon cycler orbits {#cycler}

A cycler is an orbit that travels back and forth between the Earth and the Moon, passing both bodies repeatedly. In an idealized model it repeats the round trip without propulsion, which makes it a candidate orbit for regular Earth–Moon transport and repeated observation.

SEARCH Lab is interested in whether cyclers that are stable in the idealized model can keep their repeated encounters in a realistic environment. To answer this, we study the following problems.

- Computation and stability analysis of periodic cycler orbits in the circular restricted three-body problem
- The effect of lunar orbital eccentricity and solar gravity on the persistence of repeated close passes
- Design of orbits and correction maneuvers that maintain repeated encounters in realistic ephemeris models

{% include research-figure.html image="earth-moon-cyclers.png" width="2400" height="885" caption="Three periodic cycler orbits in the Earth–Moon rotating frame. The large dot is the Earth and the small dot is the Moon; distances are in units of the Earth–Moon distance. In the circular restricted three-body problem these orbits repeat the same path without propulsion; the families were reported in earlier work and recomputed independently here. The numbers in parentheses label the orbit family, and T is the period in days." alt="Three cycler orbits in the x–y plane of the Earth–Moon rotating frame. The (1,1) orbit, with a period of 44.8 days, encloses the Earth and makes a small loop around the Moon; the (3,1) orbit, 64.3 days, and the (3,3) orbit, 78.9 days, circle the Earth several times in a star-like pattern before passing near the Moon." credit="SEARCH Lab" %}

The video below shows the (3,3) cycler flying two periods (about 158 days). The left panel is the Earth-centered inertial frame and the right panel is the Earth–Moon rotating frame, where the orbit retraces the same path every period (78.9 days).

<div class="research-video-grid research-video-grid--single">
{% include research-video.html id="earth-moon-cycler-33" file="earth-moon-cycler-33.mp4" poster="earth-moon-cycler-33.jpg" title="Earth–Moon (3,3) cycler orbit in the circular restricted three-body problem (38 s)" %}
</div>

<p class="research-video-credit">Video: SEARCH Lab</p>

{% include section.html %}

### <span class="research-area-number" aria-hidden="true">04</span>{% include research-title.html group="areas" id="area-optimal-control" %} {#area-optimal-control}

{% include research-summary.html group="areas" id="area-optimal-control" %}

<div id="guidance-control" aria-hidden="true"></div>

#### {% include research-title.html group="methods" id="optimization" %} {#optimization}

{% include research-summary.html id="optimization" %}

#### {% include research-title.html group="methods" id="ai-machine-learning" %} {#ai-machine-learning}

{% include research-summary.html id="ai-machine-learning" %}

See [integrated attitude and orbit control](#integrated-attitude-orbit-control) for our work on Mars transfer trajectories with solar sails.

{% include section.html %}

### <span class="research-area-number" id="entry-systems" aria-hidden="true">05</span>{% include research-title.html group="areas" id="area-edl" %} {#area-edl}

{% include research-summary.html group="areas" id="area-edl" %}

Mars entry, descent, and landing is the area SEARCH Lab focuses on most. We also study Earth re-entry and thermal protection systems.

#### Mars entry, descent, and landing {#edl}

SEARCH Lab studies entry, descent, and landing (EDL) technologies that allow a Mars spacecraft to enter the atmosphere, slow down, and land safely on the surface. We develop key technologies for each phase, from atmospheric entry through deceleration and landing, verify end-to-end performance through integrated simulation, and build the technical foundation for future Mars exploration.

- Entry trajectory analysis and simulation validation that account for the Martian atmospheric environment
- Spacecraft shape design and thermal protection technologies for atmospheric entry
- Guidance, control, and parachute deceleration technologies for stable descent
- Navigation, hazard avoidance, and landing control technologies for precise and safe landing
- Integrated simulation linking every phase from entry to landing, and mission performance analysis

{% include research-figure.html image="mars-edl-korean-lander-sequence.jpg" width="2058" height="1138" caption="EDL sequence for a Korean Mars landing mission concept, from atmospheric entry through parachute deployment, powered descent, and touchdown to atmospheric observations on the surface." alt="A labeled 15-step sequence: 01 entry interface point, 02 peak heating, 03 peak deceleration, 04 hypersonic guided flight, 05 parachute deployment, 06 heat shield separation with 06A release of ten free-fall probes, 07 landing leg deployment, 08 radar acquisition and TRN, 09 backshell separation and powered descent, 10 hazard avoidance, 11 vertical descent, 12 touchdown and engine cutoff, 13 balloon inflation, 14 balloon release, and 15 radiosonde science." credit="KARI, KASA Space Challenge Program Mars EDL core technology project" %}

<div class="research-video-grid research-video-grid--single">
{% include research-video.html id="mars-edl-korean-lander-conops" file="mars-edl-korean-lander-conops.mp4" poster="mars-edl-korean-lander-conops.jpg" title="Concept of operations for a Korean Mars landing mission, from atmospheric entry to surface operations (3× speed, 63 s; Korean labels)" %}
</div>

<p class="research-video-credit">Video: KARI (SEARCH Lab)</p>

##### Thermal protection materials for Mars atmospheric entry: development and testing {#mars-tps}

Compared with Earth re-entry, Mars entry involves lower entry speeds and heat fluxes, but heating lasts longer. For this environment, we develop low-density ablative thermal protection materials with domestic technology.

On November 10, 2026, KARI, the Korea Institute of Ceramic Engineering and Technology (KICET), and DACC Carbon jointly tested thermal protection materials in the 300 kW-class arc-jet facility at Vitzro Nextech. The videos below were recorded during this test.

<div class="research-video-grid">
{% include research-video.html id="mars-tps-arcjet-flow" file="mars-tps-arcjet-flow.mp4" poster="mars-tps-arcjet-flow.jpg" title="Arc-jet plasma flow heating a specimen (32 s)" %}
{% include research-video.html id="mars-tps-arcjet-infrared" file="mars-tps-arcjet-infrared.mp4" poster="mars-tps-arcjet-infrared.jpg" title="Surface temperature measured with an infrared camera (21 s)" %}
{% include research-video.html id="mars-tps-arcjet-side" file="mars-tps-arcjet-side.mp4" poster="mars-tps-arcjet-side.jpg" title="Side view of a heated specimen (32 s)" %}
{% include research-video.html id="mars-tps-arcjet-front" file="mars-tps-arcjet-front.mp4" poster="mars-tps-arcjet-front.jpg" title="Surface of a heated specimen (32 s)" %}
</div>

<p class="research-video-credit">Videos: joint arc-jet test by KARI, KICET, and DACC Carbon (Vitzro Nextech, November 10, 2026)</p>

##### Parachute deceleration technology {#mars-parachute}

We study technologies for decelerating a spacecraft by deploying a parachute at supersonic speed in the thin Martian atmosphere. Yonsei University and KARI performed fluid-structure interaction analyses that resolve the canopy's structural response together with the surrounding flow during parachute deployment. The videos below show the results.

<div class="research-video-grid">
{% include research-video.html id="mars-parachute-canopy-stress" file="mars-parachute-canopy-stress.mp4" poster="mars-parachute-canopy-stress.jpg" title="Canopy stress (16 s)" %}
{% include research-video.html id="mars-parachute-flow-pressure" file="mars-parachute-flow-pressure.mp4" poster="mars-parachute-flow-pressure.jpg" title="Flow pressure (16 s)" %}
{% include research-video.html id="mars-parachute-flow-density" file="mars-parachute-flow-density.mp4" poster="mars-parachute-flow-density.jpg" title="Flow density (16 s)" %}
{% include research-video.html id="mars-parachute-flow-velocity-z" file="mars-parachute-flow-velocity-z.mp4" poster="mars-parachute-flow-velocity-z.jpg" title="Flow z-velocity (16 s)" %}
</div>

<p class="research-video-credit">Videos: Yonsei University and KARI, fluid-structure interaction analysis of a supersonic parachute</p>

#### Earth re-entry and thermal protection systems {#reentry}

We analyze aerodynamic heating and deceleration loads as spacecraft and sample return capsules enter Earth's atmosphere at high speed. We study how to design and verify heat shields and other thermal protection systems by considering re-entry trajectories and thermal environments together.

- Re-entry trajectories, entry corridors, and recovery scenarios for sample return capsules
- Prediction of re-entry environments, including aerodynamic heating and deceleration loads
- Thermal protection system concepts and thickness sizing, and thermal response analysis of ablative and reusable materials
- Verification methods using ground tests, such as arc-jet testing, and flight tests

{% include research-figure.html image="reentry-trajectory-heating.png" width="2400" height="840" caption="Example ballistic re-entry analysis of a sample-return capsule. (a) Altitude–velocity trajectories for three entry flight-path angles (γ), with the points of peak heating and peak deceleration. (b) Stagnation-point heat flux history and total heat load (Q). Solid lines are the sum of convective and radiative heating, and dashed lines are the radiative part. (c) Peak heat flux and total heat load versus entry angle. A steeper entry raises the peak heat flux, while a shallower entry lengthens the heating and raises the total heat load. In the gray region the capsule skips back out of the atmosphere. The analysis assumes representative conditions (entry speed of 12 km/s at 120 km altitude, ballistic coefficient of 100 kg/m², nose radius of 0.2 m) and the US Standard Atmosphere 1976, and neglects Earth rotation. Convective heating uses the Detra–Kemp–Riddell correlation and radiative heating the Tauber–Sutton correlation. The same method reproduces the published peak heat flux of the Hayabusa sample-return capsule analysis (Ishii et al., 2008) within 6% for entry angles of −11° to −14°." alt="(a) Altitude–velocity trajectories for entry flight-path angles of −8°, −10°, and −12°, with peak heating marked at about 56–60 km altitude and peak deceleration at about 43–49 km. (b) Stagnation heat flux against time from entry; the peaks of convective plus radiative heating are about 1,180 W/cm² at −8°, 1,450 W/cm² at −10°, and 1,690 W/cm² at −12°, of which radiative heating is about 150, 240, and 330 W/cm², and the total heat loads are 33.1, 28.5, and 25.9 kJ/cm². (c) Peak heat flux (rising solid line) and total heat load (falling dashed line) for entry angles from 4° to 16°, with the skip-out region shallower than about 5.4° shaded gray." credit="SEARCH Lab" %}

{% include research-figure.html topic="reentry" caption="A conceptual cross-section of a sample-return capsule showing the detached bow shock, the hot shock layer, stagnation-point heating, and the forebody ablator and backshell thermal protection. The enlarged stack-up shows the temperature profile through the ablator and the bondline temperature limit that sizes its thickness. Shapes and thicknesses are not to scale." alt="A sample-return capsule facing hypersonic flow and a detached bow shock, with the stagnation point, forebody ablator, backshell thermal protection, structure, and sample canister identified. An enlarged stack-up shows the char, pyrolysis, and virgin ablator zones, the bondline, and the temperature profile, and a band below shows the analysis flow from entry trajectory to aerothermal environment, thermal protection sizing, and arc-jet and flight testing." %}

{% include section.html %}

### <span class="research-area-number" aria-hidden="true">06</span>{% include research-title.html group="areas" id="area-gnc" %} {#area-gnc}

{% include research-summary.html group="areas" id="area-gnc" %}

#### {% include research-title.html group="methods" id="attitude-dynamics-control" %} {#attitude-dynamics-control}

{% include research-summary.html id="attitude-dynamics-control" %}

See [Mars entry, descent, and landing](#edl) for navigation, guidance, and control during landing, and [integrated attitude and orbit control](#integrated-attitude-orbit-control) for coupled control of solar sails.

{% include section.html %}

## Expanding research {#expansion}

From our main research, we are extending our work to space communications and relay, solar sails, and in-space demonstration with CubeSats. We also study which missions new technologies make possible, and what conditions and verification their use requires.

### {% include icon.html icon="fa-solid fa-satellite-dish" %}{% include research-title.html id="optical-communications" %} {#optical-communications}

Returning exploration data to Earth requires communications and relay configurations suited to each mission. Deep-space optical communications uses lasers to exchange data between spacecraft and Earth. SEARCH Lab studies how trajectories, spacecraft attitude, distance from Earth, and ground station weather and atmospheric conditions affect link performance. We evaluate contact opportunities and data return, and develop system requirements, operations plans, and technology demonstration scenarios within mass, power, and thermal limits.

- Link budgets and data transmission performance under range, optics, power, and loss constraints
- Pointing, acquisition, and tracking (PAT) requirements and spacecraft attitude stability
- Ground station placement and link availability under atmospheric, weather, and visibility constraints
- Combined radio-frequency (RF) and optical operations, transmission scheduling, and technology demonstration scenarios

{% include research-figure.html topic="optical-communications" caption="A conceptual laser downlink from a spacecraft to a ground telescope. Distance, pointing error, atmospheric conditions, and contact time affect data transmission performance." alt="A laser downlink from a spacecraft terminal through the atmosphere to a ground telescope, showing range, beam spread, pointing loss, power and optics, weather and link availability, and contact time and data return." %}

#### Comparison of Mars EDL communication architectures {#mars-edl-communications}

For the entry, descent, and landing phase of a Korean Mars landing mission, we compared the data rates and cumulative data volumes of seven communication architectures spanning X-band, Ka-band, and optical links.

Related publications:

- Jae-ik Park, Sangil Ahn, "[Comparative Analysis of Martian Atmospheric Entry-Descent-Landing Communication Architectures](https://doi.org/10.7840/kics.2026.51.12.2355)," *The Journal of Korean Institute of Communications and Information Sciences* (2026).

#### Receiver-model analysis of Mars–Earth optical links {#mars-optical-downlink}

In a Mars–Earth optical downlink, very few photons arrive per pulse, so the statistical model chosen for the receiver can change the conclusions of the link budget. For a Mars–Earth downlink using M-ary pulse-position modulation (M-PPM), SEARCH Lab fixed the optical link conditions and compared an avalanche photodiode (APD) Gaussian model with an ideal Poisson photon-counting model. Under the same conditions, the required number of signal photons differed by a factor of 4.7–6.2 depending on the model, and the difference came from the detector noise model rather than the shape of the probability distribution. This factor is a sensitivity to the choice of model, not a performance difference between real detectors.

{% include research-figure.html image="mars-optical-receiver-models.png" width="2000" height="1428" caption="Uncoded bit-error rate versus signal photons per pulse. Solid lines are the APD Gaussian receiver model, dashed lines are the ideal Poisson photon-counting model, and M is the PPM order. The number of photons required for the same error rate depends on the receiver model." alt="A log-log plot of uncoded bit-error rate against signal photons per pulse. Three solid curves for the APD Gaussian model and three dashed curves for the ideal Poisson model are drawn for PPM orders 16, 64, and 256; the dashed curves fall at fewer photons than the solid ones." credit="SEARCH Lab" %}

Related publications:

- Jae-ik Park, "[Decomposing Receiver-Model Sensitivity in M-PPM Mars–Earth Optical Downlinks: APD Gaussian and Ideal Poisson Models]({{ '/en/publications/' | relative_url }})," *Optical and Quantum Electronics*, under review.

{% include section.html %}

### {% include icon.html icon="fa-solid fa-sun" %}{% include research-title.html id="solar-sail" %} {#solar-sail}

Solar sails generate thrust from solar radiation pressure as sunlight transfers momentum to the sail. We study how changing a sail's orientation alters its trajectory, and use this principle to design long-duration flights and future deep-space missions with reduced propellant needs.

- Astrodynamics accounting for solar radiation pressure and sail attitude
- Solar sail orbit raising and long-duration low-thrust trajectory design
- Design of non-Keplerian and other special orbits that solar sails make possible
- Solar sail in-space demonstration mission planning

#### Deep-space exploration with solar sails {#solar-sail-deep-space}

SEARCH Lab studies solar sail missions to several destinations, including Mars, asteroids, and solar polar orbits. A solar sail can keep accelerating for a long time without propellant, which suits missions with such long flight times. For Mars, our work covers Earth departure through operations after arrival.

- Solar sail mission concept design for destinations such as Mars, asteroids, and solar polar orbits
- Optimization of solar sail transfer trajectories from Earth to Mars
- Analysis of Mars arrival conditions for solar sail spacecraft under atmospheric entry constraints
- Orbit maintenance and attitude stabilization after Mars orbit insertion
- Long-term Mars orbit operations using solar sails

Related publications:

- Jungju Bae, Jaeyoung Kang, "[Solar sail-based energy-efficient architecture for long-term Mars orbit operations](https://doi.org/10.1016/j.ast.2026.111779)," *Aerospace Science and Technology* (2026).
- Jung-Ju Bae et al., "[Analysis of Mars Arrival Conditions for Solar Sail Spacecraft Considering Entry Interface Constraints](https://ksss.or.kr/society/tksss/media?key=tksss/bulletin/2026spring35_1.pdf)," *Korean Space Science Society 2026 Spring Conference* (2026).

#### Integrated attitude and orbit control {#integrated-attitude-orbit-control}

We combine [guidance and control](#optimization) with [attitude dynamics and control](#attitude-dynamics-control) to analyze and control coupled solar-sail orbit and attitude motion. We model solar radiation pressure forces and torques, including center-of-mass and center-of-pressure geometry, and assess mission feasibility through six-degree-of-freedom simulation with actuator limits and observation and communications pointing constraints. We also examine [AI and machine learning](#ai-machine-learning) for control command prediction and autonomous flight.

Related publications:

- Jae-ik Park, "[Indirect-method analysis for deep-learning-based optimal control of solar sail Mars transfer trajectories](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12589746)," *Korean Society for Aeronautical and Space Sciences 2025 Fall Conference* (2025, in Korean).

#### Solar sail deployment mechanism: development and ground tests {#solar-sail-ground-test}

The Korea Aerospace Research Institute (KARI) developed a ground test model with a 10 m × 10 m (100 m²) sail to advance solar sail deployment technology for deep-space exploration. A motor extends four supporting booms to unfurl the stowed membrane. Ground tests identified deployment problems and opportunities for improvement. The videos show the test model deploying from overhead and side views.

Related publications:

- Min Ki Kim et al., "[Tests and Lessons Learned of Solar Sail Deployment](https://doi.org/10.52912/jsta.2026.6.3.293)," *Journal of Space Technology and Applications* (2026, in Korean).

Further reading: [KARI press release (in Korean)](https://www.kari.re.kr/kor/article/ATCL87374b48c/18228)

<div class="research-video-grid">
{% include research-video.html id="sail-test-overhead" file="kari-solar-sail-deployment-overhead.mp4" poster="kari-solar-sail-deployment-overhead.jpg" title="Solar sail deployment, overhead view (23 s)" %}
{% include research-video.html id="sail-test-side" file="kari-solar-sail-deployment-side.mp4" poster="kari-solar-sail-deployment-side.jpg" title="Solar sail deployment, side view (22 s)" %}
</div>

#### Deorbiter for space debris removal: development and ground tests {#deorbiter-ground-test}

KARI developed a ground test model of a deorbiter to investigate technologies for capturing and removing debris from low Earth orbit. It combines towing, capture, and deployment mechanisms. The concept uses a 5 m × 5 m (25 m²) drag sail to increase atmospheric drag and bring captured objects toward re-entry. The videos show ground tests of the drag-sail deployment function.

Related publications:

- Min Ki Kim, Yoon Jeong Jang, Choon Woo Lee, "[Development and Tests of a Deorbiter for Active Space Debris Removal](https://doi.org/10.52912/jsta.2026.6.2.196)," *Journal of Space Technology and Applications* (2026, in Korean).

Further reading: [KARI press release (in Korean)](https://www.kari.re.kr/kor/article/ATCL87374b48c/18417)

<div class="research-video-grid">
{% include research-video.html id="deorbiter-test-wide" file="kari-deorbiter-drag-sail-wide.mp4" poster="kari-deorbiter-drag-sail-wide.jpg" title="Drag-sail deployment, wide view (2.4 s)" %}
{% include research-video.html id="deorbiter-test-overhead" file="kari-deorbiter-drag-sail-overhead.mp4" poster="kari-deorbiter-drag-sail-overhead.jpg" title="Drag-sail deployment, overhead view (12.9 s)" %}
</div>

{% include section.html %}

### {% include icon.html icon="fa-solid fa-satellite" %}{% include research-title.html id="cubesat" %} {#cubesat}

We study how CubeSats can demonstrate mission concepts and technologies in space. Our interests span mission design, system requirements, ground testing, and in-orbit operations. Student researchers conduct research linked to relevant national R&D programs, with the scope of their involvement and responsibilities determined by research topics and project schedules.

- CubeSat-class mission concepts and system requirements definition
- Ground testing and qualification methods for the space environment
- Satellite concepts of operations and in-orbit technology verification scenarios
- In-space demonstration mission planning linked to national R&D programs

For [attitude control](#attitude-dynamics-control) and autonomous control algorithms, we consider verification from numerical simulation to ground tests integrating onboard computers, sensors, and actuators, and assess opportunities for in-orbit demonstration according to project scope and resources.

{% include research-figure.html topic="cubesat" caption="CubeSat development translates a mission concept into system requirements, progresses through design, fabrication, and ground testing, and verifies technologies during in-orbit operations." alt="A conceptual CubeSat development and verification sequence from mission concept through system design, fabrication, ground testing, and in-orbit operations and demonstration." %}

{% include section.html %}

## Related research {#related}

We also apply our astrodynamics and mission design methods to Earth-orbit missions.

### {% include icon.html icon="fa-solid fa-globe" %}{% include research-title.html id="earth-orbit" %} {#earth-orbit}

We develop orbits and concepts of operations to meet mission objectives. We predict long-term orbital evolution under Earth's nonspherical gravity and atmospheric drag, and examine orbit maintenance strategies for the mission duration.

#### Satellite constellation design {#earth-constellation}

For Earth observation, communications, and technology demonstration, we design satellite count, orbital altitude and inclination, orbital planes, and phasing. We compare coverage, revisit intervals, and contact opportunities alongside propellant use and operational effort to identify suitable configurations.

For formation flying that requires precise relative positioning, we address [guidance and control](#optimization) using relative orbit dynamics and accounting for navigation errors.

{% include research-figure.html topic="earth-constellation" caption="Illustrative constellation with satellites distributed across three orbital planes. Colors distinguish the planes; satellite sizes and orbital altitudes are not to scale." alt="A schematic of satellites distributed across three circular orbits around Earth, with altitude, inclination, orbital planes, and satellite phasing identified as design variables." %}

#### Orbital datacenters {#orbital-datacenter}

We assess the feasibility of storing and processing data in space by integrating power, thermal management, and communications requirements. We compare candidate orbits and data processing and transfer plans against sunlight and eclipse periods and inter-satellite and ground contact opportunities.

##### Mass-penalty-based optimal altitude selection {#odc-altitude}

An orbital datacenter needs uninterrupted power and must keep rejecting the heat its computing produces. For dawn-dusk sun-synchronous orbits, SEARCH Lab summed the masses that depend on altitude, such as the battery, radiation shielding, propellant, and radiator, as mass per kilowatt of computing load (kg/kW) to find the favorable altitude.

- A dawn-dusk sun-synchronous orbit is eclipse-free all year above about 1,400 km.
- The total mass is smallest at this altitude, about 14.0 kg/kW, and rises by less than 5% up to 1,500 km.
- We therefore proposed 1,400–1,500 km as an initial candidate band. A lower radiation tolerance of the electronics favors lower altitudes.

{% include research-figure.html image="odc-altitude-mass-penalty.png" width="2400" height="930" caption="(a) Longest eclipse per orbit and (b) breakdown of the extra mass per kilowatt of computing load versus altitude for a dawn-dusk sun-synchronous orbit. In (a), the dashed line is a noon-midnight orbit for comparison and the dots are one-year numerical orbit propagations. In (b), the black line is the total and the light gray band is the candidate band of 1,400–1,500 km." alt="(a) A plot of the longest eclipse per orbit in minutes against altitude from 500 to 1,500 km. The solid dawn-dusk curve falls from about 23 minutes at 500 km to zero at about 1,400 km, and numerical propagation points at 600, 1,000, 1,300, 1,400, and 1,500 km lie on it. The dashed noon-midnight curve stays near 35 minutes at all altitudes. (b) A stacked area chart of mass penalty per kilowatt over the same altitude range. The radiator is nearly constant at about 12 kg/kW, eclipse power falls from about 11 kg/kW at 500 km to zero at about 1,400 km, and radiation and propellant are each about 1–2 kg/kW at high altitude. The total falls from 24.4 kg/kW at 500 km to 14.0 kg/kW at about 1,400 km and then rises to 14.7 kg/kW at 1,500 km." credit="SEARCH Lab" %}

Related publications:

- Jae-ik Park, Jeongheum Im, Choon Woo Lee, "[Mass-Penalty-Based Altitude Selection for Orbital Data Centers](https://doi.org/10.5140/JASS.2026.43.4.227)," *Journal of Astronomy and Space Sciences* (2026).
