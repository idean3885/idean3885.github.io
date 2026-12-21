# CLAUDE.md

Jekyll + Chirpy 테마 기반 블로그 프로젝트

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 사이트 | https://blog.idean.me |
| 테마 | [jekyll-theme-chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) |
| 언어 | 한국어 (ko) |
| 배포 | GitHub Pages (GitHub Actions) |

## 포스팅 규칙

### 파일 위치 및 네이밍

```
_posts/YYYY-MM-DD-slug.md
```

### Front Matter 필수 항목

```yaml
---
title: "제목"
date: YYYY-MM-DD HH:MM:SS +0900
categories: [상위카테고리, 하위카테고리]
tags: [태그1, 태그2]
description: >-
  요약 설명 (SEO, 미리보기용)
---
```

### `date` 규칙 (하드 규칙, 배포 404 방지)

- **타임존**: KST(+0900) 고정. 다른 타임존 금지
- **시점**: **현재 시각보다 과거**. 미래 시각(반올림 포함) 금지
- **안전 버퍼**: 배포 파이프라인 지연/큐잉을 고려해 **현재 시각 대비 최소 5분 이전** 권장
- **확정 절차**: 커밋 직전 `date '+%Y-%m-%d %H:%M:%S %z'`로 현재 시각을 재확인하고 front matter `date`가 더 과거인지 확인
- **배경**: Jekyll `future: false` 기본값에서 미래 `date` 포스트는 빌드에서 제외되어 배포 404가 발생 (이슈 #214 사례)

### 수정 시 규칙

- 포스트 수정 시 front matter에 `last_modified_at` 추가/갱신
  - 형식: `last_modified_at: YYYY-MM-DD HH:MM:SS +0900`
  - jekyll-seo-tag가 JSON-LD `dateModified`에 반영
  - 웹에서는 수정 일시가 보이지 않으나, 검색엔진/AI에는 freshness 신호로 작용
- 예외: 카테고리만 바꾼 글은 `last_modified_at` 을 갱신하지 않는다 (ADR-0009)
  - 본문이 그대로인데 갱신하면 검색엔진에 내용이 바뀌었다는 잘못된 신호가 간다

### 작성 규칙

- 본문은 `##`부터 시작 (h1은 title이 대체)
- 코드 블록에 언어 명시
- Mermaid 다이어그램 사용 가능
- 마지막 줄: `*이 글의 작성에 AI(Claude Code)를 활용했습니다.*`

### Chirpy 스타일링 규칙

| 요소 | 마크업 | 용도 |
|------|--------|------|
| TL;DR | `> **TL;DR**<br>`<br>`> 내용`<br>`{: .prompt-tip }` | 글 상단 핵심 요약 (필수). 라벨 분리, 아이디어 전환에 `<br>` (B1) |
| 정보 | `> 내용`<br>`{: .prompt-info }` | 보충 설명, 참고 사항 |
| 경고 | `> 내용`<br>`{: .prompt-warning }` | 주의 사항 |
| 위험 | `> 내용`<br>`{: .prompt-danger }` | 치명적 주의 사항 |

- TL;DR은 `## TL;DR` 헤딩 대신 blockquote + `.prompt-tip`으로 작성
- 모든 포스트에 TL;DR 필수

### AI 협업 표기 (필수)

모든 포스트 본문 최하단에 AI 협업 표기를 포함한다.

```markdown
> 이 글은 Claude와 함께 작업했습니다.
{: .prompt-info }
```

- 어떤 발행 경로(스킬, 수기, 직접 편집)든 블로그에 게시되면 반드시 포함
- 위치: 본문 마지막 섹션 이후, front matter 메타 이전

### 마크다운 줄바꿈 규칙 (Semantic Line Breaks)

**원칙:** [Semantic Line Breaks(sembr.org)](https://sembr.org/) 기반.
문장 단위로 줄바꿈하여 소스 가독성과 git diff 품질을 확보한다.

**단문/소개/README류 (스캔형 텍스트):**
- 문장마다 빈 줄(`\n\n`)로 분리하여 별도 단락으로 렌더링
- 한 문장이 길면 절(clause) 단위로 줄바꿈 (쉼표, 세미콜론 뒤)
- 한 줄 목표: 한글 기준 25-35자 (A4 12pt 기준 한 줄 이내)

**장문/블로그 포스팅 (산문형 텍스트):**
- 2-4문장을 한 단락으로 묶어 자연스러운 흐름 유지
- 단락 사이에 빈 줄로 구분
- 소스에서는 문장마다 줄바꿈 (렌더링에는 영향 없음, diff 품질 향상)

**공통:**
- 소스 한 줄 80자 이내 권장 (링크, 테이블, 뱃지 등은 예외)
- 단일 개행은 마크다운에서 무시됨. 시각적 분리가 필요하면 반드시 빈 줄 사용

## 관통 주제

부하 대응 계열 글은 하나의 질문에 답한다 (ADR-0005).

> 부하가 왔을 때 무엇이 먼저 막히는가, 그리고 그 지점마다 어떤 선택이 있는가.

- 글은 기술이 아니라 **막히는 지점**으로 정렬한다. 착수 시 어느 지점을 다루는지 먼저 정한다
- 시리즈로 묶지 않는다. 도입부 한 문장으로 주제를 참조한다 (ADR-0003 유지)
- 개인 실측은 개인 프로젝트 절, 요건 근거는 경력 사례로 칸을 분리한다
- 원문은 블로그에 둔다. 외부 플랫폼에는 요약을 새로 써서 원문으로 링크한다 (ADR-0006)

외부 요약은 값과 표를 공유해도 서술을 새로 쓴다. 외부 플랫폼은 대표 페이지 지정 태그를 외부 도메인으로 걸어 주지 않아, 문장이 겹치면 색인된 쪽이 대표로 뽑히고 원문이 밀린다.

### 지점별 현황

| 막히는 지점 | 블로그 원문 | 외부 입구 |
|---|---|---|
| 커넥션 | [부하테스트로 커넥션 상한 찾기](_posts/2026-08-28-connection-limit-load-test.md) | [벨로그 요약](https://velog.io/@idean3885/k6-connection-limit-load-test) |
| 프로토콜 | [MSA 는 왜 gRPC 를 쓰는가](_posts/2026-08-02-grpc-vs-rest-msa-adoption.md) | 없음 |
| 스레드 모델 | gRPC 글 4장이 겸한다 (단독 글 없음) | [벨로그 전체 글](https://velog.io/@idean3885/java-virtual-thread-benchmark) (ADR-0006 전 발행) |
| 장애 전파 | 미학습 | 없음 |
| 데이터 계층 | [GPU 사용량 미터링 파이프라인 구축기](_posts/2026-09-20-metering-pipeline-design.md) (**경력**) | 없음 |

글을 추가하면 이 표를 갱신한다. ADR 은 결정만 담고 현황은 담지 않는다 (ADR-0006).

## 카테고리 구조

`categories` 형식은 `[상위카테고리]` (뎁스 1) 또는 `[상위카테고리, 하위카테고리]` (뎁스 2). 시리즈 운영은 ADR-0003 으로 폐지됐다. 하위 카테고리는 **2편 이상 모인 둥지에만** 부여한다 (ADR-0004). 1편짜리 주제는 상위 카테고리만 부여한다.

상위 카테고리는 글의 성격으로 나눈다 (ADR-0009). 표의 순서가 중요도이고 개요 페이지도 이 순서로 보인다.

| 상위 카테고리 | 성격 |
|---|---|
| 개발 기록 | 어필: 직접 설계 · 구현하고 결과를 낸 글 |
| 기술 노하우 | 직접 겪어 얻은 실무 지식. 내 설계 · 구현의 결과를 보이는 글이면 개발 기록에 둔다 |
| TIL | 간단 공부 |
| 기타 | 위 셋에 들지 않는 모든 글 |

- 세 성격 가운데 하나에 들면 기타에 두지 않는다.
- 상위 카테고리를 새로 만들면 `_data/category_order.yml` 에도 순서를 넣는다. 없으면 이름순으로 맨 뒤에 놓인다.

현재 하위 카테고리 (2편 이상 둥지):

| 상위 | 하위 카테고리 |
|------|---------|
| 개발 기록 | AI 적응기 |
| 개발 기록 | 미터링 시스템 구축 |
| 기술 노하우 | 개발 사전 |
| 기술 노하우 | 실무 노하우 |
| TIL | Kubernetes |

- 미터링 시스템 구축 은 3편을 1편으로 통합해 1편이 됐으나, 외부 문서가 이 카테고리 페이지를 고정 링크하고 있어 유지한다 (ADR-0007).
- 신규 글은 기본 뎁스 1로 작성한다. 같은 하위 주제의 2편째가 생기면 그때 하위 카테고리를 신설하고 1편째도 함께 옮긴다 (ADR-0004).
- 신규 글은 1편 단독 완성형. 같은 주제를 여러 편에 걸치지 않는다 (ADR-0003).

### TIL 메모

공부한 것을 바로 쌓는 자리다. 포트폴리오급으로 쓰지 않는다 (ADR-0009).

- 틀: TL;DR, 질문 하나, 배운 것 몇 줄, 출처 순서
- 항목에 「질문」 같은 라벨 없음. 소제목이 항목을 맡고, 계기는 라벨 없는 평범한 문장 (ADR-0009)
- 배운 것은 주제와 상관없이 한 편에 모으는 것이 기본이다. 주제별로 나누지 않는다. 항목마다 질문 하나와 배운 것 몇 줄을 두고, 출처는 끝에 모은다 (ADR-0010)
- 묶는 단위와 발행 시점은 정하지 않는다. 드문드문 올려도 된다
- 제목은 배운 것으로 쓰고 날짜 · 번호 · 「TIL」 표시를 붙이지 않는다. 날짜는 글 목록이, TIL 표시는 카테고리가 맡는다
- 필수: 대외비 제거 · `date` 규칙 · AI 협업 표기. 비평가 검토는 하지 않는다
- 직군(예: DevOps)은 태그로 단다
- 메모마다 이슈를 하나 만들고 그 PR 로 닫는다. 이슈는 생명주기가 있어 묶음 목록으로 오래 쓰지 않는다

### 카테고리 개요 페이지

개요(`/categories/`)는 카테고리 디렉터리다 (ADR-0008).

- 카테고리 이름과 개수(폴더)만 노출하고 개별 글 제목은 노출하지 않는다
- 글 목록은 개별 카테고리 페이지(`/categories/{name}/`)가 맡는다. 상위 카테고리 페이지는 직속 글과 하위 글을 모두 보여 준다
- 하위 없는 단일 카테고리는 개요에서 펼치지 않고 이름 클릭으로 이동한다
- 커스텀 요소는 상단 「전체 N개 카테고리, M편」 요약 카드와 상위 카테고리 순서(`_data/category_order.yml`)만 둔다

## 참조

| 문서 | 위치 | 역할 |
|------|------|------|
| Content Architecture | [idean3885/idean3885/CONTENT_ARCHITECTURE.md](https://github.com/idean3885/idean3885/blob/main/CONTENT_ARCHITECTURE.md) | 공개 표면 설계 청사진 |
| 의사결정 기록 (ADR) | [docs/adr/](docs/adr/) | 블로그 운영 결정의 영구 기록. CLAUDE.md가 *현재 규칙*이라면 ADR은 *왜 그 규칙으로 정했는가* |

About 페이지, Blog Repo About 등 표면 관련 작업 시 청사진을 먼저 확인한다.
운영 규칙을 신설·변경할 때는 `docs/adr/`에 ADR을 작성한 뒤 CLAUDE.md를 갱신한다.

## 참조 프로젝트

이 블로그의 포스팅이 참조하는 프로젝트 목록. 참조 프로젝트가 변경되면 관련 포스팅 업데이트가 필요할 수 있다.

| 프로젝트 | 참조 포스팅 | 참조 요소 |
|----------|------------|-----------|
| [claude-ops-agent](https://github.com/idean3885/claude-ops-agent) | [AI에게 코드를 맡기고, 사람은 무엇을 하는가](https://blog.idean.me/posts/ai-era-developer-thinking/) | 커맨드명, 이슈 플로우, Provider 추상화, SessionStart 훅 |
| [claude-slack-to-notion](https://github.com/idean3885/claude-slack-to-notion) | [비개발자에게 도구를 건넨다는 것: Slack to Notion 7개월 기록](https://blog.idean.me/posts/building-for-non-developers/) | 프로젝트 구조, 데이터 흐름, uvx 배포, ntn_ 키 변경, 대화형 setup.sh, check_active_users, .mcpb 패키징 |
| [claude-slack-to-notion](https://github.com/idean3885/claude-slack-to-notion) | [자바 개발자가 본 uvx: 개념·PyPI 배포·GitHub Actions·requires-python 함정까지](https://blog.idean.me/posts/uvx-from-java-developer/) | pyproject.toml 진입점, validate→publish 2단계, auto-tag.yml, requires-python 무시 함정, setup.sh `--python` 자동 부여 |
| [claude-cross-verify](https://github.com/idean3885/claude-cross-verify) (아카이브 · [claude-ops-agent](https://github.com/idean3885/claude-ops-agent) `skills/cross-verify` 로 흡수) | [교차 검증 도구 3개월: 사상·구현·운영과 스스로 찾은 맹점](https://blog.idean.me/posts/cross-verify-tool-3month/) | 4축 검증 프레임워크, 프로필 시스템 (cross-verify.json), 프롬프트-only 구조, 4축 보안 질문 추가 + OWASP 분류 기준. 포스트는 흡수 전 독립 도구 시점 회고라 아카이브 링크 유지 |

## 이슈 사이클

```
이슈 생성 → 브랜치 → 작업 → 커밋 → PR → 리뷰 → 머지
```

### 체크박스 역할 분리

| 영역 | 체크 주체 | 역할 |
|------|-----------|------|
| 이슈 체크박스 | 사용자 | 요구사항 충족 확인 (리뷰 체크리스트) |
| PR Test plan | AI | 자가 검증 결과 |
| PR 머지 | 사용자 | 최종 승인 |

- 이슈 체크박스는 사용자가 PR 리뷰 시 확인하며 체크한다.
- AI는 이슈 체크박스를 체크하지 않는다.
- PR Test plan은 AI가 자가 검증 후 체크한다.

## Git Flow

- **main 브랜치 보호됨**: 직접 푸시 불가, PR 머지만 허용
- PR 타겟: `main`
- 브랜치명: `{타입}/{이슈번호}`
- 모든 변경은 이슈 사이클을 통해 PR로 처리 (핫픽스 포함)

## 커밋 컨벤션

타입: `init`, `feat`, `fix`, `docs`, `refactor`, `chore`
