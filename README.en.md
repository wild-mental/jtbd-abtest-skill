![AI Skills for Everyone](author/wildmental-bjpark.png)

# jtbd-abtest
> Skill for Cursor, Claude, Codex agents

**Language / 언어:** [한국어](README.md) · [English](README.en.md)

**A Skill that designs an A/B test scenario comparing your early MVP's current Screen A against a single Variant B informed by JTBD insights. With the JTBD 4 Forces (Push·Pull·Habit·Anxiety), it changes the conversion logic itself rather than just "prettier copy." Works with Cursor, Claude Code, and Codex.**

A good A/B test is not "changing copy on a hunch." But if you **start without supporting materials (JTBD interviews · Screen A)**, you can't explain what you're changing or why; if you **change many elements at once**, you can't tell what actually worked; and if you **only look at click-through rate**, you mistake it for success. This skill pre-empts those traps with a **reference-material intake gate + A/B invariants**, and produces the result as a **ready-to-apply 8-section scenario**.

---

## What this skill solves

### 1. Change the "conversion logic" with the JTBD 4 Forces

Conversion is a tug-of-war between four forces — a customer hires the product when **progress (Push+Pull) > retreat (Habit+Anxiety)**. Variant B is not prettier copy; it usually **stimulates (Push/Pull) or relieves (Habit/Anxiety) one or two Forces** to change the conversion logic itself.

### 2. Lock down the evidence first with a reference-material intake gate — this skill's core reinforcement

Before asking the user again, it **automatically scans the first invocation prompt + the call location (cwd)**. Even then, it secures only the gaps via a priority chain.

- **Gate A — JTBD interview results:** provided content **takes top priority** → if none, scan `docs/`·`research/`·`interviews/` → if still none, ask the user.
- **Gate B — Screen A:** scan the **already-built prototype/MVP app** → if none, scan **PRD·SRS·ISSUE_LIST·prototype spec documents** → if still none, ask the user.

If either one ultimately cannot be secured, it does not assert the scenario and marks the gaps as `⚠️ 가정` (assumption).

### 3. Enforce the A/B invariants

```
Same customer · Same screen · Same CTA purpose · Same goal action
→ Change only "one" core conversion logic (core message + supporting trust elements)
```

If the target changes, it becomes a segment comparison; if you change the feature substantially, it becomes a feature test. This skill holds that boundary.

### 4. Produce a ready-to-apply 8-section report as a file

The full report is saved to `<docs>/experiments/<slug>-jtbd-abtest.md`, and only 4 areas are printed to the conversation: **restated intent · save path · A→B one-line comparison · next step** (3 `---` separators).

---

## Why this skill is needed

| Common mistake | Why it's a problem | This skill's correction |
|-----------|-------------|----------------|
| Changing copy without evidence | Can't explain what's changed or why | Secure JTBD · Screen A first via gates |
| Changing several variables at once | Don't know what worked | Change only 1 core conversion logic |
| Mixing target customers | Reasons for reactions differ, can't judge | One test = one Job Story |
| Judging success by click-through only | Clicks↑ completions↓ illusion | Click-through rate + goal-action completion rate together |
| Over-reading results as PMF | Overconfidence in a limited experiment | Confirm only "whether a specific message changes behavior" |

---

## Quick start

### Prerequisites

- Cursor, Claude Code, or Codex
- (Recommended) JTBD interview results document + Screen A implementation or spec document

### Installing the skill

Choose either **personal** or **project** scope to install the skill. Both scopes fetch only `SKILL.md` via `curl`. **Do not clone this entire repository into your working repo.**

| | Personal skill | Project skill |
|---|----------|--------------|
| **Scope** | Every project I open | Current repo only |
| **Path** | `~/…/skills/jtbd-abtest/` | `<repo-root>/.cursor/skills/jtbd-abtest/`, etc. |
| **Git impact** | No files added to your working repo | Skill files can be committed to the repo (team sharing) |
| **When to use** | When using it solo across all projects | When pinning/sharing the skill in a team repo |

| Tool | Personal path | Project path |
|------|-----------|---------------|
| Cursor | `~/.cursor/skills/jtbd-abtest/` | `.cursor/skills/jtbd-abtest/` |
| Claude Code | `~/.claude/skills/jtbd-abtest/` | `.claude/skills/jtbd-abtest/` |
| Codex | `~/.agents/skills/jtbd-abtest/` | `.agents/skills/jtbd-abtest/` |

#### Personal skill (recommended — no Git repo changes)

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

#### Project skill (install into the project path)

Use this only if you want to include and share the AI skill configuration in the repo.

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

Just pick and run the tool(s) you need (Cursor / Claude Code / Codex).

#### After installing

- **Cursor**: **Reload Window** once
- **Claude Code**: skill edits reload live during a session; a new top-level `.claude/skills/` added after the session starts may require a restart
- **Codex**: if the skill doesn't show up, restart Codex

### How to use

Tell the agent which screen you want to design an A/B test for, and it applies the skill automatically. **If the evidence (JTBD · Screen A) is insufficient, it scans and then asks only about the gaps**; if it's sufficient, it writes the scenario to a file.

| Tool | Manual invocation |
|------|-----------|
| Cursor | `/jtbd-abtest` |
| Claude Code | `/jtbd-abtest` |
| Codex | `/skills` or `$jtbd-abtest` |

**Examples of requests that trigger it:**

- "Design an A/B test scenario for our landing screen"
- "Build a Variant B hypothesis from the JTBD interview results"
- "Draft one experiment to lift this CTA's conversion rate"
- "Make a comparison table of an A version vs a B version that stimulates Push/Anxiety"

---

## Reference-material intake gates (Intake Gates)

This is the skill's core reinforcement point. At the start it secures the evidence via **auto-scan → priority chain**, and does not assert a scenario until both are in hand.

### Gate A — Secure JTBD interview results (top priority)

| Order | Action |
|------|------|
| 1 | If the first invocation prompt contains JTBD insights, use them with **top priority** |
| 2 | If none, scan `<docs>`·`docs/`·`research/`·`interviews/` for a JTBD report |
| 3 | If still none, ask the user for a **JTBD interview results document** |

Items to secure: Job Story · Situation Push · Situation Pull · Holding Back Habit · Anxiety · existing alternative · desired outcome · supporting quote.

### Gate B — Secure Screen A (implementation first)

| Order | Action |
|------|------|
| 1 | Scan the already-built **prototype/MVP app** (headline · CTA · composition from routes · components · screens) |
| 2 | If none, scan **PRD · SRS · ISSUE_LIST · prototype spec documents** |
| 3 | If still none, ask the user for Screen A information |

Items to secure: test screen · screen purpose · headline · subcopy · CTA · screen composition · core conversion action (Target Action).

---

## Summary of core operating principles

### JTBD 4 Forces

| Force | Direction | What to look at |
|-------|------|---------|
| Push (situational push) | Progress | Does it evoke the pain of the existing alternative? |
| Pull (pull of the new solution) | Progress | Does it vividly promise the desired outcome? |
| Habit (status-quo inertia) | Retreat | Is there a device that gets past familiarity? |
| Anxiety (anxiety about the new) | Retreat | Is there a trust element that relieves anxiety? |

### A/B invariants (experiment is void if violated)

- Same customer · same screen · same CTA purpose · same goal action
- One test = one Job Story
- Change only 1 core conversion logic (changing the feature itself substantially makes it a feature test)
- Check the Screen A baseline first; before the sample is sufficient, it's a "learning signal," not a "verdict"

### Minimum measurement (click-through rate + completion rate together)

```text
CTA click-through rate = users who clicked the CTA / users exposed to the screen
goal-action completion rate = users who completed the goal action / users exposed to the screen
post-click completion rate = users who completed the goal action / users who clicked the CTA
```

### 8-section report

Test purpose · current Screen A diagnosis · Variant B experiment hypothesis · A/B comparison table · Variant B screen scenario · minimum measurement plan · result interpretation criteria · cautions.

---

## Output example

Each invocation's final response separates 4 areas with 3 `---` horizontal rules. The **full scenario is saved to a file** and only a summary remains in the conversation.

**Input:** "A/B test for a supplement lowest-price comparison landing. JTBD is in `docs/jtbd_C1.md`, the screen is `app/compare/page.tsx`."

**Output (summary):**

````
**[Restated intent]** Design a single-screen conversion experiment that compares the lowest-price comparison landing (Screen A) against Variant B, driven by the JTBD of the C1 value-for-money optimizer (trust in the real-time final price).

---

**[Save location]** `docs/experiments/iherb-compare-landing-jtbd-abtest.md` — full text saved. Key summary:
- Goal conversion action: enter the product link, then check the comparison result
- Variant B core hypothesis: "the real-time final price you can pay right now" is a stronger conversion message than "fast"
- Stimulated/relieved Force: Push + Anxiety
- ⚠️ 가정 (assumption): none

---

**[A → B one-line comparison]**
- Headline: A "Compare supplement lowest prices in 5 seconds" → B "The price you calculated in Excel — will it still hold at checkout?"
- CTA: A "Compare lowest prices" → B "Check the real-time final price"
- Key measurement: CTA click-through rate · result-check rate (`compare_cta_clicked` / `comparison_result_viewed`)

---

**[Next step]** Expose them to the same customer · same screen · same CTA purpose and look at both metrics together. Before the sample is sufficient, interpret as a learning signal and do not over-read it as full PMF.
````

---

## Skill structure

```
.cursor/skills/jtbd-abtest/SKILL.md   # for Cursor
.claude/skills/jtbd-abtest/SKILL.md   # for Claude Code
.agents/skills/jtbd-abtest/SKILL.md   # for Codex
```

| Section | Contents |
|------|------|
| Basic principles | First-pass auto-scan · secure JTBD/Screen A · single Variant B · A/B invariants · change only 1 logic · click-through rate + completion rate |
| JTBD 4 Forces | Push/Pull/Habit/Anxiety definitions + the A/B viewpoint |
| Intake Gates | Gate A (JTBD: provided→docs→ask) · Gate B (Screen A: implementation→spec→ask) |
| Required Sections | 8-section definitions + hypothesis-statement format · measurement formulas · 5 result-interpretation cases |
| Experiment invariants | Same customer·screen·CTA·action / only 1 logic / baseline·sample |
| Workflow | Auto-Scan → Gate → diagnose A → design B → compare·measure → interpret·checkpoint → Output |
| Output format | Restated intent + save path·summary + A→B comparison + next step (separated by 3 `---`) |
| Anti-Pattern Block | The 6 mistakes + design checkpoints |

---

## Recommended for

- Founders · POs who did JTBD interviews but are stuck on **what to A/B test and how**
- Those who want to experiment **based on conversion logic (Forces)** rather than changing copy "on a hunch"
- Those who need **copy · CTA · measurement events** to apply directly to a single screen
- Those who want to avoid the click-through-rate illusion and look **all the way to the goal-action completion rate**

---

## References

- JTBD (Jobs To Be Done) 4 Forces — Push / Pull / Habit / Anxiety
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

## License

[MIT License](LICENSE)
