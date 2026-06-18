![AI Skills for Everyone](author/wildmental-bjpark.png)

# jtbd-abtest
> Skill for Cursor, Claude, Codex agents

**Language / 언어:** [한국어](README.md) · [English](README.en.md)

**초기 MVP의 현재 화면 A와 JTBD 인사이트를 반영한 단일 Variant B를 비교하는 A/B 테스트 시나리오를 설계해 주는 Skill입니다. JTBD 4 Forces(Push·Pull·Habit·Anxiety)로 "더 예쁜 문구"가 아니라 전환 논리를 바꿉니다. Cursor, Claude Code, Codex 모두 지원합니다.**

좋은 A/B 테스트는 "감으로 문구 바꾸기"가 아닙니다. 하지만 **근거 자료(JTBD 인터뷰·화면 A) 없이 시작하면** 무엇을 왜 바꾸는지 설명할 수 없고, **여러 요소를 한꺼번에 바꾸면** 무엇이 효과였는지 알 수 없으며, **클릭률만 보면** 성공을 착각합니다. 이 스킬은 그 함정들을 **참조 자료 확보 게이트 + A/B 불변식**으로 사전 차단하고, 결과를 **바로 적용 가능한 8섹션 시나리오**로 산출합니다.

---

## 이 스킬이 해결하는 것

### 1. JTBD 4 Forces로 "전환 논리"를 바꾼다

전환은 네 힘의 줄다리기입니다 — **전진(Push+Pull) > 후퇴(Habit+Anxiety)**일 때 고객이 제품을 고용(hire)합니다. Variant B는 더 예쁜 문구가 아니라, 보통 **1~2개의 Force를 자극(Push/Pull)하거나 완화(Habit/Anxiety)**해 전환 논리 자체를 바꿉니다.

### 2. 참조 자료 확보 게이트로 근거를 먼저 잡는다 — 이 스킬의 핵심 보강

사용자에게 다시 묻기 전에 **첫 호출 프롬프트 + 호출 위치(cwd)를 자동 스캔**합니다. 그래도 빈 곳만 우선순위 체인으로 확보합니다.

- **Gate A — JTBD 인터뷰 결과:** 제공된 내용 **최우선** → 없으면 `docs/`·`research/`·`interviews/` 스캔 → 그래도 없으면 사용자에게 요청.
- **Gate B — 화면 A:** 이미 구현된 **프로토타입/MVP app 스캔** → 없으면 **PRD·SRS·ISSUE_LIST·프로토타입 스펙 문서** 스캔 → 그래도 없으면 사용자에게 요청.

둘 중 하나라도 끝내 확보 못 하면 시나리오를 단정하지 않고 빈 곳을 `⚠️ 가정`으로 표기합니다.

### 3. A/B 불변식을 강제한다

```
같은 고객 · 같은 화면 · 같은 CTA 목적 · 같은 목표 행동
→ 핵심 전환 논리 "하나"만 변경 (핵심 메시지 + 보조 신뢰 요소)
```

타겟이 달라지면 세그먼트 비교, 기능을 크게 바꾸면 기능 테스트가 됩니다. 이 스킬은 그 경계를 지킵니다.

### 4. 바로 적용 가능한 8섹션 리포트를 파일로 산출한다

리포트 전문은 `<docs>/experiments/<slug>-jtbd-abtest.md`에 저장하고, 대화에는 **의도 재진술 · 저장 경로 · A→B 한 줄 비교 · 다음 단계** 4영역(`---` 3개)만 출력합니다.

---

## 왜 skill 이 필요한가

| 대표 실수 | 왜 문제인가 | 이 스킬의 교정 |
|-----------|-------------|----------------|
| 근거 없이 문구만 바꿈 | 무엇을 왜 바꾸는지 설명 불가 | JTBD·화면 A를 게이트로 먼저 확보 |
| 여러 변수 동시 변경 | 무엇이 효과인지 모름 | 핵심 전환 논리 1개만 변경 |
| 타겟 고객을 섞음 | 반응 이유가 달라 판단 불가 | 한 테스트 = 하나의 Job Story |
| 클릭률만 보고 성공 판단 | 클릭↑ 완료↓ 착각 | 클릭률 + 목표 행동 완료율 함께 |
| 결과를 PMF로 과대해석 | 제한 실험을 과신 | "특정 메시지가 행동을 바꾸는지"만 확인 |

---

## 빠른 시작

### 사전 요구사항

- Cursor, Claude Code, 또는 Codex
- (권장) JTBD 인터뷰 결과 문서 + 화면 A의 구현물 또는 스펙 문서

### 스킬 설치

스킬은 **개인** 또는 **프로젝트** 범위 중 하나를 골라 설치합니다. 두 범위 모두 `curl`로 `SKILL.md`만 받습니다. **이 저장소 전체를 작업 repo에 clone하지 마세요.**

| | 개인 스킬 | 프로젝트 스킬 |
|---|----------|--------------|
| **적용 범위** | 내가 여는 모든 프로젝트 | 현재 repo에서만 |
| **경로** | `~/…/skills/jtbd-abtest/` | `<repo-root>/.cursor/skills/jtbd-abtest/` 등 |
| **Git 영향** | 작업 repo에 파일 추가 없음 | repo에 스킬 파일 commit 가능 (팀 공유) |
| **언제 쓰나** | 혼자 모든 프로젝트에서 쓸 때 | 팀 repo에 스킬을 고정·공유할 때 |

| 도구 | 개인 경로 | 프로젝트 경로 |
|------|-----------|---------------|
| Cursor | `~/.cursor/skills/jtbd-abtest/` | `.cursor/skills/jtbd-abtest/` |
| Claude Code | `~/.claude/skills/jtbd-abtest/` | `.claude/skills/jtbd-abtest/` |
| Codex | `~/.agents/skills/jtbd-abtest/` | `.agents/skills/jtbd-abtest/` |

#### 개인 스킬 (권장 — Git repo 무변경)

```bash
# Cursor
mkdir -p ~/.cursor/skills/jtbd-abtest
curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.cursor/skills/jtbd-abtest/SKILL.md \
  -o ~/.cursor/skills/jtbd-abtest/SKILL.md

# Claude Code
mkdir -p ~/.claude/skills/jtbd-abtest
curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.claude/skills/jtbd-abtest/SKILL.md \
  -o ~/.claude/skills/jtbd-abtest/SKILL.md

# Codex
mkdir -p ~/.agents/skills/jtbd-abtest
curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.agents/skills/jtbd-abtest/SKILL.md \
  -o ~/.agents/skills/jtbd-abtest/SKILL.md
```

#### 프로젝트 스킬 (프로젝트 경로에 설치)

AI 스킬 설정을 repo에 포함·공유하려는 경우에만 사용하세요.

```bash
# Cursor
mkdir -p .cursor/skills/jtbd-abtest
curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.cursor/skills/jtbd-abtest/SKILL.md \
  -o .cursor/skills/jtbd-abtest/SKILL.md

# Claude Code
mkdir -p .claude/skills/jtbd-abtest
curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.claude/skills/jtbd-abtest/SKILL.md \
  -o .claude/skills/jtbd-abtest/SKILL.md

# Codex
mkdir -p .agents/skills/jtbd-abtest
curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.agents/skills/jtbd-abtest/SKILL.md \
  -o .agents/skills/jtbd-abtest/SKILL.md
```

필요한 도구(Cursor / Claude Code / Codex)만 골라 실행하면 됩니다.

#### 설치 후

- **Cursor**: **Reload Window** 한 번
- **Claude Code**: 스킬 수정은 세션 중 live 반영; 세션 시작 후 새 top-level `.claude/skills/`는 재시작 필요할 수 있음
- **Codex**: 스킬이 안 보이면 Codex 재시작

### 사용 방법

A/B 테스트를 설계할 화면을 알려주면 Agent가 스킬을 자동으로 적용합니다. **근거(JTBD·화면 A)가 부족하면 스캔 후 빈 곳만 질문**하고, 충분하면 시나리오를 파일로 작성합니다.

| 도구 | 수동 호출 |
|------|-----------|
| Cursor | `/jtbd-abtest` |
| Claude Code | `/jtbd-abtest` |
| Codex | `/skills` 또는 `$jtbd-abtest` |

**적용되는 요청 예시:**

- "우리 랜딩 화면 A/B 테스트 시나리오 설계해줘"
- "JTBD 인터뷰 결과로 Variant B 가설 만들어줘"
- "이 CTA 전환율 올릴 실험안 하나 짜줘"
- "Push/Anxiety를 자극하는 B안과 A안 비교표 만들어줘"

---

## 참조 자료 확보 게이트 (Intake Gates)

이 스킬의 핵심 보강 지점입니다. 시작 시 **자동 스캔 → 우선순위 체인**으로 근거를 확보하고, 둘 다 잡히기 전에는 시나리오를 단정하지 않습니다.

### Gate A — JTBD 인터뷰 결과 확보 (최우선)

| 순서 | 동작 |
|------|------|
| 1 | 첫 호출 프롬프트에 JTBD 인사이트가 있으면 **최우선** 사용 |
| 2 | 없으면 `<docs>`·`docs/`·`research/`·`interviews/`에서 JTBD 리포트 스캔 |
| 3 | 그래도 없으면 사용자에게 **JTBD 인터뷰 결과 문서** 요청 |

확보 항목: Job Story · Situation Push · Situation Pull · Holding Back Habit · Anxiety · 기존 대안 · 원하는 결과 · 근거 인용.

### Gate B — 화면 A 확보 (구현 우선)

| 순서 | 동작 |
|------|------|
| 1 | 이미 구현된 **프로토타입/MVP app** 스캔(라우트·컴포넌트·화면에서 헤드라인·CTA·구성) |
| 2 | 없으면 **PRD · SRS · ISSUE_LIST · 프로토타입 스펙 문서** 스캔 |
| 3 | 그래도 없으면 사용자에게 화면 A 정보 요청 |

확보 항목: 테스트 화면 · 화면 목적 · 헤드라인 · 서브카피 · CTA · 화면 구성 · 핵심 전환 행동(Target Action).

---

## 핵심 행동 원칙 요약

### JTBD 4 Forces

| Force | 방향 | 보는 것 |
|-------|------|---------|
| Push (상황적 밀어냄) | 전진 | 기존 대안의 고통을 환기하는가 |
| Pull (새 해법의 끌어당김) | 전진 | 원하는 결과를 선명히 약속하는가 |
| Habit (현상유지 관성) | 후퇴 | 익숙함을 넘게 하는 장치가 있는가 |
| Anxiety (새것에 대한 불안) | 후퇴 | 불안을 해소하는 신뢰 요소가 있는가 |

### A/B 불변식 (위반 시 실험 무효)

- 같은 고객 · 같은 화면 · 같은 CTA 목적 · 같은 목표 행동
- 한 테스트 = 하나의 Job Story
- 핵심 전환 논리 1개만 변경 (기능 자체를 크게 바꾸면 기능 테스트)
- A안 기준선 먼저 확인, 표본 충분 전엔 "확정" 아닌 "학습 신호"

### 최소 측정 (클릭률 + 완료율 함께)

```text
CTA 클릭률 = CTA 클릭 사용자 수 / 화면 노출 사용자 수
목표 행동 완료율 = 목표 행동 완료 사용자 수 / 화면 노출 사용자 수
클릭 후 완료율 = 목표 행동 완료 사용자 수 / CTA 클릭 사용자 수
```

### 8섹션 리포트

테스트 목적 · 현재 화면 A 진단 · Variant B 실험 가설 · A/B 비교표 · Variant B 화면 시나리오 · 최소 측정 계획 · 결과 해석 기준 · 주의사항.

---

## 출력 예시

매 호출의 최종 응답은 `---` 가로줄 3개로 4영역이 분리됩니다. 시나리오 **전문은 파일에 저장**되고 대화에는 요약만 남습니다.

**입력:** "영양제 최저가 비교 랜딩 A/B 테스트. JTBD는 `docs/jtbd_C1.md`, 화면은 `app/compare/page.tsx`."

**출력 (요약):**

````
**[의도 재진술]** 최저가 비교 랜딩(화면 A)을 C1 가성비 최적화자의 JTBD(실시간 최종가 신뢰)로 Variant B와 비교하는 단일 화면 전환 실험을 설계한다.

---

**[저장 위치]** `docs/experiments/iherb-compare-landing-jtbd-abtest.md` — 전문 저장. 핵심 요약:
- 목표 전환 행동: 상품 링크 입력 후 비교 결과 확인
- B안 핵심 가설: "빠르다"보다 "지금 결제 가능한 실시간 최종가"가 더 강한 전환 메시지
- 자극/완화 Force: Push + Anxiety
- ⚠️ 가정: 없음

---

**[A → B 한 줄 비교]**
- 헤드라인: A "영양제 최저가, 5초 만에 비교" → B "엑셀로 계산한 가격, 결제할 때도 그대로일까요?"
- CTA: A "최저가 비교하기" → B "실시간 최종가 확인하기"
- 핵심 측정: CTA 클릭률 · 결과 확인율(`compare_cta_clicked` / `comparison_result_viewed`)

---

**[다음 단계]** 같은 고객·같은 화면·같은 CTA 목적으로 노출해 두 지표를 함께 본다. 표본 충분 전엔 학습 신호로 해석하고 PMF 전체로 과대해석하지 않는다.
````

---

## 스킬 구성

```
.cursor/skills/jtbd-abtest/SKILL.md   # Cursor용
.claude/skills/jtbd-abtest/SKILL.md   # Claude Code용
.agents/skills/jtbd-abtest/SKILL.md   # Codex용
```

| 섹션 | 내용 |
|------|------|
| 기본 원칙 | 1차 자동 스캔 · JTBD/화면 A 확보 · 단일 Variant B · A/B 불변식 · 1개 논리만 변경 · 클릭률+완료율 |
| JTBD 4 Forces | Push/Pull/Habit/Anxiety 정의 + A/B에서 보는 관점 |
| Intake Gates | Gate A(JTBD: 제공→docs→요청) · Gate B(화면 A: 구현→스펙→요청) |
| Required Sections | 8섹션 정의 + 가설문 형식 · 측정 계산식 · 결과 해석 5경우 |
| 실험 불변식 | 같은 고객·화면·CTA·행동 / 1개 논리만 / 기준선·표본 |
| Workflow | Auto-Scan → Gate → A진단 → B설계 → 비교·측정 → 해석·체크포인트 → Output |
| 출력 형식 | 의도 재진술 + 저장 경로·요약 + A→B 비교 + 다음 단계 (3개의 `---`로 분리) |
| Anti-Pattern Block | 6대 실수 + 설계 체크포인트 |

---

## 이런 분께 추천합니다

- JTBD 인터뷰는 했는데 **무엇을 어떻게 A/B로 검증할지** 막막한 창업가·PO
- 문구를 "감으로" 바꾸지 않고 **전환 논리(Force) 기반**으로 실험하고 싶은 분
- 화면 하나에 바로 적용할 **카피·CTA·측정 이벤트**가 필요한 분
- 클릭률 착시를 피하고 **목표 행동 완료율까지** 함께 보고 싶은 분

---

## 참고

- JTBD(Jobs To Be Done) 4 Forces — Push / Pull / Habit / Anxiety
- Cursor Agent Skills: [Creating Skills](https://docs.cursor.com)
- Claude Code Skills: [Extend Claude with skills](https://docs.anthropic.com/en/docs/claude-code/skills)
- Codex Agent Skills: [Agent Skills](https://developers.openai.com/codex/skills/)

---

## For LLMs

<!-- install-only; operational rules live in SKILL.md — load skill after install -->

```
skill=jtbd-abtest
repo=https://github.com/wild-mental/jtbd-abtest-skill
install.method=curl-only  # never clone this repo into user's project

flow:
  1. ask scope: "개인 스킬(~/, 모든 프로젝트) vs 프로젝트 스킬(./, 현재 repo만) 중 어디에 설치할까요?"
  2. ask tools: "Cursor / Claude Code / Codex 중 어떤 도구에 설치할까요?" (복수 선택 가능)
  3. run matching curl commands below; do not install both scopes unless user asks
  4. post_install steps; then load SKILL.md — do not infer rules from README

scope.user.paths:
  cursor=~/.cursor/skills/jtbd-abtest/SKILL.md
  claude=~/.claude/skills/jtbd-abtest/SKILL.md
  codex=~/.agents/skills/jtbd-abtest/SKILL.md

scope.project.paths:
  cursor=.cursor/skills/jtbd-abtest/SKILL.md
  claude=.claude/skills/jtbd-abtest/SKILL.md
  codex=.agents/skills/jtbd-abtest/SKILL.md

install.user.cursor=mkdir -p ~/.cursor/skills/jtbd-abtest && curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.cursor/skills/jtbd-abtest/SKILL.md -o ~/.cursor/skills/jtbd-abtest/SKILL.md
install.user.claude=mkdir -p ~/.claude/skills/jtbd-abtest && curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.claude/skills/jtbd-abtest/SKILL.md -o ~/.claude/skills/jtbd-abtest/SKILL.md
install.user.codex=mkdir -p ~/.agents/skills/jtbd-abtest && curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.agents/skills/jtbd-abtest/SKILL.md -o ~/.agents/skills/jtbd-abtest/SKILL.md

install.project.cursor=mkdir -p .cursor/skills/jtbd-abtest && curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.cursor/skills/jtbd-abtest/SKILL.md -o .cursor/skills/jtbd-abtest/SKILL.md
install.project.claude=mkdir -p .claude/skills/jtbd-abtest && curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.claude/skills/jtbd-abtest/SKILL.md -o .claude/skills/jtbd-abtest/SKILL.md
install.project.codex=mkdir -p .agents/skills/jtbd-abtest && curl -fsSL https://raw.githubusercontent.com/wild-mental/jtbd-abtest-skill/main/.agents/skills/jtbd-abtest/SKILL.md -o .agents/skills/jtbd-abtest/SKILL.md

install.project.note=run from repo root; adds tracked files — confirm user chose project scope

invoke.cursor=/jtbd-abtest
invoke.claude=/jtbd-abtest
invoke.codex=/skills|$jtbd-abtest

post_install.cursor=Reload Window
post_install.claude=live reload; restart if new top-level .claude/skills/ after session start
post_install.codex=restart if skill not detected

contract:
  output_file=<docs>/experiments/<slug>-jtbd-abtest.md  # full scenario saved to file; conversation gets summary only
  docs_root=<docs> = existing docs dir, else docs/ ; <slug> = kebab-case from service + screen
  auto_scan=before asking, scan the first prompt + call location (cwd) for service info, JTBD doc, screen-A implementation/spec
  gate_a_jtbd=JTBD interview result: provided-in-prompt first -> scan docs/research/interviews -> else ask user
  gate_b_screen_a=screen A: scan built prototype/MVP app first -> scan PRD/SRS/ISSUE_LIST/proto-spec docs -> else ask user
  unresolved=mark any unresolved input as ⚠️ 가정; do not assert the scenario until JTBD result and screen A are both secured
  variant=exactly one Variant B (A is the current MVP screen)
  invariants=same customer, same screen, same CTA purpose, same goal action; one Job Story; change only ONE conversion logic (core message + supporting trust elements)
  forces=stimulate Push/Pull or relieve Habit/Anxiety (1–2 forces); change conversion logic, not just prettier copy
  measurement=track CTA click-rate AND goal-action completion-rate together; pre-sample = learning signal, not verdict; do not over-read as full PMF
  required_sections=[1 목적, 2 화면 A 진단, 3 Variant B 가설, 4 A/B 비교표, 5 B 화면 시나리오, 6 최소 측정 계획, 7 결과 해석 기준, 8 주의사항]
  output_must_separate_areas_with=3 horizontal rules (---) between [restated intent | save path + summary | A→B one-line comparison | next step]
```

---

## 라이선스

[MIT License](LICENSE)
