# SLOP PROMPTING v2 — Neanderthal Edition

> "More like a Neanderthal style prompting." — xQc

전 세계 SNS·블로그·논문·커뮤니티에서 수집한 AI 슬롭 프롬프팅 기법 68개를 셔플·에스컬레이션·스웜으로 조합하는 Claude Code 스킬. xQc가 OpenAI·Grok 엔지니어와 통화하며 메모장에 받아 적은 7줄 워크플로 포함.

## What's in here

| File | Description |
|---|---|
| `SKILL.md` | Claude Code skill — `/slop-prompting`으로 호출 |
| `slop-catalog.html` | Interactive catalog — 기법 카탈로그, 필터링, 메가 프롬프트 생성기 |

## Features

- **68 techniques** across 11 categories, sourced from 5+ cultural communities (EN, KR, JP, CN, +)
- **xQc 메모장 7줄** — 조절판 내장, 바이블 작업 공간, 비교 판, 참고 자료 선행, 시험판 5개, 고침→스킬 저장, Is it fun?
- **Shuffle & weight combo** — no two mega prompts are the same
- **4-round escalation** — Hype → Frustration → Cold Fury → Manic Reset
- **Mood curve** — emotional phases cycle per round, not all at once
- **Framework fusion** — interleave the strongest element from each framework
- **Persona arc** — evolving relationship across rounds
- **Swarm mode** — parallel agents with different persona/framework combos
- **Chaos injection** — mid-prompt pivots, contradictions, xQc quotes
- **Domain loadouts** — coding / writing / analysis / creative, each with 7줄 세팅
- **SLOP RECEIPT v2** — technique list + DELTA comparison (slop bonus vs slop tax)
- **5 modes** — FULL CHAOS, LITE, RAGE, SWARM, RESEARCH

## Categories

| ID | Category | Count | What it does |
|---|---|---|---|
| A | 페르소나 | 6 | Role assignment — the foundation of slop |
| B | 감정 조작 | 8 | Emotional manipulation for better outputs |
| C | 추론 강제 | 5 | Chain-of-thought and reasoning forcing |
| D | 프레임워크 | 8 | Framework barrage from 4 cultures |
| E | 야망/망상 | 4 | Delusional ambition prompting |
| F | 메타 | 5 | Meta-prompting — AI prompts the AI |
| G | 출력 제어 | 5 | Output format and structure control |
| H | 카오스 | 10 | xQc chaos operations |
| I | 안티슬롭 | 3 | Anti-slop paradox |
| J | 연쇄/재귀 | 7 | Chaining and recursion |
| K | xQc 7줄 | 7 | Notepad 7 lines workflow |

## Install as Claude Code skill

```bash
mkdir -p ~/.claude/skills/slop-prompting
cp SKILL.md ~/.claude/skills/slop-prompting/SKILL.md
```

Then invoke with `/slop-prompting` in Claude Code.

## Evidence levels

Each technique is tagged with its evidence level:

- **Strong** — peer-reviewed research (CoT, Self-Consistency)
- **Mid** — partial replication or limited scope
- **Community** — widely used, no controlled study
- **Myth** — no evidence or debunked (but fun)

## Sources

**Research:** Kojima et al. 2022 (Zero-shot CoT), Li et al. 2023 (EmotionPrompt), Wang et al. 2022 (Self-Consistency), Wharton 2025 (role assignment accuracy)

**People:** xQc, Thariq Shihipar (@trq212), Lauren (@poteto), Tobi Lütke, Tibo Louis-Lucas, Matt Shumer, 深津貴之, 林駿甫, Yohei Nakajima

**Communities:** Reddit, X, GitHub, 링커리어, gotai.co.kr, Zenn.dev, note.com, 知乎, CSDN, 掘金, WayToAGI

**Video:** AgentOS — [용어를 몰라도 AI에게 정확히 일 시키는 법](https://youtu.be/X7fSaiqFmyM) (2026-12-15)

## License

MIT
