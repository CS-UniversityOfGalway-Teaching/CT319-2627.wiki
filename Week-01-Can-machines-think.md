# Can a machine appear intelligent without understanding anything?

This week, we are going to **test that question rather than just talk about it**.

We begin with **ELIZA**, a chatbot built in the 1960s that could make a conversation feel surprisingly convincing despite using very simple rules. From there, we go back to **Alan Turing** and his famous question: *Can machines think?*

Turing's answer was not to define intelligence. Instead, he proposed a test based on what we can actually observe.

We will then design and run our own **CT319 Turing Test**, using a human participant, ChatGPT and Claude, before comparing what happens in class with a controlled 2026 study of modern language models.

> [!NOTE]
> **Why start with ELIZA before Turing?**
>
> Deliberately. It is more useful to experience how easily a machine can appear convincing **before** asking what that appearance actually proves.

![CT319](https://img.shields.io/badge/CT319-Artificial%20Intelligence-1a1a1a?style=flat-square) ![Week 1](https://img.shields.io/badge/Week-1-595959?style=flat-square) ![~20 min read](https://img.shields.io/badge/reading%20time-20%20min-8c8c8c?style=flat-square) ![Story + live test](https://img.shields.io/badge/format-story%20%2B%20live%20test-8c8c8c?style=flat-square)

> [!IMPORTANT]
> **This week's question**
>
> **Can a machine appear intelligent without understanding anything?**
>
> The thread runs: **ELIZA → Alan Turing → the imitation game → our own Turing Test → modern LLMs → what did we actually test?**

```mermaid
flowchart LR
    A["Meet ELIZA<br/>(1966)"] --> B["Read Turing<br/>(1950)"]
    B --> C["The imitation game"]
    C --> D["Design our test"]
    D --> E["Human vs ChatGPT vs Claude"]
    E --> F["Did they pass?"]
    F --> G["What does passing mean?"]
```

---

## Contents

1. [Meet ELIZA](#meet-eliza)
   - [A short conversation](#a-short-conversation)
   - [What is ELIZA actually doing?](#what-is-eliza-actually-doing)
   - [The ELIZA effect](#the-eliza-effect)
   - [Try ELIZA](#try-eliza)
2. [Alan Turing](#alan-turing)
   - [Reading Turing without reading all 27 pages](#reading-turing-without-reading-all-27-pages)
   - [Three objections Turing anticipated](#three-objections-turing-anticipated)
3. [The imitation game](#the-imitation-game)
   - [The original three-person game](#the-original-three-person-game)
   - [Turing's prediction](#turings-prediction)
4. [Designing our Turing Test](#designing-our-turing-test)
   - [What would you ask?](#what-would-you-ask)
   - [The awkward questions](#the-awkward-questions)
5. [The CT319 Turing Test](#the-ct319-turing-test)
6. [A modern reality check](#a-modern-reality-check)
   - [How the experiment worked](#how-the-experiment-worked)
   - [The headline result](#the-headline-result)
   - [Why the prompt is part of the experiment](#why-the-prompt-is-part-of-the-experiment)
   - [Fifteen minutes did not make the problem disappear](#fifteen-minutes-did-not-make-the-problem-disappear)
   - [How humans actually judged](#how-humans-actually-judged)
   - [Which questions actually worked](#which-questions-actually-worked)
   - [Reading the paper selectively](#reading-the-paper-selectively)
   - [Four ideas worth taking from the paper](#four-ideas-worth-taking-from-the-paper)
   - [Questions to challenge the paper](#questions-to-challenge-the-paper)
7. [Passing is not the end of the argument](#passing-is-not-the-end-of-the-argument)
8. [Why this matters for the rest of CT319](#why-this-matters-for-the-rest-of-ct319)
9. [Key terms](#key-terms)
10. [If you remember only three things](#if-you-remember-only-three-things)
11. [One question to keep](#one-question-to-keep)
12. [Revision routes](#revision-routes)
13. [References](#references)
14. [Further reading](#further-reading)
15. [Formal lecture material](#formal-lecture-material)

**Suggested routes.** *Start* — [Meet ELIZA](#meet-eliza), [Try ELIZA](#try-eliza). *Explore* — [Alan Turing](#alan-turing), [The imitation game](#the-imitation-game). *Test* — [Designing our test](#designing-our-turing-test), [The CT319 Turing Test](#the-ct319-turing-test), [A modern reality check](#a-modern-reality-check). *Revise* — [Key terms](#key-terms), [Three things to remember](#if-you-remember-only-three-things), [Revision routes](#revision-routes).

---

## How to read this page

Inline labels mark what kind of thing a link is, and how much of your attention it is asking for. The shade is the code:

| Label | Shade | Meaning |
| --- | --- | --- |
| ![TRY](https://img.shields.io/badge/TRY-1a1a1a?style=flat-square) ![WATCH](https://img.shields.io/badge/WATCH-1a1a1a?style=flat-square) ![DISCUSS](https://img.shields.io/badge/DISCUSS-1a1a1a?style=flat-square) ![LIVE](https://img.shields.io/badge/LIVE-1a1a1a?style=flat-square) | darkest | **Do this.** Interactive, or something we run together in class. |
| ![READ](https://img.shields.io/badge/READ-595959?style=flat-square) ![ARTEFACT](https://img.shields.io/badge/ARTEFACT-595959?style=flat-square) | mid | **Core material.** The primary sources this week is built on. |
| ![EXPLORE](https://img.shields.io/badge/EXPLORE-8c8c8c?style=flat-square) ![DATA](https://img.shields.io/badge/DATA-8c8c8c?style=flat-square) ![PREPRINT](https://img.shields.io/badge/PREPRINT-8c8c8c?style=flat-square) ![OPEN ACCESS](https://img.shields.io/badge/OPEN%20ACCESS-8c8c8c?style=flat-square) | lightest | **Optional.** Depth, alternate access routes, raw data. |

Paragraphs beginning **In class** describe what we do together in the session. If you are revising later, you can skip them and the page still reads straight through.

Full citations for everything cited here are gathered in [References](#references). The formal lecture slides and notes are on **Canvas**; this page is the companion for the story, the experiment and the revision material.

---

## Meet ELIZA

> **1966. No web. No large language model. No neural chatbot.**
> Yet ELIZA could still make people feel that a computer was listening to them.

ELIZA was created by **Joseph Weizenbaum at MIT in the mid-1960s** [\[2\]](#references). Its most famous script, **DOCTOR**, imitated a Rogerian psychotherapist by matching patterns in what a user typed and transforming parts of the input into a reply.

![A conversation with ELIZA](https://commons.wikimedia.org/wiki/Special:FilePath/ELIZA%20conversation.png?width=1200)

<sub><em>Example ELIZA conversation · public-domain text image via Wikimedia Commons.</em></sub>

It is worth looking at the interface before looking at the mechanism. ELIZA is useful precisely because the *experience* comes first: a few lines of apparently responsive dialogue are enough for us to start supplying intention, empathy and understanding ourselves.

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

### The ELIZA effect

ELIZA separates two things that are easy to confuse:

1. **the behaviour we observe**, and
2. **the mechanism producing that behaviour**.

A system can produce convincing conversational behaviour using a mechanism far simpler than the user imagines. The tendency to attribute understanding, intention or emotion to a system because of its responses is known as the **ELIZA effect**.

> [!NOTE]
> The interesting part of ELIZA is not how clever the program was. It is how readily humans supplied the missing intelligence themselves.

<details>
<summary><strong>Primary source · What did Weizenbaum actually build?</strong></summary>

Weizenbaum's original paper describes a system based on **keyword-triggered decomposition rules** and **reassembly rules**. It analyses parts of the user's sentence, matches a rule, transforms the text and produces a response.

That is a much more concrete description than saying ELIZA was an early form of "AI".

![EXPLORE](https://img.shields.io/badge/EXPLORE-8c8c8c?style=flat-square) Open the [original source listing](https://commons.wikimedia.org/wiki/File:ORIGINAL_ELIZA_IN_MAD_SLIP.pdf) and search for the **DOCTOR** script. The interesting question is not whether the code "looks intelligent"; it is how those rules create an interaction that *feels* intelligent.

Full details and the MIT archive record are in [References](#references).

</details>

### Try ELIZA

![TRY](https://img.shields.io/badge/TRY-1a1a1a?style=flat-square) **2–3 min** · [Talk to ELIZA](https://www.masswerk.at/eliza/)

Do not deliberately try to break it immediately. Have an ordinary conversation first, and notice:

- When did a reply feel convincing?
- When did the illusion begin to break?
- Were you reacting to what ELIZA *understood*, or to what its words encouraged you to imagine?

Keep that last question. It returns when we get to ChatGPT and Claude.

---

## Alan Turing

| | **Alan Turing (1912–1954)** |
| --- | --- |
| ![Alan Turing in 1951](https://commons.wikimedia.org/wiki/Special:FilePath/Alan%20Turing%20(1951).jpg?width=360) | **1936** — general-purpose computation<br>**1939–45** — wartime cryptanalysis at Bletchley Park<br>**1950** — *Computing Machinery and Intelligence* |

<sub>Alan Turing, 1951 · public-domain photograph via Wikimedia Commons.</sub>

Turing is one of the foundational figures of modern computer science and a central figure in the early intellectual history of artificial intelligence. His 1950 paper opens with a question that still sounds contemporary:

> **"Can machines think?"**

But Turing immediately runs into a problem. What exactly counts as a *machine*? More importantly, what exactly do we mean by *think*?

Rather than spend the entire argument trying to define intelligence, **Turing changes the problem**. He proposes a game.

### Reading Turing without reading all 27 pages

You do **not** need to read *Computing Machinery and Intelligence* from beginning to end to get something useful from it. Navigate by section heading rather than page number — different online copies paginate differently.

| Where to look | What Turing is doing | Why it matters now |
| --- | --- | --- |
| **§1 · The Imitation Game** | Starts from "Can machines think?", then replaces the definition problem with an observable game. | This is the move behind the Turing Test. It also raises a broader AI question: **what should count as evidence?** |
| **§2 · Critique of the New Problem** | Defends the substitution. Turing knows that changing the question changes what is being measured. | Passing a behavioural test is not automatically the same thing as explaining intelligence. |
| **§6 · Contrary Views on the Main Question** | Works through objections: consciousness, mathematical limits, creativity, mistakes, humour, originality and more. | Many arguments in today's LLM debates were already recognisable in 1950. |
| **§6 · Turing's prediction** | Predicts that an average interrogator may have only about a **70% chance of correct identification after five minutes**. | A historical benchmark to compare with modern Turing-style experiments. |
| **§7 · Learning Machines** | Suggests that instead of directly programming an adult mind, we might build something more like a **child machine** and educate it. | A surprisingly modern bridge from *programming intelligence* to *learning intelligence*. |

![READ](https://img.shields.io/badge/READ-595959?style=flat-square) [Turing, *Computing Machinery and Intelligence* (1950)](https://doi.org/10.1093/mind/LIX.236.433) [\[1\]](#references)

One useful way to read Turing: do not ask only *"Was he right?"* Ask *"Which part of the problem did he choose to make measurable, and what did that leave unresolved?"*

### Three objections Turing anticipated

#### The consciousness objection

A machine might behave convincingly without settling the question of whether it has an inner experience. That distinction is still central when people argue about whether an LLM "understands".

#### The "various disabilities" objection

Turing lists claims that machines will never be able to do things such as make mistakes, use humour, learn from experience or behave with human variety. Some of these claims look very different after decades of AI development.

#### Lady Lovelace's objection

The argument is that a machine can only do what we know how to order it to do. The modern version is easy to recognise: *can a generative model really create anything new, or is it merely rearranging what people put into it?*

---

## The imitation game

```mermaid
flowchart TB
    J[Human interrogator] -->|text only| A[Participant A]
    J -->|text only| B[Participant B]
    A -. hidden identity .-> H[Human]
    B -. hidden identity .-> M[Machine]
```

The interrogator can ask questions but cannot see the participants. The job is not to inspect the machine's code, architecture or hardware. The job is simply:

> **Which participant is human?**

That moves the argument from *what is intelligence?* into something closer to: *can the machine produce behaviour that we judge to be indistinguishable from human behaviour?*

This is the substitution that makes the whole week work. Turing moves the argument from an internal property we cannot easily define to behaviour we can actually observe.

### The original three-person game

Turing's 1950 paper first describes an imitation game involving a **man, a woman and an interrogator**. He then asks what happens if a machine takes one of the roles.

That matters because the paper is not simply a recipe for a benchmark. It is an argument about **imitation, judgement and observable behaviour**.

### Turing's prediction

Turing suggested that, around fifty years later, an average interrogator might have no better than about a **70% chance of correctly identifying the machine after five minutes of questioning**.

So what would *you* ask today to expose a modern machine?

---

## Designing our Turing Test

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
> The test does not just evaluate the machine. It also exposes the assumptions of the human judge.

![DISCUSS](https://img.shields.io/badge/DISCUSS-1a1a1a?style=flat-square) **In class** — we choose a small number of questions and use them in the [CT319 Turing Test](#the-ct319-turing-test). Keep proposed questions short. The goal is **not** to defeat the models with obscure trivia; it is to find questions where our judgement about **human behaviour** becomes interesting.

---

## The CT319 Turing Test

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

Hidden behind **A**, **B** and **C** are one **human**, **ChatGPT** and **Claude**. Every witness receives the same question, and identities stay hidden until the reveal.

![LIVE](https://img.shields.io/badge/LIVE-1a1a1a?style=flat-square) **In class** — your task is to decide **which witness is human**, and then to answer the harder question: **what evidence did you use?**

Look for the cues you instinctively trust:

`style` · `hesitation` · `humour` · `knowledge` · `emotion` · `grammar` · `local detail` · `imperfection` · `confidence`

> [!NOTE]
> Our classroom activity is a **Turing-style experiment**, not a formal replication of Turing's original game or a controlled scientific study. Experimental design affects the answer.

---

## A modern reality check

Seventy-six years after Turing's paper, **Cameron R. Jones and Benjamin K. Bergen** ran a modern version of the three-party Turing Test with real human judges and contemporary language models. Their paper, *Large language models pass a standard three-party Turing test*, was published in **PNAS in May 2026** [\[3\]](#references). The studies were **randomised, controlled and preregistered**.

This was not "ask ChatGPT a few questions and see what happens". The researchers built a controlled experiment in which an interrogator chatted **simultaneously with one human and one AI witness**, without knowing which was which, and then had to choose the human. That is close to the logic of our own classroom experiment — though their study used a strict head-to-head comparison, while our three-witness version puts ChatGPT and Claude side by side because our goal is discussion, not replication.

### How the experiment worked

| Design choice | What the researchers did |
| --- | --- |
| **Participants** | 126 UC San Diego psychology participants + 158 Prolific participants in the main studies |
| **Interaction** | text-only, one human witness versus one AI witness |
| **Time** | up to **5 minutes** per game |
| **Models** | GPT-4.5, LLaMa-3.1-405B, GPT-4o and ELIZA |
| **Judgement** | choose which witness was human, report confidence, explain the decision |
| **Scale** | **1,023 analysed games** across the two main studies |
| **Replication** | a later **15-minute** study tested whether longer conversations made the machines easier to spot |

```mermaid
flowchart LR
    I[Human interrogator] -->|5 min text chat| H[Human witness]
    I -->|same interface| A[AI witness]
    H --> J[Which one is human?]
    A --> J
    J --> C[Confidence + reason]
```

### The headline result

| AI witness | Selected as human |
| --- | ---: |
| **GPT-4.5 + PERSONA** | **73%** |
| **LLaMa-3.1 + PERSONA** | **56%** |
| GPT-4.5 without PERSONA | 36% |
| LLaMa-3.1 without PERSONA | 38% |
| ELIZA | 23% |
| GPT-4o without PERSONA | 21% |

> [!IMPORTANT]
> **73% → 36%**
>
> The same GPT-4.5 model moved from **36% to 73%** when given a carefully designed human-like persona.
>
> **Evaluation is not only about the model.** Prompt, interface, context, timing and the expectations of the human judge all become part of the system being evaluated.

### Why the prompt is part of the experiment

The PERSONA prompt was more than telling the model to "sound human". The researchers instructed it to behave like a **young, relatively introverted person who knew internet culture and used informal language and slang**. The setup supplied contextual detail — a name, a location, languages, current timestamps, things a human participant might reasonably know — and artificial responses were delayed to imitate **reading, thinking and typing time**.

Without a prompt, an LLM can fail for a trivial reason: by immediately declaring that it is an AI assistant. So the interesting question is not whether prompting "cheats". Every artificial participant is shaped by human design — ELIZA by its script, an LLM by its system prompt, a future model perhaps by fine-tuning. The paper treats the ability to **adapt behaviour when instructed** as part of the capability being tested.

Keep this in mind when we run ChatGPT and Claude in class: **the prompt is part of the experimental design**.

### Fifteen minutes did not make the problem disappear

The same paper reports a replication — its *Replication with Extended Time Limit* section — that made conversations **three times longer** and replaced the deprecated GPT-4.5 with GPT-5. It ran **396 analysed games** with **205 Prolific participants** [\[3\]](#references).

| 15-minute replication | Selected as human |
| --- | ---: |
| **GPT-5 + PERSONA** | **59%** |
| **LLaMa-3.1 + PERSONA** | **56%** |
| ELIZA | 17% |

Both persona-prompted models remained difficult to distinguish from humans, while ELIZA became much easier to identify. This matters because the obvious criticism of a five-minute test is *"give me longer and I will catch it."* The replication suggests **more time alone is not enough**, at least at fifteen minutes under these conditions.

### How humans actually judged

The researchers did not only record who won. They also analysed **what interrogators tried** and **why** they believed someone was human.

| What interrogators did | Approx. share of games |
| --- | ---: |
| **Small talk / personal details** | **61%** |
| **Social and emotional probing** | **50%** |
| Ask directly whether the witness was human | 19% |
| Situational-awareness questions | 13% |
| **Knowledge and reasoning questions** | **12%** |

Only a small minority concentrated on the formal knowledge or reasoning abilities we usually associate with an "intelligence test". Judgements leaned heavily on **language style, conversational flow, personality, emotion and social behaviour**.

One of the more revealing cues was **lack of knowledge**. A mistake, a typo or an admission of ignorance could make a witness look *more* human, because modern AI systems are expected to know too much.

### Which questions actually worked

Interrogators were often most accurate when they did something **unusual** — challenging how the witness handled a question, or using familiar LLM-style jailbreak instructions. Questions about ordinary human experience, or about the weather, were comparatively weak discriminators.

That gives us something to test in our own experiment: **are the questions we think are "very human" actually good at distinguishing humans from machines?**

### Reading the paper selectively

You do **not** need to read every statistical test. If you want the important parts, use this route:

| Read | Why it matters |
| --- | --- |
| **Significance + Abstract** | the claim, models, experimental design and headline results |
| **Introduction — The Turing test** | why a modern interactive test may tell us something different from static AI benchmarks |
| **Game setup / Methods** | how a seemingly philosophical question becomes an actual controlled experiment |
| **Results — Win rates** | the 73%, 56%, 36%, 23% results and what "passing" means statistically |
| **Results — Strategies & reasons** | arguably the best section for this week: how humans actually tried to detect AI |
| **Discussion — What does the Turing test measure?** | the authors' distinction between **intelligence** and **human-likeness** |
| **Discussion — Counterfeit people** | why convincing human imitation matters even if you reject the test as a measure of intelligence |

### Four ideas worth taking from the paper

#### 1 · Passing the test is an indistinguishability claim

A model does not need to demonstrate consciousness or solve every intellectual task. In this experiment, "passing" means that human interrogators **cannot reliably distinguish it from the real human witness**. That is a narrower claim than "the model is intelligent".

#### 2 · The test may now measure human-likeness more directly than intelligence

The authors argue that contemporary machines are already exceptionally strong at many traditional knowledge, logic and numerical tasks, so those abilities may no longer be what people use to identify a human. Instead, social behaviour, imperfection, conversational rhythm and cultural cues become more diagnostic.

**The target has moved because our idea of what machines are good at has moved.**

#### 3 · Human judges are part of the benchmark

The test does not produce a model score in isolation. Performance depends on:

`model` · `prompt` · `human opponent` · `interrogator` · `shared culture` · `interface` · `time limit`

That makes the Turing Test messy — but also more interesting than a fixed benchmark with a list of questions and predetermined answers.

#### 4 · Passing has consequences even if you reject the intelligence claim

The authors use the idea of **"counterfeit people"** to discuss systems that can convincingly stand in for humans during short interactions. Even if passing tells us nothing decisive about consciousness, the capacity to be mistaken for a person matters for **social engineering, misinformation, automated work and online interaction**. That gives the experiment practical significance beyond the philosophy of mind.

### Questions to challenge the paper

A good paper should give us things to argue with.

- Is **five minutes** enough to tell us anything meaningful? What about fifteen?
- Does a carefully engineered PERSONA prompt test the model, the prompt writer, or both?
- Would **AI experts** perform differently from ordinary participants?
- Does asking a machine to imitate a human test **intelligence**, or merely social mimicry?
- Could a system become *too knowledgeable, too polite or too grammatically clean* to look human?
- If the benchmark changes as humans learn what AI sounds like, can the Turing Test ever be a stable benchmark?

> [!WARNING]
> **Do not turn 73% into "GPT-4.5 is 73% intelligent".**
>
> The number means GPT-4.5-PERSONA was **chosen as the human witness in 73% of the relevant games**. That is a result about human identification under a specific experimental setup — not a percentage measure of intelligence.

---

## Passing is not the end of the argument

Suppose ChatGPT or Claude fools most of the class. That is evidence of a remarkable capability.

But now return to ELIZA.

> **ELIZA could create the impression of understanding using simple conversational rules. Modern LLMs are vastly more capable, flexible and complex, but the same warning still matters: do not infer more about the mechanism than the behaviour actually demonstrates.**

![LIVE](https://img.shields.io/badge/LIVE-1a1a1a?style=flat-square) **In class** — we run a small number of **pre-validated challenge prompts** against the same systems. We are not looking for internet party tricks or stale "gotchas", but for tasks that help us ask:

- Is the answer internally consistent?
- Did the model notice missing information?
- Can it maintain several changing constraints?
- Does confidence track correctness?
- Does rewording the same problem change the result?

If a challenge no longer makes a current model fail, that is useful evidence too. The purpose is to investigate the system, not to manufacture a failure.

---

## Why this matters for the rest of CT319

Week 1 is not only a history lesson. It gives us three lenses that keep coming back throughout the module:

| Lens | The question it asks |
| --- | --- |
| **Behaviour** | What does the system actually do? |
| **Mechanism** | How is that behaviour being produced? |
| **Evaluation** | What have we really shown when a system performs well? |

Search algorithms, heuristics, optimisation, machine learning and modern generative AI all look different when we keep those three lenses separate.

---

## Key terms

| Term | Meaning |
| --- | --- |
| **ELIZA effect** | The tendency to attribute understanding, intention or emotion to a system because of the responses it produces. |
| **Imitation game** | Turing's substitution for "can machines think?": a text-only game in which an interrogator must identify which hidden participant is human. |
| **Indistinguishability** | The criterion for "passing": judges cannot reliably tell the machine from the human. A narrower claim than "the machine is intelligent". |
| **PERSONA prompt** | A system prompt instructing a model to adopt a specific human character and style. In the 2026 study it moved GPT-4.5 from 36% to 73%. |
| **Human-likeness vs. intelligence** | The distinction the study's authors draw: the test may now measure how human a system seems rather than how capable it is. |
| **Counterfeit people** | Systems that can convincingly stand in for humans in short interactions — a social and security concern independent of the intelligence question. |

---

## If you remember only three things

1. **Turing changed the question.** Instead of defining intelligence first, he proposed judging observable behaviour through an imitation game.
2. **Conversation makes humans infer understanding.** ELIZA demonstrated this decades before modern LLMs.
3. **Passing for human and explaining intelligence are different problems.** Behaviour tells us something important, but not everything about how it was produced.

---

## One question to keep

> **If a machine behaves intelligently enough to convince us, how much should we care about what is happening underneath?**

There is no supplied answer. We keep returning to the tension between **behaviour, mechanism and evaluation** throughout CT319.

---

## Revision routes

| Type | Time | Resource |
| --- | ---: | --- |
| ![TRY](https://img.shields.io/badge/TRY-1a1a1a?style=flat-square) | 2–3 min | [Talk to ELIZA](https://www.masswerk.at/eliza/) |
| ![WATCH](https://img.shields.io/badge/WATCH-1a1a1a?style=flat-square) | ~5 min | [The Turing test: Can a computer pass for a human? — TED-Ed](https://www.youtube.com/watch?v=3wLqsRLvV-c) |
| ![READ](https://img.shields.io/badge/READ-595959?style=flat-square) | 10–15 min guided | Turing (1950) [\[1\]](#references) — use [the reading guide](#reading-turing-without-reading-all-27-pages) |
| ![READ](https://img.shields.io/badge/READ-595959?style=flat-square) | 5–8 min | Jones & Bergen (2026) [\[3\]](#references) — use [the selective route](#reading-the-paper-selectively) |

[![TED-Ed · The Turing test — Can a computer pass for a human?](https://img.youtube.com/vi/3wLqsRLvV-c/hqdefault.jpg)](https://www.youtube.com/watch?v=3wLqsRLvV-c)

**The five-minute route.** Read the abstract of Jones & Bergen, look at [the headline result](#the-headline-result), then read the paper's *Strategies & reasons* and *What does the Turing test measure?* sections. Those two connect most directly back to our own experiment.

---

## References

1. **Turing, A. M.** (1950). *Computing Machinery and Intelligence*. **Mind**, LIX(236), 433–460. [doi:10.1093/mind/LIX.236.433](https://doi.org/10.1093/mind/LIX.236.433)
   ![ARTEFACT](https://img.shields.io/badge/ARTEFACT-595959?style=flat-square) [Computer History Museum copy + PDF](https://www.computerhistory.org/chess/doc-431614f68ed44/)

2. **Weizenbaum, J.** (1966). *ELIZA — A Computer Program for the Study of Natural Language Communication Between Man and Machine*. **Communications of the ACM**, 9(1), 36–45. [doi:10.1145/365153.365168](https://doi.org/10.1145/365153.365168)
   ![ARTEFACT](https://img.shields.io/badge/ARTEFACT-595959?style=flat-square) [Original ELIZA source + DOCTOR script](https://commons.wikimedia.org/wiki/File:ORIGINAL_ELIZA_IN_MAD_SLIP.pdf) · ![EXPLORE](https://img.shields.io/badge/EXPLORE-8c8c8c?style=flat-square) [MIT archive record for the 1965 source listing](https://dome.mit.edu/handle/1721.3/201699)

3. **Jones, C. R., & Bergen, B. K.** (2026). *Large language models pass a standard three-party Turing test*. **PNAS**, 123(21). Published 19 May 2026. [doi:10.1073/pnas.2524472123](https://doi.org/10.1073/pnas.2524472123)
   ![OPEN ACCESS](https://img.shields.io/badge/OPEN%20ACCESS-8c8c8c?style=flat-square) [PubMed Central full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13214042/) · ![PREPRINT](https://img.shields.io/badge/PREPRINT-8c8c8c?style=flat-square) [arXiv:2503.23674](https://arxiv.org/abs/2503.23674) (earlier version, titled *Large Language Models Pass the Turing Test*) · ![DATA](https://img.shields.io/badge/DATA-8c8c8c?style=flat-square) [OSF — anonymised conversation data](https://osf.io/jk7bw) · ![TRY](https://img.shields.io/badge/TRY-1a1a1a?style=flat-square) [turingtest.live](https://turingtest.live/)

---

## Further reading

Start with one thing that interests you. This is not another reading list to complete — the optional material is here for when you want to go deeper.

| If you are curious about… | Go here |
| --- | --- |
| **How the Turing Test is interpreted philosophically** | [Stanford Encyclopedia of Philosophy — The Turing Test](https://plato.stanford.edu/entries/turing-test/) |
| **ELIZA, chatbots and their cultural history** | [Computer History Museum — Chatbots Decoded](https://computerhistory.org/stories/chatbots-decoded/) |
| **A longer Turing Test explainer** | [Computerphile — The Turing Test](https://www.youtube.com/watch?v=Qbp3LJvcX38) |
| **Turing's wider legacy** | [Oxford Academic — The Alan Turing Collection](https://academic.oup.com/comjnl/pages/alan-turing-collection) |

---

## Formal lecture material

The formal **Week 1 lecture slides and notes are on Canvas**. This wiki page is the companion for the story, the experiment, the discussion and the revision material.

<sub>[↑ Contents](#contents) · [← Home](Home)</sub>
