# Week 1 - Can machines think?

> **This week's question**  
> Can a machine appear intelligent without understanding anything?

The formal Week 1 lecture slides and notes are on Canvas. This page is the companion material for the discussion, experiment and revision.

---

## Start here - meet ELIZA

**[TRY - 2 MIN] [Talk to ELIZA](https://www.masswerk.at/eliza/)**

Do this before reading the explanation below.

Talk to ELIZA for a couple of minutes. Try an ordinary conversation rather than deliberately trying to break it.

While you are using it, ask yourself:

- Does ELIZA seem to understand what you are saying?
- What made a reply feel convincing?
- At what point did the illusion start to break?

### What just happened?

ELIZA was created by Joseph Weizenbaum at MIT in the mid-1960s. Its best-known script, **DOCTOR**, imitated a Rogerian psychotherapist. It did not use a large language model, a neural network or internet-scale training data. It worked largely through rules, keywords and transformations of what the user typed.

The surprising part was not the sophistication of the program. It was the reaction of the people using it. Some users invested the conversation with emotion and meaning even when they knew the program did not understand them.

**GEM**  
A convincing conversation can make us attribute more intelligence to a system than its mechanism may justify.

[Explore ELIZA and the history of chatbots - Computer History Museum](https://computerhistory.org/stories/chatbots-decoded/)

---

## Alan Turing

Alan Turing was one of the founding figures of computer science and artificial intelligence.

Three dates are enough for this week's story:

| Year | Why it matters |
| --- | --- |
| **1936** | Turing formalised the idea of a general-purpose computing machine. |
| **1939-45** | His wartime cryptanalytic work at Bletchley Park helped turn computation into a practical engineering problem. |
| **1950** | He published *Computing Machinery and Intelligence* and opened with a deceptively simple question. |

> **Can machines think?**

Turing quickly recognised a problem. Before answering the question, we would have to agree on what *machine* and *think* mean.

Instead, he replaced the philosophical question with something that could be observed.

---

## The imitation game

The idea is simple.

An interrogator communicates through text with hidden participants. One is human; another is a machine. The interrogator can ask questions and must decide which participant is human.

The important shift is this:

**We are no longer inspecting how the machine works. We are judging its behaviour.**

### A historical wrinkle

Turing's 1950 paper first introduces the imitation game using a man, a woman and an interrogator. He then asks what happens when a machine takes one of the roles. The simplified **human versus machine** description usually taught today is therefore only part of the original argument.

### Turing's prediction

Turing suggested that, about fifty years later, computers might play the game well enough that an average interrogator would have no more than a **70% chance of making the correct identification after five minutes of questioning**.

**DISCUSS**

If you cannot reliably distinguish the machine from the human, what have you demonstrated?

- intelligence?
- human-like behaviour?
- good deception?
- limitations in the judge?
- something else?

[READ - ORIGINAL SOURCE] [Turing, *Computing Machinery and Intelligence* (1950)](https://doi.org/10.1093/mind/LIX.236.433)

[WATCH - 6 MIN] [The Turing test - TED-Ed](https://www.youtube.com/watch?v=3wLqsRLvV-c)

[GO DEEPER] [The Turing Test - Computerphile](https://www.youtube.com/watch?v=Qbp3LJvcX38)

---

## Design the CT319 test

Before we run a Turing-style test, we need to decide what counts as evidence.

What would **you** ask if your job were to expose the machine?

Possible directions include:

- common sense
- humour
- emotion
- personal experience
- ambiguity
- reasoning
- social situations
- creativity
- mistakes

But every choice creates another question.

If the machine invents a convincing personal story, have you tested experience or storytelling?  
If it deliberately makes an arithmetic mistake, does that make it more human?  
If it understands a joke, what exactly does *understands* mean?

**IN CLASS**  
We will build the questions first, then use them in the CT319 Turing Test.

---

## The CT319 Turing Test

Our classroom experiment uses three anonymous witnesses:

- one human
- ChatGPT
- Claude

The class supplies questions. The answers are shown anonymously as **A**, **B** and **C**. Your task is to identify the human.

This is a classroom variant rather than a replication of Turing's exact experimental setup.

When judging the answers, pay attention to **why** you make each choice. The reason may be more interesting than whether you are correct.

**DISCUSS**

What cues are you using?

Writing style? Hesitation? Knowledge? Humour? Emotion? Grammar? Local knowledge? Imperfection?

---

## A 2026 reality check

A preregistered study published in *Proceedings of the National Academy of Sciences* tested modern language models in a three-party Turing test.

Participants had five-minute text conversations with a human and an AI system, then selected the participant they believed was human.

The striking result:

| System | Selected as human |
| --- | ---: |
| GPT-4.5 with a human-like persona prompt | **73%** |
| GPT-4.5 without the persona prompt | **36%** |
| ELIZA | **23%** |

The persona result matters. Performance was not simply a property of *the model*. The instructions given to the model changed the outcome dramatically.

**GEM**  
AI evaluation is always an evaluation of a **system under particular conditions** - model, prompt, task, interface and human judge all matter.

The authors argue that suitably prompted modern systems can pass this form of Turing test. They also explicitly raise the harder question of whether the test is really measuring intelligence, or the ability to imitate human behaviour.

[READ - 5 MIN] [Jones and Bergen, *Large language models pass a standard three-party Turing test* (PNAS, 2026)](https://doi.org/10.1073/pnas.2524472123)

---

## Passing is not the end of the argument

Suppose ChatGPT or Claude fools the class.

That tells us something important about what modern language models can do.

It does **not**, by itself, tell us:

- whether the system is conscious
- whether it understands language in the same way humans do
- how it produced the answer
- whether its reasoning is reliable
- whether it will behave consistently on a different task

This is why we will also challenge the same systems with tasks where fluent conversation is not enough.

The objective is not to prove that an LLM is "stupid". If a challenge no longer works, that is useful evidence too.

---

## Take home

If you remember only three things from Week 1:

1. **Turing changed the question.** Instead of defining intelligence first, he proposed judging observable behaviour through the imitation game.
2. **Humans readily infer understanding from conversation.** ELIZA demonstrated this long before modern large language models.
3. **Passing for human is not the same as explaining intelligence.** Modern LLMs can be extraordinarily convincing, but a behavioural test does not tell us what mechanism produced that behaviour.

### One question to keep

> **If a machine behaves intelligently enough to convince us, how much should we care about what is happening underneath?**

We will keep returning to that distinction between **behaviour** and **mechanism** throughout CT319.

---

## Useful links

- [ELIZA simulator](https://www.masswerk.at/eliza/)
- [Computer History Museum - Chatbots Decoded](https://computerhistory.org/stories/chatbots-decoded/)
- [Turing's 1950 paper](https://doi.org/10.1093/mind/LIX.236.433)
- [TED-Ed - The Turing test](https://www.youtube.com/watch?v=3wLqsRLvV-c)
- [Computerphile - The Turing Test](https://www.youtube.com/watch?v=Qbp3LJvcX38)
- [Jones and Bergen, PNAS 2026](https://doi.org/10.1073/pnas.2524472123)

**Lecture slides and notes**  
See Canvas for the formal Week 1 material.
