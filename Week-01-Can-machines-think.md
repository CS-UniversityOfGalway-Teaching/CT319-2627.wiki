# Week 1 - Can machines think?

> **This week's question**  
> **Can a machine appear intelligent without understanding anything?**

This page is the Week 1 companion for CT319. The formal lecture slides and notes remain on Canvas. Everything below is here so you can revisit the **story, experiment, discussion and key ideas** without having to reconstruct the class from separate links.

---

## The story for this week

**ELIZA → Alan Turing → the imitation game → our own Turing Test → modern LLMs → what did we actually test?**

```mermaid
flowchart LR
    A["ELIZA<br/>1966"] --> B["Alan Turing<br/>1950"]
    B --> C["The imitation game"]
    C --> D["Design our test"]
    D --> E["Human vs ChatGPT vs Claude"]
    E --> F["Did they pass?"]
    F --> G["What does passing mean?"]
```

---

# 1. Start here - meet ELIZA

Before ChatGPT, before the web, and long before modern neural networks, there was **ELIZA**.

ELIZA was created by **Joseph Weizenbaum at MIT in the mid-1960s**. Its most famous script, **DOCTOR**, imitated a Rogerian psychotherapist by matching patterns in what a user typed and transforming parts of the input into a reply.

A conversation might look like this:

```text
YOU:   I am worried about my exams.
ELIZA: Why do you say you are worried about your exams?

YOU:   My revision is going badly.
ELIZA: Tell me more about your revision.

YOU:   I don't think I am ready.
ELIZA: Why don't you think you are ready?
```

Nothing here requires ELIZA to maintain a rich model of your life, understand examinations or experience concern. Yet the conversation can still **feel** responsive.

> [!IMPORTANT]
> **The interesting part of ELIZA is not how clever the program was. It is how readily humans supplied the missing intelligence themselves.**

### What is ELIZA actually doing?

A simplified version of the trick is:

```text
IF input contains "I am X"
THEN reply "Why do you say you are X?"

IF input contains "my X"
THEN reply "Tell me more about your X."

OTHERWISE
reply with a generic continuation such as
"Please go on."
```

<details>
<summary><strong>Why this matters</strong></summary>

ELIZA is useful because it separates two things that are easy to confuse:

1. **the behaviour we observe**, and
2. **the mechanism producing that behaviour**.

A system can produce convincing conversational behaviour using a mechanism that is much simpler than the user imagines.

This tendency to attribute understanding, intention or emotion to a system because of its responses is often discussed as the **ELIZA effect**.

</details>

### Try it

**TRY · 2-3 min**  
[Talk to ELIZA](https://www.masswerk.at/eliza/)

Don't deliberately try to break it immediately. Have an ordinary conversation first.

While you use it, ask yourself:

- When did a reply feel convincing?
- When did the illusion begin to break?
- Were you reacting to what ELIZA *understood*, or to what its words encouraged you to imagine?

> [!NOTE]
> **Hold onto that last question. We will ask it again when we get to ChatGPT and Claude.**

---

# 2. Enter Alan Turing

![Alan Turing in 1951](https://commons.wikimedia.org/wiki/Special:FilePath/Alan%20Turing%20(1951).jpg?width=420)

*Alan Turing, 1951. Public-domain photograph via Wikimedia Commons.*

Alan Turing is one of the foundational figures of modern computer science and a central figure in the early intellectual history of artificial intelligence.

For this week, three moments are enough:

| Year | Why it matters |
| --- | --- |
| **1936** | Turing formalised the idea of a general-purpose computing machine. |
| **1939-45** | His wartime cryptanalytic work at Bletchley Park connected abstract computation with real machines and real problems. |
| **1950** | He published *Computing Machinery and Intelligence*. |

The paper opens with a question that still sounds contemporary:

> **Can machines think?**

But Turing immediately runs into a problem. What exactly counts as a *machine*? More importantly, what exactly do we mean by *think*?

Rather than spend the entire argument trying to define intelligence, Turing changes the problem.

He proposes a game.

---

# 3. The imitation game

The modern simplified version looks like this:

```mermaid
flowchart TB
    J[Human interrogator] -->|text only| A[Participant A]
    J -->|text only| B[Participant B]
    A -. hidden identity .-> H[Human]
    B -. hidden identity .-> M[Machine]
```

The interrogator can ask questions but cannot see the participants.

The job is not to inspect the machine's code, architecture or hardware.

The job is simply:

> **Which participant is human?**

That changes the question from:

> *What is intelligence?*

into something closer to:

> *Can the machine produce behaviour that we judge to be indistinguishable from human behaviour?*

> [!TIP]
> **Teaching marker:** Turing moves the argument from an internal property we cannot easily define to behaviour we can actually observe.

### A historical wrinkle

Turing's original 1950 paper does not begin with the simplified human-versus-machine version usually shown today. His initial imitation game involves a **man, a woman and an interrogator**. He then asks what happens if a machine takes one of the roles.

That matters because the paper is not simply a recipe for a benchmark. It is an argument about **imitation, judgement and observable behaviour**.

### Turing's prediction

Turing suggested that, around fifty years later, an average interrogator might have no better than about a **70% chance of correctly identifying the machine after five minutes of questioning**.

That prediction gives us a useful challenge for today.

> **How would you design a test that exposes a modern machine?**

---

# 4. Design our Turing Test

Before we ask ChatGPT or Claude anything, we need to decide what would count as evidence.

## What would you ask?

Possible directions:

| Direction | What are you really testing? |
| --- | --- |
| **Common sense** | Can the participant deal with ordinary situations that are rarely stated explicitly? |
| **Humour** | Can it recognise or produce something socially appropriate and funny? |
| **Emotion** | Can it respond convincingly to emotional situations? |
| **Personal experience** | Can it produce the texture of lived experience? |
| **Ambiguity** | Can it notice when a question has more than one plausible interpretation? |
| **Reasoning** | Can it keep constraints straight and reach a defensible conclusion? |
| **Creativity** | Can it produce something surprising rather than merely plausible? |
| **Mistakes** | Does being imperfect make an answer look *more* human? |

Now the awkward part:

- If the machine invents a convincing childhood memory, did we test **experience** or **storytelling**?
- If it deliberately makes an arithmetic mistake, does that make it more human?
- If it writes a good joke, did it *understand* the joke?
- If a human gives a boring, mechanical answer, are they suddenly less intelligent?

> [!IMPORTANT]
> **The test does not just evaluate the machine. It also exposes the assumptions of the human judge.**

### In class

We will choose a small number of questions and use them in the **CT319 Turing Test**.

Keep your proposed questions short. The goal is not to defeat the models with obscure trivia. The goal is to find questions where your judgement about **human behaviour** becomes interesting.

---

# 5. The CT319 Turing Test

Our classroom version uses **three witnesses**:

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

- one human
- ChatGPT
- Claude

Every witness receives the same question. The identities are hidden until the reveal.

Your job is to decide:

> **Which witness is human?**

But there is a second question which is more important:

> **What evidence did you use?**

Look for the cues you instinctively trust:

**style · hesitation · humour · knowledge · emotion · grammar · local detail · imperfection · confidence**

### This is not a perfect replication

Our classroom activity is a **Turing-style experiment**, not a formal replication of Turing's original game or a controlled scientific study.

That distinction matters. Experimental design affects the answer.

---

# 6. A modern reality check

In 2026, a preregistered study published in *Proceedings of the National Academy of Sciences* reported results from three-party Turing tests involving modern language models.

Participants had short text conversations with a human and an AI witness and then chose which participant they believed was human.

The headline result is striking:

| System | Selected as human |
| --- | ---: |
| **GPT-4.5 + human-like persona prompt** | **73%** |
| **GPT-4.5 without the persona prompt** | **36%** |
| **ELIZA** | **23%** |

The most interesting comparison may not be GPT-4.5 versus ELIZA.

It may be:

**73% with the persona prompt → 36% without it.**

> [!IMPORTANT]
> **Evaluation is never just 'how good is the model?'**  
> We are evaluating a model **under particular conditions**: prompt, task, interface, time limit and human judge.

That is a lesson we will keep returning to throughout CT319.

<details>
<summary><strong>So did GPT-4.5 prove that it is intelligent?</strong></summary>

Not automatically.

The result shows that, under the experimental conditions used in the study, suitably prompted language models can be highly convincing **human imitators**.

It does not by itself establish:

- consciousness
- human-like understanding
- reliable reasoning
- a particular internal mechanism
- competence on unrelated tasks

The behavioural result is important. The interpretation is the argument.

</details>

---

# 7. Passing is not the end of the argument

Suppose ChatGPT or Claude fools most of the class.

That is evidence of a remarkable capability.

But now return to ELIZA.

ELIZA could create the *impression* of understanding using simple conversational rules. Modern LLMs are vastly more capable, flexible and complex, but the same philosophical warning still matters:

> **Do not infer more about the mechanism than the behaviour actually demonstrates.**

This is why we will also test the models on tasks where fluent conversation is not enough.

### Break the illusion

In class we will run a small number of **pre-validated challenge prompts** against the same systems.

We are not looking for internet party tricks or stale "gotchas".

We are looking for tasks that help us ask:

- Is the answer internally consistent?
- Did the model notice missing information?
- Can it maintain several changing constraints?
- Does confidence track correctness?
- Does rewording the same problem change the result?

> [!NOTE]
> If a challenge no longer makes a current model fail, that is useful evidence too. The purpose is to investigate the system, not to manufacture a failure.

---

# 8. Watch this - one short explanation

[![TED-Ed: The Turing test - Can a computer pass for a human?](https://img.youtube.com/vi/3wLqsRLvV-c/hqdefault.jpg)](https://www.youtube.com/watch?v=3wLqsRLvV-c)

**WATCH · about 5 min**  
[The Turing test: Can a computer pass for a human? - TED-Ed](https://www.youtube.com/watch?v=3wLqsRLvV-c)

You do not need to watch this during the lecture if we have already covered the idea. It is here as a quick revision route.

---

# 9. If you remember only three things

### 1. Turing changed the question
Instead of solving the definition of intelligence first, he proposed judging **observable behaviour** through an imitation game.

### 2. Conversation makes humans infer understanding
ELIZA demonstrated this decades before modern LLMs.

### 3. Passing for human and explaining intelligence are different problems
Modern language models can be extraordinarily convincing, but a behavioural result does not tell us everything about **how** that behaviour was produced.

---

# 10. One question to keep

> ## If a machine behaves intelligently enough to convince us, how much should we care about what is happening underneath?

There is no supplied answer.

We will keep returning to the tension between **behaviour, mechanism and evaluation** throughout CT319.

---

# Small revision pack

## TRY · 2-3 min
[Talk to ELIZA](https://www.masswerk.at/eliza/)

## WATCH · about 5 min
[The Turing test - TED-Ed](https://www.youtube.com/watch?v=3wLqsRLvV-c)

## READ · selected parts only
[Turing, *Computing Machinery and Intelligence* (1950)](https://doi.org/10.1093/mind/LIX.236.433)

For Week 1, focus on the opening formulation of the imitation game and Turing's later prediction. You do **not** need to treat the whole paper as compulsory reading.

## GEM · modern result
[Jones and Bergen, *Large language models pass a standard three-party Turing test* (PNAS, 2026)](https://doi.org/10.1073/pnas.2524472123)

The numbers worth remembering are **73%, 36%, 23%** and, more importantly, **why changing the prompt changed the result**.

## EXPLORE · optional
[Computer History Museum - Chatbots Decoded](https://computerhistory.org/stories/chatbots-decoded/)

## GO DEEPER · optional
[Computerphile - The Turing Test](https://www.youtube.com/watch?v=Qbp3LJvcX38)

---

## Formal lecture material

The formal **Week 1 lecture slides and notes are on Canvas**. This Wiki page is the companion for the story, experiment, discussion and revision material.
