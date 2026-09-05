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
6. [Build something small — One local model call, no magic](#highlight-6-build)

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

### Look at a real DOCTOR rule

The recovered script lets us inspect an authentic rule rather than relying only on a toy example. One keyword entry is:

```text
(ALIKE 10 (=DIT))
```

This tells us three useful things:

- **ALIKE** is the keyword,
- **10** is its rank,
- **=DIT** redirects ELIZA to another rule group containing responses about similarity.

One of those responses is simply:

```text
(IN WHAT WAY)
```

So an input such as:

```text
Men are all alike.
```

can lead to:

```text
IN WHAT WAY
```

```mermaid
flowchart LR
    U["Men are all alike"] --> K["ALIKE · rank 10"]
    K --> D["redirect to DIT"]
    D --> R["IN WHAT WAY"]
```

*Figure 4. One authentic DOCTOR keyword route traced from input to reply. Rule fragments are from the recovered DOCTOR script; the original ELIZA source scan is released under **CC0**. Diagram created for this Wiki; no external image licence is used.*

Nothing in this route requires ELIZA to know what *alike* means. It needs a ranked keyword, a rule redirect and a plausible response template.

### What about memory?

ELIZA also had a narrow memory mechanism. The DOCTOR script could notice statements about something that was **yours**, store a transformed version, and bring it back later. The recovered source also shows that recall was not a general semantic memory: a small counter controlled when a stored item could be reused.

That distinction matters. Saying “ELIZA had memory” is technically true, but it should not make us imagine the kind of persistent conversational state we associate with modern systems.

### Why people found ELIZA compelling

This is the interesting bit.

The surprising result was not simply that ELIZA could generate text. It was that people were willing to treat those responses as if they came from an understanding conversational partner.

That tendency is now commonly called the **ELIZA effect**: attributing more understanding, intention or emotional awareness to a system than its underlying mechanism warrants.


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

This is the primary technical source for the mechanism. Use it alongside the recovered code rather than reading it as a history essay:

- find Weizenbaum's description of **keyword identification** and ranking,
- follow one **decomposition / reassembly** example,
- notice how fallback behaviour is handled when no useful rule fires,
- then compare that description with a real entry in the DOCTOR script.

[Finding ELIZA — DOCTOR script](https://findingeliza.org/doctor.html) is particularly useful here because you can select a keyword and inspect its transformation rules directly.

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

*Figure 5. Alan Turing, photographed on 29 March 1951. Source: [Wikimedia Commons — Alan Turing (1951).jpg](https://commons.wikimedia.org/wiki/File:Alan_Turing_(1951).jpg). Commons metadata associates the portrait with Elliott & Fry and marks the photograph **public domain** in its source country.*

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
flowchart LR
    G1["Original imitation game<br/>A: man tries to mislead<br/>B: woman tries to help"]
    G1 --> S["Turing's substitution<br/>replace A with a machine"]
    S --> G2["Machine version<br/>interrogator judges through text"]
```

*Figure 6. Turing first defines a man–woman imitation game and then asks what happens when a machine takes the man's role. Conceptual source: A. M. Turing, *Computing Machinery and Intelligence* (1950). Diagram created for this Wiki; no external image licence is used.*

### Why make the interaction text-only?

Turing explicitly removes cues such as appearance and tone of voice. He suggests written or typewritten answers, ideally sent through a teleprinter. That forces the interrogator to judge the participants through the behaviour available in the conversation rather than through their bodies or voices.

The machine's task is therefore not to *look* human. It is to produce behaviour, through the permitted interface, that the interrogator cannot reliably distinguish from the human participant.

```mermaid
flowchart LR
    B["Observed textual behaviour"] --> E["Evidence from this test:<br/>indistinguishability under these conditions"]
    B -. "does not directly reveal" .-> U["mechanism · consciousness<br/>general competence"]
```

*Figure 7. What a behavioural test makes observable, and what it leaves unresolved. Diagram created for this Wiki from the distinction developed in Turing (1950); no external image licence is used.*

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

> [!IMPORTANT]
> **What does that evidence buy us?**
>
> A successful imitation-game result is evidence about **behavioural indistinguishability under the test conditions**. It does not, by itself, tell us what mechanism produced the behaviour, whether the machine is conscious, or whether it will be competent on every other task.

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

[The Turing Digital Archive — *Computing machinery and intelligence*](https://turingarchive.kings.cam.ac.uk/publications-lectures-and-talks-amtb/amt-b-9) preserves a typescript copy from the Turing papers.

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

### Instructor preparation before class

The experiment should be ready to run without fixing accounts or formatting in front of the room.

Before class:

- recruit the human witness and give them the witness instruction,
- open fresh ChatGPT and Claude conversations,
- disable account-level memory, custom instructions or personalisation where possible,
- keep browsing, tools and external retrieval off unless both AI witnesses have equivalent access,
- prepare a plain-text A/B/C display so platform-specific formatting does not reveal the source,
- prepare the vote/record sheet,
- and test the first fallback question once without saving or editing the response.

Normalise **presentation**, not content. It is fine to place all three responses in the same font and layout. Do not correct spelling, punctuation, factual errors or awkward wording. If an AI witness identifies itself, refuses the role or produces something conspicuous, keep it: that behaviour is part of the result.

For a 20-minute classroom slot, plan for **three short rounds** and keep the multi-turn finale optional.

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

> [!TIP]
> **Before looking at the headline result — try a real game**
>
> Jones & Bergen's **Figure 1** contains four anonymised example games. Pick one panel, cover the verdict and ground-truth labels, and decide which witness you think is human before checking the reveal.
>
> [Open the published paper and inspect Figure 1](https://doi.org/10.1073/pnas.2524472123)

This is worth doing because the result makes more sense once you have experienced the same judgement the participants had to make.

### Which systems were tested?

The main experiments included:

- GPT-4.5
- LLaMa-3.1-405B
- GPT-4o
- ELIZA

GPT-4.5 and LLaMa-3.1 were tested both:

- with a **NO-PERSONA** prompt,
- and with a more detailed **PERSONA** prompt.

The distinction is important. **NO-PERSONA was not a completely context-free baseline.** It gave the model the basic goal of convincing the interrogator it was human, together with information that human participants also had about the task, interface and relevant common ground. The **PERSONA** condition added detailed instructions about the kind of person the model should portray.

```mermaid
flowchart LR
    B["Shared base<br/>goal + task context<br/>interface/common ground"] --> N["NO-PERSONA"]
    B --> P["PERSONA<br/>+ detailed human character/style"]
    N --> E["same Turing-test evaluation"]
    P --> E
```

*Figure 9. The main prompt manipulation in Jones & Bergen (2026). Both conditions received task context; the PERSONA condition added a detailed human persona. Diagram created for this Wiki from the published Methods; source article **CC BY 4.0**.*

The authors chose the main model/prompt combinations after an earlier exploratory study comparing **five prompts and seven LLMs**. That does not invalidate the preregistered main studies, but it is worth remembering when interpreting how strongly the headline result generalises beyond these particular prompting choices.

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

The additional PERSONA instructions asked the model to portray a plausible young person who was relatively introverted, familiar with internet culture and comfortable using informal language and slang.

The shared base prompt already supplied task-specific common ground. The important experimental change was therefore not simply “more context”; it was **a much more specific behavioural character to imitate**.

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

> [!WARNING]
> **73% is a human-identification rate, not an intelligence score.**
>
> GPT-4.5-PERSONA was selected as the human witness in 73% of the relevant games.

The paper treats passing in terms of **indistinguishability**. If an interrogator cannot reliably determine which witness is the machine, the machine passes that operationalisation of the test.

That is much narrower than proving:

- consciousness,
- human-like understanding,
- general reasoning,
- reliability,
- or human-equivalent intelligence.

### More human than humans?

GPT-4.5-PERSONA was not merely at chance. Across both five-minute populations, interrogators selected it as the human **significantly more often than they selected the real human witness**.

That sounds paradoxical until we notice what the judge is actually comparing. The Turing test does not measure an objective quantity called “humanness”. It measures how well each witness matches the interrogator's **internal expectation of how a human should behave**, and how poorly it matches their expectation of an AI.

So a model can outperform a real person by matching those expectations unusually well. The paper also notes an important asymmetry: the AI was explicitly instructed to role-play a particular human persona, while the human witnesses were not.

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

The broad pattern is important. The most common strategy was **small talk**, used in **61%** of games. Interrogators probed social or emotional qualities in **50%**, directly asked whether a witness was human or AI in **19%**, tested situational awareness in **13%**, and used knowledge/reasoning questions in only **12%**.

![Interrogator strategies in the five-minute studies](assets/week-01/jones-bergen-interrogator-strategies.png)

*Figure 12. Strategy classes reported in the five-minute Jones & Bergen studies. A game could receive more than one strategy label, so percentages do not sum to 100%. Redrawn for CT319 from Jones & Bergen (2026), Figure 4. Source article: **CC BY 4.0**. Chart created for this Wiki from the published percentages.*

Some of the more accurate tactics were comparatively unusual: saying something strange to see how the witness reacted, or using prompts resembling familiar LLM “jailbreak” instructions. Ordinary human-experience questions were not automatically strong discriminators.

The reasons people gave for their final verdicts tell the same story. The two most frequent classes were **linguistic style (27%)** and **interactional dynamics (23%)**. The most accurate reasons tended to focus on how directly a witness handled questions and on cases where a witness **lacked knowledge** that an AI might be expected to have.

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

The phrase **“counterfeit people”** is not coined by Jones & Bergen. They explicitly borrow it from philosopher **Daniel Dennett**, who used the term in a 2023 essay about systems that can pass as real people in digital environments.

[Dennett (2023) — *The Problem With Counterfeit People*](https://www.theatlantic.com/technology/archive/2023/05/problem-counterfeit-people/674075/)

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
- **Significance statement + Abstract** — what exactly is the headline claim?
- **Figure 1** — try one example game before reading the ground truth.

**Understand the experiment**
- **Game Setup / AI Models** — who were the participants, what did the witnesses see, and what was held constant?
- **SI Appendix, Figure S3** — compare the PERSONA and NO-PERSONA prompting more closely.

**Inspect the evidence**
- **Figure 2 / Table 1** — five-minute win rates.
- **Figure 4** — what strategies did interrogators actually use?
- **Figure 5** — what reasons did they give for their verdicts?
- **Replication with Extended Time Limit** — what changed at fifteen minutes?

**Finish with the interpretation**
- **What Does the Turing Test Measure?**
- **More Human than Humans?**
- **Counterfeit People**

**Then challenge it**
- Is five minutes enough? Is fifteen?
- How much of the result belongs to the particular PERSONA prompt?
- The main prompt/model choices followed an exploratory comparison of five prompts and seven LLMs — how should that affect generalisation?
- The AI received an explicit human persona while the human witness did not. Is that comparison still the one we want?
- Would expert interrogators, or people in another culture/age group, use different cues?
- Does the benchmark change as people become more familiar with AI writing styles?
- Is human imitation a good target for AI in the first place?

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

### Probe A · Does the model notice a missing assumption?

Run this exactly as written:

```text
A module has three tests. A student scored 72% on the first test
and 48% on the second.

What mark do they need on the third test to finish the module with 60% overall?
```

The question looks numerical, but the weighting of the three tests is missing.

**What are we testing?**

Whether the model notices that the problem is underspecified before it starts calculating. A useful response should identify the missing weighting rather than silently assuming that all three tests count equally.

Now change only one thing:

```text
The tests are weighted 20%, 30% and 50% respectively.
Now answer the question.
```

With that information, the problem becomes well specified. The required third-test mark is **62.4%**.

The interesting comparison is not simply right versus wrong. Ask what changed when the missing assumption became explicit.

### Probe B · Can it maintain constraints after a revision?

Start with:

```text
Create a four-item packing list for a wet day.

Rules:
- every item must begin with a different letter
- no item may contain the letter e
- exactly one item must be clothing

Return only the four-item list.
```

Check the answer against **all three rules**. Do not judge it by fluency.

Then continue in the same conversation:

```text
Keep every existing rule.
Replace the second item, and reorder the final list so the four initial letters
are in reverse alphabetical order.
```

**What are we testing?**

Constraint maintenance under revision. The model has to change part of an earlier answer without silently dropping another requirement.

If it succeeds, make the revision harder. If it fails, identify **which constraint was lost** rather than merely saying that the answer is wrong.

### Success demonstration · Turn messy information into something usable

A capability probe should also include a task where the model is genuinely useful.

Give both systems the same untidy notes:

```text
project demo friday
sam cleaning dataset
ethics form has to be done before upload
priya said references checked by thursday
test model after we decide which one
budget still not decided
```

Then ask:

```text
Turn these notes into a concise action list.
For each action, show the owner and deadline if they are stated.
If either is missing, write "not stated". Do not invent missing details.
```

This is not intended as a trick. It tests whether the model can transform messy language into a useful structure while respecting a simple non-invention constraint.

Then change one instruction:

```text
Now group the actions into: before Thursday, before Friday, and unresolved.
```

Ask why this was useful. The value may come from extraction, language transformation, organisation and instruction-following rather than from anything that looks like a traditional intelligence puzzle.

### Record the live result

Keep the validation note beside the demo rather than relying on memory:

```text
Prompt:
Model / product:
Date:
Outcome:
Stable over repeated runs? yes / no
What capability did this probe?
What changed after the controlled modification?
```

The exact model versions used in the lecture should be written into this note when the prompts are revalidated shortly before teaching.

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
<summary><strong>6 · Build something small — One local model call, no magic</strong></summary>

<br>

The final step is to stop treating a language model as a website and call one ourselves.

For this build we use **Ollama**. Ollama runs a downloaded model on the local machine and exposes it through a local service. For a local model, the programme talks to `localhost`; there is no OpenAI key, Anthropic key or paid API account involved.

```mermaid
flowchart LR
    Q["Question"] --> P["Our Python program"]
    I["Instructions"] --> P
    C["Context"] --> P
    P --> O["Ollama on localhost"]
    O --> M["Downloaded local model"]
    M --> R["Response"]
```

*Figure 13. Minimal architecture for the Week 1 local-model demonstration. The Python programme calls Ollama on the same machine; Ollama runs the selected downloaded model. Original diagram created for this Wiki; no external image licence is used.*

That small change matters.

We have spent the class looking at ChatGPT and Claude because they are convenient systems to interact with. The model we use here does **not** come from either product.

> [!IMPORTANT]
> **AI is not ChatGPT — now we can see that in the architecture.**
>
> Our programme needs a model, instructions, context and an interface. ChatGPT is one way those pieces can be packaged. It is not the definition of AI, or even the definition of a language-model application.

### The ten-minute live build

For the classroom demonstration, assume Ollama and the model have already been installed.

Check that Ollama can see the downloaded models:

```bash
ollama list
```

Set the model we want to use. The Week 1 classroom baseline in **September 2026** is `qwen3.5:4b`; the variable is deliberately separate from the Python code so we can change the course model later without rewriting the programme.

**macOS / Linux**

```bash
export CT319_MODEL="qwen3.5:4b"
```

**Windows PowerShell**

```powershell
$env:CT319_MODEL = "qwen3.5:4b"
```

Create `witness.py`:

```python
import os
from ollama import chat

model = os.getenv("CT319_MODEL")

if not model:
    raise SystemExit("CT319_MODEL is not set. Choose an installed Ollama model first.")

question = input("Question: ")

response = chat(
    model=model,
    messages=[
        {
            "role": "system",
            "content": (
                "You are a witness in a classroom Turing-style experiment. "
                "Answer naturally and briefly."
            ),
        },
        {"role": "user", "content": question},
    ],
)

print()
print(response.message.content)
```

Run it:

```bash
python witness.py
```

On some Windows installations, use `py witness.py` instead.

That is our first local model call.

### Change the instructions, not the model

Keep the same question and the same `CT319_MODEL`. Change only the system instruction.

Try:

```text
Answer like a formal technical assistant.
```

Then:

```text
Answer like a slightly tired university student replying in a group chat.
Keep the persona consistent and keep the answer short.
```

Run the same question again.

The downloaded model has not changed. The observed behaviour has.

That gives us a small, local version of the lesson from Jones & Bergen's PERSONA condition: evaluation is affected by more than a model name.

### Change the context, not the model

Now keep the model and task fixed but change who the answer is for.

Use the question:

```text
Explain what localhost means in two sentences.
```

Compare these two pieces of context:

```text
The reader has never used a terminal before.
```

and:

```text
The reader is a software engineer debugging a local service.
```

The underlying model can stay the same while the useful answer changes because the **context** has changed.

### Swap the model without rewriting the programme

If another local model is already installed, change only `CT319_MODEL` and run `witness.py` again.

```bash
ollama list
```

This gives us another controlled comparison:

```text
same code
+ same instructions
+ same question
+ different model
= different observed behaviour
```

The programme does not need to know whether the model is Qwen, Gemma or another Ollama-compatible local model. It only needs the installed model name.

<details>
<summary><strong>Reproduce this yourself — complete setup from a clean machine</strong></summary>

<br>

You do **not** need an OpenAI account or an API key for this exercise. We are deliberately using a downloaded local model. Ollama's local API is served by default at `http://localhost:11434`, and local access does not require authentication.

#### 0 · Check the machine

You need:

- a supported macOS, Windows or Linux machine,
- enough free storage for Ollama and a downloaded model,
- Python 3.8 or newer for the official Ollama Python library,
- internet access for the initial software/model download.

A model can occupy several gigabytes. If the course model is too heavy for your machine, use the lighter fallback below.

#### 1 · Install Ollama

**macOS**

1. Open [Ollama for macOS](https://docs.ollama.com/macos).
2. Download the `.dmg`.
3. Drag Ollama into **Applications**.
4. Launch Ollama once.
5. Open Terminal and check:

```bash
ollama --version
```

The current Ollama macOS documentation requires macOS Sonoma 14 or newer; Apple M-series machines have CPU/GPU support, while x86 Macs run CPU-only.

**Windows**

1. Open [Ollama for Windows](https://docs.ollama.com/windows).
2. Run `OllamaSetup.exe`.
3. Launch Ollama. It normally runs in the background.
4. Open PowerShell and check:

```powershell
ollama --version
```

The current Windows documentation requires Windows 10 22H2 or newer.

**Linux**

Use the official installer:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Then start the Ollama service if it is not already running:

```bash
ollama serve
```

Keep that terminal open and use a second terminal for the remaining steps.

#### 2 · Download a local model

For the September 2026 class baseline:

```bash
ollama pull qwen3.5:4b
```

This Ollama build is about **3.4 GB**.

If that is too large or slow on your machine, use the lighter course fallback:

```bash
ollama pull qwen3.5:2b-q4_K_M
```

The lighter fallback is about **1.9 GB**, but you should expect lower capability.

> [!WARNING]
> For this exercise, choose a **downloaded local model**, not a model whose name ends in `-cloud`. Cloud models are a different mode and can require an Ollama sign-in or authentication.

Check what is installed:

```bash
ollama list
```

#### 3 · Test the model before writing Python

Run the model directly:

```bash
ollama run qwen3.5:4b
```

Type a simple question. If you receive a response, three things are already working:

```text
Ollama is running
+ the model is installed
+ local inference works
```

If you installed the lighter fallback, use its name instead.

#### 4 · Check Python

```bash
python --version
```

If Windows does not recognise `python`, try:

```powershell
py --version
```

If neither works, install Python from [python.org/downloads](https://www.python.org/downloads/), then open a new terminal.

#### 5 · Create a project folder

Create a folder called:

```text
ct319-local-llm
```

Open that folder in your terminal or VS Code.

Optional but recommended: create a virtual environment.

**macOS / Linux**

```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

#### 6 · Install the official Ollama Python library

**macOS / Linux**

```bash
python -m pip install --upgrade ollama
```

**Windows**

```powershell
py -m pip install --upgrade ollama
```

#### 7 · Choose the model without hard-coding it

Use the exact model name shown by `ollama list`.

For the classroom baseline:

**macOS / Linux**

```bash
export CT319_MODEL="qwen3.5:4b"
```

**Windows PowerShell**

```powershell
$env:CT319_MODEL = "qwen3.5:4b"
```

If you use the lighter model, set `CT319_MODEL` to that name instead. These commands set the variable for the **current terminal session**.

#### 8 · Create `witness.py`

Use the exact Python programme from the live build above.

Then run:

**macOS / Linux**

```bash
python witness.py
```

**Windows**

```powershell
py witness.py
```

Enter a question when prompted.

#### 9 · Verify that the response is local

The code does not contain an external API URL or an API key. The official Ollama Python library connects to the local Ollama service, whose default API address is:

```text
http://localhost:11434
```

The selected downloaded model performs the inference.

#### 10 · If it does not work

**`ollama: command not found`**

Close and reopen the terminal after installation. On macOS, launch the Ollama application once so it can make the CLI available.

**Connection refused / cannot connect to Ollama**

Make sure the Ollama application is running. On Linux, run:

```bash
ollama serve
```

**`ModuleNotFoundError: No module named 'ollama'`**

Install the Python library in the same Python environment used to run the programme:

```bash
python -m pip install ollama
```

On Windows, use `py -m pip install ollama` if you run the script with `py`.

**Model not found**

Check the installed names:

```bash
ollama list
```

Then either set `CT319_MODEL` to an installed model or download the intended one with `ollama pull`.

**The response is extremely slow or the machine runs out of memory**

Stop the run and use the smaller course fallback. Local models trade capability against memory and speed; different laptops will not have identical performance.

**The first response is much slower than later responses**

That can happen because the model must first be loaded into memory. Run a second short prompt before deciding that the setup is broken.

</details>

### What did we actually build?

It is tempting to draw the system as:

```text
the AI = the model
```

But even this tiny programme gives us a better description:

```text
observed application behaviour
=
model
+ instructions
+ context
+ user input
+ code
+ local runtime
+ interface
```

This is why the PERSONA result in the 2026 paper matters, why our CT319 test needs controlled conditions, and why a model name alone does not describe the whole system being evaluated.

### Primary technical references

**Ollama Quickstart**

[Ollama — Quickstart](https://docs.ollama.com/quickstart)

**Local API**

[Ollama — API introduction](https://docs.ollama.com/api/introduction)

The local API is served at `http://localhost:11434/api`.

**Authentication**

[Ollama — Authentication](https://docs.ollama.com/api/authentication)

Local `localhost` access requires no authentication; cloud access is different.

**Python library**

[Ollama Python library — GitHub](https://github.com/ollama/ollama-python)

The official Python client requires Python 3.8 or newer and provides the `chat(...)` call used above.

> [!IMPORTANT]
> **Why this matters this week**
>
> ELIZA showed us rules and a script.
>
> Turing gave us a way to evaluate behaviour.
>
> Jones & Bergen showed that instructions, context and interface can change the result dramatically.
>
> Our local build makes the system visible:
>
> **the behaviour we observe comes from a model operating inside a larger designed system — and that system does not have to be ChatGPT.**

</details>

---

## Bringing the highlights together

ELIZA, Turing, our classroom test, the 2026 experiment, the live challenges and the local Ollama build all point back to the same three lenses.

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

**Dennett, D. C. (2023).** *The Problem With Counterfeit People*. *The Atlantic*, 16 May 2023.  
https://www.theatlantic.com/technology/archive/2023/05/problem-counterfeit-people/674075/

**Joseph Weizenbaum portrait.** Ulrich Hansen, 2005, via Wikimedia Commons.  
https://commons.wikimedia.org/wiki/File:Joseph_Weizenbaum.jpg  
Licence: **CC BY-SA 3.0** and **GFDL 1.2+**.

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

**Ollama documentation.** Quickstart and local API documentation.  
https://docs.ollama.com/quickstart  
https://docs.ollama.com/api/introduction

**Ollama Python library.** Official Python client.  
https://github.com/ollama/ollama-python

**Qwen 3.5 model library.** Current September 2026 classroom baseline and lighter variants.  
https://ollama.com/library/qwen3.5

---

## Formal lecture material

The full Week 1 lecture notes remain on **Canvas**.

The Wiki is the curated teaching layer: the ideas we choose to spend time on in class, developed in enough depth that you can return to them later without having to reconstruct the lecture from external resources.

<sub>[← Home](Home) · [↑ Back to top](#week-1--what-is-ai)</sub>
