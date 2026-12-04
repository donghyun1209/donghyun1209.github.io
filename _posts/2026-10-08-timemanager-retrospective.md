---
title: "TimeManager 회고: 에러 없이 틀리는 것들"
date: 2026-10-08 09:00:00 +0900
categories: [EPITECH, TimeManager]
tags: [회고, elixir, phoenix, postgresql, vue, 팀 프로젝트]
---

프랑스 EPITECH 교환학생 기간의 첫 팀 프로젝트로 직원 근무 시간 관리 시스템 TimeManager를 만들었다. 백엔드는 Elixir/Phoenix와 PostgreSQL, 프론트는 Vue다. 나는 사용자·스킬·태스크 API를 만들고 화면에 연결하는 일을 했다. 웹 개발은 거의 처음이었다.\\
For the first team project of my EPITECH exchange semester in France, we built TimeManager, a system for managing employees' working hours. The backend is Elixir/Phoenix with PostgreSQL, and the frontend is Vue. I built the user, skill, and task APIs and connected them to the screens. Web development was almost entirely new to me.

---

## 제일 어려웠던 건 에러가 안 나는 버그였다

에러가 뜨는 문제는 그래도 메시지를 읽고 고치면 됐다. 오래 헤맨 건 겉보기에 멀쩡한 쪽이었다. 프로필 수정 요청을 서버가 기대하는 것과 다른 모양으로 보냈더니, 서버는 200을 주는데 아무것도 바뀌지 않았다. 화면만 보면 성공이라 DB를 직접 열어 보고서야 알았다.\\
When a problem threw an error, I could at least read the message and fix it. What kept me stuck were the ones that looked fine. I sent a profile update in a different shape than the server expected, and it returned 200 while nothing changed. The screen looked like a success, so I only found out by opening the DB.

Vue에서는 `ref` import 하나를 빠뜨려 페이지 전체가 깨졌는데 build는 통과했다. 통과했다는 표시와 실제로 동작하는 것은 다른 얘기였다.\\
In Vue, one missing `ref` import broke a whole page, yet the build passed. A passing check and a working feature were two different things.

---

## 이름 하나 보여 주려고 백엔드를 고쳤다

직원 화면의 태스크 표에는 담당자가 `#7` 같은 id로만 보였다. 직원에게는 사용자 목록을 볼 권한이 없어서 화면에서 이름을 찾아올 수 없었다. 팀원과 상의해서 태스크 응답에 이름을 같이 넣기로 했고, 백엔드 한 곳을 고치니 태스크를 돌려주는 응답 6개가 모두 바뀌었다. 화면에서 불편한 점이 꼭 화면에서 풀리는 건 아니었다.\\
In the employees' task table, assignees only showed up as ids like `#7`. Employees aren't allowed to read the user list, so the screen couldn't look the names up. I talked it over with a teammate and we put the names in the task response itself; one backend change updated all six responses that return tasks. A problem you see on the screen isn't always solved on the screen.

---

## 남은 것

웹 UI를 마무리한 시점에도 직원이 API로 남의 출퇴근 기록을 볼 수 있는 문제는 남아 있었다. 화면에서 숨기는 것과 서버에서 막는 것은 다르다.\\
Even when the web UI was done, employees could still see other people's clock records through the API. Hiding something on the screen is not the same as blocking it on the server.
