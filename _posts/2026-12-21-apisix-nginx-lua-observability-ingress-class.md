---
title: "APISIX 는 nginx 위의 Lua 애플리케이션, 관측 신호가 남는 조건, 인그레스 클래스를 비워 두는 이유"
date: 2026-12-21 21:20:00 +0900
categories: [TIL]
tags: [apisix, nginx, lua, observability, opentelemetry, kubernetes, ingress, devops]
description: "APISIX 가 nginx 위에서 Lua 로 게이트웨이를 구현한 애플리케이션이라는 것과 그래서 접근 로그가 언제 남는지, 수집기가 없을 때 앱이 메트릭 · 트레이스를 어떻게 보내는지, 인그레스 클래스를 비워 두는 이유를 정리한 공부 메모입니다."
---

> **TL;DR**<br>
> APISIX 는 nginx 위에서 Lua 로 게이트웨이를 구현한 애플리케이션이라, 접근 로그도 nginx 가 요청이 끝날 때 남깁니다.<br>
> 메트릭은 기본으로 켜져 있어 수집기에 닿지 못하면 WARN 만 남기고 그 회차를 버리고, 트레이스는 주소가 없으면 전송기 자체가 없습니다.<br>
> 인그레스 컨트롤러가 하나면 클래스를 비워 두고 클러스터 기본 클래스에 맡기는 쪽이 교체 비용이 작습니다.
{: .prompt-tip }

## 1. APISIX 는 nginx 위의 Lua 애플리케이션이다

API 게이트웨이(APISIX) 접근 로그에 회원 번호 · traceId 를 남기면서, 게이트웨이의 구조와 로그가 남는 시점을 확인했습니다.<br>
APISIX 는 nginx 에 Lua 실행 모듈(ngx_lua)을 얹고, 게이트웨이 기능을 Lua 코드로 구현한 nginx 애플리케이션입니다.
라우팅 · 플러그인 같은 요청 처리 로직은 모두 nginx 워커 프로세스 안에서 LuaJIT 로 실행됩니다.
Spring Boot 앱과 내장 Tomcat 의 관계와 같습니다.

| 레이어 | Spring Boot 앱 | APISIX |
|---|---|---|
| 아래 (연결 · 타임아웃 · 로그) | 내장 Tomcat | nginx |
| 위 (요청을 어떻게 처리할지) | Spring 앱 코드 | Lua 코드 (라우팅 · 플러그인) |

그래서 접근 로그도 nginx 가 남기고, 시점과 조건도 nginx 를 따릅니다.

- 응답의 마지막 바이트를 보낸 뒤, 요청이 끝날 때 기록
- 게이트웨이 타임아웃은 504, 클라이언트가 먼저 끊으면 499. 진행 중인 요청은 로그에 없음
- 버퍼를 켜면 버퍼가 차거나, `flush` 시간이 지나거나, 워커가 종료될 때 파일에 기록
- 강제 종료되면 처리 중이던 요청과 버퍼에 있던 완료 요청이 함께 유실될 수 있음
- 로그의 `@timestamp` 는 요청이 시작된 시각이 아니라 끝난 시각

장애를 볼 때는 이 순서로 읽습니다.

```text
게이트웨이 로그 (누가 · 무엇을)
  → 트레이스 (어디서 막혔나)
  → 앱 스택 트레이스 로그 (왜)
  → 메트릭 (전반적인 상태)
```

## 2. 수집기가 없는 환경에서 앱은 무엇을 보내는가

Spring Boot 4 앱의 메트릭 · 트레이스를 OTLP 수집기로 보내게 바꾸면서, 수집기가 없는 환경의 동작을 확인했습니다.<br>
메트릭과 트레이스가 다르게 동작합니다.

| 신호 | 켜지는 조건 | 수집기가 없을 때 |
|---|---|---|
| 메트릭 | `micrometer-registry-otlp` 의존성이 있으면 기본으로 켜짐 | 회차마다 WARN 로그를 남기고 그 회차를 버림 |
| 트레이스 | 전송 주소 설정이 있을 때만 전송기 빈 생성 | 주소가 없으면 전송기가 없어 전송 시도 · 실패 로그 모두 없음 |

메트릭 전송은 재시도 · 버퍼가 없습니다.
그래도 카운터는 누적값이라 다음 회차가 성공하면 총량이 복구됩니다.<br>
메트릭 전송이 켜진 앱에서 이 WARN 이 주기적으로 쌓이면,
수집기가 아직 반영되지 않았다는 신호로 읽을 수 있습니다.

## 3. 인그레스 클래스는 비워 둬도 되는가

인그레스 컨트롤러를 다른 제품으로 바꾸니 클래스 이름이 바뀌어,
values 에 고정해 둔 클래스 때문에 인그레스가 오류 없이 주소를 받지 못했습니다.

- 클래스를 비우면 생성 때 클러스터 기본 IngressClass 로 채워짐
- 기본 클래스는 `ingressclass.kubernetes.io/is-default-class: "true"` 어노테이션이 있는 IngressClass
- 채우기는 DefaultIngressClass admission 이 생성 때만 하고 업데이트는 무시. 이미 있는 인그레스에서 클래스를 지우면 다시 채워지지 않음
- 기본 클래스가 둘 이상이면 클래스 없는 인그레스 생성이 막힘

그래서 컨트롤러가 하나면 클래스를 비워 두고, 설치 때 기본 클래스가 정확히 1개인지만 점검하면 됩니다.<br>
컨트롤러를 다른 제품으로 바꿔도 앱 values 를 고칠 필요가 없습니다.

## 출처

### 게이트웨이 · 관측 신호 (1 · 2절)

- Spring Boot 4.0 소스, `OtlpTracingConfigurations` (트레이스 전송기 생성 조건)
- Spring Boot 4.0 소스, `OtlpMetricsExportAutoConfiguration` (메트릭 전송 기본 켜짐)
- Micrometer 소스, `OtlpMeterRegistry.publish` · `OtlpConfig.url` (기본 전송 주소)
- [APISIX: Architecture](https://apisix.apache.org/docs/apisix/architecture-design/apisix/)
- [nginx: ngx_http_log_module](https://nginx.org/en/docs/http/ngx_http_log_module.html) (로그 기록 시점 · 버퍼)

### 로컬 실측 (1절)

- 게이트웨이 타임아웃 · 클라이언트 끊김 · 강제 종료 시 접근 로그 비교

### 인그레스 클래스 (3절)

- [Kubernetes: Ingress · Default IngressClass](https://kubernetes.io/docs/concepts/services-networking/ingress/#default-ingress-class)
- [Kubernetes: Admission Controllers · DefaultIngressClass](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#defaultingressclass)

> 이 글은 Claude와 함께 작업했습니다.
{: .prompt-info }
