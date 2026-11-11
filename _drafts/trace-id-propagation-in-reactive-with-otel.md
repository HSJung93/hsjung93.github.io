---
title: "Reactive 에서 trace-id 가 사라질 때: OpenTelemetry 와 Ansible"
date: 2026-12-31 08:00:00 +0900
categories: [개발, 백엔드]
tags: []
---

<!-- 목차 스켈레톤(2 depth). 재료: ~/p-review/13_포스팅_목차.md B6, 10_외부용_재료_2026.md. [채울 것]은 기억에서 채울 자리 -->

## 증상: 요청 하나가 로그에서 조각난다

- Reactive(WebFlux) 환경에서 요청 하나의 로그가 여러 trace-id로 끊김
- 원인: 스레드 홉핑. Reactor 연산자는 스레드 중립이고 Scheduler(parallel, boundedElastic)가 스레드를 바꾼다 → ThreadLocal 기반 MDC가 깨진다. 기존 초안 'hopping threads and schedulers' 재활용

## 원리: B3 헤더와 context propagation

- B3: X-B3-TraceId / X-B3-SpanId / X-B3-ParentSpanId / X-B3-Sampled 멀티 헤더와 `b3` 싱글 헤더. 기존 초안 'b3-propagation' 재활용
- Reactor Context로 trace 정보를 흘려 보내는 방식과 한계

## 선택: 수동 전파 vs OpenTelemetry Agent

- 코드마다 수동 전파는 누락이 생긴다 → Java Agent 자동 계측
- [채울 것] Agent 버전, 계측 범위, 성능 영향 확인

## 배포: Ansible로 모든 인스턴스에 일관되게

- Agent 바이너리·JVM 옵션·exporter 설정을 플레이북으로. 수동 설정 차이를 없애는 것이 목적
- [채울 것] 플레이북 구성 요지

## 검증: 끝에서 끝까지 하나의 trace

- 게이트웨이 → 서비스 → 외부 호출이 한 trace로 이어진 화면
- [채울 것] 검증 방법, 끊겼던 구간이 어떻게 이어졌나

## 교훈

- 관측 가능성은 '나중에 붙이는 것'이 아니라 배포 파이프라인의 일부
- Reactive에서는 ThreadLocal을 전제한 모든 것이 깨진다
