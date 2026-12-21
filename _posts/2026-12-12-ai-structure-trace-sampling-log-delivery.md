---
title: "AI 협업 구조 조정 · 트레이스 샘플링 · 로그 최소 1회 전달"
date: 2026-12-12 23:50:00 +0900
last_modified_at: 2026-12-21 22:23:12 +0900
categories: [TIL]
tags: [ai-collaboration, observability, opentelemetry, tracing, fluent-bit, loki, devops]
description: "안전장치는 복구 비용이 큰 행위에만 두고, 트레이스는 헤드 · 테일 샘플링의 잃는 것을 보고 선택하고, 로그 최소 1회 전달은 잃지 않는 경계로 말한다는 공부 메모입니다."
---

> **TL;DR**<br>
> AI 협업 구조의 안전장치는 복구 비용이 큰 행위에만 두고, 나머지는 작은 단위로 빠르게 진행합니다. 롤포워드는 그 뒤 고치는 방법 중 하나입니다.<br>
> 트레이스 샘플링은 헤드(시작 때 결정)와 테일(끝난 뒤 결정)이 각자 잃는 것이 다릅니다.<br>
> 로그 최소 1회 전달은 디스크 버퍼 · 무제한 재시도 · 실패를 실패로 돌려주는 출력이 함께 있어야 하고, 「디스크 상한까지」라는 경계로 말합니다.
{: .prompt-tip }

## 1. AI 협업 구조는 늘렸다 줄였다 한다

사고마다 규칙을 하나씩 더했더니 흐름이 무거워졌습니다.<br>
규칙과 게이트는 각자 맞았습니다.
쌓이니 흐름이 무거워졌고,
긴급 대응에서는 게이트를 우회하는 모드가 기본 경로가 되었습니다.
게이트가 있어도 거치지 않게 된 것입니다.

그래서 안전장치를 둘 자리를 복구 비용으로 다시 정했습니다.

| 구분 | 행위 | 처리 |
|---|---|---|
| 복구 비용이 큼 | 남이 이미 본 것 · 남이 이미 받은 것 · 원본이 사라지는 것 | 안전장치를 둡니다. |
| 롤백 가능 | 그 밖의 대부분 | 작은 단위로 빠르게 진행하고, 잘못되면 롤포워드나 롤백으로 고칩니다. |

Amazon 2015 주주 서한의 Type 1 · Type 2 결정과 같은 구분입니다.
롤백할 수 없는 결정(Type 1, 단방향 문)은 신중하게,
롤백할 수 있는 결정(Type 2, 양방향 문)은 작은 단위가 빠르게 내립니다.

롤포워드가 정답인 것은 아닙니다.
롤백할 수 있는 결정을 고치는 방법 중 하나이고,
앞으로 고치는 비용이 더 크면 롤백이 낫습니다.

구조는 한 번에 정답을 잡는 것이 아니라,
늘렸다 줄였다 하며 계속 잡아 가는 것입니다.

## 2. 트레이스 샘플링: 헤드 샘플링과 테일 샘플링

트레이스는 전부 남길 수 없어, 언제 누가 무엇을 버리는지 정해야 합니다.<br>
로그는 전부 남기고, 양이 폭발적으로 느는 트레이스는 보통 샘플링합니다.
결정 시점에 따라 둘로 나뉩니다.

| 항목 | 헤드 샘플링 | 테일 샘플링 |
|---|---|---|
| 결정 시점 | 트레이스 시작 때, 전체를 보지 않고 | 스팬을 전부(또는 대부분) 모은 뒤 |
| 결정 주체 | 보통 앱의 SDK | 수집기(Collector) |
| 얻는 것 | 수집량과 앱 부하가 비율대로 일정 | 에러 · 느린 요청을 선택해 남김 |
| 잃는 것 | 버린 비율 안의 오류 | 메모리 상한을 넘은 트레이스, 결정 뒤에 온 스팬 |

OpenTelemetry 문서는 헤드 샘플링만으로는
오류가 든 트레이스를 모두 남긴다고 보장할 수 없다고 적습니다.
테일 샘플링은 그 대가로 상태를 가진(stateful) 수집기가 필요합니다.

Collector 의 테일 샘플링 프로세서에서 잃는 지점은 설정으로 보입니다.

- `decision_wait`(기본 30초): 트레이스마다 이만큼 스팬을 모은 뒤 결정합니다.
- `num_traces`(기본 50,000): 메모리에 들고 있는 트레이스 수입니다. 넘치면 기본으로 가장 오래된 트레이스부터 밀려납니다(`block_on_overflow: false`).
- `decision_cache`(기본 꺼짐): 스팬을 메모리에서 내린 뒤에도 트레이스 ID 별 결정을 기억해, 늦게 온 스팬에 같은 결정을 적용합니다.

한 트레이스의 스팬은 같은 수집기 인스턴스에 모여야 합니다.
그래서 수집기를 두 층으로 두고,
앞 층의 load balancing exporter 가 트레이스 ID 기준(기본값)으로 뒤 층에 나눠 보냅니다.

## 3. 로그 수집 최소 1회 전달은 「어디까지 잃지 않는가」로 정한다

수집기가 재시작하거나 출력이 막혀도 로그를 잃지 않으려면 아래 장치가 있어야 합니다.

### 읽기 시작 위치

Fluent Bit tail 입력은 위치 DB 에 기록이 있으면 그 위치부터 이어 읽습니다.
기록이 없을 때만 아래 두 설정이 적용됩니다.

| 설정 | 대상 | 기본값 | 동작 |
|---|---|---|---|
| `read_from_head` | 시작할 때 이미 있던 파일 | false | 끝부터 읽음 |
| `read_newly_discovered_files_from_head` | 시작한 뒤 새로 생긴 파일 | true | 처음부터 읽음 |

「처음 보는 파일은 끝부터 읽는다」고 알고 있었는데,
원문을 대조해 보니 시작할 때 있던 파일에만 맞는 말이었습니다.

### 세 조건

최소 1회 전달은 세 가지가 함께 있어야 성립합니다.

| 조건 | 설정 |
|---|---|
| 디스크 버퍼 | 입력에 `storage.type filesystem` |
| 무제한 재시도 | 출력에 `Retry_Limit no_limits` (기본값은 1회) |
| 실패를 실패로 돌려주는 출력 | 출력이 `Retry` 를 돌려줄 때만 다시 보냄 |

출력이 받자마자 `OK` 를 돌려주면 청크는 그때 지워지므로,
앞의 둘은 동작할 기회가 없습니다.

### 경계와 중복

출력별 `storage.total_limit_size` 를 채우면 가장 오래된 청크부터 버리므로,
보장은 「디스크 상한을 채우기 전까지는 잃지 않는다」는 경계로 말합니다.
버틸 시간은 「디스크 상한 ÷ 유입 속도」로 계산하고,
예를 들어 상한 10GB, 유입 5MB/s 이면 약 34분입니다.

반대로 중복은 생깁니다.
비정상 종료 뒤에는 이미 보낸 기록을 조금 다시 읽을 수 있다고 문서에 적혀 있습니다.
Loki 가 직전 줄과 시각 · 내용이 같은 줄을 버리는 규칙은 순서 어긋난 쓰기를 끈 설정에서만 동작합니다.
순서 어긋난 쓰기 허용은 기본으로 켜져 있으므로, 중복이 수집 단계에서 걸러진다고 가정할 수 없습니다.
대신 조회할 때 같은 나노초 시각 · 레이블 · 내용인 줄은 하나로 합쳐 보여 줍니다.

## 출처

- Jeff Bezos, [2015 Letter to Shareholders](https://www.sec.gov/Archives/edgar/data/1018724/000119312516530910/d168744dex991.htm) (Type 1 · Type 2 결정)
- OpenTelemetry 문서, [Sampling](https://opentelemetry.io/docs/concepts/sampling/)
- OpenTelemetry Collector Contrib, [Tail Sampling Processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md)
- OpenTelemetry Collector Contrib, [Load Balancing Exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/loadbalancingexporter/README.md)
- Fluent Bit 문서, [Tail](https://docs.fluentbit.io/manual/data-pipeline/inputs/tail) · [Buffering](https://docs.fluentbit.io/manual/data-pipeline/buffering) · [Scheduling and Retries](https://docs.fluentbit.io/manual/administration/scheduling-and-retries)
- Grafana Loki 문서, [Components](https://grafana.com/docs/loki/latest/get-started/components/) (Timestamp Ordering, Querier)

> 이 글은 Claude와 함께 작업했습니다.
{: .prompt-info }
