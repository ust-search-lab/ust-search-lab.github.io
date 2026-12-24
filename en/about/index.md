---
title: About
ref: about
nav:
  order: 1
  tooltip: About the lab
---

# {% include icon.html icon="fa-solid fa-circle-info" %}About SEARCH Lab
{: .page-title }

The Space Exploration Architecture Lab (SEARCH Lab) conceives and designs exploration missions to the Moon, Mars, and deep space. Building on astrodynamics and space exploration mission design, we study the mission configurations, system requirements, and concepts of operations needed to achieve scientific and technical exploration goals.
{: .page-intro }

<ol class="about-process" aria-label="Research process">
  <li><span class="about-process-dot" aria-hidden="true"></span><span>Mission design</span></li>
  <li><span class="about-process-dot" aria-hidden="true"></span><span>Analysis &amp; verification</span></li>
  <li><span class="about-process-dot" aria-hidden="true"></span><span>Technology demonstration</span></li>
</ol>

<div class="about-section" markdown="1">

## Space exploration architecture

In space exploration, where to go, which path to take, what to observe, which spacecraft and payloads are needed, and how to approach and land on the target body are all connected. SEARCH Lab views these questions from the perspective of a single exploration mission. We analyze how mission design, propulsion, guidance, navigation and control, structures and thermal design, power, communications, payloads, and ground operations interact, and identify suitable mission configurations under multiple requirements and constraints.

For a lunar orbiter mission such as Danuri, for example, the flight path and operations plan must be examined together with propellant, power, and communications constraints. For Mars entry, descent, and landing (EDL), we consider entry conditions, trajectories, guidance and control, and thermal and deceleration requirements together, accounting for atmospheric uncertainty.

</div>

<div class="about-section" markdown="1">

## Main research areas

{% for area in site.data.research-topics.areas -%}
- [{{ area.en.title }}]({{ '/en/research/' | relative_url }}#{{ area.id }})
{% endfor %}

From this foundation, we aim to extend our research to space communications and relay missions, exploration missions using new spaceflight technologies such as solar sails, and in-space demonstration missions with CubeSat-class satellites. See [Research]({{ '/en/research/' | relative_url }}) for details of each area and the theoretical foundations.

</div>

<div class="about-section" markdown="1">

## Collaboration and verification

SEARCH Lab draws on the expertise of its principal investigator and collaborating researchers to conduct research linked to national R&D programs and space exploration projects at the Korea Aerospace Research Institute (KARI). Depending on the research topic, we bring together experience in theoretical research, numerical analysis, and system development to address design and verification challenges in actual missions.

We assess assumptions in physical models and the validity of numerical results, and incorporate analytical findings into mission requirements, system designs, and operational plans. We also study how CubeSat ground testing and in-space demonstrations can verify the applicability of design methods and key technologies.

</div>

<div class="about-section" markdown="1">

## Student research participation

Student researchers participate in the lab's research projects, contributing to mission design, systems analysis, performance verification, and the development of operational concepts according to their research topics and the stage of each project. CubeSat demonstration projects can provide opportunities to verify designs through hardware fabrication, ground environmental testing, and in-orbit operations. Students learn how to apply analysis and simulation results to design, testing, and operations.

</div>

<div class="about-invitation">
  <p>We welcome students who want to conceive missions to the Moon, Mars, and beyond with us and carry their ideas into actual space missions and in-space demonstrations.</p>
  <div class="about-actions">
    <a href="{{ '/en/people/' | relative_url }}">Meet our people <span aria-hidden="true">→</span></a>
    <a href="{{ '/en/students/' | relative_url }}">For students <span aria-hidden="true">→</span></a>
  </div>
</div>

{% if site.consulting_enabled %}

## Industry collaboration and technical advisory

Drawing on Danuri mission design and operations experience and astrodynamics research, Jae-ik Park provides mission design and feasibility analysis, modeling and simulation review, and practical workshops for companies and research organizations. [Space Mission Advisory]({{ '/en/consulting/' | relative_url }}) describes the service scope, key deliverables, and engagement process.

{% endif %}
