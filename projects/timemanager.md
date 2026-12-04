---
layout: page
title: "TimeManager (EPITECH)"
permalink: /projects/timemanager/
---

> **EPITECH TimeManager** — 프랑스 EPITECH 교환학생 기간 중 진행한 팀 프로젝트.

**학교**: EPITECH (프랑스) — 교환학생 과정\\
**형태**: 팀 프로젝트\\
**상태**: 완료 (2026.09 ~ 2026.10)

---

**기술 스택 (제가 다룬 백엔드 파트)**: Elixir · Phoenix · PostgreSQL

## 개발 로그

개발 과정은 아래 회고에 정리했습니다.

{% for post in site.posts %}{% if post.categories contains 'TimeManager' %}
- [{{ post.title }}]({{ post.url }}) <small>{{ post.date | date: "%Y-%m-%d" }}</small>
{% endif %}{% endfor %}
