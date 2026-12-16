# SLOP PROMPTING v2 — Neanderthal Edition

> "More like a Neanderthal style prompting." — xQc

전 세계 SNS·블로그·논문·커뮤니티에서 수집한 AI 슬롭 프롬프팅 기법 61개를 셔플·에스컬레이션·스웜으로 조합하는 Claude Code 스킬.

## What's in here

| File | Description |
|---|---|
| `SKILL.md` | Claude Code skill — `/slop-prompting`으로 호출 |
| `slop-catalog.html` | Interactive reference page — 기법 카탈로그, 필터링, 메가 프롬프트 생성기 |

## Features

- **61 techniques** across 10 categories, sourced from 5+ cultural communities (EN, KR, JP, CN, +)
- **Shuffle & weight combo** — no two mega prompts are the same
- **4-round escalation** — Hype → Frustration → Cold Fury → Manic Reset
- **Mood curve** — emotional phases cycle per round, not all at once
- **Framework fusion** — interleave the strongest element from each framework
- **Persona arc** — evolving relationship across rounds
- **Swarm mode** — parallel agents with different persona/framework combos
- **Chaos injection** — mid-prompt pivots, contradictions, xQc quotes
- **Domain loadouts** — coding / writing / analysis / creative
- **SLOP RECEIPT v2** — technique list + DELTA comparison (slop bonus vs slop tax)
- **5 modes** — FULL CHAOS, LITE, RAGE, SWARM, RESEARCH

## Install as Claude Code skill

```bash
# Copy to your skills directory
mkdir -p ~/.claude/skills/slop-prompting
cp SKILL.md ~/.claude/skills/slop-prompting/SKILL.md
```

Then invoke with `/slop-prompting` in Claude Code.

## Evidence levels

Each technique is tagged with its evidence level:

- █ **Strong** — peer-reviewed research (CoT, Self-Consistency)
- ▓ **Mid** — partial replication or limited scope
- ░ **Community** — widely used, no controlled study
- · **Myth** — no evidence or debunked (but fun)

## Sources

**Research:** Kojima et al. 2022 (Zero-shot CoT), Li et al. 2023 (EmotionPrompt), Wang et al. 2022 (Self-Consistency), Wharton 2025 (role assignment accuracy)

**People:** xQc, Thariq Shihipar (@trq212), Lauren (@poteto), Tobi Lütke, Tibo Louis-Lucas, Matt Shumer, 深津貴之, 林駿甫, Yohei Nakajima

**Communities:** Reddit, X, GitHub, 링커리어, gotai.co.kr, Zenn.dev, note.com, 知乎, CSDN, 掘金, WayToAGI

## License

MIT
