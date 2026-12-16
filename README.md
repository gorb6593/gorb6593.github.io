# 이해규 이력서

GitHub Pages에서 빌드하는 Jekyll 이력서입니다.

## 이력서와 프로젝트 수정

- 소개, 회사 정보, 프로젝트 노출 순서, 기술과 자격은 [`_config.yml`](_config.yml)에서 수정합니다.
- 프로젝트 목록과 상세 글은 [`_projects/`](_projects/)의 Markdown 파일을 사용합니다. 상단의 `title`, `period`, `summary`를 바꾸면 이력서 목록에도 반영됩니다. 본문에 설계 결정, 구현 흐름, 성과 수치와 측정 기준을 추가할 수 있습니다.
- 새 경력 프로젝트를 추가하려면 Markdown 파일에 고유한 `project_id`를 정하고, `_config.yml`의 해당 회사 `projects` 목록에 같은 값을 추가합니다. 기존 글의 주소를 유지하려면 `permalink`를 그대로 둡니다.

## 공부 기록 추가

공부 기록은 이력서에 링크 없이 `/study/`에서 열립니다. [`_study/`](_study/)에 아래 형식으로 Markdown 파일을 추가하면 같은 주제 아래 날짜 역순으로 표시됩니다. 새 주제는 `topic`에 원하는 이름을 쓰면 됩니다.

~~~md
---
title: TLS와 인증서 복습
topic: 정보보안기사
date: 2026-12-08
summary: TLS가 보호하는 정보와 인증서 검증 과정 정리
---

## 공부한 내용

## 틀린 문제와 이유

## 다음에 복습할 내용
~~~

공부 페이지는 검색 결과 노출을 막도록 요청하며 사이트 방문 추적을 실행하지 않습니다. GitHub Pages에 배포하면 주소를 아는 사람이 열 수 있고, 공개 저장소에서도 원본 Markdown을 읽을 수 있습니다.

## 학습 로드맵

`/study/roadmap/`에서 roadmap.sh 형태의 단계별 로드맵을 볼 수 있고, `/study/` 상단에서 링크합니다.

- 내용과 상태는 [`_data/roadmap.yml`](_data/roadmap.yml)에서 수정합니다. `status`는 `todo`(예정), `doing`(진행 중), `done`(완료)입니다.
- 노트를 항목에 연결하려면 `_study/` 노트의 front matter에 `roadmap: sec-os`처럼 항목의 `id`를 추가합니다. 연결된 노트는 해당 항목에 링크로 표시됩니다.
