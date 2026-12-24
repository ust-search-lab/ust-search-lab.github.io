---
title: About
ref: about
nav:
  order: 1
  tooltip: 연구실 소개
---

# {% include icon.html icon="fa-solid fa-circle-info" %}About SEARCH Lab
{: .page-title }

우주탐사 아키텍처 연구실(Space Exploration Architecture Lab, SEARCH Lab)은 달과 화성, 그리고 심우주를 향한 탐사임무를 구상하고 설계하는 연구실입니다. 우주비행역학과 우주탐사 임무설계를 기반으로, 탐사의 과학적·기술적 목표를 실현하기 위한 임무 구성과 시스템 요구조건, 운용개념을 연구합니다.
{: .page-intro }

<ol class="about-process" aria-label="연구 흐름">
  <li><span class="about-process-dot" aria-hidden="true"></span><span>임무 설계</span></li>
  <li><span class="about-process-dot" aria-hidden="true"></span><span>해석과 검증</span></li>
  <li><span class="about-process-dot" aria-hidden="true"></span><span>기술실증</span></li>
</ol>

<div class="about-section" markdown="1">

## 우주탐사 아키텍처

우주탐사에서는 어디로, 어떤 경로로 갈지, 무엇을 관측할지, 어떤 우주선과 탑재체가 필요한지, 목표 천체에 어떻게 접근하고 착륙할지가 서로 연결되어 있습니다. SEARCH Lab은 이 문제들을 하나의 탐사임무라는 관점에서 바라봅니다. 임무설계와 추진, 유도·항법·제어, 구조·열, 전력, 통신, 탑재체, 지상운용 사이의 관계를 분석하고, 여러 요구조건과 제약을 고려해 적절한 임무 구성을 찾습니다.

예를 들어 다누리와 같은 달궤도선 임무에서는 비행경로와 운용계획을 추진제, 전력, 통신 조건과 함께 검토해야 합니다. 화성 대기 진입·하강·착륙(EDL) 임무에서는 대기환경의 불확실성을 고려해 진입 조건, 비행궤적, 유도·제어, 열 및 감속 요구조건을 함께 다룹니다.

</div>

<div class="about-section" markdown="1">

## 주요 연구분야

{% for area in site.data.research-topics.areas -%}
- [{{ area.ko.title }}]({{ '/research/' | relative_url }}#{{ area.id }})
{% endfor %}

이를 기반으로 우주 통신·중계 임무, 태양돛과 같은 새로운 우주비행기술을 활용한 탐사임무, 초소형위성을 활용한 우주실증 임무로 연구를 확장하고자 합니다. 분야별 연구 내용과 이론적 기반은 [Research]({{ '/research/' | relative_url }})에서 소개합니다.

</div>

<div class="about-section" markdown="1">

## 협력 연구와 검증

SEARCH Lab은 책임교수와 협력연구원의 전문성을 바탕으로 한국항공우주연구원(KARI)의 국가연구개발사업 및 우주탐사 프로젝트와 연계한 연구를 수행합니다. 연구주제에 따라 이론 연구, 수치해석과 시스템 개발 경험을 연결하여 실제 임무에서 요구하는 설계와 검증 문제를 함께 다룹니다.

연구에서는 물리 모델의 가정과 수치해석 결과의 타당성을 검토하고, 분석 결과를 임무 요구조건, 시스템 설계와 운용계획에 반영합니다. 또한 초소형위성을 활용한 지상시험과 우주실증으로 설계 방법과 핵심 기술의 적용 가능성을 검증하는 방안을 연구합니다.

</div>

<div class="about-section" markdown="1">

## 학생연구원의 연구 참여

학생연구원은 연구실의 연구과제에 참여하며, 연구주제와 과제의 진행 단계에 따라 임무설계, 시스템 분석, 성능 검증과 운용개념 수립을 수행합니다. 초소형위성 우주실증 프로젝트에서는 하드웨어 제작, 지상 환경시험과 궤도상 운용을 통한 설계 검증을 경험할 수 있습니다. 학생연구원은 해석과 시뮬레이션 결과를 설계, 시험과 운용에 반영하는 방법을 배웁니다.

</div>

<div class="about-invitation">
  <p>달과 화성, 그리고 그 너머를 향한 임무를 함께 구상하고, 아이디어를 실제 우주임무와 우주실증으로 이어갈 학생연구원을 기다립니다.</p>
  <div class="about-actions">
    <a href="{{ '/people/' | relative_url }}">구성원 보기 <span aria-hidden="true">→</span></a>
    <a href="{{ '/students/' | relative_url }}">학생연구원 안내 <span aria-hidden="true">→</span></a>
  </div>
</div>

{% if site.consulting_enabled %}

## 산업 협력과 기술자문

박재익은 다누리 임무설계와 운영 경험과 우주비행역학 연구를 바탕으로, 기업과 연구기관을 위한 임무설계와 타당성 분석, 모델과 시뮬레이션 검토, 실무 워크숍을 제공합니다. [우주임무 기술자문]({{ '/consulting/' | relative_url }})에서 서비스 범위, 주요 산출물과 진행 절차를 확인할 수 있습니다.

{% endif %}
