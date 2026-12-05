---
layout: archive
title: "CV"
title_ko: "이력서"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

<div data-lang="en" markdown="1">

[Download CV (PDF)](/files/Daehee_Han_CV_2026.pdf){: .btn .btn--primary}

## Education

* **Korea University**, M.S. student in Brain and Cognitive Engineering, Mar 2027–Present
* **Chungbuk National University**, B.A. in Psychology, Mar 2020 - Feb 2027 (including military service)
* **Chungbuk National University**, B.S. in Computer Science, double major, Mar 2020 - Feb 2027

## Research experience

* **[Brain Signal Processing Lab (BSPL)](https://bspl-ku.github.io/), Korea University** — Research Intern, Jun 2026–Sep 2026
* **[Bioinformatics & Machine Learning Lab](https://bml-cbnu.github.io/), Chungbuk National University** — Research Intern, Jan 2025–Jun 2026

## Research interests

* NeuroAI
* fMRI foundation models
* Brain decoding
* Deep learning for brain disorders

## Publication

{% for post in site.publications reversed %}
* {{ post.citation }}
{% endfor %}

## Award

* Encouragement Award, Undergraduate/Junior Paper Competition, Korea Software Congress (KSC 2025)

## Certifications

* **Survey Analyst, Junior (사회조사분석사 2급)** — Human Resources Development Service of Korea

## Technical background

* Programming: Python, R, C/C++
* Machine learning and deep learning: PyTorch, scikit-learn
* Neuroimaging: AFNI, FreeSurfer
* Data analysis: NumPy, Pandas

</div>

<div data-lang="ko" markdown="1">

[이력서 PDF 다운로드](/files/Daehee_Han_CV_2026.pdf){: .btn .btn--primary}

## 학력

* **고려대학교**, 뇌공학과 석사과정, 2027년 3월–
* **충북대학교**, 심리학과 학사, 2020년 3월–2027년 2월 (군복무 기간 포함)
* **충북대학교**, 소프트웨어학과 복수전공, 2020년 3월–2027년 2월

## 연구 경력

* **고려대학교 [Brain Signal Processing Lab (BSPL)](https://bspl-ku.github.io/)** — 연구 인턴, 2026년 6월–2026년 9월
* **충북대학교 [Bioinformatics & Machine Learning Lab](https://bml-cbnu.github.io/)** — 연구 인턴, 2025년 1월–2026년 6월

## 연구 관심 분야

* NeuroAI
* fMRI foundation models
* Brain decoding
* 뇌질환을 위한 딥러닝

## 논문

{% for post in site.publications reversed %}
* {{ post.citation_ko }}
{% endfor %}

## 수상

* 한국소프트웨어종합학술대회(KSC 2025) 대학생·주니어 논문경진대회 장려상

## 자격증

* **사회조사분석사 2급 (Survey Analyst, Junior)** — 한국산업인력공단

## 기술 역량

* 프로그래밍: Python, R, C/C++
* 머신러닝 및 딥러닝: PyTorch, scikit-learn
* 신경영상 분석: AFNI, FreeSurfer
* 데이터 분석: NumPy, Pandas

</div>
