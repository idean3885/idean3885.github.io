---
title: "쿠버네티스 컨트롤러와 오퍼레이터 패턴"
date: 2026-12-09 03:29:00 +0900
categories: [TIL, Kubernetes]
tags: [kubernetes, controller, operator, crd, devops]
description: "인그레스에 어노테이션 한 줄을 넣으면 nginx 동작이 바뀌는 이유를 컨트롤러의 조정 루프로 정리한 공부 메모입니다."
---

> **TL;DR**<br>
> 컨트롤러는 원하는 상태(spec)를 감시하며 현재 상태를 맞추는 조정 루프(reconcile loop)입니다.<br>
> 오퍼레이터는 CRD 와 앱 전용 운영 지식을 더한 컨트롤러라서, 컨트롤러 패턴의 확장입니다.
{: .prompt-tip }

## 질문

인그레스에 어노테이션 한 줄을 넣으면 왜 nginx 동작이 바뀌는가.

nginx 에 직접 손대지 않았는데 동작이 바뀝니다.
인그레스 컨트롤러가 인그레스 객체를 감시하다가,
바뀐 선언(어노테이션 포함)을 읽어 자기가 맡은 nginx 에 반영하기 때문입니다.
그 「감시하고 맞춘다」가 컨트롤러라는 패턴입니다.

## 배운 것

컨트롤러 패턴은 세 개념이 차례로 쌓여 만들어집니다.

| 개념 | 뜻 |
|---|---|
| 선언형 API | 사용자는 원하는 상태를 spec 에 적고, 시스템은 관찰한 현재 상태를 status 에 적습니다. |
| 조정 | 컨트롤러가 spec 과 현재 상태의 차이를 보고 현재 상태를 spec 쪽으로 움직입니다. |
| 컨트롤러 패턴 | 이 조정 루프를 자원 종류마다 하나씩 둡니다. |

오퍼레이터는 여기에 두 가지를 더합니다.
CRD(커스텀 리소스 정의)로 새 자원 종류를 만들고,
그 앱을 사람이 운영할 때 쓰던 지식(배포 · 복구 순서 같은 것)을 조정 루프에 넣습니다.
그래서 새 개념이 아니라 컨트롤러 패턴의 확장입니다.

이 방식이 쿠버네티스의 공식 방식이 된 이유는 네 가지로 정리했습니다.

| 이유 | 내용 |
|---|---|
| 레벨 기반(level-based) | 변화의 순간(엣지)이 아니라 최신 선언을 봅니다. 이벤트를 놓쳐도 최신 spec 으로 수렴합니다. |
| 작은 컨트롤러 여럿 | 하나로 얽힌 거대한 루프 대신, 상태의 한 측면만 맡는 단순한 컨트롤러를 여럿 둡니다. |
| 선언형 | 원하는 상태를 파일로 적으므로 Git 으로 관리할 수 있고, 같은 선언을 여러 번 적용해도 결과가 같습니다(멱등). |
| CRD 확장성 | 코어를 고치지 않고 새 자원 종류와 그 컨트롤러를 추가합니다. |

처음 보는 CRD 는 이 순서로 읽습니다.

| 순서 | 볼 것 | 답하는 질문 |
|---|---|---|
| 1 | 컨트롤러 파드 이름 | 누가 이 자원을 조정하는가 |
| 2 | 서비스 계정 | 그 파드가 어떤 신원으로 API 를 부르는가 |
| 3 | ClusterRole 권한 목록 | 무엇을 읽고 바꿀 수 있는가 |
| 4 | CRD 목록 | 어떤 자원 종류를 새로 만들었는가 |
| 5 | spec 과 status | 사용자가 무엇을 선언하고, 컨트롤러가 무엇을 보고하는가 |

## 출처

- Kubernetes 문서, [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- Kubernetes 문서, [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- Kubernetes API conventions, [Spec and Status](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#spec-and-status) (레벨 기반 서술도 이 문서)
- Brandon Philips, [Introducing Operators: Putting Operational Knowledge into Software](https://www.redhat.com/en/blog/introducing-operators-putting-operational-knowledge-into-software) (CoreOS, 2016-11-03)
- Burns 외, [Borg, Omega, and Kubernetes](https://research.google/pubs/borg-omega-and-kubernetes/) (ACM Queue 14, 2016. 초록만 확인)

> 이 글은 Claude와 함께 작업했습니다.
{: .prompt-info }
