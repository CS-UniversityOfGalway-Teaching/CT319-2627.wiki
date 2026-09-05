# Week 1 · Can machines think?

![CT319](https://img.shields.io/badge/CT319-Artificial%20Intelligence-6f42c1?style=flat-square) ![Week 1](https://img.shields.io/badge/Week-1-blue?style=flat-square) ![~20 min read](https://img.shields.io/badge/reading%20time-20%20min-informational?style=flat-square) ![Story + live test](https://img.shields.io/badge/format-story%20%2B%20live%20test-orange?style=flat-square)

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

![A conversation with ELIZA](https://commons.wikimedia.org/wiki/Special:FilePath/ELIZA%20conversation.png?width=900)

<sub>Example ELIZA conversation · public-domain text image via Wikimedia Commons.</sub>

> [!TIP]
> **Look at the interface before you look at the mechanism.**  
> ELIZA is useful because the *experience* comes first. A few lines of apparently responsive dialogue are enough for us to start supplying intention, empathy and understanding ourselves.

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

<details>
<summary><strong>Primary source · What did Weizenbaum actually build?</strong></summary>

Weizenbaum's original ELIZA paper describes a system based on **keyword-triggered decomposition rules** and **reassembly rules**. In other words, it analyses parts of the user's sentence, matches a rule, transforms the text and produces a response.

That is a much more concrete description than saying ELIZA was an early form of “AI”.

- [Weizenbaum, *ELIZA — a computer program for the study of natural language communication between man and machine* (1966)](https://doi.org/10.1145/365153.365168)
- [Original ELIZA source code + DOCTOR script](https://commons.wikimedia.org/wiki/File:ORIGINAL_ELIZA_IN_MAD_SLIP.pdf)
- [MIT archive record for the 1965 source listing](https://dome.mit.edu/handle/1721.3/201699)

<kbd>EXPLORE</kbd> If you are curious, open the original source listing and search for the **DOCTOR** script. The interesting question is not whether the code “looks intelligent”; it is how those rules create an interaction that *feels* intelligent.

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

### Read Turing without reading all 27 pages
<sub>📄 A guided route through the 1950 paper</sub>

You do **not** need to read *Computing Machinery and Intelligence* from beginning to end to get something useful from it.

> [!TIP]
> **Use the section headings, not page numbers.** Different online copies paginate differently.

| Where to look | What Turing is doing | Why it matters now |
| --- | --- | --- |
| **§1 · The Imitation Game** | Starts from **“Can machines think?”**, then replaces the definition problem with an observable game. | This is the move behind the Turing Test. It also raises a broader AI question: **what should count as evidence?** |
| **§2 · Critique of the New Problem** | Defends the substitution. Turing knows that changing the question changes what is being measured. | Passing a behavioural test is not automatically the same thing as explaining intelligence. |
| **§6 · Contrary Views on the Main Question** | Works through objections: consciousness, mathematical limits, creativity, mistakes, humour, originality and more. | Many arguments that appear in today's LLM debates were already recognisable in 1950. |
| **§6 · Turing's prediction** | Predicts that an average interrogator may have only about a **70% chance of correct identification after five minutes**. | This gives us a historical benchmark to compare with modern Turing-style experiments. |
| **§7 · Learning Machines** | Suggests that instead of directly programming an adult mind, we might build something more like a **child machine** and educate it. | This is a surprisingly modern bridge from *programming intelligence* to *learning intelligence*. |

<details>
<summary><strong>Three arguments in §6 worth noticing</strong></summary>

**The consciousness objection**  
A machine might behave convincingly without settling the question of whether it has an inner experience. That distinction is still central when people argue about whether an LLM “understands”.

**The “various disabilities” objection**  
Turing lists claims that machines will never be able to do things such as make mistakes, use humour, learn from experience or behave with human variety. Some of these claims look very different after decades of AI development.

**Lady Lovelace's objection**  
The argument is that a machine can only do what we know how to order it to do. The modern version is easy to recognise: *can a generative model really create anything new, or is it merely rearranging what people put into it?*

</details>

<kbd>READ</kbd> [Turing, *Computing Machinery and Intelligence* (1950)](https://doi.org/10.1093/mind/LIX.236.433)  
<kbd>ARTEFACT</kbd> [Computer History Museum copy + PDF](https://www.computerhistory.org/chess/doc-431614f68ed44/)

> [!NOTE]
> **One useful way to read Turing:** do not ask only *“Was he right?”* Ask *“Which part of the problem did he choose to make measurable, and what did that leave unresolved?”*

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

## Why this matters for the rest of CT319
<sub>🧭 Three lenses we will keep using</sub>

> [!IMPORTANT]
> Week 1 is not only a history lesson. It gives us three questions that will keep coming back throughout the module:
>
> **Behaviour** — What does the system actually do?  
> **Mechanism** — How is that behaviour being produced?  
> **Evaluation** — What have we really shown when a system performs well?

Search algorithms, heuristics, optimisation, machine learning and modern generative AI all look different when we keep those three lenses separate.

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
<sub>📚 Start small, then follow the rabbit hole if you want to</sub>

### Quick revision

| Type | Time | Resource |
| --- | ---: | --- |
| <kbd>TRY</kbd> | 2–3 min | [Talk to ELIZA](https://www.masswerk.at/eliza/) |
| <kbd>WATCH</kbd> | ~5 min | [The Turing test — TED-Ed](https://www.youtube.com/watch?v=3wLqsRLvV-c) |
| <kbd>READ</kbd> | 10–15 min guided | [Turing, *Computing Machinery and Intelligence* (1950)](https://doi.org/10.1093/mind/LIX.236.433) — use the reading guide above |
| <kbd>GEM</kbd> | ~3 min | [Jones and Bergen, three-party Turing test (PNAS, 2026)](https://doi.org/10.1073/pnas.2524472123) |

### Explore further

| If you are curious about… | Go here |
| --- | --- |
| **How the Turing Test is interpreted philosophically** | [Stanford Encyclopedia of Philosophy — The Turing Test](https://plato.stanford.edu/entries/turing-test/) |
| **Turing's paper as a historical artefact** | [Computer History Museum — *Computing Machinery and Intelligence*](https://www.computerhistory.org/chess/doc-431614f68ed44/) |
| **The original ELIZA paper** | [Joseph Weizenbaum, 1966](https://doi.org/10.1145/365153.365168) |
| **The actual ELIZA source + DOCTOR script** | [Wikimedia Commons — original source listing](https://commons.wikimedia.org/wiki/File:ORIGINAL_ELIZA_IN_MAD_SLIP.pdf) |
| **ELIZA, chatbots and their cultural history** | [Computer History Museum — Chatbots Decoded](https://computerhistory.org/stories/chatbots-decoded/) |
| **A longer Turing Test explainer** | [Computerphile — The Turing Test](https://www.youtube.com/watch?v=Qbp3LJvcX38) |
| **Turing's wider legacy** | [Oxford Academic — The Alan Turing Collection](https://academic.oup.com/comjnl/pages/alan-turing-collection) |

> [!TIP]
> **Do not treat this as another reading list.** Start with one thing that interests you. The Wiki is designed so that the optional material is there when you want to go deeper.

---

## Formal lecture material
<sub>🎓 Slides live elsewhere</sub>

The formal **Week 1 lecture slides and notes are on Canvas**. This Wiki page is the companion for the story, experiment, discussion and revision material.

[↑ Back to top](#week-1--can-machines-think)  ·  [← Home](Home)
