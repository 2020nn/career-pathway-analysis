# Standing Instructions, Compliance Checks and Human Review

**[English](#) | [한국어](#한국어)**

> **Status:** The rules in section 1 were already in use during this project, and the problems in section 4 are real corrections I made. The compliance block (section 2), the review levels (section 3) and the rule for updating instructions (section 4) were designed at the end of the project as lessons for later work. The same thinking led to the automated checks and answer-key comparison in [SAM-software-licence-review](https://github.com/2020nn/SAM-software-licence-review).

## Why this exists

The same rules came up in almost every request: read the master resume first, do not overstate my role, keep LinkedIn and the master resume in sync. Repeating them by hand meant some were occasionally forgotten. So the recurring rules are written once as **standing instructions** that apply to every session.

Writing a rule down does not guarantee it is followed, and AI output quality varies from one draft to the next. So the process has three parts:

```
Standing instructions → Output with a compliance block → Human review → Failure log → Update instructions
        ^                                                                                      |
        └──────────────────────────────────────────────────────────────────────────────────────┘
```

## 1. Standing instructions

| Rule | Applies to | Why |
|---|---|---|
| Read the latest master resume before drafting anything | Resumes, cover letters, LinkedIn | It is the single source of truth |
| Use only facts that are in the master resume. Do not invent or inflate | All career documents | Honesty, and every line must be defensible in an interview |
| Describe support work as support ("supported", "participated in"), not ownership ("led", "owned") | All career documents | AI drafts tended to overstate my role |
| Use job titles only, with no classification grades | Resumes, cover letters | Consistent presentation |
| When LinkedIn wording changes, update the master resume to match | LinkedIn edits | The two must never contradict each other |
| Run a fit check against the target role families before drafting | Job applications | Spend time only on applications that move me towards the target |
| Follow draft → rebuttal → verification → final | Important documents | A single pass produces confident but overstated writing ([workflow](application-workflow.md)) |
| Take no external action without my approval | Applications, profile changes, messages | I own every decision |
| Do not store third-party personal data | Research | Data minimisation ([governance](../governance/ai-use-governance.md)) |

## 2. Compliance check: were the instructions applied? *(lesson for later work)*

An instruction can be skipped silently. So every career document ends with a short compliance block, filled in by the AI:

```
Instruction check
- Master resume read: yes (version or date)
- Claims not found in the master resume: none / [list]
- Ownership verbs (led, owned, managed, responsible for): none / [list with justification]
- Classification grades used: none
- LinkedIn ↔ master resume update needed: yes / no
- Remaining uncertainties: [list]
```

The block is a self-report, not proof. It tells me where to look, and section 3 checks whether it is true.

## 3. Human review *(review levels: lesson for later work)*

Review effort is matched to the risk of the output.

| Output | Review level |
|---|---|
| Anything that leaves my hands (a submitted application, a public LinkedIn change) | Full review |
| Internal drafts | Quick review (steps 1 and 2, changed lines only) |
| Research summaries | Spot-check two or three sources against the summary |

**Full review (about 10 minutes):**

1. **Trace every fact.** For each claim, number, date and organisation, find it in the master resume. Anything I cannot find is removed.
2. **Scan for overstatement.** Search for ownership verbs such as *led, owned, managed, responsible for, spearheaded* and confirm each one against what actually happened.
3. **Check consistency.** Titles and dates match LinkedIn and the master resume.
4. **Check fit.** The document addresses the top three requirements of the job description.
5. **Interview test.** Could I explain and defend every line if asked in an interview? If not, rewrite or remove it.
6. **Verify the compliance block.** If it says "no grades used" or "no unsupported claims", confirm that it is true.

## 4. Failure log: turning problems into better instructions

When a review finds a problem, I record it. For later work: if the same kind of problem appears twice, the related instruction is added or made stricter. The cases below are corrections already made during this project.

| Problem found | Rule it relates to | Fix |
|---|---|---|
| Headline described me as an "IT compliance and governance professional" | No overstatement | Changed to "IT and compliance professional", because my title was not a governance title |
| "Audit work for the IT Governance team" | Support vs ownership | Changed to "supported the IT Governance team" |
| Migration work described as if I led it | Support vs ownership | Changed to "participated in pre-go-live testing" |
| An assumption written as a fact | Only verified facts | Removed, or labelled as an estimate |

These cases are also described in [Repositioning process](../progress/profile-repositioning.md).

## What this shows

This is a small control cycle: a policy (standing instructions), an evidence step (the compliance block), an independent check (human review) and continual improvement (the failure log). It is the same pattern used to govern any process where the output cannot be trusted by default.

---

## 한국어

# 고정 지시사항, 적용 확인, 사람의 검수

> **상태:** 1장의 규칙은 이 프로젝트 동안 이미 사용했고, 4장의 문제들은 실제로 제가 고친 사례입니다. 적용 확인 블록(2장), 검수 수준(3장), 지시사항 수정 규칙(4장)은 프로젝트를 마치며 다음 작업을 위한 교훈으로 설계했습니다. 같은 생각이 [SAM-software-licence-review](https://github.com/2020nn/SAM-software-licence-review)의 자동 점검과 정답 대조로 이어졌습니다.

### 왜 만들었나

거의 모든 요청에서 같은 규칙이 반복됐습니다. 마스터 이력서를 먼저 읽을 것, 제 역할을 과장하지 말 것, LinkedIn과 마스터 이력서를 맞출 것 등입니다. 매번 손으로 다시 말하다 보니 가끔 빠지는 규칙이 생겼습니다. 그래서 반복되는 규칙은 **고정 지시사항(standing instructions)**으로 한 번 적어 두고 모든 세션에 적용되게 했습니다.

하지만 규칙을 적어 둔다고 항상 지켜지는 것은 아니고, AI 결과물의 품질도 매번 다릅니다. 그래서 과정을 세 부분으로 나눴습니다.

```
고정 지시사항 → 적용 확인 블록이 붙은 결과물 → 사람의 검수 → 실패 기록 → 지시사항 수정
      ^                                                                          |
      └──────────────────────────────────────────────────────────────────────────┘
```

### 1. 고정 지시사항

| 규칙 | 적용 대상 | 이유 |
|---|---|---|
| 무엇을 쓰든 최신 마스터 이력서를 먼저 읽는다 | 이력서, 커버레터, LinkedIn | 단일 기준 자료이기 때문 |
| 마스터 이력서에 있는 사실만 쓴다. 지어내거나 부풀리지 않는다 | 모든 경력 문서 | 정직성, 그리고 모든 문장을 면접에서 설명할 수 있어야 함 |
| 지원 업무는 지원으로("supported", "participated in") 쓰고, 주도한 것처럼("led", "owned") 쓰지 않는다 | 모든 경력 문서 | AI 초안이 제 역할을 과장하는 경향이 있었음 |
| 직함만 쓰고 직급 등급은 쓰지 않는다 | 이력서, 커버레터 | 일관된 표기 |
| LinkedIn 표현이 바뀌면 마스터 이력서도 똑같이 고친다 | LinkedIn 수정 | 두 문서가 서로 어긋나면 안 됨 |
| 초안 작성 전에 목표 직무군과의 적합성을 점검한다 | 지원서 | 목표에 다가가는 지원에만 시간을 씀 |
| 초안 → 반박 → 검증 → 최종 순서를 따른다 | 중요한 문서 | 한 번에 쓰면 자신감 있지만 과장된 글이 나옴 ([워크플로](application-workflow.md#한국어)) |
| 제 승인 없이 외부 행동을 하지 않는다 | 지원, 프로필 수정, 메시지 | 모든 결정은 제가 함 |
| 제3자의 개인정보를 저장하지 않는다 | 리서치 | 데이터 최소화 ([거버넌스](../governance/ai-use-governance.md#한국어)) |

### 2. 적용 확인: 지시사항이 실제로 적용됐나? *(다음 작업을 위한 교훈)*

지시사항은 조용히 빠질 수 있습니다. 그래서 모든 경력 문서 끝에 AI가 채우는 짧은 확인 블록을 붙입니다.

```
지시사항 확인
- 마스터 이력서 확인: 예 (버전 또는 날짜)
- 마스터 이력서에 없는 내용: 없음 / [목록]
- 주도 표현 (led, owned, managed, responsible for): 없음 / [목록과 근거]
- 직급 등급 사용: 없음
- LinkedIn ↔ 마스터 이력서 수정 필요: 예 / 아니오
- 남은 불확실성: [목록]
```

이 블록은 AI의 자기 보고일 뿐 증거가 아닙니다. 어디를 봐야 할지 알려줄 뿐이고, 그게 사실인지는 3단계에서 확인합니다.

### 3. 사람의 검수 *(검수 수준: 다음 작업을 위한 교훈)*

검수의 강도는 결과물의 위험도에 맞춥니다.

| 결과물 | 검수 수준 |
|---|---|
| 밖으로 나가는 것 (제출하는 지원서, 공개되는 LinkedIn 수정) | 전체 검수 |
| 내부 초안 | 빠른 검수 (1·2단계를 바뀐 줄에만) |
| 리서치 요약 | 출처 2~3개를 골라 요약과 대조 |

**전체 검수 (약 10분):**

1. **모든 사실 추적.** 주장, 숫자, 날짜, 회사 정보를 하나씩 마스터 이력서에서 찾습니다. 찾을 수 없으면 뺍니다.
2. **과장 표현 찾기.** *led, owned, managed, responsible for, spearheaded* 같은 주도 표현을 검색해서 실제 있었던 일과 맞는지 하나씩 확인합니다.
3. **일관성 확인.** 직함과 날짜가 LinkedIn, 마스터 이력서와 일치하는지 봅니다.
4. **적합성 확인.** 채용공고의 핵심 요건 세 가지를 다루고 있는지 봅니다.
5. **면접 테스트.** 면접에서 질문받으면 모든 문장을 설명하고 방어할 수 있는지 봅니다. 못 하겠으면 고치거나 뺍니다.
6. **확인 블록 검증.** "직급 등급 없음", "근거 없는 주장 없음"이라고 돼 있으면 정말 그런지 확인합니다.

### 4. 실패 기록: 문제를 더 나은 지시사항으로

검수에서 문제가 나오면 기록합니다. 다음 작업에서는 같은 종류의 문제가 두 번 나오면 관련 지시사항을 추가하거나 더 엄격하게 고칩니다. 아래는 이 프로젝트 동안 이미 고친 사례입니다.

| 발견한 문제 | 관련 규칙 | 수정 |
|---|---|---|
| 헤드라인에 "IT compliance and governance professional"이라고 씀 | 과장 금지 | 제 직함이 거버넌스 직함이 아니어서 "IT and compliance professional"로 수정 |
| "IT 거버넌스 팀의 감사 업무를 맡았다" | 지원 vs 주도 | "IT 거버넌스 팀을 지원했다"로 수정 |
| 시스템 전환 업무를 주도한 것처럼 씀 | 지원 vs 주도 | "오픈 전 테스트에 참여했다"로 수정 |
| 추측을 사실처럼 씀 | 확인된 사실만 | 삭제하거나 추정이라고 표시 |

이 사례들은 [재구성 과정](../progress/profile-repositioning.md#한국어)에도 나와 있습니다.

### 이것이 보여주는 것

작은 통제 순환입니다. 정책(고정 지시사항), 증거(확인 블록), 독립적인 점검(사람의 검수), 지속적인 개선(실패 기록)으로 이루어져 있습니다. 결과물을 기본적으로 믿을 수 없는 모든 프로세스를 관리할 때 쓰는 것과 같은 구조입니다.
