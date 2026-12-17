---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

[Download my CV (PDF)]({{ '/files/cv.pdf' | relative_url }}) · Updated December 2026

## Academic Appointment

**Assistant Professor of Accounting** · 2025–present  
School of Business, Sun Yat-sen University

## Education

- **Fudan University** · 2020–2025  
  Ph.D. in Management (Accounting), School of Management
- **Washington University in St. Louis** · 2024–2025  
  Visiting Doctoral Student, Olin Business School
- **University of International Business and Economics** · 2016–2020  
  Bachelor's degrees in Management (Accounting) and Economics (Finance, minor)

## Publications

{% for paper in site.publications reversed %}
{% if paper.category == 'manuscripts' and paper.citation %}
<p>{{ paper.citation }}</p>
{% endif %}
{% endfor %}

## Teaching

Undergraduate courses at Sun Yat-sen University

{% for course in site.teaching reversed %}
<p><strong>{{ course.term }}</strong> · <a href="{{ course.url | relative_url }}">{{ course.title }}</a> · Instructor</p>
{% endfor %}

## Conference Activities

- **Discussant** · Journal of Accounting, Auditing & Finance International Symposium, Xiamen, 2026
- **Presenter** · American Accounting Association Annual Meeting, Washington, D.C., 2024
- **Presenter** · 22nd Symposium on Empirical Accounting Research in China, Beijing, 2023

## Professional Service

Ad hoc reviewer for the *Journal of Accounting, Auditing & Finance* and the 2026 Management Accounting Section Midyear Meeting.

## Honors and Awards

- Outstanding Reviewer Award, Management Accounting Section Midyear Meeting, American Accounting Association, 2026
- National Scholarship for Doctoral Students, 2023 and 2024
