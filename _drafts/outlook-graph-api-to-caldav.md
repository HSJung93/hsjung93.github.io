---
title: "Outlook 을 CalDAV 로 번역하기"
date: 2026-12-31 08:00:00 +0900
categories: [개발, 백엔드]
tags: []
---

<!-- 목차 스켈레톤(2 depth). 재료: ~/p-review/13_포스팅_목차.md B3, 10_외부용_재료_2026.md. [채울 것]은 기억에서 채울 자리 -->

## 사용자 증가 정체와 Outlook 연동 요구

- B2C 캘린더 서비스. 성장이 멈춘 구간에서 Outlook 사용자를 끌어오려면 연동이 필요했다
- 결과를 먼저: 20만 명 이상 신규 연동(전체 사용자의 약 2%)

## 두 세계의 모델 차이: Graph API vs CalDAV/iCalendar

- CalDAV는 WebDAV 위의 프로토콜. 리소스(캘린더·이벤트)와 프로퍼티(getetag, displayname, calendar-data), PROPFIND/REPORT
- iCalendar(VEVENT, RRULE, VTIMEZONE)와 Graph API 이벤트 객체(recurrence pattern/range, timeZone 필드)의 표현 차이
- 어려운 지점: 반복 규칙의 표현력 차이, 예외 일정(EXDATE vs exception occurrences), 타임존, 참석자 상태
- 기존 초안 'CalDAV 프로퍼티란' 내용을 배경 설명으로 재활용

## 변환을 어디서 하나: 서버 사이드

- 클라이언트(앱) 변환 vs 서버 변환. 서버를 택한 이유: 모든 클라이언트에 한 번에, 변환 규칙의 단일 정본
- 동기화 방향과 충돌 처리(어느 쪽이 정본인가) [채울 것]

## 가장 괴로웠던 변환 2가지

- [채울 것] 반복 일정의 예외 처리 사례
- [채울 것] 타임존 경계(DST, 부동 시간) 사례

## 20만 명 이후: 유지보수 문제

- 순환 의존, 2,000개 넘는 단위 테스트가 변경을 막는 상태
- 배치 작업을 Spring Batch로 이관
- 헥사고날 아키텍처 리팩터: 어댑터(Graph API, CalDAV, DB)를 분리해 순환 의존 해소
- [채울 것] 리팩터 전후 의존 그래프, 테스트 구조 변화

## 복잡한 시스템을 팀에 남기기

- 아키텍처·도메인(Artemis, CalDAV, iCalendar, Timezone) 시각화 문서
- 신규 구성원 대상 기술 설명회. 무엇을 먼저 설명했나
- [채울 것] 설명회에서 가장 많이 나온 질문

## 교훈

- 프로토콜 번역 계층은 '어느 쪽 모델이 정본인가'를 먼저 정해야 한다
- 연동 기능의 성공이 유지보수 부채를 만든다. 리팩터는 성장 뒤에 온다
