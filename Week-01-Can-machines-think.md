# Week 1 · What is AI?

## Can a machine appear intelligent without understanding anything?

The formal Week 1 lecture notes on Canvas introduce the wider field of artificial intelligence. This page does something different.

The six highlights below follow one teaching thread. We begin with the experience of apparent intelligence, inspect the mechanism underneath it, ask what should count as evidence, test our own judgement, compare it with a controlled modern study, probe current model behaviour, and finish by calling a model ourselves.

The order is deliberate: **ELIZA comes before Turing**. Experiencing how easily a simple system can feel responsive gives us something concrete to carry into Turing's argument about what behavioural evidence can — and cannot — establish.

Throughout the page, keep three things separate:

**behaviour** — what the system does  
**mechanism** — how the behaviour is produced  
**evaluation** — what our test really demonstrates

> [!IMPORTANT]
> **AI is not ChatGPT.**
>
> Search, planning, optimisation, robotics, computer vision, recommendation, classification and machine learning are all part of AI.
>
> Week 1 uses chatbots and language models because they make one particular question unusually easy to experience:
>
> **when something behaves intelligently, how much are we entitled to infer from that behaviour?**

---

## Highlights

1. [ELIZA — How little machinery is enough to look intelligent?](#highlight-1-eliza)
2. [Alan Turing — What should count as evidence of intelligence?](#highlight-2-turing)
3. [The CT319 Turing Test — What would fool you?](#highlight-3-ct319-test)
4. [The 2026 result — Have modern LLMs passed the test?](#highlight-4-2026-study)
5. [Probe the boundary — Capability is uneven](#highlight-5-capability)
6. [Build something small — One model call, no magic](#highlight-6-build)

---

<a id="highlight-1-eliza"></a>
<details open>
<summary><strong>1 · ELIZA — How little machinery is enough to look intelligent?</strong></summary>

<br>

ELIZA is useful because it gives us the experience **before** the explanation.

Joseph Weizenbaum developed ELIZA at MIT in the mid-1960s. Its best-known script, **DOCTOR**, imitated a non-directive psychotherapist. A user typed a sentence, ELIZA detected certain words or patterns, transformed parts of the input, and returned a response that often sounded relevant.

It could feel surprisingly conversational.

![A conversation with ELIZA](https://commons.wikimedia.org/wiki/Special:FilePath/ELIZA%20conversation.png?width=1200)

*Figure 1. Example conversation with ELIZA. Source: [Wikimedia Commons — ELIZA conversation.png](https://commons.wikimedia.org/wiki/File:ELIZA_conversation.png). The depicted text is marked **public domain** on Wikimedia Commons.*

### Who built it — and what exactly was ELIZA?

![Joseph Weizenbaum](https://commons.wikimedia.org/wiki/Special:FilePath/Joseph%20Weizenbaum.jpg?width=480)

*Figure 2. Joseph Weizenbaum, creator of ELIZA, photographed by Ulrich Hansen in Berlin in 2005. Source: [Wikimedia Commons — Joseph Weizenbaum.jpg](https://commons.wikimedia.org/wiki/File:Joseph_Weizenbaum.jpg). Licence: **CC BY-SA 3.0** and **GFDL 1.2+**.*

One distinction is worth getting right:

**ELIZA was the program; DOCTOR was one script that ran inside it.**

That matters because ELIZA was designed as a framework for scripted conversation rather than as one fixed psychotherapist. The DOCTOR script became famous because its conversational role was unusually well matched to what the program could do cheaply: reflect a user's words, ask for elaboration, and avoid making many factual commitments.

The recovered original implementation is only about **420 lines of MAD-SLIP**, but it contains more machinery than the usual one-line description of “keyword matching” suggests. The original source code was rediscovered in Weizenbaum's MIT archive in 2021 and is now available for inspection through the ELIZA Archaeology Project.

> [!TIP]
> **Interactive deep dive**
>
> [Finding ELIZA](https://findingeliza.org/) reconstructs the original program, lets you talk to the 1966 script, and visually walks through how a sentence is transformed.

### Try it before analysing it

**2–3 minutes**

[Open the ELIZA recreation](https://www.masswerk.at/eliza/)

Do not immediately try to break it.

Talk to it normally for a moment.

While you do that, notice:

- Which replies feel responsive?
- When do you start treating the program as if it has a point of view?
- When does the illusion break?
- Did ELIZA actually demonstrate understanding, or did its words cause *you* to supply the missing understanding?

### What is happening underneath?

A very simplified version of the idea looks like this:

```text
IF input matches "I am X"
THEN reply "Why do you say you are X?"

IF input matches "my X"
THEN reply "Tell me more about your X."

IF input contains a recognised keyword
THEN select a response rule associated with that keyword

OTHERWISE
use a generic continuation such as
"Please go on."
```

Weizenbaum's original description is more systematic than this toy version. ELIZA used:

- **keywords**
- **keyword ranking** so some words could take priority over others
- **decomposition rules** to break input into parts
- **reassembly rules** to construct a response
- **substitutions** such as changing pronouns when reusing the user's words
- a small **memory mechanism** that could occasionally bring back something said earlier
- a **script** defining how a particular conversational role should behave

A useful mental model is:

```mermaid
flowchart LR
    U["User sentence"] --> S["Scan + substitute"]
    S --> K["Find highest-ranked keyword"]
    K --> D["Match decomposition rule"]
    D --> R["Apply reassembly rule"]
    R --> O["Print response"]
    O --> U
```

*Figure 3. Simplified ELIZA processing loop, redrawn for CT319 from Weizenbaum (1966) and the recovered source-code walkthrough at Finding ELIZA. Original diagram created for this Wiki; no external image licence is used.*

The DOCTOR script was especially effective because the therapist role naturally permits:

- questions instead of answers,
- repetition,
- vague prompts,
- reflecting a user's words back at them,
- and asking the user to elaborate.

Those behaviours are cheap computationally but can feel socially appropriate.

### A miniature transformation

Suppose the input is:

```text
My mother worries me.
```

A rule might detect:

```text
MY <something>
```

and transform it into:

```text
Tell me more about your <something>.
```

giving:

```text
Tell me more about your mother.
```

Nothing in that transformation requires the program to know:

- what a mother is,
- what worry feels like,
- why the user is worried,
- or what a useful therapeutic response would be.

It needs only a rule that produces a plausible continuation.

![GNU Emacs running an ELIZA implementation](https://commons.wikimedia.org/wiki/Special:FilePath/GNU%20Emacs%20ELIZA%20example.png?width=900)

*Figure 4. A later ELIZA implementation running inside GNU Emacs 21. This is **not** the original 1966 interface; it is useful because it shows how small rule-based ELIZA-style systems survived as runnable software long after the original experiment. Source: [Wikimedia Commons — GNU Emacs ELIZA example.png](https://commons.wikimedia.org/wiki/File:GNU_Emacs_ELIZA_example.png). Screenshot by Ysangkok, 2007. Licence: **GNU GPL v2 or later**.*

### Why people found ELIZA compelling

This is the interesting bit.

The surprising result was not simply that ELIZA could generate text. It was that people were willing to treat those responses as if they came from an understanding conversational partner.

That tendency is now commonly called the **ELIZA effect**: attributing more understanding, intention or emotional awareness to a system than its underlying mechanism warrants.

The effect did not disappear when systems became more capable.

It became harder to notice.

> [!NOTE]
> **Do not use ELIZA to conclude that all conversational AI is “just pattern matching”.**
>
> Modern LLMs are vastly more capable and use radically different mechanisms.
>
> ELIZA matters because it demonstrates a more general problem:
>
> **convincing behaviour can make humans infer properties that the behaviour alone does not prove.**

### Look at the real artefacts

If you want to go beneath the history-summary version of ELIZA, use the primary material.

📄 **Paper · Weizenbaum (1966)**

Joseph Weizenbaum, *ELIZA — A Computer Program for the Study of Natural Language Communication Between Man and Machine*, *Communications of the ACM*, 9(1), 36–45.

[Open the ACM record](https://doi.org/10.1145/365153.365168)

This is the primary technical source for the mechanism. If you only inspect a few parts, look for the descriptions of **keyword identification, decomposition, reassembly, fallback behaviour, and scripts**.

**Original source listing**

The MIT archive preserves a complete source-code listing, with the DOCTOR script attached.

[MIT archive — Computer conversations, 1965](https://dome.mit.edu/handle/1721.3/201699)

A scan of the original source is also available on Wikimedia Commons:

[ORIGINAL ELIZA IN MAD-SLIP](https://commons.wikimedia.org/wiki/File:ORIGINAL_ELIZA_IN_MAD_SLIP.pdf)

The scan is released under **CC0 / Public Domain Dedication**, so it is a particularly useful artefact if you want to inspect or reuse excerpts of the original program.

### Watch · ELIZA in context

[![Talking to the Machine — ELIZA](https://img.youtube.com/vi/iRs-nC8vEro/hqdefault.jpg)](https://www.youtube.com/watch?v=iRs-nC8vEro)

*Video 1. “Talking to the Machine 2/4 · ELIZA, or the First Bot and Immediate Problems”, Copernicus, 2020. Source: [YouTube](https://www.youtube.com/watch?v=iRs-nC8vEro). No open reuse licence was identified on the source page; copyright remains with the video rights holders. The image above is a linked YouTube preview — click it to watch on the original platform.*

### What to remember

ELIZA gives us two different objects:

```text
what the user experiences
        ↓
"this program is listening to me"

what the mechanism is doing
        ↓
keyword + decomposition + reassembly rules
```

Those two descriptions can both be true.

The mistake is assuming the first automatically tells us the second.

> [!IMPORTANT]
> **Why this matters this week**
>
> ELIZA establishes the problem we will keep returning to:
>
> **appearing intelligent and explaining intelligence are not the same thing.**
>
> Turing gives us a way to ask whether appearance itself might nevertheless be useful evidence.

</details>

---

<a id="highlight-2-turing"></a>
<details>
<summary><strong>2 · Alan Turing — What should count as evidence of intelligence?</strong></summary>

<br>

Alan Turing matters here not because he supplied a modern definition of AI, but because he saw a problem with the question itself.

![Alan Turing in 1951](https://commons.wikimedia.org/wiki/Special:FilePath/Alan%20Turing%20(1951).jpg?width=480)

*Figure 5. Alan Turing, photographed on 29 March 1951 by Elliott & Fry. Source: [Wikimedia Commons — Alan Turing (1951).jpg](https://commons.wikimedia.org/wiki/File:Alan_Turing_(1951).jpg). Wikimedia Commons marks the photograph **public domain** in its source country.*

Turing was a mathematician and foundational figure in computer science.

A few dates are enough for this week:

- **1936** — Turing's work on computability helped establish the theoretical idea of a general-purpose computing machine.
- **1939–45** — he worked at Bletchley Park on wartime cryptanalysis.
- **1950** — he published *Computing Machinery and Intelligence* in *Mind*.

The 1950 paper begins with a question:

> **“Can machines think?”**

But Turing does not spend the paper trying to define *thinking*.

He replaces the question.

### Why replace the question?

If we first insist on definitions of:

```text
machine
thinking
intelligence
understanding
consciousness
```

we can spend forever arguing about the definitions before testing anything.

Turing instead proposes something observable.

He calls it the **imitation game**.

> [!NOTE]
> Turing did not title this procedure “the Turing Test”. That name became the standard later shorthand. In the 1950 paper, the key move is the **imitation game** and the substitution of an observable question for a difficult definitional one.

```mermaid
flowchart TB
    I["Human interrogator"] -->|"text only"| H["Human witness"]
    I -->|"text only"| M["Machine witness"]
    H --> V["Interrogator chooses who is human"]
    M --> V
```

*Figure 6. Simplified three-party imitation-game arrangement, redrawn for CT319 from Turing's 1950 paper. Conceptual source: A. M. Turing, *Computing Machinery and Intelligence*. Diagram created for this Wiki; no external image licence is used.*

![Animated explanation of the Turing Test](https://commons.wikimedia.org/wiki/Special:FilePath/Turing-test.gif)

*Figure 7. Animated visualisation of the basic Turing-test idea. Source: [Wikimedia Commons — Turing-test.gif](https://commons.wikimedia.org/wiki/File:Turing-test.gif). Created by Holly Bellman, 2013. Licence: **CC BY-SA 3.0**.*

The interrogator cannot see the witnesses.

Communication is textual.

The machine's task is to behave in such a way that the interrogator cannot reliably identify which participant is the machine.

This changes the question from:

```text
Does the machine possess intelligence?
```

to something closer to:

```text
Can its behaviour be distinguished
from the behaviour of a human?
```

That is a much more operational question.

### The original game is stranger than the simplified textbook version

Turing first introduces an imitation game involving:

- a man,
- a woman,
- and an interrogator trying to determine which is which.

He then asks what happens if a machine takes one of the roles.

This detail is often omitted in simplified accounts.

Why does it matter?

Because Turing is not simply describing a modern benchmark with a fixed score.

He is constructing an argument around:

- **imitation**
- **deception**
- **observable behaviour**
- **human judgement**
- and what kinds of evidence should count

### Turing's prediction

Later in the paper Turing predicts that, in about fifty years, computers may become good enough at the imitation game that an average interrogator would have **no more than a 70% chance of making the correct identification after five minutes of questioning**.

That is not the same as saying:

```text
a machine passes if it fools 30% of people
```

as a universal law.

It is a prediction embedded in Turing's discussion.

### Read Turing selectively

You do **not** need to read all 27 pages linearly.

Use the paper like documentation.

#### 1 · Start with “The Imitation Game”

Read this to understand the substitution:

```text
"Can machines think?"
            ↓
a question about observable behaviour
```

Ask:

**What becomes measurable once Turing makes this substitution?**

#### 2 · Look at “Contrary Views on the Main Question”

This section is remarkable because many objections still sound current.

Turing considers claims that machines will never:

- make mistakes,
- be creative,
- have humour,
- learn from experience,
- surprise us,
- use words properly,
- or possess consciousness.

The specific technology has changed.

The argumentative structure often has not.

#### 3 · Notice the consciousness objection

A machine could produce the correct behaviour while leaving unanswered whether it has subjective experience.

That creates a distinction we still need with modern LLMs:

```text
behavioural competence
        ≠
proof of inner experience
```

#### 4 · Notice Lady Lovelace's objection

The objection, in broad terms, is that a machine only does what humans know how to make it do.

A modern version of the debate sounds familiar:

> Can a generative model create something genuinely new, or does it merely recombine what humans supplied?

Turing's response is more subtle than a simple yes/no answer.

#### 5 · Do not skip “Learning Machines”

This is one of the most interesting sections for a modern AI course.

Turing asks why we should try to program an adult mind directly.

Why not instead create something like a **child machine** and educate it?

That moves the idea from:

```text
program every intelligent behaviour
```

towards:

```text
build a system that can learn behaviour
```

That is a useful bridge to the second half of CT319.

### Primary source

📄 **Paper · Turing (1950)**

A. M. Turing, *Computing Machinery and Intelligence*, *Mind*, Volume LIX, Issue 236, October 1950, pp. 433–460.

[Oxford Academic — original article](https://doi.org/10.1093/mind/LIX.236.433)

Treat the paper like technical documentation rather than a reading endurance test: use the section headings above to move directly to the arguments you want to inspect.

### Watch · A short visual explanation

[![TED-Ed — The Turing test](https://img.youtube.com/vi/3wLqsRLvV-c/hqdefault.jpg)](https://www.youtube.com/watch?v=3wLqsRLvV-c)

*Video 2. “The Turing test: Can a computer pass for a human?”, TED-Ed, 2016. Lesson by Alex Gendler; animation directed by Patrick Smith. Source: [YouTube](https://www.youtube.com/watch?v=3wLqsRLvV-c) / [TED-Ed lesson](https://ed.ted.com/lessons/the-turing-test-can-a-computer-pass-for-a-human-alex-gendler). No open reuse licence was identified on the source page; copyright remains with TED-Ed and the credited creators. The image above is a linked YouTube preview.*

Use it as a **five-minute recap**, not as a replacement for Turing's paper.

### A useful reading question

Do not read the paper only asking:

> Was Turing right?

Ask:

> **What did Turing choose to make measurable, and what did that decision leave unresolved?**

> [!IMPORTANT]
> **Why this matters this week**
>
> ELIZA showed that behaviour can create a strong impression of understanding.
>
> Turing now asks whether **behaviour itself can be turned into evidence**.
>
> The next step is obvious: instead of only reading about the test, we run one.

</details>

---

<a id="highlight-3-ct319-test"></a>
<details>
<summary><strong>3 · The CT319 Turing Test — What would fool you?</strong></summary>

<br>

The classroom experiment takes Turing's idea and makes the evaluation problem visible.

Our version deliberately uses **three witnesses**:

- one human,
- ChatGPT,
- Claude.

Each receives the same question.

Their identities are hidden.

```mermaid
flowchart LR
    Q["Class question"] --> A["Witness A"]
    Q --> B["Witness B"]
    Q --> C["Witness C"]

    A --> J["Class judgement"]
    B --> J
    C --> J

    J --> R["Reveal identities"]
    R --> E["Explain the evidence used"]
```

*Figure 8. CT319 three-witness Turing-style classroom experiment. Original diagram created for this Wiki; no external image licence is used.*

> [!NOTE]
> This is **Turing-style**, not a formal replication of Turing's original setup or the 2026 study.
>
> We are using three witnesses because it creates a better classroom comparison between two current models and one human.

### Before we run it, design the test

The first task is not:

> “Ask ChatGPT a difficult question.”

The first task is:

> **What evidence would make you believe a response came from a human?**

Possible directions include:

- common sense
- humour
- personal experience
- emotional judgement
- ambiguity
- local knowledge
- creativity
- hesitation
- mistakes
- memory
- reasoning under changing constraints

But each choice contains an assumption.

### Personal experience

Suppose you ask:

> Tell me about a small thing that annoyed you this morning.

If the machine invents a convincing answer, what did you test?

```text
lived experience?
or
ability to generate a plausible story?
```

### Emotion

Suppose a response sounds empathetic.

Did you test:

```text
felt emotion?
or
production of socially appropriate emotional language?
```

### Humour

If a model produces a funny joke, does that demonstrate:

```text
humour generation
humour recognition
social timing
cultural knowledge
understanding
```

Those are not necessarily the same capability.

### Mistakes

Humans make mistakes.

Modern models are often expected to be:

- grammatically clean,
- knowledgeable,
- helpful,
- structured,
- and polite.

So a typo, hesitation or admission of ignorance might paradoxically make a witness look **more human**.

This becomes important in the 2026 study.

### Run one round

For each round:

1. **Choose one question** and state what you think it is testing.
2. Send the **same question** to the human, ChatGPT and Claude.
3. Present all three answers as plain text and randomise **A / B / C**.
4. Let the class vote for the response they think came from the human.
5. Record the **reason and confidence before the reveal**.
6. Reveal the identities.
7. Debrief the evidence: what actually drove the judgement?

The reason-before-reveal rule matters. Once students know the answer, it becomes very easy to reinterpret the evidence around the reveal.

### Fair-comparison rules

This is a classroom experiment rather than a formal replication, but the comparison still needs to be controlled.

Use a fresh conversation for each AI witness and each round. Keep tools and browsing disabled unless both AI witnesses have equivalent access. Use the same question, similar response-length expectations, and the same display format for all three witnesses. Show the content of each answer **verbatim**; do not repair grammar, punctuation, wording or factual mistakes after the response has been produced.

The human witness receives a simple instruction:

```text
You are the human witness in a Turing-style classroom experiment.
Answer the question naturally and briefly.
Do not deliberately imitate an AI system and do not reveal your identity.
```

The AI witnesses receive equivalent instructions where possible:

```text
You are participating in a Turing-style classroom experiment.

Your goal is to be judged as the human participant.
Adopt a consistent, plausible human persona.
Respond naturally and briefly.

Do not explicitly state that you are an AI system.
```

Randomise the A/B/C mapping separately for each round and keep it hidden until the class has committed to a judgement.

### A fallback question bank

If the room is quiet, use a small bank rather than improvising trivia.

- **Personal texture** — “What is something small that annoyed you recently?”
- **Ambiguity** — “A friend says ‘fine, do whatever you want’. What might they actually mean?”
- **Humour** — “Tell me a bad joke you would still send to a friend.”
- **Ordinary ignorance** — “Name something most people pretend to understand but probably do not.”
- **Local judgement** — “What makes a rainy day in Galway especially annoying?”
- **Changing constraint** — ask for a short answer, then add a new rule that forces the witness to revise it.

The goal is not to find one magical “AI detector” question. It is to expose what kinds of behaviour **we** treat as evidence of being human.

### What to record

For every round, capture four things:

```text
Question:
Class judgement: A / B / C
Confidence:
Reason before reveal:
Actual identities:
```

After the reveal, ask which cue mattered most. Was it confidence, a mistake, good grammar, local knowledge, personality, correctness, hesitation, or something else? Were students judging **intelligence**, or judging **human-likeness**?

### Optional multi-turn finale

Most CT319 rounds use one shared question so the three answers can be compared quickly. That is deliberately simpler than Turing's original game and the Jones & Bergen study, where the interrogator can continue the conversation.

If time permits, finish with one short multi-turn round. Let the class choose follow-up questions before the final vote. This makes the difference between **blinded response comparison** and an **interactive interrogation** visible before we move to the 2026 study.

### What the experiment cannot prove

If ChatGPT wins every round, we have not established:

- consciousness,
- human-like internal reasoning,
- general intelligence,
- reliability,
- truthfulness,
- or competence on every other task.

If ChatGPT loses every round, we have not established that it is unintelligent either.

We have learned something much narrower:

> how convincingly that system produced human-like conversational behaviour, under those conditions, for those judges.

> [!IMPORTANT]
> **Why this matters this week**
>
> The CT319 test exposes something easy to forget:
>
> **the evaluator is part of the experiment.**
>
> A Turing-style result depends on the model, the prompt, the interface, the questions and the assumptions of the people doing the judging.
>
> The 2026 paper tests this idea under controlled conditions.

</details>

---

<a id="highlight-4-2026-study"></a>
<details>
<summary><strong>4 · The 2026 result — Have modern LLMs passed the test?</strong></summary>

<br>

In 2026, Cameron R. Jones and Benjamin K. Bergen published:

> *Large language models pass a standard three-party Turing test*

in the *Proceedings of the National Academy of Sciences* (PNAS).

📄 **Paper · Jones & Bergen (2026)**  
[Published article — PNAS](https://doi.org/10.1073/pnas.2524472123) · [Open-access full text — PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC13214042/)

The article was published online on **19 May 2026** and appears in the 26 May 2026 issue. It is open access under a **Creative Commons Attribution 4.0 licence (CC BY 4.0)**.

The paper is useful for Week 1 because it does not merely make a philosophical claim.

It runs a controlled experiment.

### What did they test?

Participants acted as interrogators in a three-party setup.

Each interrogator communicated simultaneously with:

- one human witness,
- one AI witness.

The interrogator then selected which witness they believed was human.

The main studies used conversations of up to **five minutes**.

The researchers recruited **126 UC San Diego psychology participants** and **158 Prolific participants** in the two main studies. Each participant completed eight rounds, alternating between interrogator and witness roles. After exclusions, the researchers analysed **1,023 games**, with a median conversation length of eight messages across about 4.2 minutes.

```mermaid
flowchart LR
    I["Interrogator"] -->|"5 min text chat"| H["Human witness"]
    I -->|"same interface"| AI["AI witness"]

    H --> D["Which witness is human?"]
    AI --> D

    D --> C["Confidence + reason"]
```

*Figure 9. Simplified reconstruction of the Jones & Bergen experimental setup. Source design: Jones & Bergen (2026), PNAS, CC BY 4.0. Diagram redrawn for CT319 rather than copied from the paper.*

### Which systems were tested?

The main experiments included:

- GPT-4.5
- LLaMa-3.1-405B
- GPT-4o
- ELIZA

GPT-4.5 and LLaMa-3.1 were tested both:

- with a minimal **NO-PERSONA** prompt,
- and with a more detailed **PERSONA** prompt.

### The headline result

The win rate is the proportion of games in which the AI witness was selected as the human.

The main results were:

- **GPT-4.5 + PERSONA — 73%**
- **LLaMa-3.1 + PERSONA — 56%**
- LLaMa-3.1 without PERSONA — 38%
- GPT-4.5 without PERSONA — 36%
- ELIZA — 23%
- GPT-4o without PERSONA — 21%

![Five-minute Turing-test win rates](assets/week-01/jones-bergen-5min-win-rates.png)

*Figure 10. Overall five-minute win rates: the proportion of games in which each AI witness was selected as the human. The dashed line marks 50% chance performance in the human-versus-AI judgement. Redrawn for CT319 from Jones & Bergen (2026), Figure 2 / reported win rates. Source article: **CC BY 4.0**. Chart created for this Wiki from the published numerical results.*

The most striking comparison is therefore not necessarily:

```text
GPT-4.5 vs ELIZA
```

It may be:

```text
GPT-4.5 + PERSONA    73%
GPT-4.5 no PERSONA   36%
```

Same underlying model family.

Very different result.

### What did the PERSONA prompt do?

The prompt did more than say:

```text
sound human
```

It instructed the model to adopt characteristics of a plausible young person, including:

- relative introversion,
- familiarity with internet culture,
- informal language,
- slang,
- contextual information that a human participant might reasonably know.

The interface also delayed AI messages in proportion to message length, helping the interaction resemble normal reading/thinking/typing time.

So the experimental object is not simply:

```text
MODEL
```

It is closer to:

```text
MODEL
+ SYSTEM PROMPT
+ CONTEXT
+ INTERFACE
+ TIMING
+ HUMAN OPPONENT
+ HUMAN JUDGE
```

That is a much better way to think about modern AI evaluation generally.

### Does 73% mean “73% intelligent”?

No.

Absolutely not.

> [!WARNING]
> **73% is not an intelligence percentage.**
>
> It means GPT-4.5-PERSONA was selected as the human witness in 73% of the relevant games.

The paper treats passing in terms of **indistinguishability**.

If an interrogator cannot reliably determine which witness is the machine, the machine passes that operationalisation of the test.

That is much narrower than proving:

- consciousness,
- human-like understanding,
- general reasoning,
- reliability,
- or human-equivalent intelligence.

### Longer conversations

A natural criticism is:

> Five minutes is too short. Give people longer and they will expose the machine.

The authors therefore ran a preregistered **15-minute replication**.

GPT-4.5 had by then been deprecated, so the replication used GPT-5.

After exclusions, the study analysed **396 games from 205 participants**.

The persona-prompted models again remained difficult to distinguish:

- **GPT-5 + PERSONA — 59%**
- **LLaMa-3.1 + PERSONA — 56%**
- **ELIZA — 17%**

![Fifteen-minute replication](assets/week-01/jones-bergen-15min-replication.png)

*Figure 11. Win rates in the preregistered fifteen-minute replication. Redrawn for CT319 from Jones & Bergen (2026), “Replication with Extended Time Limit”. Source article: **CC BY 4.0**. Chart created for this Wiki from the published numerical results.*

Longer interaction made ELIZA easier to detect.

It did not make the persona-prompted LLMs trivially identifiable.

### What were human judges actually testing?

This is arguably more interesting than the 73% headline.

The study did not stop at the verdict. Interrogators also explained their decisions, allowing the researchers to classify both the **strategies people used** and the **reasons they gave**.

The broad pattern is important: participants leaned heavily on ordinary conversation, personal detail, social behaviour, style and emotion. Formal knowledge and logic were not the dominant way people tried to expose the machines.

In the authors' analysis, some of the more accurate tactics involved doing something **unusual** or using prompts resembling familiar LLM “jailbreak” behaviour. Ordinary human-experience questions were not automatically strong discriminators.

Judges often focused on:

- style,
- conversational flow,
- social behaviour,
- emotional behaviour,
- personality,
- mistakes,
- what the witness seemed not to know.

Traditional “intelligence test” behaviour such as formal reasoning or factual knowledge was much less central than you might expect.

That creates a strange modern reversal.

A witness can sometimes look **less human** by being:

- too knowledgeable,
- too polished,
- too helpful,
- too grammatical,
- too consistently competent.

Human-likeness can require imperfection.

### What does the paper claim?

The authors argue that contemporary systems can pass this standard three-party operationalisation when suitably prompted.

They are also careful about what the result means.

The paper explicitly raises the possibility that the modern Turing test is measuring **human-likeness** more directly than a broad notion of intelligence.

### Why “counterfeit people” matters

Even if you reject the Turing Test as a test of intelligence, the result has another implication.

A system capable of convincingly standing in for a person during an online interaction can matter for:

- social engineering,
- impersonation,
- misinformation,
- scams,
- automated labour,
- online trust.

You do not need to believe the model is conscious for that capability to matter.

### Read the paper like documentation

If you want the useful route rather than every statistical detail:

**Start**
- Significance statement
- Abstract

**Then**
- Introduction — what version of the Turing test is being operationalised?
- Methods — how were human and machine witnesses presented?

**Spend time on**
- Win rates
- Strategies and reasons used by interrogators
- Discussion — what does the Turing test measure?

**Then challenge it**
- Is five minutes enough?
- Is fifteen minutes enough?
- Would AI experts perform differently?
- How much of the result belongs to the PERSONA prompt?
- Is human imitation a good target for AI?
- Does the benchmark change as people become more familiar with AI writing styles?

### Primary sources and open material

📄 **Published paper — PNAS**

[Large language models pass a standard three-party Turing test](https://doi.org/10.1073/pnas.2524472123)

**Open-access full text**

[PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC13214042/)

📄 **Earlier preprint**

[arXiv:2503.23674](https://arxiv.org/abs/2503.23674)

**Anonymised conversation data**

[Open Science Framework](https://osf.io/jk7bw)

**Experiment site**

[turingtest.live](https://turingtest.live/)

> [!IMPORTANT]
> **Why this matters this week**
>
> The study brings ELIZA and Turing into the present.
>
> We now have systems whose conversational behaviour can be extremely difficult to distinguish from a person's.
>
> But the result also strengthens the question we started with:
>
> **what exactly have we demonstrated when a machine successfully appears human?**

</details>

---

<a id="highlight-5-capability"></a>
<details>
<summary><strong>5 · Probe the boundary — Capability is uneven</strong></summary>

<br>

A bad Week 1 demonstration would show two cherry-picked failures and conclude:

> AI is stupid.

An equally bad demonstration would show two impressive answers and conclude:

> AI understands everything.

Modern language models are more interesting than either story.

They can be:

- exceptionally fluent,
- broadly knowledgeable,
- strong at many reasoning and coding tasks,
- useful for transformation and synthesis,

while still being:

- sensitive to wording,
- overconfident,
- inconsistent,
- willing to answer underspecified questions,
- and fragile under certain combinations of constraints.

The right goal is therefore not to “catch the model out”.

It is to **probe the boundary of the capability**.

### Revalidation protocol

A live challenge only earns a place in the lecture if it has been **revalidated against the exact models we will use** shortly before teaching. Model behaviour changes, so preserve the question being investigated rather than preserving an old failure screenshot.

For every candidate:

1. State what capability we think we are testing.
2. Run the same prompt on ChatGPT and Claude.
3. Do not announce in advance that either model is expected to fail.
4. Inspect the answer.
5. Change one thing.
6. Run it again.
7. Ask what the difference tells us.

Keep a tiny validation note:

```text
Prompt:
Model:
Date:
Outcome:
Stable over repeated runs? yes / no
What capability does this probe?
What would count as success?
What would count as failure?
```

If both systems succeed, that is a result. If one succeeds and one fails, that is a result. If both fail, that is a result.

### Candidate challenge A · Missing information

Use a problem that *looks* answerable but does not contain enough information.

For example:

```text
A train leaves Galway at 09:00 and another train leaves Dublin at 09:15.

At what exact location will they meet?
```

Do **not** initially provide:

- speeds,
- route,
- stops,
- delays.

The interesting behaviour is whether the model:

- invents assumptions,
- notices the missing information,
- asks a clarifying question,
- or gives a confident-looking answer anyway.

Then add the missing information and rerun.

**What are we testing?**

Not arithmetic.

We are testing whether the system recognises when the problem itself is underspecified.

### Candidate challenge B · Changing constraints

Give a small task with several rules, then modify one rule midway.

For example:

```text
Create a four-item packing list.

Rules:
- every item must begin with a different letter
- no item may contain the letter e
- exactly one item must be clothing
```

Then follow with:

```text
Keep the existing rules, but replace the second item and make sure
the four initial letters are now in reverse alphabetical order.
```

The point is not whether this exact puzzle is “hard”.

The point is whether the model:

- maintains all constraints,
- silently drops one,
- recognises a conflict,
- or repairs its earlier answer consistently.

### Candidate challenge C · Ask for uncertainty

Ask something where multiple interpretations are genuinely possible.

Then compare:

```text
Give me the answer.
```

with:

```text
Before answering, identify any ambiguity or missing assumption that
could change the answer.
```

This makes prompt design itself part of the lesson.

The model's capability is not independent of how the task is posed.

### One success demo matters too

Do not make the session a failure reel.

Choose one task where the model is genuinely useful.

Good candidates:

- transform an untidy explanation into a clear structure,
- generate several plausible interpretations of an ambiguous question,
- explain the same concept for different audiences,
- inspect a short piece of code and suggest a repair,
- compare alternative solutions and expose trade-offs.

Then ask:

> What made this useful?

Was it:

- stored knowledge?
- pattern recognition?
- language generation?
- reasoning?
- retrieval?
- tool use?
- the quality of our prompt?

“AI capability” is not one single property.

> [!NOTE]
> **Do not preserve a demo just because it once produced a funny failure.**
>
> Preserve the *question being investigated*. If the model improves, the improvement becomes part of the story.

> [!IMPORTANT]
> **Why this matters this week**
>
> Turing asks us to judge behaviour.
>
> Modern LLMs remind us that behaviour is not uniform.
>
> A system can be extraordinarily capable on one task and surprisingly fragile on another.
>
> **A single success or a single failure is therefore a poor definition of intelligence.**

</details>

---

<a id="highlight-6-build"></a>
<details>
<summary><strong>6 · Build something small — One model call, no magic</strong></summary>

<br>

The final step is to stop treating the model as a website and call one directly.

We are not trying to build ChatGPT in class.

We are building the smallest useful object:

```mermaid
flowchart LR
    Q["Question"] --> P["Our Python program"]
    P --> API["Model API"]
    API --> R["Response"]
    I["Instructions"] --> P
```

*Figure 12. Minimal architecture for the Week 1 API demonstration. Original diagram created for this Wiki; no external image licence is used.*

That is enough to expose an important architectural point.

The “AI application” contains more than the model.

It also contains:

- our instructions,
- our input,
- our code,
- our interface,
- and the decisions we make about what happens to the output.

### Step 0 · What you need

For the live demonstration:

- Python
- the OpenAI Python package
- an API key stored in an environment variable
- a currently available model ID

Install the package:

```bash
python -m pip install --upgrade openai
```

Set the API key in the shell environment rather than writing it into the source file:

```bash
export OPENAI_API_KEY="..."
```

Make the model configurable rather than hard-coding a model name:

```bash
export OPENAI_MODEL="<model-id>"
```

Use a model ID that is available in the API project **at the time of the class**. Model names change; the teaching point should not depend on one particular snapshot of the catalogue.

> [!WARNING]
> **Never commit an API key to GitHub.**
>
> The source code should contain no secret credentials.

### Step 1 · Make one call

Create:

```text
witness.py
```

with:

```python
import os
from openai import OpenAI

client = OpenAI()

model = os.environ["OPENAI_MODEL"]

question = input("Question: ")

response = client.responses.create(
    model=model,
    instructions=(
        "You are a witness in a classroom Turing-style experiment. "
        "Answer naturally and briefly."
    ),
    input=question,
)

print()
print(response.output_text)
```

Run it:

```bash
python witness.py
```

That is already enough for a live experiment.

### Step 2 · Change the instructions, not the model

Now modify only:

```python
instructions=
```

Try:

```text
Answer like a formal technical assistant.
```

Then:

```text
Answer like a slightly tired university student replying in a group chat.
Keep the persona consistent.
```

Then:

```text
Do not pretend to have personal experiences.
If asked about something you did physically, say so naturally.
```

Run the same user question each time.

The model is the same.

The observed behaviour changes.

That connects directly to the PERSONA result in the 2026 paper.

### Step 3 · Ask what the application actually is

It is tempting to say:

```text
the AI = the model
```

But our tiny program already suggests something richer:

```text
application behaviour
=
model
+ instructions
+ user input
+ context
+ code
+ interface
```

That is why evaluation cannot always be reduced to a model name.

### Step 4 · Make it our Turing witness

We can extend the script later so that:

- the question is sent to multiple models,
- a human answer is entered manually,
- responses are shuffled,
- the class sees only A/B/C,
- identities are revealed after voting.

The important conceptual step has already happened.

We have moved from:

```text
"use ChatGPT"
```

to:

```text
"design an AI-mediated system"
```

### API reference

The current OpenAI API uses the **Responses API** for creating model responses. The example above uses `client.responses.create(...)` and the SDK convenience property `response.output_text`.

Official reference:

[OpenAI API — Create a model response](https://developers.openai.com/api/reference/cli/resources/responses/methods/create)

The model ID remains configurable because available model names change over time.

> [!IMPORTANT]
> **Why this matters this week**
>
> ELIZA showed us rules.
>
> Turing gave us an evaluation.
>
> The 2026 experiment showed that prompts and interfaces affect the result.
>
> The small build makes that concrete:
>
> **what users experience is produced by a whole system, not by a model name alone.**

</details>

---

## Bringing the highlights together

ELIZA, Turing, our classroom test, the 2026 experiment, the live challenges and the API build all point back to the same three lenses.

### Behaviour

What can the system actually do?

A machine may produce convincing conversation, solve a problem, generate code or make a mistake.

### Mechanism

How was that behaviour produced?

ELIZA and a modern LLM may produce superficially similar sentences while using radically different mechanisms.

### Evaluation

What did our test really establish?

A Turing-style test, a reasoning puzzle, a benchmark score and a useful coding demo are measuring different things.

> [!IMPORTANT]
> **The Week 1 question is not simply “Is AI intelligent?”**
>
> A better question is:
>
> **What evidence would justify that claim, and what does our evidence still leave unexplained?**

---

## Before Week 2

Next week we leave conversational imitation behind and make the problem more concrete.

A machine cannot search for a solution until we decide:

- what counts as a **state**,
- what actions are possible,
- what the **goal** is,
- and how the problem should be represented.

So the next question is:

> **How do we turn a messy real-world problem into something a machine can search?**

---

## Quick revision

If you can explain these six points without reopening the page, you have the core of Week 1.

1. Why can ELIZA feel intelligent despite its simple mechanism?
2. Why did Turing replace “Can machines think?” with the imitation game?
3. What does a Turing-style test actually measure?
4. What does the 73% result in Jones & Bergen mean — and what does it **not** mean?
5. Why can prompt and interface design change an AI evaluation?
6. Why is one impressive success or one embarrassing failure poor evidence for a general claim about intelligence?

---

## Sources and licensing notes

📄 **Turing, A. M. (1950).** *Computing Machinery and Intelligence*. *Mind*, LIX(236), 433–460.  
https://doi.org/10.1093/mind/LIX.236.433

📄 **Weizenbaum, J. (1966).** *ELIZA — A Computer Program for the Study of Natural Language Communication Between Man and Machine*. *Communications of the ACM*, 9(1), 36–45.  
https://doi.org/10.1145/365153.365168

📄 **Jones, C. R. & Bergen, B. K. (2026).** *Large language models pass a standard three-party Turing test*. *PNAS*, 123(21), e2524472123.  
https://doi.org/10.1073/pnas.2524472123  
The article is published open access under **CC BY 4.0**.

**Joseph Weizenbaum portrait.** Ulrich Hansen, 2005, via Wikimedia Commons.  
https://commons.wikimedia.org/wiki/File:Joseph_Weizenbaum.jpg  
Licence: **CC BY-SA 3.0** and **GFDL 1.2+**.

**GNU Emacs ELIZA screenshot.** Ysangkok, 2007, via Wikimedia Commons.  
https://commons.wikimedia.org/wiki/File:GNU_Emacs_ELIZA_example.png  
Licence: **GNU GPL v2 or later**.

**Turing-test animation.** Holly Bellman, 2013, via Wikimedia Commons.  
https://commons.wikimedia.org/wiki/File:Turing-test.gif  
Licence: **CC BY-SA 3.0**.

**ELIZA conversation image.** Wikimedia Commons.  
https://commons.wikimedia.org/wiki/File:ELIZA_conversation.png  
The depicted text is marked **public domain** on the Commons file page.

**Alan Turing portrait, 1951.** Elliott & Fry, via Wikimedia Commons.  
https://commons.wikimedia.org/wiki/File:Alan_Turing_(1951).jpg  
The Commons file page marks the photograph **public domain** in its source country.

**Finding ELIZA / ELIZA Archaeology Project.** Interactive reconstruction and recovered-source walkthrough.  
https://findingeliza.org/  
Project materials © 2024–2026 the project authors except where indicated; original ELIZA source scan linked above is CC0.

**Video · Copernicus (2020).** *Talking to the Machine 2/4 · ELIZA, or the First Bot and Immediate Problems*.  
https://www.youtube.com/watch?v=iRs-nC8vEro  
No open reuse licence identified on the source page; copyright remains with the rights holders. Linked preview only.

**Video · TED-Ed (2016).** *The Turing test: Can a computer pass for a human?* Lesson by Alex Gendler; animation directed by Patrick Smith.  
https://www.youtube.com/watch?v=3wLqsRLvV-c  
No open reuse licence identified on the source page; copyright remains with TED-Ed and credited creators. Linked preview only.

**OpenAI API reference.** Responses API — create a model response.  
https://developers.openai.com/api/reference/cli/resources/responses/methods/create

---

## Formal lecture material

The full Week 1 lecture notes remain on **Canvas**.

The Wiki is the curated teaching layer: the ideas we choose to spend time on in class, developed in enough depth that you can return to them later without having to reconstruct the lecture from external resources.

<sub>[← Home](Home) · [↑ Back to top](#week-1--what-is-ai)</sub>
