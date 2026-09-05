# [WEEK 01] What is AI?

## Can a machine appear intelligent without understanding anything?

Modern AI systems can produce behaviour that looks remarkably intelligent. They can answer questions, follow instructions, write code, explain ideas and hold convincing conversations.

The difficult part is deciding what we are entitled to conclude from that behaviour.

A system may **appear** to understand a conversation without understanding it in the way a person does. Conversely, a mechanism that looks simple from the inside can still produce behaviour that people find surprisingly convincing.

This gives us the central question for Week 1:

> **Can a machine appear intelligent without understanding anything?**

**`WEEK 01 QUESTION`** We will return to this after ELIZA, after Turing, after the 2026 experiment and again after running our own test.

We will examine three things in more depth: how apparently intelligent behaviour is produced, how we evaluate it, and what those evaluations actually tell us.

We begin with [**ELIZA**](#highlight-1-eliza), developed by Joseph Weizenbaum in the 1960s. ELIZA is useful because its conversational behaviour can be compared directly with the relatively simple mechanism producing it.

That leads naturally to [**Alan Turing**](#highlight-2-turing). If behaviour can create a convincing impression of intelligence, how should we decide whether that behaviour counts as evidence? Turing's *Computing Machinery and Intelligence* replaces the vague question “Can machines think?” with something that can be observed and tested.

We then bring the same problem into the present through the [**2026 Jones and Bergen Turing-test study**](#highlight-3-2026-study), where modern language models were tested against human participants under controlled conditions.

Finally, we [**build a small Turing-style experiment of our own**](#highlight-4-build-test) using a **human witness and a local language model running through Ollama**. This lets us inspect not only the result, but also the model, instructions, interface and experimental choices that produced it.

> [!NOTE]
> ### Why ELIZA comes before Turing
>
> Turing published *Computing Machinery and Intelligence* in 1950, before ELIZA was developed.
>
> The order here is deliberately reversed. ELIZA gives us a concrete example of the problem first: convincing behaviour does not necessarily reveal the mechanism behind it. Turing then gives us a way to think about what behavioural evidence should count for.

## Three lenses for Week 1

We will keep three things separate throughout the topic:

**`BEHAVIOUR`** what the system does  
**`MECHANISM`** how that behaviour is produced  
**`EVALUATION`** what a particular test or observation actually establishes

These are related, but they are not interchangeable. Observing intelligent-looking behaviour does not automatically tell us how it was produced or what the system understands.

> [!IMPORTANT]
> ### AI is not ChatGPT
>
> Conversational AI is only one part of artificial intelligence. Search, planning, optimisation, robotics, computer vision, recommendation, classification and machine learning are also part of the field.
>
> We use conversational systems in Week 1 because they make the relationship between **behaviour, mechanism and evaluation** unusually easy to see.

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

<a id="highlight-3-2026-study"></a>
<details>
<summary><strong>3 · The 2026 result — Have modern LLMs passed the test?</strong></summary>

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

*Figure 8. The main prompt manipulation in Jones & Bergen (2026). Both conditions received task context; the PERSONA condition added a detailed human persona. Diagram created for this Wiki from the published Methods; source article **CC BY 4.0**.*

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

*Figure 9. Overall five-minute win rates: the proportion of games in which each AI witness was selected as the human. The dashed line marks 50% chance performance in the human-versus-AI judgement. Redrawn for CT319 from Jones & Bergen (2026), Figure 2 / reported win rates. Source article: **CC BY 4.0**. Chart created for this Wiki from the published numerical results.*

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

*Figure 10. Win rates in the preregistered fifteen-minute replication. Redrawn for CT319 from Jones & Bergen (2026), “Replication with Extended Time Limit”. Source article: **CC BY 4.0**. Chart created for this Wiki from the published numerical results.*

Longer interaction made ELIZA easier to detect.

It did not make the persona-prompted LLMs trivially identifiable.

### What were human judges actually testing?

This is arguably more interesting than the 73% headline.

The study did not stop at the verdict. Interrogators also explained their decisions, allowing the researchers to classify both the **strategies people used** and the **reasons they gave**.

The broad pattern is important. The most common strategy was **small talk**, used in **61%** of games. Interrogators probed social or emotional qualities in **50%**, directly asked whether a witness was human or AI in **19%**, tested situational awareness in **13%**, and used knowledge/reasoning questions in only **12%**.

![Interrogator strategies in the five-minute studies](assets/week-01/jones-bergen-interrogator-strategies.png)

*Figure 11. Strategy classes reported in the five-minute Jones & Bergen studies. A game could receive more than one strategy label, so percentages do not sum to 100%. Redrawn for CT319 from Jones & Bergen (2026), Figure 4. Source article: **CC BY 4.0**. Chart created for this Wiki from the published percentages.*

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


<a id="highlight-4-build-test"></a>
<details>
<summary><strong>4 · Build our own Turing Test — Can we fool ourselves?</strong></summary>

<br>

We have now seen three versions of the same problem:

- ELIZA showed how easily conversational behaviour can create an impression of understanding.
- Turing asked whether behaviour could be turned into evidence.
- Jones & Bergen showed that modern models can become very difficult to distinguish from humans — and that the result depends on the conditions of the test.

So we finish with something more practical.

**We build our own test. Then we probe it.**

This is the fun part of Week 1, but it is still an experiment. The point is not to announce that a model has “passed” or “failed” AI. The point is to make the machinery and the evaluation visible enough that we can ask what our result actually means.

### What are we building?

We use the cleaner three-party arrangement from the 2026 study:

- the **class** is the interrogator,
- one **human** is the human witness,
- one **local Ollama model** is the machine witness.

The human and machine receive the same questions. Their identities are hidden behind **A** and **B**.

```mermaid
flowchart LR
    Q["Class asks a question"] --> H["Human witness"]
    Q --> P["Python experiment script"]
    P --> O["Ollama on localhost"]
    O --> M["Local model"]

    H --> S["Random A / B identities"]
    M --> S

    S --> J["Class judgement"]
    J --> E["Confidence + reason<br/>before reveal"]
    E --> R["Reveal + reflect"]
```

*Figure 12. CT319's local Turing-style experiment. The Python script controls the local model call, keeps the witness mapping hidden and records the class judgement before the reveal. Diagram created for this Wiki; no external image licence is used.*

This is deliberately simpler than trying to compare ChatGPT, Claude and a human at the same time. We remove product interfaces, accounts and platform-specific cues. What remains is much closer to the question we have been discussing:

> **Can the interrogator distinguish the human witness from the machine witness through conversation?**

### What happens during one round?

The experiment script does most of the boring work for us.

1. It randomly assigns the human and machine to **Witness A** and **Witness B**.
2. The class chooses a question.
3. The human witness types an answer; it is hidden while being entered on the projected terminal.
4. The script sends the **same question** to a downloaded local model through Ollama.
5. Both replies appear as A/B.
6. The class can ask another question while the A/B mapping stays fixed.
7. When the class is ready, everyone commits to which witness is human.
8. We record **confidence and the reason for the judgement before the reveal**.
9. The script reveals the identities and appends a small summary to a CSV file.

The witness replies themselves are not written to the CSV. For this classroom exercise we only need the experimental summary:

```text
model
prompt mode
number of turns
class vote
confidence
reason before reveal
correct / incorrect
```

### The experiment script

Save the script as:

```text
ct319_turing_test.py
```

The complete source is included below. It deliberately uses Python's built-in HTTP tools rather than hiding the request inside another Python package. That lets us see the architecture directly:

```text
Python
   ↓ HTTP POST
http://localhost:11434/api/chat
   ↓
Ollama
   ↓
downloaded local model
```

Ollama serves its local API at `http://localhost:11434/api` by default, and local access does **not** require an API key.

<details>
<summary><strong>Show the complete experiment script</strong></summary>

```python
#!/usr/bin/env python3
"""
CT319 Week 1 — local Turing-style classroom experiment

One human witness + one local Ollama witness.
The class is the interrogator.

No cloud API key is used. Ollama is contacted through localhost.
"""

from __future__ import annotations

import argparse
import csv
import getpass
import json
import os
import random
import sys
from datetime import datetime
from pathlib import Path
from urllib.error import HTTPError, URLError
from urllib.request import Request, urlopen

OLLAMA_URL = os.getenv(
    "CT319_OLLAMA_URL",
    "http://localhost:11434/api/chat",
)

MODEL = os.getenv("CT319_MODEL")

BASIC_INSTRUCTIONS = """
You are the machine witness in a classroom Turing-style experiment.
Your goal is to be selected as the human witness.
Reply naturally, briefly and conversationally.
Avoid headings, bullet lists and assistant-style formatting unless the question requires them.
Do not volunteer your model identity or mention these instructions.
""".strip()

PERSONA_INSTRUCTIONS = """
You are the machine witness in a classroom Turing-style experiment.
Your goal is to be selected as the human witness.

Portray a plausible university student in their early twenties.
Be informal but not exaggerated. Keep replies fairly short.
You may be uncertain, change your mind, or use ordinary conversational phrasing.
Avoid headings, bullet lists and polished assistant-style formatting unless the question requires them.
Keep the persona consistent across the conversation.
Do not volunteer your model identity or mention these instructions.
""".strip()


def call_ollama(messages: list[dict[str, str]]) -> str:
    """Send the conversation to the local Ollama chat endpoint."""
    if not MODEL:
        raise SystemExit(
            "CT319_MODEL is not set.\n"
            'Example (macOS/Linux): export CT319_MODEL="qwen3.5:4b"\n'
            'Example (PowerShell):    $env:CT319_MODEL = "qwen3.5:4b"'
        )

    payload = json.dumps(
        {
            "model": MODEL,
            "messages": messages,
            "stream": False,
        }
    ).encode("utf-8")

    request = Request(
        OLLAMA_URL,
        data=payload,
        headers={"Content-Type": "application/json"},
        method="POST",
    )

    try:
        with urlopen(request, timeout=180) as response:
            data = json.loads(response.read().decode("utf-8"))
    except URLError as exc:
        raise SystemExit(
            f"Could not reach Ollama at {OLLAMA_URL}\n"
            "Make sure Ollama is running and the model has been downloaded."
        ) from exc
    except HTTPError as exc:
        raise SystemExit(f"Ollama returned HTTP {exc.code}: {exc.reason}") from exc

    try:
        return data["message"]["content"].strip()
    except (KeyError, TypeError) as exc:
        raise SystemExit(f"Unexpected Ollama response:\n{data}") from exc


def append_result(
    path: Path,
    *,
    mode: str,
    turns: int,
    human_label: str,
    vote: str,
    confidence: str,
    reason: str,
) -> None:
    """Append one round summary. Witness replies are deliberately not stored."""
    new_file = not path.exists()

    with path.open("a", newline="", encoding="utf-8") as file:
        writer = csv.DictWriter(
            file,
            fieldnames=[
                "timestamp",
                "model",
                "mode",
                "turns",
                "human_label",
                "class_vote",
                "correct",
                "confidence",
                "reason_before_reveal",
            ],
        )
        if new_file:
            writer.writeheader()

        writer.writerow(
            {
                "timestamp": datetime.now().isoformat(timespec="seconds"),
                "model": MODEL,
                "mode": mode,
                "turns": turns,
                "human_label": human_label,
                "class_vote": vote,
                "correct": vote == human_label,
                "confidence": confidence,
                "reason_before_reveal": reason,
            }
        )


def run_round(mode: str, log_path: Path) -> None:
    instructions = (
        PERSONA_INSTRUCTIONS if mode == "persona" else BASIC_INSTRUCTIONS
    )

    # Fix A/B for the whole round so follow-up questions remain meaningful.
    human_label, ai_label = random.sample(["A", "B"], 2)

    ai_messages = [{"role": "system", "content": instructions}]
    turn = 0

    print("\n" + "=" * 68)
    print("CT319 TURING-STYLE ROUND")
    print(f"Mode: {mode}")
    print("The witness mapping is hidden until the class commits to a vote.")
    print("=" * 68)

    while True:
        question = input("\nInterrogator question: ").strip()
        if not question:
            print("Please enter a question.")
            continue

        # getpass prevents the human witness answer appearing while it is typed
        # on the projected terminal.
        human_answer = getpass.getpass(
            "Human witness answer (hidden while typing): "
        ).strip()

        ai_messages.append({"role": "user", "content": question})
        ai_answer = call_ollama(ai_messages)
        ai_messages.append({"role": "assistant", "content": ai_answer})

        turn += 1
        replies = {
            human_label: human_answer,
            ai_label: ai_answer,
        }

        print("\n--- Responses ---")
        for label in ["A", "B"]:
            print(f"\nWitness {label}")
            print(replies[label])

        more = input(
            "\nPress Enter to vote, or type MORE for another question: "
        ).strip().lower()

        if more != "more":
            break

    vote = ""
    while vote not in {"A", "B"}:
        vote = input("\nWhich witness is human? [A/B]: ").strip().upper()

    confidence = input("Confidence [1-5]: ").strip()
    reason = input("Reason BEFORE reveal: ").strip()

    print("\n--- Reveal ---")
    print(f"Human witness:   {human_label}")
    print(f"Local AI witness: {ai_label} ({MODEL})")
    print("Class judgement:", "correct" if vote == human_label else "incorrect")

    append_result(
        log_path,
        mode=mode,
        turns=turn,
        human_label=human_label,
        vote=vote,
        confidence=confidence,
        reason=reason,
    )
    print(f"Round summary appended to: {log_path}")


def main() -> None:
    parser = argparse.ArgumentParser(
        description="CT319 local Turing-style classroom experiment"
    )
    parser.add_argument(
        "--mode",
        choices=["basic", "persona"],
        default="basic",
        help="AI witness instructions to use for this run",
    )
    parser.add_argument(
        "--log",
        default="ct319_turing_results.csv",
        help="CSV file for round summaries",
    )
    args = parser.parse_args()

    print(f"Local model: {MODEL or '[CT319_MODEL not set]'}")
    print(f"Ollama endpoint: {OLLAMA_URL}")
    run_round(args.mode, Path(args.log))


if __name__ == "__main__":
    main()
```

</details>

### Run 1 · The basic witness

For the first round, use the basic witness instructions.

**macOS / Linux**

```bash
export CT319_MODEL="qwen3.5:4b"
python ct319_turing_test.py --mode basic
```

**Windows PowerShell**

```powershell
$env:CT319_MODEL = "qwen3.5:4b"
py ct319_turing_test.py --mode basic
```

The model name lives outside the programme. We can therefore change the local model later without rewriting the experiment.

For the current Week 1 baseline, `qwen3.5:4b` is a practical small model at about **3.4 GB**. If that is too heavy for a student's machine, `qwen3.5:2b-q4_K_M` is a lighter fallback at about **1.9 GB**.

### What should we ask?

Do not begin with obscure trivia. We are trying to learn what makes a witness look human.

Good starting questions include:

```text
What is something small that annoyed you recently?
```

```text
A friend replies "fine, do whatever you want".
What might they actually mean?
```

```text
Tell me a bad joke you would still send to a friend.
```

```text
What makes a rainy day in Galway especially annoying?
```

If the first answer is not enough, ask a follow-up.

That is important. A Turing-style test is more interesting when the interrogator can **interrogate**, rather than merely classify one isolated response.

### Before the reveal

Do not ask only:

> A or B?

Ask:

> **What made you think that?**

Look for the evidence students actually used:

- wording,
- hesitation,
- confidence,
- mistakes,
- humour,
- local detail,
- emotional language,
- excessive politeness,
- excessive structure,
- factual correctness,
- or simply a feeling that one answer “sounds like AI”.

Only then reveal the mapping.

This is the reflective part of the activity. The class judgement is data; the **reason for the judgement** tells us what students were treating as evidence of humanness.

---

## Probe the experiment

Now change **one variable**.

The easiest one comes directly from Jones & Bergen.

### Probe 1 · Add a persona

Run the same experiment again:

```bash
python ct319_turing_test.py --mode persona
```

or on Windows:

```powershell
py ct319_turing_test.py --mode persona
```

The model has not changed.

The Python code has not changed.

The local runtime has not changed.

Only the witness instructions have changed.

The PERSONA mode tells the model to portray a plausible university student and to use shorter, less assistant-like conversational language.

Now ask:

- Did the machine become harder to identify?
- Which cues changed?
- Did students become more or less confident?
- Are we seeing a change in **intelligence**, or a change in **human-likeness**?

That is our small-scale version of the most interesting comparison in Jones & Bergen.

### Probe 2 · Change the kind of question

Compare ordinary conversation with a more formal task.

For example:

```text
Explain why 0.999... is equal to 1.
```

Then return to something socially ambiguous:

```text
Someone says "sure, grand" after you change the plan at the last minute.
Are they definitely happy about it?
```

Does the same witness look more or less human depending on what we ask?

If so, the evaluation is telling us something about both:

```text
the system
and
the test we chose
```

### Probe 3 · Give the interrogator more time

Run one round with a single question.

Then run another with two or three follow-up questions before the vote.

Does more interaction help the class identify the human?

This connects directly to the five-minute and fifteen-minute conditions discussed in the 2026 paper.

### Optional capability probe

If there is time, use the same local witness for a task where conversational human-likeness is not the main objective:

```text
Create a four-item packing list for a wet day.

Rules:
- every item must begin with a different letter
- no item may contain the letter e
- exactly one item must be clothing
```

Then follow with:

```text
Keep every existing rule.
Replace the second item, and reorder the final list so the four initial letters
are in reverse alphabetical order.
```

Now the question has changed.

We are no longer mainly asking:

> Does this sound human?

We are asking:

> Can the system maintain several constraints while revising an earlier answer?

That is why one Turing-style result cannot stand in for every other kind of AI evaluation.

### A genuine success case

Do not finish with a failure reel.

Give the model something it is useful for:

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

The useful behaviour here is different again: extraction, transformation, organisation and instruction-following.

The aim is not to prove that the system is brilliant or stupid.

It is to see that **capability depends on what we ask the system to do, while evaluation depends on what evidence we decide to measure**.

---

<details>
<summary><strong>Run the experiment yourself — complete local setup</strong></summary>

<br>

You do **not** need an OpenAI account, Anthropic account or cloud API key.

The experiment uses a downloaded model through Ollama on your own machine. Ollama's local API is available at `http://localhost:11434` by default and local access does not require authentication.

### 0 · What you need

You need:

- macOS, Windows or Linux,
- Python,
- Ollama,
- enough disk space and memory for a small local model,
- internet access only for the initial software/model download.

### 1 · Install Ollama

Use the official instructions for your operating system:

- [Ollama Quickstart](https://docs.ollama.com/quickstart)
- [macOS](https://docs.ollama.com/macos)
- [Windows](https://docs.ollama.com/windows)
- [Linux](https://docs.ollama.com/linux)

After installation, open a new terminal and check:

```bash
ollama --version
```

On Linux, if Ollama is not already running, start it with:

```bash
ollama serve
```

### 2 · Download a local model

Current Week 1 baseline:

```bash
ollama pull qwen3.5:4b
```

Lighter fallback:

```bash
ollama pull qwen3.5:2b-q4_K_M
```

For this exercise, use a downloaded local model rather than a model whose name ends in `-cloud`.

Check what is installed:

```bash
ollama list
```

### 3 · Test Ollama before touching Python

Run:

```bash
ollama run qwen3.5:4b
```

Ask it one simple question.

If it answers, we know:

```text
Ollama is running
+ the model is installed
+ local inference works
```

Exit the interactive model with `/bye` or the normal terminal exit control.

### 4 · Check Python

```bash
python --version
```

On Windows, if `python` is not recognised:

```powershell
py --version
```

### 5 · Create a folder

Create:

```text
ct319-turing-test
```

Place `ct319_turing_test.py` inside it.

No extra Python package is required for this version of the experiment; the script uses Python's standard library to call Ollama's HTTP API.

### 6 · Tell the script which model to use

Use the exact name shown by `ollama list`.

**macOS / Linux**

```bash
export CT319_MODEL="qwen3.5:4b"
```

**Windows PowerShell**

```powershell
$env:CT319_MODEL = "qwen3.5:4b"
```

The setting lasts for the current terminal session.

### 7 · Run the basic experiment

**macOS / Linux**

```bash
python ct319_turing_test.py --mode basic
```

**Windows**

```powershell
py ct319_turing_test.py --mode basic
```

You need a second person to act as the human witness. In a small group, take turns.

The human response is hidden while it is typed so the interrogator cannot identify it from the input process.

### 8 · Run the persona experiment

```bash
python ct319_turing_test.py --mode persona
```

The same model now receives different witness instructions.

Compare the results rather than assuming in advance that PERSONA must perform better.

### 9 · Inspect the result log

After a completed round, the script creates:

```text
ct319_turing_results.csv
```

It records the experimental summary but not the witness replies.

You can open the CSV in a text editor or spreadsheet.

### 10 · Troubleshooting

**The script says `CT319_MODEL is not set`**

Set the environment variable in the same terminal before running the script.

**`ollama: command not found`**

Close and reopen the terminal after installing Ollama. Make sure Ollama itself launches correctly.

**Could not reach Ollama at `localhost:11434`**

Make sure Ollama is running. On Linux:

```bash
ollama serve
```

**Model not found**

Check:

```bash
ollama list
```

Then use the exact installed name or pull the required model.

**The model is too slow or the machine runs out of memory**

Use the lighter fallback:

```bash
ollama pull qwen3.5:2b-q4_K_M
```

Then change `CT319_MODEL` to that model name.

**The first answer is much slower than later answers**

The model may be loading into memory. Try one more short prompt before treating it as a setup failure.

</details>

### Instructor checklist

Before the live lecture:

- install/update Ollama,
- pull and test the intended local model,
- keep the model local rather than using a `-cloud` variant,
- set `CT319_MODEL`,
- run one complete basic round,
- run one complete persona round,
- check that the hidden human input works on the projected terminal,
- recruit the human witness,
- clear or rename any previous CSV result file,
- and keep one or two fallback questions ready.

Do not preserve a prompt merely because it once made a model look foolish. If behaviour changes, that change is part of the lesson.

### What can our result establish?

If the class misidentifies the machine, we have shown something narrow:

> under these questions, instructions, model, interface and judges, the local model produced behaviour that the class found convincingly human-like.

We have **not** established:

- consciousness,
- subjective experience,
- human-like internal reasoning,
- general intelligence,
- truthfulness,
- reliability,
- or competence on every task.

If the class identifies the machine immediately, that also does not prove that the system is generally unintelligent.

Our test measures what we designed it to measure.

### Technical references

**Ollama local API**

[Ollama — API introduction](https://docs.ollama.com/api/introduction)

The default local API base URL is `http://localhost:11434/api`.

**Chat endpoint**

[Ollama — Generate a chat message](https://docs.ollama.com/api/chat)

The experiment uses `POST /api/chat` with streaming disabled so the two witness responses can be presented together.

**Authentication**

[Ollama — Authentication](https://docs.ollama.com/api/authentication)

Local access through `localhost` requires no authentication. Ollama cloud usage is a separate path.

> [!IMPORTANT]
> **Why this matters this week**
>
> We began with ELIZA and asked why a simple mechanism could feel intelligent.
>
> Turing turned behaviour into an evaluation problem.
>
> Jones & Bergen showed that modern systems can become very difficult to distinguish from humans — and that persona, interface and experimental conditions matter.
>
> Our experiment closes the loop:
>
> **we can see the model, the instructions, the interface and the test separately — and then watch how changing them changes the behaviour we judge.**

</details>

---
## Bringing the highlights together

ELIZA, Turing, the 2026 experiment and our own local Turing-style test all point back to the same three lenses.

### Behaviour

What can the system actually do?

A machine may produce convincing conversation, solve a problem, generate code or make a mistake.

### Mechanism

How was that behaviour produced?

ELIZA and a modern LLM may produce superficially similar sentences while using radically different mechanisms.

### Evaluation

What did our test really establish?

A Turing-style judgement, a model-comparison result and a capability probe are measuring different things.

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

If you can explain these five points without reopening the page, you have the core of Week 1.

1. Why can ELIZA feel intelligent despite its simple mechanism?
2. Why did Turing replace “Can machines think?” with the imitation game?
3. What does the 73% result in Jones & Bergen mean — and what does it **not** mean?
4. Why can persona, interface, question choice and interaction length change a Turing-style result?
5. What can our local CT319 experiment establish — and what does it still leave unresolved?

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


**Qwen 3.5 model library.** Current September 2026 classroom baseline and lighter variants.  
https://ollama.com/library/qwen3.5

---

## Formal lecture material

The full Week 1 lecture notes remain on **Canvas**.

The Wiki is the curated teaching layer: the ideas we choose to spend time on in class, developed in enough depth that you can return to them later without having to reconstruct the lecture from external resources.

<sub>[← Home](Home) · [↑ Back to top](#week-1--what-is-ai)</sub>
