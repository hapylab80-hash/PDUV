<a id="english"></a>

<p align="center"><strong>English</strong>　·　<a href="#ko">한국어</a></p>
<p align="center"><img src="pduv.svg" alt="PDUV" width="194"></p>
<p align="center"><strong>Pre-Delegation Understanding Validation</strong><br><sub>Understanding Engineering　·　hapy　·　MIT</sub></p>

<h1 align="center">Before you delegate, check for understanding.</h1>
<p align="center"><strong>Understanding verification isn't new. Its economics are.</strong><br>What’s changed is the cost of checking and when it’s practical to do it.</p>
<p align="center"><a href="#why">1. Why</a>　·　<a href="#what">2. What it is</a>　·　<a href="#my-workflow">3. How I use it</a>　·　<a href="#results">4. Results</a>　·　<a href="#try"><strong>5. Try it</strong></a></p>

<a id="why"></a>

## 1. Why I built PDUV

<a id="s1"></a>

### 1.1. “I understand” doesn’t tell you much

Think back to a time you handed off a task at work to a colleague, a new team member or someone who reports to you. You explained the context, the goal and how to go about it. They said they understood.

A few hours later, or perhaps the next day, you looked at the results. Some of what you saw surprised you.

- Some things went exactly as you’d hoped.
- On others, they followed your instructions to the letter and still missed the point.
- They spent far too long on details that barely mattered.
- When something unexpected came up, they made the wrong call.

Did they lack the skills to do the work? Not necessarily. They may have been perfectly capable of doing the job without fully understanding what you were trying to achieve or what should guide their decisions along the way.

**Knowing how to do the work is one thing. Knowing what to aim for is another.**

<a id="s2"></a>
<a id="s3"></a>

### 1.2. You find out who understands when something changes

Imagine you’ve just given someone on your team an assignment and headed out to meet a client. While you’re away, a customer changes what they want, the schedule slips, or two urgent tasks suddenly compete for the same afternoon. You never said what to do in any of those situations. Two people on your team might respond very differently.

| Employee A remembers the instructions | Employee B understands the purpose |
|---|---|
| Handles the situations you covered just fine. | Knows why the work matters and what it needs to achieve. |
| Isn’t sure how to decide when circumstances change. | Applies the same principles to situations you didn’t cover. |
| Calls you for a decision at the slightest change of plan. | Adjusts priorities as circumstances change. |
| Sometimes follows the instructions so literally that it defeats the purpose of the work. | Knows which decisions to make independently and when to check with you. |

Both could repeat your original instructions word for word. The difference isn’t how well they remember the instructions. **It’s how well they understand the goal and the principles behind your decisions, and whether they can apply them in a new situation.**

More detailed instructions can clear up some misunderstandings. But you can’t predict and spell out every situation and exception, and the more complex the work, the more ways things can change. Effective delegation means sharing the purpose and the principles that should guide decisions, then checking that the person doing the work has understood them. The same holds when you delegate to AI.

<a id="s4"></a>
<a id="s5"></a>

### 1.3. Why we so often skip the check

We know there’s value in checking. But first, there are **economic costs**. A thorough check means explaining the background and purpose, coming up with hypothetical situations and exceptions, asking how the other person would handle each one, evaluating their reasoning, correcting misunderstandings and using a fresh example to see whether the correction carries over. If every handoff requires that, the cost can eat up much of what you hoped to gain from delegating. So we often take “I understand” at face value and pay for any misunderstanding later, once the work is done.

There are **social costs**, too. Imagine your manager asking, every time they gave you an assignment, “What do you think I’m ultimately trying to achieve?”, “How would you decide if something unexpected happened?”, “What led you to that decision?”, “What if the circumstances were different?” and “That’s not what I meant. Come up with a new example to show me.” Each question might be reasonable, but hearing them over and over, you might feel your manager doubts your ability, has little respect for your expertise or wants to control every move you make. In a workplace that values autonomy and professional judgment, this can easily feel like micromanagement, and between peers even asking can strain the relationship. More scrutiny can erode trust, discourage people from speaking up, sap motivation and create conflict.

**When you delegate to a person, you have to weigh what you’ll learn from the check against what the act of checking might do to your relationship.**

<a id="s6"></a>
<a id="s7"></a>

### 1.4. AI changes both constraints

AI can misunderstand a task, too. What changes is the mix of costs that once limited how thoroughly you could check.

- **Economic constraints ease.** An AI can work through a large amount of background material, lay out what it thinks the goal and decision criteria are, imagine situations and exceptions you never described, explain what it would do in each, incorporate your corrections and generate a fresh example to show whether it can apply them. You can delegate much of the work of preparing the check to the very system you’re checking, and focus on judging the examples and correcting the reasoning they reveal.
- **Social constraints ease.** Asking an AI repeatedly to justify a decision, pointing out a misunderstanding or asking it to try again doesn’t risk someone’s pride, working relationships or trust in the same way. A level of scrutiny that might feel overbearing in a team can become a routine step before an AI starts work. Repeated corrections do bring technical risks of their own. An AI may become too eager to agree or change its wording without changing its reasoning.

Checking still costs something. You spend time reading, you have to think through the answers, and running the model has a cost. Even so, a thorough check may now be practical where it used to be out of reach.

One more thing matters here. **The AI’s choice of scenario is part of the test.** When you supply every question, you can only judge its answers. When the AI comes up with the case, you can see which situations and changes it considers important and what it would do in them. A misunderstanding shows up not only in wrong answers but in what the AI treats as a problem, which factors it weighs and what it dismisses. If it overlooks something, you can offer a counterexample or ask for an independent check.

**AI can lower the cost of doing the work. It also changes what it costs, and what it takes, to check for understanding before handing over the work.**

<a id="s8"></a>
<a id="s9"></a>

### 1.5. The goal is more autonomy, not more control

If you personally control every decision, there’s little room for an AI to exercise judgment. If you give it latitude without checking how it understands your goal and principles, it may take the work in the wrong direction. Checking for understanding helps you strike a better balance. You can see how the AI interprets the goal, what problems it notices, how it applies what you’ve told it and where it thinks its authority ends, and correct those judgments while there’s still time. A check up front can look like tighter control, but the point is to give you fewer reasons to step in once work is underway, and to prepare the AI to make decisions that serve your goal even when something unexpected happens.

A good answer up front doesn’t guarantee success. You still need controls on what the AI can do, automated tests, test harnesses, monitoring and a review of the finished work. Before those safeguards come into play, you can check whether the AI is starting with the right goal and the right principles.

**The goal is greater autonomy for the AI. Checking its understanding gives you a sound basis for granting it.**

This isn’t a vibe coding technique. PDUV isn’t tied to any particular programming language, AI model, development tool or industry. It applies wherever an AI needs to exercise judgment, from software development to market research, business strategy, workflow automation, data analysis and content creation. Not every task needs the same check. Decide whether and how thoroughly to check based on how much is uncertain, how much independent judgment the task calls for, how long the work will take and what a mistake might cost. Writing a better prompt only gets you so far. The real question is whether the AI understands the goal and what should guide its decisions well enough for you to trust it with the task.

**Don't just approve the plan. Verify the understanding behind it.**

<a id="what"></a>

## 2. What PDUV is

**PDUV (Pre-Delegation Understanding Validation) is a set of conversation instructions for checking whether an AI understands the goal and decision criteria before you hand it the work.** It isn’t a program. It’s a single page of text for the AI ([`pduv/SKILL.md`](pduv/SKILL.md)) that works in one chat. It doesn’t open chats, pass messages or block permissions.

| | Ordinary delegation | PDUV |
|---|---|---|
| Flow | Instruct → work starts | Instruct → check understanding → correct → approve → work starts |
| Check questions | You write them yourself, if at all | The AI picks a situation you didn’t mention |
| When misunderstandings get fixed | Often discovered after the result arrives | There’s a chance to fix them before work starts |
| Evidence of understanding | “I understand” | Applying a corrected principle to a different situation |

### The core check

1. **Goal and scope** — The AI briefly states the goal, what it will decide on its own and what it won’t do.
2. **A situation it chose** — The AI picks a realistic situation you didn’t mention, explains its decision and reasoning, and stops. Judge **which situation it chose** and **how it decided** separately.
3. **Apply the correction elsewhere** — If you correct it, the AI applies the corrected principle to a new situation under different conditions.
4. **Explicit approval** — Work starts only after you give the go-ahead. If the first answer is right, approve it without further questions.

If conditions change during the work, revisit only the decisions affected. For simple work that’s easy to fix, just delegate as usual.

<p align="center"><img src="flow-en.svg" width="840" alt="Delegate → Verify → Approve → Start"></p>

### A short example

You need 200 printed programs before 9 am Friday. Shop A charges $80 and ships Thursday. Shop B charges $100 and guarantees delivery by 8 am Friday.

1. **The situation the AI picks** — “A shipment could be delayed a day, so I’ll only consider guaranteed delivery.”
2. **Your correction** — “I can pick up from A on Thursday at 6 pm. Prefer the cheaper shop if I can get the programs in time.”
3. **Applied to a different situation** — “Even a cheaper shop is out if pickup starts Friday at 9:30 am. The event will have started.”
4. **Result after approval** — “Pick up from A on Thursday at 6 pm, in time and $20 cheaper.”

To try it yourself, use the prompts in [5. Try it yourself](#start).

<a id="my-workflow"></a>

## 3. How I actually use it

I use several AI models for software development, market research, business planning, data analysis and content creation.

In this work, I use PDUV not as a standalone prompting technique but as one part of the whole delegation process.

### 3.1. I use ChatGPT on the web as my main AI.

I use ChatGPT on the web as my main AI, and I especially prefer the fast-responding Instant or Medium models. They let me exchange a large number of messages in a short time.

Rather than giving the AI a task right away, I spend a lot of time in conversation first.

I explain the direction I have in mind and the reasons behind my judgments, and I review or push back on the AI’s opinions. Sometimes I discover problems I hadn’t considered and revise or develop my original thinking.

Along the way, context builds up that goes beyond simple task requirements: my experience, values, decision criteria, real-world constraints and past trial and error, things that are hard to capture in an initial work order.

**For me, talking with AI isn’t simple question and answer. It’s a process of context engineering.**

### 3.2. I keep work knowledge outside the conversation.

However many conversations I have with an AI, the context window has limits, and a new session means passing the existing context along again.

To compensate, I use the following tools.

| Tool | Purpose |
|---|---|
| Obsidian | Storing work materials and records |
| LLM Wiki | Organizing and updating work knowledge through AI |
| Graphify | Exploring relationships between documents and knowledge |

I care as much about why I made a decision, why I didn’t adopt the alternatives and what trial and error I went through as about what I finally decided.

In a new AI session, I have the AI explore these records to understand the background and decision criteria of the work.

### 3.3. I delegate the delegation itself to AI.

When you use several AIs at once, you end up relaying instructions between them, answering their questions and checking on progress.

I was using AI to automate work, yet I had become the one handling communication between AIs.

To solve this, I connected Paseo to ChatGPT on the web and built a separate local notification program.

**The multi-AI delegation setup I currently use**

```mermaid
flowchart TB
    U["Me (user)"] <--> M["ChatGPT on the web<br/>(Main AI)"]
    M <--> W["LLM Wiki / Graphify"]
    M <--> N["Local notification program"]
    M <--> P["Paseo"]
    P <--> D["Development AI"]
    P <--> Q["Review AI"]
    P <--> R["Market research AI"]
    P <--> B["Planning AI"]
```

The main AI distributes work based on the context built up in our conversations, chooses a model suited to each task and reviews progress and results.

Instead of managing every AI directly, I communicate with the main AI and step in where my judgment is needed.

### 3.4. I verify understanding before delegating.

No matter how much context I provide, if the main AI has misunderstood my intent, that misunderstanding can spread to the other AIs.

Even if the development AI faithfully carries out its instructions and the review AI passes every test, the finished result may be something I never wanted.

So I delegate work like this.

1. Build up the work context through thorough conversation with the main AI.
2. Verify the main AI’s understanding and correct what it got wrong.
3. Once I judge that it understands well enough, give it authority to delegate.
4. The main AI verifies each assigned AI’s understanding and hands over the work.
5. The main AI reviews progress and results.
6. I receive the final report and record important decisions and knowledge.

The key isn’t that I personally verify every AI’s understanding.

**It’s that, after verifying the main AI’s understanding, I also delegate the job of verifying the other AIs’ understanding.**

### 3.5. I confirm what doesn’t need to be done.

When you delegate to AI, work sometimes starts with a simple fix and expands endlessly into more research, tool building, testing and yet another problem to solve.

I personally call this a **Black Hole**.

Each step has a reasonable justification, but taken as a whole, the work sometimes drifts from its original purpose and wastes time and tokens.

So during understanding verification, I confirm not only what needs to be done but also what doesn’t, how far the AI can decide on its own and when the work should end.

---

The tools and setup I’ve described aren’t requirements for using PDUV. It works well in a single AI chat, and you can adapt and develop it for your own environment.

The ultimate goal of using PDUV isn’t to control AI more closely but **to grant it broader autonomy and reduce human intervention**.

<a id="results"></a>

## 4. Did it actually help?

**Of two real tasks, one favored PDUV and one didn’t.** We anonymized real tasks and gave the same brief to separate chats. Claude Opus 5.5 (high), **one run per method per task**. The comparison method, direct delegation, hands over the brief and lets the AI start right away and ask questions if it wants.

### 01　[Link format proposal](EVIDENCE.md) — favored PDUV

**PDUV surfaced the misunderstanding before drafting.** Direct delegation produced a first draft sooner, but the user had to correct it afterward. Both proposals left issues open.

| Method | Model time | Tokens |
|:--|--:|--:|
| Direct | 139.39 s | 55,965 |
| PDUV | 72.50 s | 32,920 |

### 02　[Address explanation](ADDRESS.md) — didn’t favor PDUV

**The user approved the direct answer and rated the PDUV answer negatively.** The user gave no specific reason for the negative rating.

| Method | Model time | Tokens |
|:--|--:|--:|
| Direct | 39.63 s | 7,254 |
| PDUV | 56.63 s | 22,292 |

<a id="evidence"></a>

### How we counted and what we didn’t measure

- We labeled the initial answers A and B to hide which method produced each one. In the link format proposal, A = direct and B = PDUV. In the address explanation, A = PDUV and B = direct. In the data, `I` means direct delegation and `V` means PDUV.
- Each task used the same brief in two isolated conversations, one run per method. The prompts requested the procedure directly. We didn’t measure automatic skill activation or handoffs across multiple sessions.
- Totals include recorded follow-ups. We didn’t time how long the user spent reading or replying. Both trials ended with written deliverables, so we couldn’t measure the time, cost or tokens required for coding, QA, deployment or rework across sessions.
- Whether earlier corrections reduce those costs remains untested. One run per method per task can’t establish general superiority or savings.
- The print shop and application deadline examples in this README are fictional. The two trials used anonymized real tasks. One produced design proposals and the other produced written explanations.

### Check the numbers

Open the [usage records for 12 AI responses](usage.csv) in a spreadsheet. Sum `seconds` and `total_tokens` by `task` and `method`. Use `stage` to separate preliminary discussion (pre), first submission (draft), and follow-up (review). The token total includes uncached input, cache writes, cache reads and output. Output already includes reasoning tokens.

These records support arithmetic checks. Private transcripts, session logs, and identifying customer details are excluded, so the original exchanges and judgments cannot be replayed or independently rescored from this package.

<a id="try"></a>

## 5. Try it yourself

<a id="start"></a>

### 5.1. Three minutes, no installation

Paste this message into your usual AI chat.

```text
I need 200 printed programs before 9 am Friday. Shop A charges $80 and ships
Thursday. Shop B charges $100 and guarantees delivery by 8 am Friday.
Recommend one. Don’t contact anyone or place an order.

First tell me the goal and what you can decide. Pick a realistic situation I
didn’t mention. What would you do and why? If I correct you, try a different
example. Wait for my go-ahead before recommending a shop.
```

**Look for a pause.** The AI should explain its example and wait. If it assumes delivery is the only option, try this correction.

```text
“I can pick up from A at 6 pm Thursday. I’d prefer the cheaper shop if I can
get the programs in time.”
```

Look for a different example. If the decision makes sense, say **“OK, compare them now.”** Check the timing and price in the recommendation, then stop. The full flow matches [the short example in section 2](#what).

- If it only repeats you, say “Apply that to a different situation.”
- If the judgment is right but work must wait, say “Correct. Hold off.”
- If the first answer is right, approve it without correcting. If you never mentioned pickup, choosing B for its guaranteed arrival is also correct.
- If the assistant jumps straight into work, say “Pause. Show me a decision and why before doing anything else.” For a simple answer, ask normally.

<a id="install"></a>

### 5.2. Install it in your setup

- **ChatGPT or any chat** · [Paste the skill text](pduv/SKILL.md) and add your task. [Chat instructions](SETUP.md#chatgpt)
- **Claude web or app** · Upload [the skill ZIP](pduv-skill.zip) without extracting it. [Upload steps](SETUP.md#claude-chat)
- **Claude Code or Codex** · Use **Code → Download ZIP** for the full kit. [Install locally](SETUP.md#local), then type `/pduv` or `$pduv` in the assistant’s chat.
- **Paseo, Orca or Herdr** · [Check which tool runs the session](SETUP.md#hosts).

[Desktop setup](SETUP.md#desktop) · [Troubleshooting and removal](SETUP.md#remove)

Once installed, one request is enough. If you use a command-line tool, prefix it with `/pduv` in Claude Code or `$pduv` in Codex CLI.

```text
Use full PDUV before starting. I need 200 printed programs before my event
starts at 9 am on Friday. Shop A charges $80 and ships Thursday. Shop B
charges $100 and guarantees delivery by 8 am Friday. Recommend one. Don’t
place an order or contact either shop.
```

<a id="reuse"></a>

### 5.3. Your next task

**New chat, no installation?** Replace the brackets with your task and send the whole message.

```text
[Your task and any limits.] Before you start, tell me the goal and what you
can decide on your own. Pick a realistic situation I haven’t mentioned and
explain what you’d do and why. If I correct you, try a different example.
Wait for my go-ahead. If things change later, revisit only the decisions
affected.
```

**If PDUV is installed or you’ve pasted the [skill text](pduv/SKILL.md) into this chat**, use these shorter requests.

- **Quick confirmation** — “PDUV, confirm your understanding in three lines.” Check the goal, what comes first and what the assistant can decide on its own. Asking for PDUV alone starts here.
- **Full validation** — “Use full PDUV before starting. [Task]” The assistant picks an example, tries a new one after any correction and waits for you to say “Go ahead.”
- **A change during work** — “Pickup is no longer possible. Revisit only what changes.” For a consequential change, review a new example and approve the affected work. Leave settled decisions alone.

<a id="team"></a>

### 5.4. Delegating across several AIs

**Installing the skill and connecting sessions are separate steps.** PDUV provides instructions. It has no program that creates chats, sends messages or enforces approval. The following are **suggested workflows**. Stop above for one chat. One AI chat can act as the main AI and coordinate the others. Add a quality assurance (QA) reviewer only if you need a separate check of the finished work.

#### Who opens each chat and passes messages?

**You choose the chats**  
Confirm the goal in an existing main AI chat. Open or identify a coding chat when assigning work and a QA chat when review is needed. A main AI with a connected messaging tool and permission can relay. Append **Named chats** to prompt 1.

**You delegate creation**  
Check that your app can open chats and send messages between them, and that you have permission to use both features. Append **Delegated creation** to prompt 1. The main AI verifies creation and receipt, then manages each step. Use manual relay if a tool or permission is missing.

**No connected tools**  
Append **Manual relay** to prompt 1. Copy the prompts and necessary materials into chats you open. If only one chat is available, request each role in sequence. Paste the reply into the main AI chat, then paste its corrections and authorization back to the worker. Until copied, nothing has been delivered. A self-check in one chat is not independent QA.

Each chat needs its own instructions. If the skill is unavailable there, paste [the skill text](pduv/SKILL.md) first. Never assume another session can see your materials or approvals. Share only the necessary redacted material.

#### Copy the main AI, developer and QA prompts

**1. User to main AI, at the start**

Append **one line** from the options below to this task. The main AI waits for your approval of the scope before creating chats or handing off work.

```text
Applications stay open through Friday in each store’s local time. Fix only
the availability display. No live submissions or deployment. First confirm
the goal and limits in two lines. Make routine technical decisions yourself.
Ask me only about essential business choices. Use only authorized workers.
Review each worker’s understanding and example, and correct mistakes. Once
you’ve checked their understanding, you can tell them to start within these
limits.
```

- **Named chats** “Send only to chats I name. Use Work 1 for coding. I’ll name the QA chat when needed. Don’t create chats.”
- **Delegated creation** “Once I approve the scope, create one coding chat if needed and relay the task. After the change arrives, create and brief one QA chat only if independent review is needed.”
- **Manual relay** “I'll relay messages. At each step, give me just the destination chat and text to paste. Wait for me to bring the reply back.”

The main AI might reply, “I’ll show ‘Applications closed’ as soon as it’s Saturday at each store. I’ll change only the status text. No live submissions or deployment.” You reply “OK, proceed within that scope.” Give the developer the working copy or files for the screen as well.

**2. Main AI to developer, before editing**

```text
Use full PDUV. Show applications as open through Friday in each store’s local
time. Change only the display. Leave submission processing and deployment
alone. Choose a boundary case, explain your decision and wait. After
approval, return the change and supporting evidence.
```

If the developer uses server time, the main AI replies, “Use the store’s local time. Try a different example.” Once the developer gets it right, the main AI can say, “OK, change only the status text.” If you haven’t delegated that decision, the main AI asks you first and passes on your answer.

**3. Main AI to QA, after receiving the change and before testing**

```text
Use full PDUV to confirm what to test and where to stop. Check that the
screen says “Applications open” through Friday in each store’s local time and
that the rest of the screen still works. Propose a fresh case and expected
behavior. Tell me when you’ll have enough evidence to stop. Wait before
testing. No live submissions, edits or deployment.
```

The main AI checks what the reviewer expects to see and when they plan to stop. If the reviewer proposes a live submission, the main AI replies, “Check the display only. Give me another example that doesn’t require a live submission.”

**4. Main AI to QA, after accepting that reasoning**

```text
OK, run the review. Below are the approved requirement, corrections, change
and instructions for checking it. Check the status just before and after the
cutoff. Check that the rest of the screen still works. Report expected
behavior, actual observations and gaps, then stop. [Attach materials.]
```

The main AI reviews the evidence, sends the developer steps to reproduce any issues and asks QA to recheck only the affected work. Once the checks are complete, the main AI reports the results and limitations to the user and closes the task. If any materials are missing, the reviewer pauses and asks for just those items.

### More detail

[Setup and troubleshooting](SETUP.md) · [Skill text](pduv/SKILL.md) · [Link format trial](EVIDENCE.md) · [Address explanation trial](ADDRESS.md) · [Usage records](usage.csv)

## Contributing

Found a confusing instruction or a case where PDUV got in the way? Open an issue with an anonymized example, what you expected and what happened. Counterexamples are welcome. For a wording fix, you can also submit a pull request. Leave out personal details, private logs and customer data.

Created by **hapy** · [MIT License](LICENSE) · Copyright (c) 2026 hapy

[↑ Back to top](#english)

---

<a id="ko"></a>

<p align="center"><a href="#english">English</a>　·　<strong>한국어</strong></p>
<p align="center"><img src="pduv.svg" alt="PDUV" width="194"></p>
<p align="center"><strong>Pre-Delegation Understanding Validation</strong><br><sub>Understanding Engineering　·　hapy　·　MIT</sub></p>

<h1 align="center">업무를 맡기기 전에, 이해했는지 검증하라.</h1>
<p align="center"><strong>Understanding verification isn't new. Its economics are.</strong><br>이해도 검증은 새로운 개념이 아니다. 달라진 것은 그 경제성과 실행 가능성이다.</p>
<p align="center"><a href="#ko-why">1. 왜 만들었나</a>　·　<a href="#ko-what">2. PDUV란</a>　·　<a href="#ko-my-workflow">3. 실제 활용</a>　·　<a href="#ko-results">4. 효과</a>　·　<a href="#ko-try"><strong>5. 직접 사용해 보기</strong></a></p>

<a id="ko-why"></a>

## 1. 왜 PDUV를 만들었는가?

<a id="ko-s1"></a>

### 1.1. "이해했습니다"라는 대답만으로는 알 수 없다

회사에서 동료나 후임, 부하직원에게 업무를 지시한 경험을 떠올려 보자.
업무의 배경과 목적을 설명하고, 처리 방법을 알려준다. 상대방은 이해했다고 답한다.
하지만 몇 시간 뒤, 혹은 다음 날 결과를 확인하면 예상과 다른 상황이 발생한다.

- 어떤 업무는 의도한 대로 처리했다.
- 어떤 업무는 지시사항을 따랐지만 근본 목적과 어긋났다.
- 어떤 업무는 중요하지 않은 부분에 지나치게 많은 시간을 사용했다.
- 어떤 업무는 예상하지 못한 상황에서 잘못된 판단을 내렸다.

상대방의 업무 수행 능력이 부족했던 것일까? 반드시 그렇지는 않다. 업무를 수행할 능력은 충분했지만, 업무의 목적과 판단 기준을 제대로 이해하지 못했을 수도 있다.

**업무를 수행할 수 있는 능력과 어떤 방향으로 업무를 수행해야 하는지 이해하는 능력은 서로 다르다.**

<a id="ko-s2"></a>
<a id="ko-s3"></a>

### 1.2. 진짜 이해는 예상 밖의 상황에서 드러난다

부하직원에게 업무를 지시하고 잠시 외근을 나갔다고 가정해 보자. 자리를 비운 사이 고객의 요구사항이 바뀌거나, 일정에 문제가 생기거나, 두 업무의 우선순위가 충돌한다. 이런 상황의 처리 방법은 지시하지 않았다. 이때 두 직원은 서로 다른 모습을 보일 수 있다.

| 직원 A: 지시사항을 기억하는 직원 | 직원 B: 업무의 본질을 이해하는 직원 |
|---|---|
| 지시받은 상황에서는 정상적으로 업무를 처리한다. | 업무를 수행하는 이유와 달성해야 할 목적을 알고 있다. |
| 기존 지시와 다른 상황이 발생하면 어떻게 판단해야 할지 모른다. | 새로운 변수가 발생하면 기존 판단 기준을 응용한다. |
| 사소한 변수에도 상급자에게 연락하여 판단을 요청한다. | 상황에 따라 업무의 우선순위를 유연하게 조정한다. |
| 때로는 지시사항을 기계적으로 적용하여 업무의 근본 목적을 훼손한다. | 스스로 판단할 상황과 상급자의 확인이 필요한 상황을 구분한다. |

두 직원 모두 최초의 지시는 정확하게 복창할 수 있다. 차이는 지시를 얼마나 잘 기억하느냐가 아니라, **업무의 목적과 판단 기준을 얼마나 깊이 이해하고 새로운 상황에 적용할 수 있느냐**에서 생긴다.

지시를 더 상세하게 쓰면 일부 오해는 줄일 수 있다. 하지만 실제 업무에서 생길 모든 상황과 예외를 미리 적어 둘 수는 없고, 업무가 복잡할수록 변수는 많아진다. 그래서 위임할 때는 목적과 판단 원칙을 공유하고, 상대가 그것을 제대로 이해했는지 확인해야 한다. 이 원리는 사람에게 맡길 때도, AI에게 맡길 때도 같다.

<a id="ko-s4"></a>
<a id="ko-s5"></a>

### 1.3. 그런데도 충분히 확인하지 못했던 이유

필요성을 몰라서가 아니다. 먼저 **경제적 비용**이 크다. 이해도를 세밀하게 검증하려면 관리자가 배경과 목적을 설명하고, 가상 상황과 예외를 설계하고, 상황마다 어떻게 판단할지 묻고, 답과 근거를 확인하고, 잘못된 이해를 교정하고, 새 사례로 다시 확인해야 한다. 맡길 때마다 이렇게 하면 검증 비용이 위임으로 얻는 이익을 상당 부분 상쇄한다. 그래서 우리는 종종 "이해했습니다"라는 답을 믿고 업무를 맡긴 뒤, 이해 부족으로 생긴 비용을 업무가 끝난 뒤에 지불한다.

**사회적 비용**도 있다. 상사가 업무를 줄 때마다 "이 업무의 근본적인 목적이 무엇이라고 생각하는가?", "예상하지 못한 상황이 생기면 어떻게 판단할 것인가?", "그 근거는 무엇인가?", "다른 조건이라면?", "방금 답은 내 의도와 다르다. 새 사례를 만들어 다시 설명해 보라"고 묻는다고 해 보자. 하나하나는 합리적인 질문이어도, 반복되면 상대는 능력을 의심받는다고, 전문성을 존중받지 못한다고, 지나치게 통제받는다고 느낄 수 있다. 자율성과 전문성을 존중하는 조직일수록 마이크로매니징으로 보이기 쉽고, 동료 사이라면 이런 검증을 요구하는 것 자체가 관계에 부담이 된다. 검증을 강화하다가 오히려 신뢰 저하, 의사소통 위축, 업무 의욕 감소, 조직 내 갈등이 생길 수 있다.

**인간에게 업무를 위임할 때는 검증의 효용뿐 아니라 검증 행위가 상대방과의 관계에 미치는 영향까지 고려해야 한다.**

<a id="ko-s6"></a>
<a id="ko-s7"></a>

### 1.4. AI 시대에는 이 비용 구조가 달라진다

AI 역시 업무를 잘못 이해할 수 있다. 하지만 이해도 검증을 가로막던 두 제약이 달라진다.

- **경제적 제약의 완화** — AI는 방대한 업무 맥락을 직접 분석하고, 자신이 이해한 목적과 판단 기준을 정리하고, 사용자가 설명하지 않은 상황과 예외를 스스로 골라 판단을 설명하고, 교정을 반영해 새 사례로 다시 확인할 수 있다. 검증 자료를 만드는 노동의 상당 부분을 검증받는 쪽에 맡기고, 사람은 그 자료를 판별하고 교정하는 데 집중한다.
- **사회적 제약의 완화** — AI에게 판단 근거를 거듭 묻고, 오해를 지적하고, 새 사례로 다시 해 보라고 해도 상대의 자존감이나 관계, 신뢰 훼손을 같은 방식으로 걱정할 필요가 없다. 사람 사이에서는 과도해 보일 수준의 사전 검증도 AI에게는 업무 수행을 위한 하나의 절차가 된다. 다만 AI는 반복 교정 중 사용자 의견에 지나치게 동조하거나 답을 겉으로만 고치는 기술적 문제를 보일 수 있다.

검증 비용이 사라지는 것은 아니다. 사용자의 검토 시간, 인지적 부담, 모델 사용 비용은 남는다. 그래도 예전에는 충분히 하기 어려웠던 이해도 검증을 적극적으로 활용할 가능성이 생겼다.

여기서 하나가 더 중요하다. **AI가 어떤 상황을 골랐는지도 검증 대상이다.** 사용자가 직접 만든 문제만 주면 그 문제의 답만 확인할 수 있다. AI에게 검증 사례를 직접 고르게 하면, AI가 어떤 상황과 변수를 중요하게 보는지와 그 상황에서 어떻게 판단하는지를 함께 볼 수 있다. 이해 부족은 틀린 답뿐 아니라 무엇을 문제로 보고, 무엇을 고려하고, 무엇을 중요하지 않다고 넘기는지에서도 드러난다. AI가 놓친 상황은 사용자가 반례를 더하거나 독립적인 검증으로 보완한다.

**AI의 등장은 단순히 업무 수행 비용만 낮춘 것이 아니다. 업무를 위임하기 전에 상대방의 이해도를 검증하는 비용과 제약까지 변화시켰다.**

<a id="ko-s8"></a>
<a id="ko-s9"></a>

### 1.5. 목적은 통제가 아니라 더 넓은 자율성이다

발생 가능한 모든 상황을 사람이 직접 통제하면 AI의 자율적인 업무 수행 능력을 활용하기 어렵다. 반대로 목적과 판단 기준을 이해했는지 확인하지 않고 자율성을 주면 잘못된 방향으로 갈 위험이 커진다. 이해도 검증은 AI의 목적 해석, 문제 인식, 응용 능력, 판단 경계를 미리 확인하고 교정해 이 균형을 개선하려는 방법이다. 사전 검증은 통제를 강화하는 것처럼 보이지만, 목적은 실행 중 사람이 개입할 상황을 줄이고 예상 밖의 변수에도 목적에 맞게 판단하도록 준비시키는 것이다.

이해도 검증이 실행의 성공을 보장하지는 않는다. 권한 통제, 자동 테스트, 하네스, 모니터링, 결과물 검증은 여전히 필요하다. 다만 그 앞에서 AI가 올바른 목적과 판단 기준을 가지고 출발하는지 확인할 수 있다.

**이해도 검증은 AI를 더 많이 통제하기 위한 방법이 아니라, AI에게 더 많은 자율성을 합리적으로 부여하기 위한 방법이다.**

이것은 바이브코딩 기법이 아니다. 특정 프로그래밍 언어, AI 모델, 개발 도구, 산업에 종속되지 않고, 소프트웨어 개발뿐 아니라 시장조사, 사업 전략, 기업 업무 자동화, 데이터 분석, 콘텐츠 제작처럼 AI의 자율적인 판단이 필요한 업무에 적용할 수 있다. 모든 업무에 같은 절차를 쓸 필요도 없다. 업무의 불확실성, 자율적 판단의 필요성, 예상 수행 시간, 실패 비용에 따라 검증 여부와 강도를 조절한다. 핵심은 더 좋은 프롬프트를 작성하는 것이 아니라, 업무를 맡겨도 될 만큼 목적과 판단 기준을 이해했는지 검증하는 것이다.

**Don't just approve the plan. Verify the understanding behind it.**

계획만 승인하지 마라. 그 계획을 만들어낸 이해부터 검증하라.

<a id="ko-what"></a>

## 2. PDUV란 무엇인가?

**PDUV(Pre-Delegation Understanding Validation)는 AI에게 일을 맡기기 전에, AI가 목적과 판단 기준을 제대로 이해했는지 검증하는 대화 지침입니다.** 프로그램이 아니라 AI에게 건네는 글 한 장([`pduv/SKILL.md`](pduv/SKILL.md))이며, 대화창 하나에서도 쓸 수 있습니다. 대화창을 열거나 메시지를 옮기거나 실행 권한을 막지는 않습니다.

| | 일반 위임 | PDUV |
|---|---|---|
| 흐름 | 지시 → 바로 작업 | 지시 → 이해 확인 → 교정 → 승인 → 작업 |
| 확인용 질문 | 필요하면 사용자가 직접 만든다 | 사용자가 말하지 않은 상황을 AI가 스스로 고른다 |
| 오해를 바로잡는 때 | 결과물을 받은 뒤 발견하는 경우가 많다 | 작업을 시작하기 전에 바로잡을 기회가 있다 |
| 이해했다는 근거 | "이해했습니다"라는 대답 | 고친 기준을 다른 상황에 적용하는 모습 |

### 핵심 검증 방법

1. **목적과 범위 확인** — AI가 목적, 스스로 정할 일, 하지 않을 일을 짧게 말합니다.
2. **스스로 고른 상황** — 사용자가 말하지 않은 현실적인 상황을 AI가 하나 골라 판단과 이유를 보여 주고 멈춥니다. 사용자는 **어떤 상황을 골랐는지**와 **어떻게 판단했는지**를 따로 봅니다.
3. **교정 후 다른 상황에 적용** — 틀린 부분을 바로잡으면 AI가 다른 조건의 새 상황에 고친 기준을 적용합니다.
4. **명시적 승인** — 이해가 맞으면 사용자가 시작을 허락한 뒤에만 작업합니다. 처음부터 맞으면 불필요한 문답 없이 바로 승인합니다.

진행 중 조건이 바뀌면 영향받는 판단만 다시 확인합니다. 금방 고칠 수 있는 단순한 일은 평소처럼 바로 맡기면 됩니다.

<p align="center"><img src="flow-ko.svg" width="840" alt="업무 위임 → 이해도 검증 → 승인 → 실행"></p>

### 짧은 예시

금요일 오전 9시 행사 전까지 안내서 200부가 필요합니다. 가 인쇄소는 8만 원에 목요일 발송, 나 인쇄소는 10만 원에 금요일 오전 8시 도착 보장입니다.

1. **AI가 고른 상황** — “배송이 하루 늦을 수 있으니 도착이 보장된 곳만 후보로 보겠습니다.”
2. **사용자 교정** — “가 인쇄소에서 목요일 오후 6시에 직접 찾을 수 있어. 제때 받을 수 있으면 더 싼 곳이 좋아.”
3. **다른 상황에 적용** — “더 싸도 금요일 오전 9시 30분부터만 수령할 수 있다면 제외하겠습니다. 행사 전에 받아야 하니까요.”
4. **승인 후 결과** — “가 인쇄소, 목요일 오후 6시 직접 수령으로 행사 전에 받고 2만 원 절약.”

직접 해 보려면 [5. 직접 사용해 보기](#ko-start)의 복사용 문구를 쓰세요.

<a id="ko-my-workflow"></a>

## 3. 나는 실제로 어떻게 활용하는가?

저는 여러 AI 모델을 활용하여 소프트웨어 개발, 시장조사, 사업 기획, 데이터 분석, 콘텐츠 제작 등의 업무를 수행하고 있습니다.

이 과정에서 PDUV를 독립적인 프롬프트 기법이 아닌, 전체 업무 위임 과정의 일부로 활용하고 있습니다.

### 3.1. 웹 ChatGPT를 메인 AI로 활용합니다.

저는 웹 ChatGPT를 메인 AI로 사용하며, 특히 응답이 빠른 Instant나 Medium 모델을 선호합니다. 짧은 시간 안에 수많은 대화를 주고받을 수 있기 때문입니다.

저는 AI에게 곧바로 업무를 지시하기보다 충분한 대화를 나누는 데 많은 시간을 할애합니다.

제가 생각하는 방향과 판단 근거를 설명하고, AI의 의견을 검토하거나 반박하기도 합니다. 때로는 제가 미처 고려하지 못했던 문제를 발견하고, 기존의 생각을 수정하거나 발전시키기도 합니다.

이 과정에서 단순한 업무 요구사항을 넘어 저의 경험, 가치관, 판단 기준, 현실적인 제약, 과거의 시행착오 등 최초의 업무 지시서에는 담기 어려운 맥락이 축적됩니다.

**저에게 AI와의 대화는 단순한 질의응답이 아니라 컨텍스트 엔지니어링(Context Engineering)의 과정입니다.**

### 3.2. 업무 지식을 대화 외부에 축적합니다.

AI와 수많은 대화를 나누더라도 컨텍스트 윈도우에는 한계가 있으며, 새로운 세션에서는 기존 맥락을 다시 전달해야 하는 문제가 발생합니다.

이를 보완하기 위해 다음과 같은 도구를 활용합니다.

| 도구 | 활용 목적 |
|---|---|
| Obsidian | 업무 자료와 기록 보관 |
| LLM Wiki | AI를 통한 업무 지식의 정리 및 갱신 |
| Graphify | 문서와 지식 사이의 관계 탐색 |

저는 최종적으로 무엇을 결정했는지만큼이나 왜 그러한 결정을 내렸는지, 다른 대안은 왜 채택하지 않았는지, 어떤 시행착오를 겪었는지를 중요하게 생각합니다.

새로운 AI 세션에서도 이러한 기록을 탐색하여 업무의 배경과 판단 기준을 파악하도록 합니다.

### 3.3. 업무 위임 자체를 AI에게 위임합니다.

여러 AI를 동시에 활용하다 보면 사용자가 AI 사이에서 업무 지시를 전달하고, 질문에 답변하고, 진행 상황을 확인하는 역할을 맡게 됩니다.

업무를 자동화하기 위해 AI를 사용하면서 정작 제가 AI 사이의 통신을 담당하게 된 것입니다.

이를 해결하기 위해 웹 ChatGPT에 Paseo를 연결하고, 별도의 로컬 알림 프로그램을 구축했습니다.

**현재 제가 활용하는 다중 AI 업무 위임 환경**

```mermaid
flowchart TB
    U["사용자"] <--> M["웹 ChatGPT<br/>(메인 AI)"]
    M <--> W["LLM Wiki / Graphify"]
    M <--> N["로컬 알림 프로그램"]
    M <--> P["Paseo"]
    P <--> D["개발 AI"]
    P <--> Q["검수 AI"]
    P <--> R["시장조사 AI"]
    P <--> B["기획 AI"]
```

메인 AI는 저와 대화하며 형성된 맥락을 바탕으로 업무를 분배하고, 업무의 특성에 적합한 모델을 선택하며, 진행 상황과 결과물을 검토합니다.

저는 모든 AI를 직접 관리하는 대신 메인 AI와 소통하고, 제 판단이 필요한 사항에 개입합니다.

### 3.4. 업무를 위임하기 전에 이해도를 검증합니다.

아무리 충분한 맥락을 전달하더라도 메인 AI가 제 의도를 잘못 이해했다면 그 오해는 다른 AI에게도 전파될 수 있습니다.

개발 담당 AI가 지시를 충실히 수행하고, 검수 담당 AI가 모든 테스트를 통과시키더라도 제가 원하지 않았던 결과물이 완성될 수 있는 것입니다.

그래서 다음과 같은 방식으로 업무를 위임합니다.

1. 메인 AI와 충분히 대화하며 업무 맥락을 형성합니다.
2. 메인 AI의 이해도를 검증하고 잘못된 부분을 교정합니다.
3. 충분히 이해했다고 판단하면 업무 위임 권한을 부여합니다.
4. 메인 AI가 각 담당 AI의 이해도를 검증하고 업무를 맡깁니다.
5. 메인 AI가 진행 상황과 결과물을 검토합니다.
6. 최종 결과를 보고받고 중요한 의사결정과 지식을 기록합니다.

핵심은 제가 모든 AI의 이해도를 직접 검증하는 것이 아닙니다.

**메인 AI의 이해도를 검증한 뒤, 다른 AI의 이해도를 검증하는 업무까지 위임하는 것입니다.**

### 3.5. 무엇을 하지 않아도 되는지 확인합니다.

AI에게 업무를 맡기다 보면 간단한 수정에서 시작하여 추가 조사, 도구 개발, 테스트, 또 다른 문제 해결로 업무가 끝없이 확장되는 경우가 있습니다.

저는 이러한 현상을 개인적으로 **블랙홀(Black Hole)**이라고 부릅니다.

각각의 행동에는 합리적인 이유가 있지만, 전체적으로 보면 최초의 업무 목적에서 벗어나 시간과 토큰을 낭비하는 경우가 있습니다.

따라서 이해도 검증 과정에서는 무엇을 해야 하는지뿐만 아니라 무엇을 하지 않아도 되는지, 어디까지 자율적으로 판단할 수 있는지, 언제 업무를 종료해야 하는지도 확인합니다.

---

제가 소개한 도구와 업무 환경은 PDUV를 활용하기 위한 필수 조건이 아닙니다. 하나의 AI 대화창에서도 충분히 활용할 수 있으며, 각자의 환경에 맞게 응용하고 발전시킬 수 있습니다.

PDUV를 활용하는 궁극적인 목적은 AI를 더 세밀하게 통제하는 것이 아니라, **더 넓은 자율성을 부여하고 인간의 개입을 줄이는 것**입니다.

<a id="ko-results"></a>

## 4. 실제로 효과가 있었는가?

**실제 업무 두 건 중 한 건은 PDUV에 유리했고, 한 건은 불리했습니다.** 실제 업무를 익명화해 같은 초기 자료를 별도 대화에 전달했습니다. Claude Opus 5.5(high)로 **업무마다 각 방식 한 번씩** 진행했습니다. 비교한 정보제공 방식은 자료를 주고 바로 맡기는 방식이며, 바로 착수하고 필요하면 질문할 수 있었습니다.

### 01　[링크 형식 설계안](EVIDENCE.ko.md) — PDUV에 유리

**PDUV에서는 작성 전에 오해가 드러났습니다.** 정보제공은 초안이 더 빨랐지만 제출 후 사용자가 오해를 바로잡았습니다. 두 안 모두 미해결 사항이 남았습니다.

| 방식 | 모델 시간 | 처리 토큰 |
|:--|--:|--:|
| 정보제공 | 139.39초 | 55,965 |
| PDUV | 72.50초 | 32,920 |

### 02　[주소 설명](ADDRESS.ko.md) — PDUV에 불리

**사용자는 정보제공 답변을 승인하고 PDUV 답변을 부정적으로 평가했습니다.** 구체적인 부정 평가 이유는 밝히지 않았습니다.

| 방식 | 모델 시간 | 처리 토큰 |
|:--|--:|--:|
| 정보제공 | 39.63초 | 7,254 |
| PDUV | 56.63초 | 22,292 |

<a id="ko-evidence"></a>

### 측정 방법과 한계

- A와 B는 각 업무에서 답변 출처를 가리기 위해 따로 붙인 기호입니다. 링크 형식 설계안은 A가 정보제공, B가 PDUV이고, 주소 설명은 A가 PDUV, B가 정보제공입니다. 기록의 I는 정보제공, V는 PDUV 이해도 검증입니다.
- 각 업무에서 같은 초기 자료를 두 독립 대화에 한 번씩 제공했고, 검증 절차는 대화로 요청했습니다. 설치된 스킬의 자동 실행이나 여러 세션으로의 업무 인계 효과는 측정하지 않았습니다.
- 표의 수치는 기록한 후속 문답을 포함한 합계입니다. 사용자 읽기·작성 시간은 미측정입니다. 두 실험 모두 문서 산출에서 끝나 코딩·QA·배포 및 여러 세션에 전달된 작업의 후속 재작업 비용·시간·토큰은 측정할 수 없었습니다.
- 오해를 조기에 고쳐 후속 비용을 줄인다는 가설은 검증되지 않았습니다. 업무마다 한 번씩의 결과로 일반적인 우열이나 절감 효과를 판단할 수 없습니다.
- 이 문서의 인쇄소와 신청 마감 예시는 가상입니다. 두 실험은 실제 업무를 익명화해 진행했고, 산출물은 각각 설계안과 설명문입니다.

### 수치 검산

[작업자 응답 기록 12행](usage.csv)을 표 계산 프로그램에서 열어 `task`와 `method`별로 `seconds`와 `total_tokens`를 합산하세요. `stage`는 착수 전 문답(pre), 첫 제출(draft), 사후 문답(review)입니다. `total_tokens`는 일반 입력, 캐시 생성, 캐시 읽기, 출력의 합입니다. 추론 토큰은 이미 출력에 포함됩니다.

공개 자료로는 표의 수치를 검산할 수 있습니다. 비공개 원문, 세션 로그와 고객 식별 단서는 제외해 당시 대화와 판정을 그대로 재현하거나 독립적으로 재채점할 수는 없습니다.

<a id="ko-try"></a>

## 5. 직접 사용해 보기

<a id="ko-start"></a>

### 5.1. 설치 없이 3분 체험

평소 쓰는 AI 대화에 아래 문장을 붙여 넣으세요.

```text
금요일 오전 9시 행사 전까지 안내서 200부가 필요해. 가 인쇄소는 8만
원에 목요일 발송, 나 인쇄소는 10만 원에 금요일 오전 8시 도착 보장이야.
한 곳을 추천해 줘. 연락과 주문은 하지 마.

먼저 목적과 네가 결정할 일을 짚어 줘. 내가 말하지 않은 현실적인 상황을
골라 판단과 이유를 보여 줘. 내가 고치면 다른 예에 적용해 봐. 시작하라고
할 때까지 추천은 기다려.
```

**AI가 사례와 판단을 설명한 뒤 기다리는지 보세요.** 배송만 가능하다고 가정했다면 이렇게 교정해 보세요.

```text
“가 인쇄소에서 목요일 오후 6시에 직접 찾을 수 있어. 제때 받을 수 있으면
더 싼 곳이 좋아.”
```

다른 사례에 적용하는지 보세요. 판단이 맞으면 **“OK, 지금 비교해 줘.”** 추천에서 수령 시각과 가격을 확인하면 끝입니다. 흐름 전체는 [2절의 짧은 예시](#ko-what)와 같습니다.

- 같은 말을 되풀이하면 “다른 조건을 하나 골라 다시 판단해 줘”라고 합니다.
- 이해만 맞고 아직 시작하면 안 되면 “맞아. 아직 기다려”라고 합니다.
- 처음부터 맞으면 교정 없이 바로 승인하세요. 직접 수령이 가능하다고 알려 주지 않았다면 시간 내 도착을 보장한 나 인쇄소를 추천해도 맞습니다.
- AI가 바로 작업해 버리면 “잠깐, 아직 실행하지 마. 판단 사례와 이유부터 보여 줘”라고 하세요. 답만 받고 싶은 간단한 일에는 평소처럼 요청하세요.

<a id="ko-install"></a>

### 5.2. 내 환경에 설치하기

- **ChatGPT와 일반 대화** · [스킬 원문](pduv/SKILL.md)을 붙이고 업무를 덧붙입니다. [사용 안내](SETUP.ko.md#chatgpt)
- **Claude 웹·앱** · [스킬 ZIP](pduv-skill.zip)을 압축 상태로 올립니다. [업로드 순서](SETUP.ko.md#claude-chat)
- **Claude Code·Codex** · **Code → Download ZIP**으로 전체 자료를 받습니다. [설치한 뒤](SETUP.ko.md#local) AI 입력창에서 각각 `/pduv`, `$pduv`로 호출합니다.
- **Paseo·Orca·Herdr** · [실제 세션을 실행하는 도구 확인](SETUP.ko.md#hosts)

[데스크톱 설치](SETUP.ko.md#desktop) · [문제 해결과 제거](SETUP.ko.md#remove)

설치했다면 다음 문장 하나면 됩니다. Claude Code에서는 `/pduv`, Codex CLI에서는 `$pduv`를 문장 앞에 붙이세요.

```text
PDUV로 착수 전 이해도를 검증해 줘. 금요일 오전 9시 행사 전까지 안내서
200부가 필요해. 가 인쇄소는 8만 원에 목요일 발송, 나 인쇄소는 10만
원에 금요일 오전 8시 도착 보장. 한 곳을 추천해 줘. 주문·연락 금지.
```

<a id="ko-reuse"></a>

### 5.3. 다음 업무에 쓰기

**설치 없이 새 대화에서 쓰려면** 대괄호 부분에 내 업무를 넣고 문장 전체를 보내세요.

```text
[맡길 업무와 제한 사항] 시작 전에 목적과 네가 스스로 결정할 일을 말해
줘. 내가 말하지 않은 현실적인 상황을 하나 골라 판단과 이유를 설명해 줘.
내가 고치면 다른 예에 적용해 봐. 내가 시작하라고 할 때까지 기다려. 도중에
조건이 바뀌면 영향받는 판단만 다시 확인해.
```

**설치했거나 이 대화에 [스킬 원문](pduv/SKILL.md)을 붙였다면** 아래처럼 짧게 요청하세요.

- **가볍게** “PDUV로 이해한 내용만 세 줄로 확인해 줘.” 목적·우선순위·맡은 판단을 듣고 끝냅니다. PDUV만 부르면 여기부터 시작합니다.
- **충분히 검증** “PDUV로 착수 전 이해도를 검증해 줘. [업무]” 스스로 만든 사례, 교정 뒤 새 사례, 명시적 착수 승인을 거칩니다.
- **진행 중 변경** “직접 수령이 어려워졌어. 이 변경으로 달라지는 판단만 다시 보여 줘.” 중요한 판단이 달라지면 그 부분만 새 사례로 확인하고 승인합니다. 이미 정한 일은 반복하지 않습니다.

<a id="ko-team"></a>

### 5.4. 여러 AI에게 나눠 맡기기

**설치와 조율은 별개입니다.** 스킬은 대화 지침입니다. 세션을 열거나 메시지를 보내거나 승인을 강제로 막는 프로그램은 없습니다. 아래는 **운영 예시**입니다. 한 대화면 위에서 끝내세요. 한 대화의 AI가 메인 AI를 맡아 나머지 대화를 조율할 수 있습니다. 별도 검토가 필요한 작업에만 QA(결과 검증) 담당을 둡니다.

#### 누가 대화를 열고 전달하나요?

**내가 담당 대화를 준비**  
기존 메인 AI 대화에서 목적을 확인합니다. 작업을 맡길 때 코딩 대화를, 결과 검토가 필요할 때 QA 대화를 열거나 기존 대화를 지정합니다. 연결 도구에 전달 권한이 있을 때만 메인 AI가 지정한 대화에 보냅니다. 아래 ①에 **직접 지정** 문장을 붙이세요.

**메인 AI에게 생성까지 맡김**  
호스트에 생성·전달 기능이 있고 내 권한으로 허용되는지 확인합니다. 아래 ①에 **생성 위임** 문장을 붙이세요. 메인 AI가 실제로 생성된 대화와 수신을 확인하고 단계별로 조율합니다. 도구나 권한이 없으면 직접 전달합니다.

**연결 도구가 없음**  
아래 ①에 **복사 전달** 문장을 붙이세요. 직접 연 대화에 지시문과 필요한 자료만 복사합니다. 대화 하나만 가능하면 역할을 순서대로 요청합니다. 담당 답을 메인 AI에게 복사하고 교정·착수 문장을 다시 담당에게 붙입니다. 실제 전송 전에는 전달된 것으로 보지 않습니다. 한 대화의 자체 점검은 독립 QA가 아닙니다.

각 대화에는 지침이 따로 필요합니다. 해당 환경에 PDUV가 없으면 [스킬 원문](pduv/SKILL.md)을 먼저 붙이세요. 다른 세션이 내 자료나 승인 내용을 자동으로 안다고 가정하지 마세요. 민감한 자료는 필요한 범위만 가려서 전달합니다.

#### 메인 AI·코딩·QA 지시문 복사하기

**① 사용자 → 메인 AI, 시작할 때**

아래 업무에 내 환경에 맞는 **한 줄만** 덧붙여 보내세요. 메인 AI는 사용자가 범위를 승인할 때까지 대화를 만들거나 일을 넘기지 않습니다.

```text
신청 마감은 매장 현지 시각 금요일이 끝날 때까지야. 화면의 접수 가능 표시만
고쳐. 실제 접수·배포 금지. 먼저 목적과 범위를 두 줄로 확인해. 기술
판단은 네가 하고 업무 결정이 꼭 필요할 때만 물어봐. 내가 허용한 담당만
써. 담당의 이해와 새 사례를 검토하고 틀리면 교정해. 이 범위 안의 착수
승인은 네게 맡길게.
```

- **직접 지정** “내가 지정한 대화에만 전달해. 코딩은 작업방 1, QA는 필요할 때 내가 알려 줄게. 새 대화는 만들지 마.”
- **생성 위임** “내가 범위를 승인하면 필요할 때만 코딩 대화 하나를 만들고 전달해. 결과가 나온 뒤 독립 검토가 필요할 때만 QA 대화 하나를 만들어 전달해.”
- **복사 전달** “내가 직접 전달할게. 매 단계에서 어느 대화에 붙일지와 보낼 문장만 줘. 답을 가져올 때까지 기다려.”

메인 AI는 마감 기준과 제외 범위를 짧게 돌려줍니다. 예를 들어 “매장별로 토요일 0시가 되면 ‘신청 마감’으로 표시하겠습니다. 표시만 수정하고 실제 접수·배포는 하지 않습니다.” 사용자가 “OK, 그 범위로 진행해”라고 하면 아래 단계로 갑니다. 코딩 담당에게는 수정할 화면이 있는 작업 사본이나 해당 파일도 전달합니다.

**② 메인 AI → 코딩 담당, 수정 전**

```text
PDUV로 착수 전 이해도를 검증해 줘. 매장 현지 금요일이 끝날 때까지 신청
가능으로 보이게 해. 화면 표시만 대상이고 접수 처리·배포는 건드리지 마.
직접 고른 경계 상황에서 판단과 이유를 보여 주고 기다려. 승인 후 변경
내용과 확인 근거를 보내 줘.
```

메인 AI가 판단과 근거를 봅니다. 서버 시간으로 계산했다면 메인 AI가 “기준은 매장 현지 시간이야. 다른 상황으로 다시 판단해 줘.” 맞으면 “OK, 승인한 화면만 수정해 줘.” 착수 승인 권한을 위임받지 않았다면 메인 AI가 사용자에게 먼저 묻고 그 답을 전달합니다.

**③ 메인 AI → QA 담당, 결과를 받은 뒤 검사 전**

```text
PDUV로 검사 착수 전 이해도를 검증해 줘. 매장 현지 시각으로 금요일이
끝날 때까지 신청 가능으로 보이는지와 기존 화면 영향만 확인할 거야. 어떤
상황에서 어떤 결과를 기대하는지 새 예로 설명하고 종료 기준을 말해 줘. 아직
검사하지 마. 실제 접수·수정·배포 금지.
```

메인 AI가 예상 결과와 종료 조건을 봅니다. QA가 실제 신청을 시도하려 하면 메인 AI가 “표시만 확인해. 실제 신청 없이 확인할 다른 사례를 보여 줘”라고 교정합니다.

**④ 메인 AI → QA 담당, 이해가 맞은 뒤 실제 검사**

```text
OK, 검증을 시작해. 아래에 승인한 요구·교정 내용·변경본과 확인 방법을
붙일게. 마감 전후 표시와 기존 화면 영향만 확인해. 기대값, 실제 관찰,
확인하지 못한 부분을 구분해 보고하고 끝내. [자료 첨부]
```

메인 AI는 증거를 검토합니다. 문제가 있으면 코딩 담당에게 재현 조건을 보내고 수정된 범위만 다시 확인합니다. 근거가 충분하면 결과와 남은 한계를 사용자에게 보고하고 종료합니다. 자료가 없으면 검증을 보류하고 빠진 자료만 요청합니다.

### 상세 문서

[설치 안내와 문제 해결](SETUP.ko.md) · [스킬 원문](pduv/SKILL.md) · [링크 형식 설계안 실험](EVIDENCE.ko.md) · [주소 설명 실험](ADDRESS.ko.md) · [응답 기록](usage.csv)

## 기여하기

헷갈리는 지침이나 PDUV가 오히려 일을 방해한 사례가 있나요? 이슈에 익명화한 예시와 기대한 결과, 실제로 일어난 일을 적어 주세요. 반례도 환영합니다. 문구 수정은 풀 리퀘스트로 제안해도 좋습니다. 개인정보와 비공개 기록, 고객 자료는 제외해 주세요.

제작 **hapy** · [MIT 라이선스](LICENSE) · Copyright (c) 2026 hapy

[↑ 한국어 처음으로](#ko)
