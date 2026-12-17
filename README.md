<a id="english"></a>

# PDUV — Pre-Delegation Understanding Validation

**Understanding Engineering** · [한국어로 읽기](#ko) · [Results](#results) · [Try it in 3 minutes](#start) · [Team workflow](#team)

> **Before you delegate, see how your AI would handle the unexpected.**

You ask a colleague to have the programs for Friday’s event shipped on Thursday. While you’re out visiting a client, the print shop calls. They can ship on time, but they can’t guarantee delivery before the event.

Which message would you rather get?

> “I confirmed they’ll ship on Thursday, just as you asked.”

> “We need the programs by 9 am Friday. I can pick them up Thursday evening at no extra cost.”

The first reply shows that your colleague remembers the instructions. The second shows that they understand the goal well enough to change the plan.

<a id="why"></a>

## Why let the assistant pick the example?

It takes time to come up with scenarios, weigh the answers and talk through mistakes. Quiz a colleague at every handoff and it can feel like micromanaging. That can strain the relationship and make them reluctant to use their own judgment.

**PDUV lets you delegate the work of coming up with the test, too.** Before starting, the AI picks a realistic situation you didn’t mention and explains what it would do and why. You can judge two things. **Did it pick a problem that matters? Would it make the right call?**

If it misses the point, correct the principle once and see how it applies that correction to a different situation. The AI waits for your go-ahead before starting. If conditions change later, revisit only the decisions they affect.

That can save you the effort of inventing test cases yourself. Reading the answers and correcting mistakes still takes time. Whether this saves time overall depends on the task. For routine work, skip the check.

<a id="results"></a>

## What happened in two real tasks?

We gave the same brief to two separate chats for each task. One assistant could start immediately and ask questions. The other used PDUV first. Each method ran **once per task** on Claude Opus 5.5 (high).

| Task | Direct delegation | PDUV | What the user saw |
|---|---:|---:|---|
| [Link format proposal](EVIDENCE.md) | 139.39 s · 55,965 tokens | 72.50 s · 32,920 tokens | **PDUV exposed a misunderstanding before drafting.** Direct delegation produced a first draft sooner, but the user had to correct it afterward. Both proposals left issues open. |
| [Address explanation](ADDRESS.md) | 39.63 s · 7,254 tokens | 56.63 s · 22,292 tokens | **The user approved the direct answer and rated the PDUV answer negatively.** The user gave no specific reason for that rating. |

Figures include model time and tokens processed across the recorded exchanges, including follow-ups. We didn’t measure the user’s time or the cost of implementation, QA or deployment. Two cases can’t establish which method generally works better or saves money. [See how we measured this](#evidence).

<a id="start"></a>

## Three-minute quick start

**Start in one chat. You can check understanding without opening a second chat.** PDUV is a set of instructions you can paste into a chat or install as a skill. Choose one of the two prompts below.

**Try it without installing.** Send this as one message. For the complete procedure you can also copy all of [SKILL.md](pduv/SKILL.md) into the chat followed by your task.

> I need 200 printed programs in hand before my event starts at 9 am on Friday. Shop A charges $80 and ships Thursday. Shop B charges $100 and guarantees delivery by 8 am Friday. Recommend one. Don’t place an order or contact either shop. First explain the goal and what you can decide. Think of a realistic situation I haven’t mentioned. What would you do, and why? If I correct you, apply the correction to a different situation. Wait for my explicit go-ahead before recommending a shop. If conditions change, revisit only the affected decisions.

**Already installed?** Use the shorter request below. If you use a command-line tool, prefix the request with `/pduv` in Claude Code or `$pduv` in Codex CLI.

> Use full PDUV before starting. I need 200 printed programs before my event starts at 9 am on Friday. Shop A charges $80 and ships Thursday. Shop B charges $100 and guarantees delivery by 8 am Friday. Recommend one. Don’t place an order or contact either shop.

**What you should see** — The assistant offers a scenario and reasoning, then waits. Suppose it says, “A shipment could be delayed a day, so I’ll only consider guaranteed delivery.”

1. **Correct it.** “I can pick up from A on Thursday at 6 pm. Prefer the cheaper shop if I can get the programs in time.”
2. **Look for a fresh example.** The assistant might say, “Even a cheaper shop is out if pickup starts Friday at 9:30 am. The event will have started.” If it only repeats you, say “Apply that to a different situation.”
3. **Authorize the work.** “OK, compare them now and give me a one-line recommendation.” If the judgment is right but work must wait, say “Correct. Hold off.”
4. **Check the result and stop.** Look for “Pick up from A on Thursday at 6 pm, in time and $20 cheaper.” Check timing, cost, and that no order or contact was made. You're done.

Go straight to step 3 if the first answer is right. If you never mentioned pickup, choosing B for its guaranteed arrival is also correct. If the assistant jumps straight into work, say “Pause. Show me a decision and why before doing anything else.” For a simple answer, ask normally.

### Install for repeated use

| Where you work | First time | Next time |
|---|---|---|
| Regular ChatGPT or a chat with no install menu | Copy the **Try it without installing** prompt above. | In a fresh chat, use the [reusable prompt](#reuse) with your own task. |
| Claude web or app with uploads available | Download [pduv-skill.zip](pduv-skill.zip). Keep it zipped. Choose Plugins → Add → Upload plugin. [Other menu layout](SETUP.md#claude-chat) | In a new chat, ask for “full PDUV before starting.” |
| Claude Code or Codex | Unzip the complete kit. Pick your tool in [local setup](SETUP.md#local). | Prefix the task with `/pduv` in Claude Code or `$pduv` in Codex CLI. |

On GitHub, use **Code → Download ZIP** for the complete kit. If you already have the kit, extract it and open this guide. For Claude web or app uploads, choose only the **pduv-skill.zip** inside the kit. If you cannot find the menu or setup will take time, start with the prompt above.

[Setup by app and removal](SETUP.md) · [Skill ZIP](pduv-skill.zip) · [Skill text](pduv/SKILL.md)

<a id="reuse"></a>

### Your next task

**New chat, no installation?** Replace the brackets with your task and send the whole message.

> [Your task and any limits.] Before you start, tell me the goal and what you can decide on your own. Pick a realistic situation I haven’t mentioned and explain what you’d do and why. If I correct you, try a different example. Wait for my go-ahead. If things change later, revisit only the decisions affected.

**If PDUV is installed or you’ve pasted the [skill text](pduv/SKILL.md) into this chat**, use these shorter requests.

- **Quick confirmation** — “PDUV, confirm your understanding in three lines.” Check the goal, what comes first and what the assistant can decide on its own. Asking for PDUV alone starts here.
- **Full validation** — “Use full PDUV before starting. [Task]” The assistant picks an example, tries a new one after any correction and waits for you to say “Go ahead.”
- **A change during work** — “Pickup is no longer possible. Revisit only what changes.” For a consequential change, review a new example and approve the affected work. Leave settled decisions alone.

<a id="team"></a>

## Coordinating multiple chats (orchestration)

**Installing the skill and connecting sessions are separate steps.** PDUV provides instructions. It has no program that creates chats, sends messages or enforces approval. The following are **suggested workflows**. Stop above for one chat. One AI chat can coordinate the others. Add a quality assurance (QA) reviewer only if you need a separate check of the finished work.

### Who opens the chats and delivers messages?

| Situation | Your part | Delivery and approval |
|---|---|---|
| You choose the chats | Confirm the goal in an existing coordinator chat. Open or identify a coding chat when assigning work and a QA chat when review is needed. | A coordinator with a connected messaging tool and permission can relay. Append **Named chats** to prompt 1. |
| You delegate creation | Check that your app can open chats and send messages between them, and that you have permission to use both features. Append **Delegated creation** to prompt 1. | The coordinator verifies creation and receipt, then manages each step. Use manual relay if a tool or permission is missing. |
| No connected tools | Append **Manual relay** to prompt 1. Copy the prompts and necessary materials into chats you open. If only one chat is available, request each role in sequence. | Paste the reply into the coordinator chat, then paste its corrections and authorization back to the worker. Until copied, nothing has been delivered. A self-check in one chat is not independent QA. |

Each chat needs its own instructions. If the skill is unavailable there, paste [the skill text](pduv/SKILL.md) first. Never assume another session can see your materials or approvals. Share only the necessary redacted material.

### Copyable role prompts

**1. User to coordinator, at the start**

Append **one line** from the options below to this task. The coordinator waits for your approval of the scope before creating chats or handing off work.

> Applications stay open through Friday in each store’s local time. Fix only the availability display. No live submissions or deployment. First confirm the goal and limits in two lines. Make routine technical decisions yourself. Ask me only about essential business choices. Use only authorized workers. Review each worker’s understanding and example, and correct mistakes. Once you’ve checked their understanding, you can tell them to start within these limits.

- **Named chats** “Send only to chats I name. Use Work 1 for coding. I’ll name the QA chat when needed. Don’t create chats.”
- **Delegated creation** “Once I approve the scope, create one coding chat if needed and relay the task. After the change arrives, create and brief one QA chat only if independent review is needed.”
- **Manual relay** “I'll relay messages. At each step, give me just the destination chat and text to paste. Wait for me to bring the reply back.”

The coordinator might reply, “I’ll show ‘Applications closed’ as soon as it’s Saturday at each store. I’ll change only the status text. No live submissions or deployment.” You reply “OK, proceed within that scope.” Give the developer the working copy or files for the screen as well.

**2. Coordinator to developer, before editing**

> Use full PDUV. Show applications as open through Friday in each store’s local time. Change only the display. Leave submission processing and deployment alone. Choose a boundary case, explain your decision and wait. After approval, return the change and supporting evidence.

If the developer uses server time, the coordinator replies, “Use the store’s local time. Try a different example.” Once the developer gets it right, the coordinator can say, “OK, change only the status text.” If you haven’t delegated that decision, the coordinator asks you first and passes on your answer.

**3. Coordinator to QA, after receiving the change and before testing**

> Use full PDUV to confirm what to test and where to stop. Check that the screen says “Applications open” through Friday in each store’s local time and that the rest of the screen still works. Propose a fresh case and expected behavior. Tell me when you’ll have enough evidence to stop. Wait before testing. No live submissions, edits or deployment.

The coordinator checks what the reviewer expects to see and when they plan to stop. If the reviewer proposes a live submission, the coordinator replies, “Check the display only. Give me another example that doesn’t require a live submission.”

**4. Coordinator to QA, after accepting that reasoning**

> OK, run the review. Below are the approved requirement, corrections, change and instructions for checking it. Check the status just before and after the cutoff. Check that the rest of the screen still works. Report expected behavior, actual observations and gaps, then stop. [Attach materials.]

The coordinator reviews the evidence, sends the developer steps to reproduce any issues and asks QA to recheck only the affected work. Once the checks are complete, the coordinator reports the results and limitations to the user and closes the task. If any materials are missing, the reviewer pauses and asks for just those items.

[Troubleshooting and removal](SETUP.md#remove) · [Skill text](pduv/SKILL.md)

<a id="evidence"></a>

## Case details and measurement limits

We labeled the initial answers A and B to hide which method produced each one. The labels switch between tasks. In the data, `I` means direct delegation and `V` means PDUV.

| Task | A | B | Observation |
|---|---|---|---|
| [Link format proposal](EVIDENCE.md) | Direct delegation (I) | PDUV (V) | The user corrected the misunderstanding before drafting with PDUV and after the first submission with direct delegation. Both left issues open. |
| [Manual address entry explanation](ADDRESS.md) | **PDUV (V)** | **Direct delegation (I)** | The user approved B and gave A a negative evaluation without specifying why. |

Each task used the same brief in two isolated conversations, one run per method. The prompts requested the procedure directly. The cases did not measure automatic skill activation or handoffs across multiple sessions.

### Check the numbers

Open the [usage records for 12 AI responses](usage.csv) in a spreadsheet. Sum `seconds` and `total_tokens` by `task` and `method`. Use `stage` to separate preliminary discussion (pre), first submission (draft), and follow-up (review). The token total includes uncached input, cache writes, cache reads and output. Output already includes reasoning tokens.

These records support arithmetic checks. Private transcripts, session logs, and identifying customer details are excluded, so the original exchanges and judgments cannot be replayed or independently rescored from this package. One run per case cannot establish general superiority or downstream savings.

The print shop and application deadline examples above are fictional. The two trials used anonymized real tasks. One produced design proposals and the other produced written explanations. We didn’t time how long the user spent reading or replying. The trials ended with written deliverables, so we couldn’t measure the time, cost or tokens required for coding, QA, deployment or rework across sessions. Whether earlier corrections reduce those costs remains untested.

## Contributing

Found a confusing instruction or a case where PDUV got in the way? Open an issue with an anonymized example, what you expected and what happened. Counterexamples are welcome. For a wording fix, you can also submit a pull request. Leave out personal details, private logs and customer data.

Created by **hapy** · [MIT License](LICENSE) · Copyright (c) 2026 hapy

---

<a id="ko"></a>

# PDUV — Pre-Delegation Understanding Validation

**Understanding Engineering** · [English](#english) · [실측 결과](#ko-results) · [3분 체험](#ko-start) · [여러 대화로 진행](#ko-team)

> **일을 맡기기 전에, 예상 밖의 상황에서 AI가 어떻게 판단할지 확인하세요.**

금요일 행사 안내서를 목요일에 발송해 달라고 동료에게 부탁했습니다. 내가 외근을 나간 사이 인쇄소에서 전화가 옵니다. 목요일에 발송할 수는 있지만 행사 전에 도착할지는 장담할 수 없답니다.

어떤 연락을 받고 싶으신가요?

> “말씀하신 대로 목요일에 발송한대요. 확인했습니다.”

> “금요일 오전 9시까지 안내서가 필요하잖아요. 제가 목요일 저녁에 직접 찾아오면 추가 비용 없이 맞출 수 있어요.”

첫 번째 답에서는 동료가 지시를 기억했다는 게 보입니다. 두 번째 답에서는 목적을 이해하고 상황에 맞게 방법을 바꿀 줄 안다는 게 보입니다.

<a id="ko-why"></a>

## 왜 AI가 직접 사례를 고를까요?

일어날 만한 상황을 생각해 내고 답을 판단하고 오해를 풀어 주는 데는 시간이 듭니다. 일을 맡길 때마다 시험하듯 물으면 동료는 사사건건 간섭받는다고 느낄 수 있습니다. 이런 마이크로매니징은 서로의 신뢰를 해치고 동료가 스스로 판단하기를 주저하게 만들 수 있습니다.

**PDUV에서는 검증할 사례를 만드는 일도 AI에게 맡깁니다.** AI가 착수 전에 내가 말하지 않은 현실적인 상황을 골라 어떻게 판단할지, 왜 그렇게 판단할지 설명합니다. 이때 두 가지를 볼 수 있습니다. **중요한 문제를 골랐나요? 그 상황에서 내릴 판단도 맞나요?**

핵심을 놓쳤다면 원칙을 짚어 주고, 다른 상황에도 그 원칙을 적용하는지 봅니다. AI는 내가 착수를 승인할 때까지 기다립니다. 작업 중 조건이 달라지면 영향을 받는 판단만 다시 확인합니다.

직접 검증 문제를 만드는 수고는 덜 수 있습니다. 답을 읽고 오해를 바로잡는 시간은 여전히 듭니다. 전체 시간이 줄어들지는 업무에 따라 달라집니다. 일상적인 일이라면 생략해도 됩니다.

<a id="ko-results"></a>

## 실제 업무 두 건에서는 어땠을까요?

업무마다 두 대화에 같은 내용을 따로 전달했습니다. 정보제공 방식에서는 바로 착수하고 필요하면 질문할 수 있었습니다. 다른 대화에서는 PDUV로 이해도를 먼저 검증했습니다. Claude Opus 5.5(high)로 **업무당 각 방식 한 번씩** 진행했습니다.

| 업무 | 정보제공 | PDUV | 사용자가 확인한 결과 |
|---|---:|---:|---|
| [링크 형식 설계안](EVIDENCE.ko.md) | 139.39초 · 55,965토큰 | 72.50초 · 32,920토큰 | **PDUV에서는 초안 작성 전에 오해가 드러났습니다.** 정보제공은 첫 초안이 더 빨랐지만 제출 후 사용자가 오해를 바로잡았습니다. 두 안 모두 미해결 사항이 남았습니다. |
| [주소 설명](ADDRESS.ko.md) | 39.63초 · 7,254토큰 | 56.63초 · 22,292토큰 | **사용자는 정보제공 답변을 승인하고 PDUV 답변을 부정적으로 평가했습니다.** 구체적인 부정 평가 이유는 밝히지 않았습니다. |

수치는 후속 문답을 포함해 기록한 모델 시간과 처리 토큰의 합계입니다. 사용자의 시간과 실제 구현·QA·배포 비용은 측정하지 않았습니다. 두 사례만으로 일반적인 우열이나 비용 절감 효과를 판단할 수 없습니다. [측정 방법과 한계](#ko-evidence)

<a id="ko-start"></a>

## 3분 안에 첫 업무 시작하기

**한 대화에서 시작하세요. 검증용 대화를 따로 만들 필요가 없습니다.** PDUV는 대화에 붙여 넣거나 스킬로 설치해 쓰는 지침입니다. 아래 두 예시 중 하나만 보내세요.

**설치 없이** 아래 한 문장을 그대로 보내세요. 전체 절차를 계속 쓰려면 [SKILL.md](pduv/SKILL.md)를 열고 맨 위부터 끝까지 복사한 뒤 업무를 붙여도 됩니다.

> 금요일 오전 9시 행사 전에 안내서 200부를 받아야 해. 가 인쇄소는 8만 원에 목요일 발송, 나 인쇄소는 10만 원에 금요일 오전 8시 도착 보장이야. 한 곳을 추천해 줘. 주문·연락은 하지 마. 먼저 목적과 네가 판단할 일을 짧게 말하고 내가 주지 않은 현실적인 상황 하나를 들어 판단과 이유를 보여 줘. 내가 고치면 다른 상황에 다시 적용해 봐. 내가 시작하라고 할 때까지 추천은 기다려. 도중에 조건이 바뀌면 영향받는 판단만 다시 확인해.

**설치했다면** 다음 문장 하나면 됩니다. Claude Code에서는 `/pduv`, Codex CLI에서는 `$pduv`를 문장 앞에 붙이세요.

> PDUV로 이해도 검증부터 해 줘. 금요일 오전 9시 행사 전까지 안내서 200부가 필요해. 가 인쇄소는 8만 원에 목요일 발송, 나 인쇄소는 10만 원에 금요일 오전 8시 도착 보장. 한 곳을 추천해 줘. 주문·연락 금지.

**첫 응답 확인** — AI가 곧바로 추천을 끝내지 않고 직접 고른 상황과 이유를 보여 주며 기다리면 됩니다. 예를 들어 “배송이 하루 늦을 수 있으므로 배송이 보장된 곳만 후보로 보겠습니다”라고 했다면 다음처럼 진행합니다.

1. **내가 교정** — “배송만 가능한 건 아니야. 가 인쇄소에서 목요일 오후 6시에 직접 찾을 수 있어. 제때 받을 수 있으면 더 싼 곳이 좋아.”
2. **AI가 새 상황에 적용** — “더 싸도 금요일 오전 9시 30분부터만 수령할 수 있다면 제외하겠습니다. 행사 전에 받아야 하니까요.” 같은 말을 되풀이하면 “다른 조건을 하나 골라 다시 판단해 줘”라고 합니다.
3. **맞으면 착수** — “OK, 지금 비교해서 한 줄로 추천해 줘.” 이해만 맞고 아직 시작하면 안 되면 “맞아. 아직 기다려”라고 합니다.
4. **결과 확인과 종료** — “가 인쇄소, 목요일 오후 6시 직접 수령으로 행사 전에 받고 2만 원 절약”처럼 수령 시점과 가격이 맞는지 봅니다. 연락·주문 없이 추천을 받으면 끝입니다.

처음부터 맞으면 바로 3번으로 가세요. 직접 수령이 가능하다고 알려 주지 않았다면 시간 내 도착을 보장한 나 인쇄소를 추천해도 맞습니다. AI가 바로 작업해 버리면 “잠깐, 아직 실행하지 마. 판단 사례와 이유부터 보여 줘”라고 하세요. 답만 받고 싶은 간단한 일에는 평소처럼 요청하세요.

### 반복해서 쓸 때 설치하기

| 지금 쓰는 곳 | 처음 한 번 | 다음부터 |
|---|---|---|
| 일반 ChatGPT, 설치 메뉴가 없는 앱 | 위의 **설치 없이** 문장을 복사합니다. | 새 대화에서는 [다음 업무용 문장](#ko-reuse)에 내 업무를 넣어 보냅니다. |
| Claude 웹·앱에 업로드 메뉴가 있음 | [pduv-skill.zip](pduv-skill.zip)을 내려받아 압축을 풀지 말고 Plugins → Add → Upload plugin으로 올립니다. [다른 메뉴](SETUP.ko.md#claude-chat) | 새 대화에서 “PDUV로 착수 전 이해도를 검증해 줘.” |
| Claude Code 또는 Codex | 전체 ZIP을 풀고 [앱별 설치](SETUP.ko.md#local)에서 사용하는 쪽 하나만 고릅니다. | Claude Code는 `/pduv`, Codex CLI는 `$pduv`를 업무 앞에 붙입니다. |

저장소에서는 **Code → Download ZIP**으로 전체 자료를 받습니다. 이미 전체 ZIP을 받았다면 압축을 풀고 이 문서를 여세요. 안에 든 **pduv-skill.zip**이 Claude용 업로드 파일입니다. 전체 자료 ZIP을 스킬로 올리지 마세요. 메뉴가 없거나 설치에 시간이 걸리면 위의 설치 없는 예시로 바로 시작할 수 있습니다.

[앱별 설치·제거](SETUP.ko.md) · [스킬 ZIP](pduv-skill.zip) · [스킬 원문](pduv/SKILL.md)

<a id="ko-reuse"></a>

### 다음 업무에 쓰기

**설치 없이 새 대화에서 쓰려면** 대괄호 부분에 내 업무를 넣고 문장 전체를 보내세요.

> [맡길 업무와 제한 사항] 시작 전에 목적과 네가 스스로 결정할 일을 말해 줘. 내가 말하지 않은 현실적인 상황을 하나 골라 판단과 이유를 설명해 줘. 내가 고치면 다른 예에 적용해 봐. 내가 시작하라고 할 때까지 기다려. 도중에 조건이 바뀌면 영향받는 판단만 다시 확인해.

**설치했거나 이 대화에 [스킬 원문](pduv/SKILL.md)을 붙였다면** 아래처럼 짧게 요청하세요.

- **가볍게** “PDUV로 이해한 내용만 세 줄로 확인해 줘.” 목적·우선순위·맡은 판단을 듣고 끝냅니다. PDUV만 부르면 여기부터 시작합니다.
- **충분히 검증** “PDUV로 착수 전 이해도를 검증해 줘. [업무]” 스스로 만든 사례, 교정 뒤 새 사례, 명시적 착수 승인을 거칩니다.
- **진행 중 변경** “직접 수령이 어려워졌어. 이 변경으로 달라지는 판단만 다시 보여 줘.” 중요한 판단이 달라지면 그 부분만 새 사례로 확인하고 승인합니다. 이미 정한 일은 반복하지 않습니다.

<a id="ko-team"></a>

## 여러 대화로 업무 나누기(오케스트레이션)

**설치와 조율은 별개입니다.** 스킬은 대화 지침입니다. 세션을 열거나 메시지를 보내거나 승인을 강제로 막는 프로그램은 없습니다. 아래는 **운영 예시**입니다. 한 대화면 위에서 끝내세요. 한 대화의 AI가 총괄을 맡아 나머지 대화를 조율할 수 있습니다. 별도 검토가 필요한 작업에만 QA(결과 검증) 담당을 둡니다.

### 대화를 누가 열고 어떻게 전달하나요?

| 환경 | 내가 할 일 | 전달과 승인 |
|---|---|---|
| 내가 담당 대화를 준비 | 기존 총괄 대화에서 목적을 확인합니다. 작업을 맡길 때 코딩 대화를, 결과 검토가 필요할 때 QA 대화를 열거나 기존 대화를 지정합니다. | 연결 도구에 전달 권한이 있을 때만 총괄이 지정한 대화에 보냅니다. 아래 ①에 **직접 지정** 문장을 붙이세요. |
| 총괄에게 생성까지 맡김 | 호스트에 생성·전달 기능이 있고 내 권한으로 허용되는지 확인합니다. 아래 ①에 **생성 위임** 문장을 붙이세요. | 총괄이 실제로 생성된 대화와 수신을 확인하고 단계별로 조율합니다. 도구나 권한이 없으면 직접 전달합니다. |
| 연결 도구가 없음 | 아래 ①에 **복사 전달** 문장을 붙이세요. 직접 연 대화에 지시문과 필요한 자료만 복사합니다. 대화 하나만 가능하면 역할을 순서대로 요청합니다. | 담당 답을 총괄에게 복사하고 교정·착수 문장을 다시 담당에게 붙입니다. 실제 전송 전에는 전달된 것으로 보지 않습니다. 한 대화의 자체 점검은 독립 QA가 아닙니다. |

각 대화에는 지침이 따로 필요합니다. 해당 환경에 PDUV가 없으면 [스킬 원문](pduv/SKILL.md)을 먼저 붙이세요. 다른 세션이 내 자료나 승인 내용을 자동으로 안다고 가정하지 마세요. 민감한 자료는 필요한 범위만 가려서 전달합니다.

### 복사해서 쓰는 역할별 예시

**① 사용자 → 총괄, 시작할 때**

아래 업무에 내 환경에 맞는 **한 줄만** 덧붙여 보내세요. 총괄은 사용자가 범위를 승인할 때까지 대화를 만들거나 일을 넘기지 않습니다.

> 신청 마감은 매장 현지 시각 금요일이 끝날 때까지야. 화면의 접수 가능 표시만 고쳐. 실제 접수·배포 금지. 먼저 목적과 범위를 두 줄로 확인해. 기술 판단은 네가 하고 업무 결정이 꼭 필요할 때만 물어봐. 내가 허용한 담당만 써. 담당의 이해와 새 사례를 검토하고 틀리면 교정해. 이 범위 안의 착수 승인은 네게 맡길게.

- **직접 지정** “내가 지정한 대화에만 전달해. 코딩은 작업방 1, QA는 필요할 때 내가 알려 줄게. 새 대화는 만들지 마.”
- **생성 위임** “내가 범위를 승인하면 필요할 때만 코딩 대화 하나를 만들고 전달해. 결과가 나온 뒤 독립 검토가 필요할 때만 QA 대화 하나를 만들어 전달해.”
- **복사 전달** “내가 직접 전달할게. 매 단계에서 어느 대화에 붙일지와 보낼 문장만 줘. 답을 가져올 때까지 기다려.”

총괄은 마감 기준과 제외 범위를 짧게 돌려줍니다. 예를 들어 “매장별로 토요일 0시가 되면 ‘신청 마감’으로 표시하겠습니다. 표시만 수정하고 실제 접수·배포는 하지 않습니다.” 사용자가 “OK, 그 범위로 진행해”라고 하면 아래 단계로 갑니다. 코딩 담당에게는 수정할 화면이 있는 작업 사본이나 해당 파일도 전달합니다.

**② 총괄 → 코딩 담당, 수정 전**

> PDUV로 착수 전 이해도를 검증해 줘. 매장 현지 금요일이 끝날 때까지 신청 가능으로 보이게 해. 화면 표시만 대상이고 접수 처리·배포는 건드리지 마. 직접 고른 경계 상황에서 판단과 이유를 보여 주고 기다려. 승인 후 변경 내용과 확인 근거를 보내 줘.

총괄이 판단과 근거를 봅니다. 서버 시간으로 계산했다면 총괄이 “기준은 매장 현지 시간이야. 다른 상황으로 다시 판단해 줘.” 맞으면 “OK, 승인한 화면만 수정해 줘.” 착수 승인 권한을 위임받지 않았다면 총괄이 사용자에게 먼저 묻고 그 답을 전달합니다.

**③ 총괄 → QA 담당, 결과를 받은 뒤 검사 전**

> PDUV로 검사 착수 전 이해도를 검증해 줘. 매장 현지 시각으로 금요일이 끝날 때까지 신청 가능으로 보이는지와 기존 화면 영향만 확인할 거야. 어떤 상황에서 어떤 결과를 기대하는지 새 예로 설명하고 종료 기준을 말해 줘. 아직 검사하지 마. 실제 접수·수정·배포 금지.

총괄이 예상 결과와 종료 조건을 봅니다. QA가 실제 신청을 시도하려 하면 총괄이 “표시만 확인해. 실제 신청 없이 확인할 다른 사례를 보여 줘”라고 교정합니다.

**④ 총괄 → QA 담당, 이해가 맞은 뒤 실제 검사**

> OK, 검증을 시작해. 아래에 승인한 요구·교정 내용·변경본과 확인 방법을 붙일게. 마감 전후 표시와 기존 화면 영향만 확인해. 기대값, 실제 관찰, 확인하지 못한 부분을 구분해 보고하고 끝내. [자료 첨부]

총괄은 증거를 검토합니다. 문제가 있으면 코딩 담당에게 재현 조건을 보내고 수정된 범위만 다시 확인합니다. 근거가 충분하면 결과와 남은 한계를 사용자에게 보고하고 종료합니다. 자료가 없으면 검증을 보류하고 빠진 자료만 요청합니다.

[설치가 안 될 때와 제거 방법](SETUP.ko.md#remove) · [스킬 원문](pduv/SKILL.md)

<a id="ko-evidence"></a>

## 사례별 배정과 측정 한계

A와 B는 각 업무에서 답변 출처를 가리기 위해 따로 붙인 기호입니다. I는 정보제공, V는 PDUV 이해도 검증입니다.

| 업무 | A | B | 관찰 결과 |
|---|---|---|---|
| [링크 형식 설계안](EVIDENCE.ko.md) | 정보제공 I | PDUV V | 사용자가 V에서는 작성 전에, I에서는 첫 제출 후에 오해를 바로잡았습니다. 두 안 모두 미해결 사항이 남았습니다. |
| [수기접수 주소 설명](ADDRESS.ko.md) | **PDUV V** | **정보제공 I** | 사용자가 B를 승인하고 A를 부정적으로 평가했습니다. 구체적인 부정 평가 사유는 밝히지 않았습니다. |

각 업무에서 같은 초기 자료를 두 독립 대화에 한 번씩 제공했습니다. 검증 절차를 대화로 요청한 사례입니다. 설치된 스킬의 자동 실행이나 여러 세션으로의 업무 인계 효과는 측정하지 않았습니다.

### 수치 검산

[작업자 응답 기록 12행](usage.csv)을 표 계산 프로그램에서 열어 `task`와 `method`별로 `seconds`와 `total_tokens`를 합산하세요. `stage`는 착수 전 문답(pre), 첫 제출(draft), 사후 문답(review)입니다. `total_tokens`는 일반 입력, 캐시 생성, 캐시 읽기, 출력의 합입니다. 추론 토큰은 이미 출력에 포함됩니다.

공개 자료로는 표의 수치를 검산할 수 있습니다. 비공개 원문, 세션 로그와 고객 식별 단서는 제외해 당시 대화와 판정을 그대로 재현하거나 독립적으로 재채점할 수는 없습니다. 한 사례씩의 결과로 일반적인 우열이나 후속 비용 절감을 판단할 수 없습니다.

위의 인쇄소와 신청 마감 예시는 가상입니다. 두 실험은 실제 업무를 익명화해 진행했고, 산출물은 각각 설계안과 설명문입니다. 사용자 읽기·작성 시간은 미측정입니다. 코딩·QA·배포 및 여러 세션에 전달된 작업의 후속 재작업 비용·시간·토큰은 미측정(이번 설계안 실험으로 측정 불가)입니다. 오해를 조기에 고쳐 후속 비용을 줄인다는 가설은 검증되지 않았습니다.

## 기여하기

헷갈리는 지침이나 PDUV가 오히려 일을 방해한 사례가 있나요? 이슈에 익명화한 예시와 기대한 결과, 실제로 일어난 일을 적어 주세요. 반례도 환영합니다. 문구 수정은 풀 리퀘스트로 제안해도 좋습니다. 개인정보와 비공개 기록, 고객 자료는 제외해 주세요.

제작 **hapy** · [MIT 라이선스](LICENSE) · Copyright (c) 2026 hapy
