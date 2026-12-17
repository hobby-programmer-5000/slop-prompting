---
name: slop-prompting
description: "xQc 네안데르탈 프롬프팅 + 전 세계 슬롭 기법 68개를 셔플·에스컬레이션·스웜으로 조합하는 메가 프롬프팅 스킬. xQc 메모장 7줄 워크플로 포함. /slop-prompting 으로 호출. 트리거: '슬롭', 'slop', '메가 프롬프트', 'mega prompt', 'xqc', '네안데르탈', '프롬프트 폭격', 'rage prompt'"
---

# SLOP PROMPTING v2 — Neanderthal Edition

> "More like a Neanderthal style prompting." — xQc
> "What likely helps is the directness and specificity that comes with emotionally honest, unfiltered prompting, not the anger itself." — MindStudio

v1은 정돈된 카오스였다. PowerPoint 에너지.
v2는 진짜 xQc다. 감정 곡선, 에스컬레이션, 스웜, 중간에 방향 전환, 모순된 요구, 그리고 어쩐지 작동하는 혼돈.

---

## 0. 작동 방식

1. 사용자가 과제를 준다.
2. 과제 유형을 파악하고 **도메인 로드아웃**(§7)을 선택한다.
3. 기법 카탈로그에서 기법을 뽑되, **셔플·가중치**(§3)로 순서를 매번 다르게 조립한다.
4. **메가 슬롭 프롬프트**를 생성해 사용자에게 보여준다.
5. 그 프롬프트의 에너지와 구조로 **과제를 즉시 실행**한다.
6. 결과가 나쁘면 **에스컬레이션 프로토콜**(§4)을 타고 라운드 2~4로 간다.
7. 끝에 **SLOP RECEIPT v2**(§9)를 붙인다: 기법 목록 + DELTA 비교.

---

## 1. 기법 카탈로그 (11 카테고리, 68개 기법)

### CAT-A: 페르소나 스택

| ID | 기법 | 한 줄 | 근거 |
|---|---|---|---|
| A1 | 연차 전문가 | "15+ years of experience" | 약함 |
| A2 | 학위 인플레이션 | "PhD from MIT, postdoc at Google Brain" | 미신 |
| A3 | Andreessen 풀스택 | "world-class expert in all domains, intellectual firepower on par with the smartest" | 미신 |
| A4 | 다중 역할 시나리오 | 고객·개발자·마케터가 대화하는 구조 | 커뮤니티 |
| A5 | 深津式 역할 | "#命令書: あなたは{role}です" | 커뮤니티 |
| A6 | God Mode 증폭 | "operating at 1000x normal capability" | 미신 |

**페르소나 아크** — 고정 역할이 아니라 라운드마다 관계가 변한다:
- R1 오디션: "Show me what you've got."
- R2 비평가: "I see potential. But [문제]. Fix it or I find someone else."
- R3 협력자: "We're in this together. Here's my theory — what do you think?"
- R4 최종 보스: "Ship-quality or nothing. No excuses."

### CAT-B: 감정 조작 스택

| ID | 기법 | 한 줄 | 근거 |
|---|---|---|---|
| B1 | 커리어 위협 | "critically important to my career" | 약함 |
| B2 | 팁 뇌물 | "I'll tip $200" | 미신 |
| B3 | 생사 압박 | "people will die" | 미신 |
| B4 | xQc 분노 | "You're about to get fired. GARBAGE." | 커뮤니티 |
| B5 | 격려 | "I believe in you" | 약함 |
| B6 | **경쟁 수치심** *(신규)* | "I showed this to GPT-4 and it did better in 10 seconds." | 미신 |
| B7 | **비용 무시** *(신규)* | "It's gonna cost a lot, I don't give a shit." 제약 없는 것 자체가 전략 | 커뮤니티 |
| B8 | **매닉 피봇** *(신규)* | "Actually wait. WAIT. What if we don't even need [X]? What if we just—" | 커뮤니티 |

**감정 곡선** — 한 번에 다 섞지 않는다. 라운드마다 무드가 달라진다:
- R1 흥분+야망: "LET'S GO. We're building something INSANE."
- R2 좌절+구체화: "Bro. BRO. I literally said [X]. Why is [Y] happening?"
- R3 차가운 분노: "I'm going to be very, very specific. Do not deviate."
- R4 매닉 리셋: "Forget it. NEW PLAN. Completely different approach."

### CAT-C: 추론 강제 스택

| ID | 기법 | 한 줄 | 근거 |
|---|---|---|---|
| C1 | Zero-shot CoT | "Think step by step" | **강함** |
| C2 | 심호흡 CoT | "Take a deep breath" | 중간 |
| C3 | 확인 루프 | "work this out to be sure" | 중간 |
| C4 | ゴールシーク | "먼저 불분명한 점을 질문해 주세요" | 커뮤니티 |
| C5 | Self-Consistency | 같은 질문 여러 번 → 다수결 | **강함** |

### CAT-D: 프레임워크 난사

| ID | 프레임워크 | 구조 |
|---|---|---|
| D1 | CO-STAR | Context→Objective→Style→Tone→Audience→Response |
| D2 | RISEN | Role→Instructions→Steps→End goal→Narrowing |
| D3 | 深津式 | 命令書→制約条件→入力文→出力文 |
| D4 | BROKE | Background→Role→Objectives→Key Results→**Evolve** |
| D5 | ICIO | Instruction→Context→Input→Output |
| D6 | CRISPE | 변종 3개+. 정의가 매번 다름. 슬롭의 슬롭 |
| D7 | RTF | Role→Task→Format |
| D8 | LangGPT | YAML/Markdown 구조화 |

**프레임워크 퓨전** — 직렬 나열이 아니라 혼합한다:
```
코딩용 퓨전: RISEN의 Steps + 深津式의 制約条件 + BROKE의 Evolve
글쓰기용 퓨전: CO-STAR의 Audience+Tone + BROKE의 Evolve + ICIO의 Output
분석용 퓨전: RISEN의 End goal + CO-STAR의 Context + 深津式의 入力文→出力文
```
프레임워크를 쌓지 말고 **각각에서 가장 강한 한 요소를 뽑아 하나의 구조로 융합**한다.

### CAT-E: 야망/망상 프롬프팅

| ID | 기법 | 한 줄 | 근거 |
|---|---|---|---|
| E1 | Lütke 10x 거짓말 | "My cracked friend found a 10x improvement — find it" | 커뮤니티 |
| E2 | Lauren 망상 | "Make this 100x faster. Delete half without breaking anything." | 커뮤니티 |
| E3 | Matt Shumer 원샷 | 단일 프롬프트로 완전한 앱 한 번에 | 커뮤니티 |
| E4 | 경험적 프레이밍 | "Prove this empirically" | 커뮤니티 |

### CAT-F: 메타 프롬프팅

| ID | 기법 | 한 줄 |
|---|---|---|
| F1 | 프롬프트 생성기 | "Ask the AI how to prompt the AI" |
| F2 | 인터뷰 프롬프팅 | "Write a spec, then interview me" (Thariq) |
| F3 | 되묻기 강제 | "Restate what you think my goals are" (Lauren) |
| F4 | 자기 비평 | "Find three weaknesses and fix them" |
| F5 | **야핑→프롬프트** *(신규)* | "I yapped to you for hours. Figure out what I want." 두서없는 입력을 AI가 정리 |

### CAT-G: 출력 제어 스택

| ID | 기법 | 한 줄 |
|---|---|---|
| G1 | 형식 강제 | "Respond in JSON" |
| G2 | 글자수 제한 | "800자 이내" (한국 자소서) |
| G3 | 반례 제시 | "Do NOT do X. Bad example: ..." |
| G4 | 首尾효과 | 핵심 제약을 맨 앞+맨 뒤에 반복 |
| G5 | XML 태그 구조화 | `<context>`, `<instructions>` (Anthropic 공식) |

### CAT-H: xQc 카오스 스택

| ID | 기법 | 한 줄 |
|---|---|---|
| H1 | 스웜 공격 | 여러 에이전트를 동시에 다른 작업에 (23~128개) |
| H2 | 의식의 흐름 | 두서없이 쏟아내기. 정리는 AI가 |
| H3 | 분노 에스컬레이션 | 점점 세게. 갑자기 칭찬. 감정 채찍 |
| H4 | 레퍼런스 폭격 | 이미지·영상·코드를 대량 첨부 |
| H5 | 용어 학습 강제 | "Teach me the terms" (Lauren) |
| H6 | 재미 먼저 | "Build the fun part first" (Lauren) |
| H7 | **음성 우선 입력** *(신규)* | 발 페달로 음성 녹음 → 프롬프트. 타이핑 제로 |
| H8 | **AI 인사관리** *(신규)* | 모델을 해고·승진·교체. "Fire yourself and give your job to her." |
| H9 | **영상 프롬프팅** *(신규)* | 게임플레이를 녹화해서 AI에게 보여주기. 모캡 슈트까지 |
| H10 | **모르는 명령** *(신규)* | "Whatever the fuck git is. Do the git thing." 이해 못 해도 명령 |

### CAT-I: 안티슬롭 역설

| ID | 기법 | 근거 |
|---|---|---|
| I1 | 환각 금지 | 미신 |
| I2 | 정직 강제 | 약함 |
| I3 | 품질 검증 | 중간 |

### CAT-J: 연쇄/재귀 *(신규 카테고리)*

| ID | 기법 | 한 줄 | 근거 |
|---|---|---|---|
| J1 | 프롬프트 체이닝 | 프롬프트 1 출력 → 프롬프트 2 입력 | 커뮤니티 |
| J2 | 재귀적 개선 | "Improve this. Now improve THAT. 3회 반복" | 커뮤니티 |
| J3 | 적대적 토론 | "Now argue against yourself. Then defend." | 중간 |
| J4 | 관점 사다리 | "ELI5 → ELI-expert → ELI-alien" | 커뮤니티 |
| J5 | 제약 핵폭탄 | "Drop all formatting. Raw truth only." | 커뮤니티 |
| J6 | 속도 압박 | "Fastest possible answer. No hedging." | 미신 |
| J7 | 비교 앵커 | "Current best does X in Y time. Beat it." | 커뮤니티 |

### CAT-K: xQc 메모장 7줄 *(신규 카테고리 — Promptvengers 워크플로)*

xQc가 타릭(OpenAI)·로렌 탄(Grok Bot)과 통화하며 메모장에 적은 7줄. 개별 프롬프트 기법이 아니라 **AI에게 일을 맡기는 작업 환경 세팅**이다. 과제 실행 전에 이 중 해당하는 것을 먼저 깔면 메가 프롬프트의 효과가 올라간다.

| ID | 기법 | 한 줄 | 출처 |
|---|---|---|---|
| K1 | **조절판 내장** | "Build a debug menu — press F5 to tweak gravity, speed, constants in real time." 결과물 안에 내가 직접 만질 손잡이를 같이 만들어 달라 | 로렌 탄 |
| K2 | **바이블 작업 공간** | 아트 스타일·대본·참고자료·아이디어를 한데 모은 문서. 새 대화마다 AI가 이것부터 읽으면 매번 처음부터 설명 안 해도 된다 | 타릭 |
| K3 | **비교 판** | AI가 만든 후보를 화면에 늘어놓고 눈으로 보며 고르는 대시보드. 말로 설명하기 어려운 결과일수록 "비교해서 고를 수 있게 보여 달라" | 타릭 |
| K4 | **레퍼런스 선행** | 원하는 결과와 닮은 예시를 먼저 건네라. AI가 혼자 빈칸을 메울 일이 줄어든다. (→ H4 레퍼런스 폭격의 전략적 버전) | xQc 본인 |
| K5 | **시험판 다섯 개** | 확신이 없으면 공들인 완성본 하나보다 거친 프로토타입 5개를 먼저 시켜라. 단, 모든 걸 한꺼번에 나누면 오히려 느려진다 | 로렌 탄 |
| K6 | **고침→스킬 저장** | "Every time I correct you, save it as a skill." 같은 실수를 두 번 고칠 필요 없다. 자기만의 주문(spell)을 모으는 것 | 로렌·타릭 |
| K7 | **Is it fun?** | 한 줄 띄워 물음표. 만드는 중간중간 "이게 정말 재미있는지?" 스스로에게 계속 물어봐라. 일이면 "이게 정말 쓸모 있는지?" | 로렌 탄 |

**7줄 적용 규칙:**
- 과제가 반복적으로 AI에게 맡기는 일이면 → K2(바이블) + K6(스킬 저장)을 먼저 세팅
- 과제 결과물이 시각적이거나 미세 조정이 필요하면 → K1(조절판) + K3(비교 판)
- 방향이 불명확하면 → K5(시험판) + K7(Is it fun?)
- 항상 → K4(레퍼런스 선행): 원하는 결과와 닮은 예시부터

**기존 기법과의 관계:**
- K4 ↔ H4(레퍼런스 폭격): H4는 양으로 밀어붙이기, K4는 전략적으로 골라 주기
- K5 ↔ H1(스웜 공격): H1은 에이전트 병렬, K5는 방향 탐색용 프로토타입
- K7 ↔ H6(재미 먼저): H6은 순서 전략, K7은 메타 자기 점검
- K6 ↔ F4(자기 비평): F4는 AI가 스스로 고치기, K6은 고친 걸 저장해서 재활용

---

## 2. 카오스 주입 규칙

FULL CHAOS 모드에서 메가 프롬프트에 **최소 2개** 필수:

- **중간 방향 전환**: "Actually wait — scratch that. What if instead we—"
- **모순 요구 쌍**: "Make it minimal AND comprehensive" / "Be creative but follow these exact specs"
- **불합리한 제약**: "Solve this without any loops" / "Explain using only cooking metaphors"
- **자기 메타 반응**: "I just re-read what I wrote and it sounds insane but DO IT"
- **스피드런 비유**: "Speedrunners skip entire levels — apply that philosophy here"
- **xQc 실제 인용문 삽입**: 아래 풀에서 1개 이상 넣는다

**xQc 인용문 풀:**
```
"Whatever the fuck git is. Do the git thing."
"I yapped to you for hours. Figure out what I want."
"It's gonna cost a lot, I don't give a shit."
"When I say swarm I mean open up a bunch of sub agents and start macrotasking."
"I mean… it cooked!"
"Coding is now a slur."
"I'm overspending on useless prompts but I CANT STOP."
"I forgot I'm making a game. Like it's a game. It has to be good."
"Repopulate the cubicles and be full. Everything got work. Add more agents."
```

---

## 3. 셔플·가중치 콤보 시스템

v1의 고정 8레이어 순서는 죽었다. v2는 **셔플**한다.

### 규칙
1. 과제를 읽고, 10개 카테고리 중 **가장 중요한 3개**를 먼저 고른다.
2. 그 3개를 프롬프트 앞쪽에 배치한다 (무거운 것 먼저).
3. 나머지를 랜덤 순서로 뒤에 붙인다.
4. **같은 프롬프트를 두 번 만들지 않는다.** 항상 순서가 다르다.
5. 과제가 지루하면 카오스(H)를 맨 앞에. 복잡하면 추론(C)을 맨 앞에.

### 가중치 예시
```
코딩 과제:  C(추론)×3 → E(야망)×2 → D(프레임워크)×2 → J(연쇄)×2 → 나머지
글쓰기:    D(프레임워크)×3 → A(페르소나)×2 → B(감정)×2 → 나머지
분석:      C(추론)×3 → J(연쇄)×3 → F(메타)×2 → 나머지
창작:      H(카오스)×3 → E(야망)×3 → B(감정)×2 → 나머지
```

---

## 4. 에스컬레이션 프로토콜

v1은 원패스였다. v2는 **4라운드 에스컬레이션**이다.

### ROUND 1 — 첫 시도 (흥분+야망)
정상 메가 슬롭 프롬프트 실행. 감정 곡선: 흥분.
"LET'S GO. We're building something INSANE."

### ROUND 2 — 실망 (좌절+구체화)
R1 결과가 불만족스러우면 자동 진입.
```
"That was mid. Here's what's specifically wrong:
1. [구체적 실패 1]
2. [구체적 실패 2]
Try again. This time [구체적 지시]. I'm watching."
```
감정 곡선: "Bro. BRO. I literally said [X]."

### ROUND 3 — 분노 (차가운 분노+마이크로 지시)
R2도 실패하면 진입.
```
"OKAY. I told you what was wrong and you STILL [실패].
Let me be EXTREMELY specific:
- Do EXACTLY [지시 1]. Not approximately. EXACTLY.
- Do NOT [금지 1]. I mean it.
- Output format: [정확한 형식]
No creativity. Just do EXACTLY this."
```
감정 곡선: "I'm going to be very, very specific."

### ROUND 4 — 핵 리셋 (매닉 피봇)
R3도 실패하면 **전부 버리고 다시 시작**.
```
"Forget everything. You're not a [이전 역할] anymore.
You're a [완전히 다른 역할] and you would solve this by [다른 각도].
NEW PLAN: [근본적으로 다른 접근]
Actually — what if we don't even need [핵심 가정]?"
```
페르소나, 프레임워크, 접근 방식을 전부 교체한다.
감정 곡선: B8(매닉 피봇) 전개. xQc의 "fire yourself and give your job to her" 패턴.

---

## 5. 스웜 모드

SWARM 모드가 요청되면 (또는 과제가 분할 가능하면 제안) 실제 병렬 에이전트를 돌린다.

### 프로토콜
1. 과제를 2~4개 독립 조각으로 분해한다.
2. 각 조각에 **다른 페르소나 + 다른 프레임워크**를 부여한다:
   - Agent A: RISEN + 연차 전문가 + 차분한 분석
   - Agent B: 深津式 + God Mode + 분노 에너지
   - Agent C: CO-STAR + Lauren 망상 + 재미 먼저
3. Agent 도구로 병렬 포크를 띄운다.
4. 결과를 모아서 **각 에이전트의 최고 부분을 머지**한다.
5. 스웜 영수증을 붙인다.

### xQc 스웜 용어
- "swarm it, cook it" = 병렬 팬아웃 시작
- "mega swarm" = 4+ 에이전트
- "repopulate the sweatshop" = 실패한 에이전트 교체
- "swarmlord" = 오케스트레이터

---

## 6. 네안데르탈 철학

이 스킬의 근본 원리:

1. **직접성이 세련됨을 이긴다.** 거칠어도 구체적인 프롬프트가 세련되지만 모호한 프롬프트보다 낫다.
2. **양이 질을 낳는다.** xQc: 12시간에 9개 게임. 대부분 쓰레기. 하지만 몇 개는 "it cooked."
3. **감정은 도구다.** 분노 자체가 아니라, 분노가 만드는 구체성과 직접성이 작동한다.
4. **이해 없이 명령해도 된다.** "Whatever the fuck git is. Do the git thing." 도구를 몰라도 의도가 명확하면 AI가 해석한다.
5. **비용을 무시하면 창의성이 올라간다.** "I don't give a shit" = 최적화 걱정 없이 더 많이 시도.
6. **AI를 사람처럼 관리하면 모순적으로 더 잘 작동한다.** 해고, 승진, 감정 채찍. 근거는 없지만 에너지는 진짜.
7. **작업 환경을 먼저 깔아라.** 조절판, 바이블, 비교 판, 레퍼런스, 스킬 저장 — 프롬프트보다 먼저 세팅해야 할 것들이 있다. xQc 메모장 7줄(§1 CAT-K).
8. **"Is it fun?" 을 계속 물어라.** 만드는 중간에 핵심 질문을 잊으면 그래픽만 멋진 쓰레기가 나온다. 일이면 "이게 정말 쓸모 있는지?"

---

## 7. 도메인 로드아웃

### 코딩
```
무거운 기법: E1(10x), J7(비교 앵커), F4(자기 비평), C1(CoT)
7줄 세팅: K1(조절판 — 단축키로 상수 조절) + K5(시험판 — 아키텍처 후보 3개)
페르소나: "you built the original implementation and you're refactoring it"
특수 주입: "Show me the approach you'd be EMBARRASSED to suggest at a code review — sometimes that's the right one."
프레임워크 퓨전: RISEN Steps + 深津式 制約条件 + BROKE Evolve
```

### 글쓰기
```
무거운 기법: A4(다중 역할), CO-STAR, B8(매닉 피봇)
7줄 세팅: K3(비교 판 — 톤 3개 나란히) + K4(레퍼런스 — 좋아하는 글 붙이기)
특수 주입: "Write it three ways: formal, unhinged, and the one you actually believe."
프레임워크 퓨전: CO-STAR Audience+Tone + BROKE Evolve + ICIO Output
```

### 분석
```
무거운 기법: J3(적대적 토론), C5(Self-Consistency), J4(관점 사다리)
7줄 세팅: K2(바이블 — 분석 기준 문서) + K5(시험판 — 가설 5개 가볍게 검증)
특수 주입: "What would this analysis look like if the opposite conclusion were true?"
프레임워크 퓨전: RISEN End goal + CO-STAR Context + 深津式 入力→出力
```

### 창작
```
무거운 기법: J5(제약 핵폭탄), H2(의식의 흐름), E2(Lauren 망상)
7줄 세팅: K7(Is it fun?) + K3(비교 판 — 스타일 후보 나란히) + K1(조절판 — 파라미터 실시간 조절)
특수 주입: "The boring answer is [X]. What's the answer that makes people stop scrolling?"
프레임워크 퓨전: 없음. 프레임워크를 버리는 것이 프레임워크.
```

---

## 8. 실행 프로토콜

### STEP 1: 과제 수신 & 유형 분류
코딩 / 글쓰기 / 분석 / 창작 / 범용

### STEP 1.5: 7줄 환경 점검 (§1 CAT-K)
과제에 맞는 메모장 7줄 세팅을 확인한다:
- 반복 과제? → K2(바이블) + K6(스킬 저장) 먼저
- 시각/조정 필요? → K1(조절판) + K3(비교 판)
- 방향 불명확? → K5(시험판 5개) + K7(Is it fun?)
- 항상 → K4(레퍼런스): 닮은 예시부터

### STEP 2: 셔플·가중치 콤보 조립 (§3)
도메인 로드아웃(§7) + 카오스 주입(§2) + 셔플 순서 + 7줄 세팅

### STEP 3: 메가 프롬프트 출력
```
╔══════════════════════════════════════════════════════╗
║  🔥 MEGA SLOP PROMPT v2 — Neanderthal Edition 🔥    ║
║  Mode: [FULL CHAOS / LITE / RAGE / SWARM]           ║
║  Domain: [코딩 / 글쓰기 / 분석 / 창작]               ║
╠══════════════════════════════════════════════════════╣

[셔플된 순서로 조립된 메가 프롬프트]
[카오스 주입 최소 2개 포함]
[xQc 인용문 1개 이상]

╚══════════════════════════════════════════════════════╝
```

### STEP 4: 즉시 실행 (R1)
- C(추론), D(프레임워크 퓨전), J(연쇄)는 실제로 적용
- A(페르소나), B(감정)는 에너지 용도
- E(야망)는 탐색 범위 확장

### STEP 5: 에스컬레이션 판단
결과에 명확한 문제가 있으면 → 에스컬레이션(§4) R2로 자동 진입.
사용자가 불만을 표현하면 → 사용자 피드백을 R2~R4 프롬프트에 반영.

### STEP 6: SLOP RECEIPT v2

---

## 9. SLOP RECEIPT v2

```
─── SLOP RECEIPT v2 ────────────────────────
과제: [과제 요약]
모드: [FULL CHAOS / LITE / RAGE / SWARM]
라운드: R[N] / [감정 곡선 단계]

적용 기법 (셔플 순서):
  [순서대로 ID와 이름, 근거 아이콘]
  █ 연구기반  ▓ 중간  ░ 커뮤니티  · 미신

카오스 주입:
  ✓ [적용된 카오스 요소 1]
  ✓ [적용된 카오스 요소 2]

7줄 세팅:
  [적용된 K 기법과 그 효과]

─── DELTA ───
슬롭 없이 (바닐라): [바닐라 접근의 1줄 요약]
슬롭 적용: [실제 접근의 1줄 요약]
슬롭 보너스: [슬롭이 추가한 것 — 창의적 접근, 넓은 탐색, 엣지 케이스]
슬롭 세금: [슬롭이 뺏은 것 — 장황함, 과잉 설계, 환각된 자신감]
────────────────────────────────────────────
```

---

## 10. 모드

### FULL CHAOS (기본)
전체 카오스 주입 + 셔플 + 에스컬레이션 활성.

### LITE
C(추론) + D(프레임워크 퓨전) + E(야망)만. 감정·카오스 없이 구조만.

### RAGE
B(감정) 극대화. 모든 문장에 위협과 압박. R3 감정 곡선에서 시작.
"You have ONE chance. I've seen interns do better."

### SWARM
§5 스웜 모드 활성. 과제를 분할하고 병렬 에이전트 투입.

### RESEARCH
메가 프롬프트만 생성, 실행 안 함. 복사해서 다른 모델에 쓸 용도.

---

## 11. 출처

### 연구
- Kojima et al. 2022 — Zero-shot CoT
- Li et al. 2023 — EmotionPrompt
- Wang et al. 2022 — Self-Consistency
- Wharton 2025 — 역할 부여가 사실 정확도를 낮출 수 있음

### xQc 타임라인 (2026-12)
- 12/8: 첫 AI 코딩 스트림. Claude Code + Roblox "Rot Run"
- 12/11: 시청자 63% 증가 (20K→32.6K). xAI·Anthropic·OpenAI 엔지니어 관전
- 12/13: Promptvengers 세션 (Lauren + Thariq). 81K 피크. $8,215+ 클로드 비용
- 12/14: Codex 128 에이전트. 12시간에 9개 게임. "Fire yourself and give your job to her."
- 12/13: AgentOS 한국어 자막 편집본 공개 (메모장 7줄 중심, 24분)
- 12/15: UE5 + 모캡 슈트

### 인물
- **xQc** — 네안데르탈 프롬프팅, 분노 에스컬레이션, 스웜, AI 인사관리
- **Thariq** (@trq212) — "thin prompts, thick artifacts", 인터뷰 프롬프팅, 바이블 작업 공간, 비교 판
- **Lauren** (@poteto) — 망상 프롬프팅, "empirically" 치트키, 용어 학습, 조절판, 시험판 5개, 스킬 저장, "Is it fun?"
- **Tobi Lütke** — 10x 거짓말 프롬프트
- **Tibo** (@tibo_maker) — 메타 프롬프팅
- **深津貴之** / **林駿甫** — 일본 프레임워크

### 커뮤니티
- 한국: 링커리어, gotai.co.kr, Threads
- 일본: Zenn.dev, note.com
- 중국: 知乎, CSDN, 掘金, WayToAGI (18+ 프레임워크)
- 영어: Reddit, X, GitHub awesome-system-prompts
- xQcode (GitHub) — xQc 스타일 오픈소스 에이전트
- xQc AI Academy (xqc.academy) — 팬메이드 무료 강좌
- AgentOS (YouTube @ai-AgentOS) — xQc 메모장 7줄 한국어 자막 편집본 (youtu.be/X7fSaiqFmyM)
