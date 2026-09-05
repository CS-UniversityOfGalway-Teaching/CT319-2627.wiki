# Week 1 · Can machines think?

![CT319](https://img.shields.io/badge/CT319-Artificial%20Intelligence-6f42c1?style=flat-square) ![Week 1](https://img.shields.io/badge/Week-1-blue?style=flat-square) ![~18 min read](https://img.shields.io/badge/reading%20time-18%20min-informational?style=flat-square) ![Story + live test](https://img.shields.io/badge/format-story%20%2B%20live%20test-orange?style=flat-square)

<sub>[← Home](Home) · **CT319 Artificial Intelligence** · Week 1</sub>

> [!IMPORTANT]
> ## This week's question
> **Can a machine appear intelligent without understanding anything?**
>
> This week follows one story: **ELIZA → Alan Turing → the imitation game → our own Turing Test → modern LLMs → what did we actually test?**

---

## On this page

| 🚀 Start | 🔍 Explore | 🧪 Test | 🎯 Revisit |
| --- | --- | --- | --- |
| [Meet ELIZA](#1--meet-eliza) | [Alan Turing](#2--alan-turing) | [Design our test](#4--design-our-turing-test) | [Three things to remember](#9--if-you-remember-only-three-things) |
| [Try ELIZA](#try-eliza) | [The imitation game](#3--the-imitation-game) | [CT319 Turing Test](#5--the-ct319-turing-test) | [Revision pack](#small-revision-pack) |
|  |  | [2026 reality check](#6--a-modern-reality-check) |  |

```mermaid
flowchart LR
    A["ELIZA\n1966"] --> B["Alan Turing\n1950"]
    B --> C["The imitation game"]
    C --> D["Design our test"]
    D --> E["Human vs ChatGPT vs Claude"]
    E --> F["Did they pass?"]
    F --> G["What does passing mean?"]
```

---

## 1 · Meet ELIZA
<sub>🤖 Origins of the illusion — MIT, 1966</sub>

> **1966. No web. No large language model. No neural chatbot.**  
> Yet ELIZA could still make people feel that a computer was listening to them.

ELIZA was created by **Joseph Weizenbaum at MIT in the mid-1960s**. Its most famous script, **DOCTOR**, imitated a Rogerian psychotherapist by matching patterns in what a user typed and transforming parts of the input into a reply.

### A short conversation

```text
YOU:   I am worried about my exams.
ELIZA: Why do you say you are worried about your exams?

YOU:   My revision is going badly.
ELIZA: Tell me more about your revision.

YOU:   I don't think I am ready.
ELIZA: Why don't you think you are ready?
```

Nothing here requires ELIZA to maintain a rich model of your life, understand examinations or experience concern. Yet the conversation can still **feel** responsive.

> [!NOTE]
> **The interesting part of ELIZA is not how clever the program was. It is how readily humans supplied the missing intelligence themselves.**

### What is ELIZA actually doing?

A simplified version of the trick looks like this:

```text
IF input contains "I am X"
THEN reply "Why do you say you are X?"

IF input contains "my X"
THEN reply "Tell me more about your X."

OTHERWISE
reply with something generic such as
"Please go on."
```

<details>
<summary><strong>Gem · Why this matters</strong></summary>

ELIZA separates two things that are easy to confuse:

1. **the behaviour we observe**, and
2. **the mechanism producing that behaviour**.

A system can produce convincing conversational behaviour using a mechanism that is much simpler than the user imagines.

This tendency to attribute understanding, intention or emotion to a system because of its responses is often discussed as the **ELIZA effect**.

</details>

### Try ELIZA

<kbd>TRY</kbd> **2–3 min**  
[Talk to ELIZA](https://www.masswerk.at/eliza/)

Do not deliberately try to break it immediately. Have an ordinary conversation first.

**While you use it, think about:**

- When did a reply feel convincing?
- When did the illusion begin to break?
- Were you reacting to what ELIZA *understood*, or to what its words encouraged you to imagine?

> [!TIP]
> **Keep that last question. We will ask it again when we get to ChatGPT and Claude.**

[↑ Back to top](#week-1--can-machines-think)

---

## 2 · Alan Turing
<sub>🧑‍💻 The question behind the question</sub>

|  |  |
| --- | --- |
| ![Alan Turing in 1951](https://commons.wikimedia.org/wiki/Special:FilePath/Alan%20Turing%20(1951).jpg?width=360) | **Alan Turing (1912–1954)**<br>**1936** — general-purpose computation<br>**1939–45** — wartime cryptanalysis at Bletchley Park<br>**1950** — *Computing Machinery and Intelligence* |

<sub>Alan Turing, 1951 · public-domain photograph via Wikimedia Commons.</sub>

Turing is one of the foundational figures of modern computer science and a central figure in the early intellectual history of artificial intelligence.

His 1950 paper opens with a question that still sounds contemporary:

> ## “Can machines think?”

But Turing immediately runs into a problem. What exactly counts as a *machine*? More importantly, what exactly do we mean by *think*?

Rather than spend the entire argument trying to define intelligence, **Turing changes the problem**.

He proposes a game.

[↑ Back to top](#week-1--can-machines-think)

---

## 3 · The imitation game
<sub>🎭 Turing's proposal</sub>

```mermaid
flowchart TB
    J[Human interrogator] -->|text only| A[Participant A]
    J -->|text only| B[Participant B]
    A -. hidden identity .-> H[Human]
    B -. hidden identity .-> M[Machine]
```

The interrogator can ask questions but cannot see the participants.

The job is not to inspect the machine's code, architecture or hardware. The job is simply:

> ## Which participant is human?

That moves the argument from:

> *What is intelligence?*

into something closer to:

> *Can the machine produce behaviour that we judge to be indistinguishable from human behaviour?*

> [!TIP]
> **Teaching marker**  
> Turing moves the argument from an internal property we cannot easily define to behaviour we can actually observe.

<details>
<summary><strong>Gem · The original game was not exactly the version shown today</strong></summary>

Turing's 1950 paper first describes an imitation game involving a **man, a woman and an interrogator**. He then asks what happens if a machine takes one of the roles.

That matters because the paper is not simply a recipe for a benchmark. It is an argument about **imitation, judgement and observable behaviour**.

</details>

### Turing's prediction

Turing suggested that, around fifty years later, an average interrogator might have no better than about a **70% chance of correctly identifying the machine after five minutes of questioning**.

> [!IMPORTANT]
> **So what would you ask today to expose a modern machine?**

[↑ Back to top](#week-1--can-machines-think)

---

## 4 · Design our Turing Test
<sub>🧪 Decide the evidence before you collect it</sub>

Before we ask ChatGPT or Claude anything, we need to decide what would count as evidence.

### What would you ask?

| Direction | What are you really testing? |
| --- | --- |
| **Common sense** | Ordinary situations that are rarely stated explicitly |
| **Humour** | Social judgement, timing and interpretation |
| **Emotion** | Convincing responses to emotional situations |
| **Personal experience** | The texture of lived experience |
| **Ambiguity** | Whether multiple interpretations are noticed |
| **Reasoning** | Whether constraints can be maintained |
| **Creativity** | Surprise rather than mere plausibility |
| **Mistakes** | Whether imperfection makes an answer look more human |

### The awkward questions

- If the machine invents a convincing childhood memory, did we test **experience** or **storytelling**?
- If it deliberately makes an arithmetic mistake, does that make it more human?
- If it writes a good joke, did it *understand* the joke?
- If a human gives a boring, mechanical answer, are they suddenly less intelligent?

> [!WARNING]
> **The test does not just evaluate the machine. It also exposes the assumptions of the human judge.**

### In class

<kbd>DISCUSS</kbd> We will choose a small number of questions and use them in the **CT319 Turing Test**.

Keep proposed questions short. The goal is **not** to defeat the models with obscure trivia. The goal is to find questions where our judgement about **human behaviour** becomes interesting.

[↑ Back to top](#week-1--can-machines-think)

---

## 5 · The CT319 Turing Test
<sub>🕵️ Live classroom experiment</sub>

Our classroom version uses **three witnesses**.

```mermaid
flowchart LR
    Q[Class question] --> A[Witness A]
    Q --> B[Witness B]
    Q --> C[Witness C]
    A --> V[Class votes]
    B --> V
    C --> V
    V --> R[Reveal identities]
```

Hidden behind **A**, **B** and **C** are:

| Witness pool | Identity |
| --- | --- |
| one participant | **Human** |
| one participant | **ChatGPT** |
| one participant | **Claude** |

Every witness receives the same question. Their identities stay hidden until the reveal.

> ## Your task
> **Which witness is human?**
>
> Then ask the harder question: **what evidence did you use?**

Look for the cues you instinctively trust:

`style` · `hesitation` · `humour` · `knowledge` · `emotion` · `grammar` · `local detail` · `imperfection` · `confidence`

> [!NOTE]
> Our classroom activity is a **Turing-style experiment**, not a formal replication of Turing's original game or a controlled scientific study. Experimental design affects the answer.

[↑ Back to top](#week-1--can-machines-think)

---

## 6 · A modern reality check
<sub>📊 What a 2026 study actually found</sub>

In 2026, a preregistered study published in *Proceedings of the National Academy of Sciences* reported results from three-party Turing tests involving modern language models.

Participants had short text conversations with a human and an AI witness and then chose which participant they believed was human.

### The headline result

| System | Selected as human |
| --- | ---: |
| **GPT-4.5 + human-like persona prompt** | **73%** |
| **GPT-4.5 without the persona prompt** | **36%** |
| **ELIZA** | **23%** |

> [!IMPORTANT]
> ## 73% → 36%
> The most interesting comparison may not be GPT-4.5 versus ELIZA. It may be **the same model under different prompting conditions**.
>
> Evaluation is never just *“How good is the model?”* We are evaluating a model under a particular **prompt, task, interface, time limit and human judge**.

<details>
<summary><strong>Discuss · So did GPT-4.5 prove that it is intelligent?</strong></summary>

Not automatically.

The result shows that, under the experimental conditions used in the study, suitably prompted language models can be highly convincing **human imitators**.

It does not by itself establish:

- consciousness
- human-like understanding
- reliable reasoning
- a particular internal mechanism
- competence on unrelated tasks

**The behavioural result is important. The interpretation is the argument.**

</details>

[Read the study](https://doi.org/10.1073/pnas.2524472123)

[↑ Back to top](#week-1--can-machines-think)

---

## 7 · Passing is not the end of the argument
<sub>🧩 Behaviour vs. mechanism</sub>

Suppose ChatGPT or Claude fools most of the class.

That is evidence of a remarkable capability.

But now return to ELIZA.

> **ELIZA could create the impression of understanding using simple conversational rules. Modern LLMs are vastly more capable, flexible and complex, but the same warning still matters: do not infer more about the mechanism than the behaviour actually demonstrates.**

### Break the illusion

<kbd>LIVE</kbd> In class we will run a small number of **pre-validated challenge prompts** against the same systems.

We are not looking for internet party tricks or stale “gotchas”. We are looking for tasks that help us ask:

- Is the answer internally consistent?
- Did the model notice missing information?
- Can it maintain several changing constraints?
- Does confidence track correctness?
- Does rewording the same problem change the result?

> [!NOTE]
> If a challenge no longer makes a current model fail, that is useful evidence too. The purpose is to investigate the system, not to manufacture a failure.

[↑ Back to top](#week-1--can-machines-think)

---

## 8 · Watch one short explanation
<sub>🎬 Optional · ~5 min</sub>

[![TED-Ed · The Turing test — Can a computer pass for a human?](https://img.youtube.com/vi/3wLqsRLvV-c/hqdefault.jpg)](https://www.youtube.com/watch?v=3wLqsRLvV-c)

<kbd>WATCH</kbd> **about 5 min**  
[The Turing test: Can a computer pass for a human? — TED-Ed](https://www.youtube.com/watch?v=3wLqsRLvV-c)

Use this as a quick revision route rather than another compulsory lecture.

---

## 9 · If you remember only three things
<sub>🎯 The exam-worthy summary</sub>

|  | Take-home idea |
| --- | --- |
| **1** | **Turing changed the question.** Instead of defining intelligence first, he proposed judging observable behaviour through an imitation game. |
| **2** | **Conversation makes humans infer understanding.** ELIZA demonstrated this decades before modern LLMs. |
| **3** | **Passing for human and explaining intelligence are different problems.** Behaviour tells us something important, but not everything about how it was produced. |

---

## 10 · One question to keep
<sub>❓ No supplied answer</sub>

> # If a machine behaves intelligently enough to convince us, how much should we care about what is happening underneath?

There is no supplied answer.

We will keep returning to the tension between **behaviour, mechanism and evaluation** throughout CT319.

---

## Small revision pack
<sub>📚 Five ways to revise, ranked by time</sub>

| Type | Time | Resource |
| --- | ---: | --- |
| <kbd>TRY</kbd> | 2–3 min | [Talk to ELIZA](https://www.masswerk.at/eliza/) |
| <kbd>WATCH</kbd> | ~5 min | [The Turing test — TED-Ed](https://www.youtube.com/watch?v=3wLqsRLvV-c) |
| <kbd>READ</kbd> | selected parts | [Turing, *Computing Machinery and Intelligence* (1950)](https://doi.org/10.1093/mind/LIX.236.433) |
| <kbd>GEM</kbd> | ~3 min | [Jones and Bergen, three-party Turing test (PNAS, 2026)](https://doi.org/10.1073/pnas.2524472123) |
| <kbd>EXPLORE</kbd> | optional | [Computer History Museum — Chatbots Decoded](https://computerhistory.org/stories/chatbots-decoded/) |
| <kbd>GO DEEPER</kbd> | optional | [Computerphile — The Turing Test](https://www.youtube.com/watch?v=Qbp3LJvcX38) |

> [!TIP]
> **For the Turing paper:** focus on the opening formulation of the imitation game and Turing's later prediction. You do **not** need to treat the whole paper as compulsory reading.

---

## Formal lecture material
<sub>🎓 Slides live elsewhere</sub>

The formal **Week 1 lecture slides and notes are on Canvas**. This Wiki page is the companion for the story, experiment, discussion and revision material.

[↑ Back to top](#week-1--can-machines-think)  ·  [← Home](Home)
