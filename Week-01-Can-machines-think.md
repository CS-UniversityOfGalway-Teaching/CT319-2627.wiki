# Can a machine appear intelligent without understanding anything?

This week, we are going to **test that question rather than just talk about it**.

We begin with **ELIZA**, a chatbot built in the 1960s that could make a conversation feel surprisingly convincing despite using very simple rules. From there, we go back to **Alan Turing** and his famous question: *Can machines think?*

Turing's answer was not to define intelligence. Instead, he proposed a test based on what we can actually observe.

We will then design and run our own **CT319 Turing Test**, using a human participant, ChatGPT and Claude, before comparing what happens in class with a controlled 2026 study of modern language models.

> [!NOTE]
> **Why start with ELIZA before Turing?**
>
> Deliberately. It is more useful to experience how easily a machine can appear convincing **before** asking what that appearance actually proves.

![CT319](https://img.shields.io/badge/CT319-Artificial%20Intelligence-1a1a1a?style=flat-square) ![Week 1](https://img.shields.io/badge/Week-1-595959?style=flat-square) ![Core route ~25 min](https://img.shields.io/badge/core%20route-~25%20min-8c8c8c?style=flat-square) ![Story + live test](https://img.shields.io/badge/format-story%20%2B%20live%20test-8c8c8c?style=flat-square)

## Contents

1. [What you should know this week](#what-you-should-know-this-week)
2. [What is Artificial Intelligence?](#what-is-artificial-intelligence)
3. [The foundations of AI](#the-foundations-of-ai)
4. [A selective history of AI](#a-selective-history-of-ai)
5. [Meet ELIZA](#meet-eliza)
6. [Alan Turing](#alan-turing)
7. [The imitation game](#the-imitation-game)
8. [Designing our Turing Test](#designing-our-turing-test)
9. [The CT319 Turing Test](#the-ct319-turing-test)
10. [A modern reality check](#a-modern-reality-check)
11. [Passing is not the end of the argument](#passing-is-not-the-end-of-the-argument)
12. [How AI solves problems](#how-ai-solves-problems)
13. [Problem representation](#problem-representation)
14. [Farmer Jones and the river](#farmer-jones-and-the-river)
15. [From a puzzle to state-space search](#from-a-puzzle-to-state-space-search)
16. [Why this matters for the rest of CT319](#why-this-matters-for-the-rest-of-ct319)
17. [Key terms](#key-terms)
18. [Check yourself](#check-yourself)
19. [If you remember only three things](#if-you-remember-only-three-things)
20. [One question to keep](#one-question-to-keep)
21. [Revision routes](#revision-routes)
22. [Labels used on this page](#labels-used-on-this-page)
23. [References](#references)
24. [Further reading](#further-reading)
25. [Formal lecture material](#formal-lecture-material)

**Suggested routes.** *In class* — [Meet ELIZA](#meet-eliza) → [Alan Turing](#alan-turing) → [The imitation game](#the-imitation-game) → [CT319 Turing Test](#the-ct319-turing-test) → [2026 reality check](#a-modern-reality-check). *Build the foundations* — [What is AI?](#what-is-artificial-intelligence) → [Foundations](#the-foundations-of-ai) → [History](#a-selective-history-of-ai). *Bridge into Week 2* — [How AI solves problems](#how-ai-solves-problems) → [Problem representation](#problem-representation) → [Farmer Jones](#farmer-jones-and-the-river) → [State-space search](#from-a-puzzle-to-state-space-search). *Revise* — [Key terms](#key-terms) → [Check yourself](#check-yourself) → [Revision routes](#revision-routes).

## What you should know this week

By the end of Week 1, you should be able to:

- explain why **AI is broader than ChatGPT or generative AI**;
- describe several intellectual **foundations of AI** and recognise a few major milestones in its history;
- explain the difference between **observable behaviour** and the mechanism that produces it;
- describe **ELIZA**, Turing's **imitation game**, and what a Turing-style test can and cannot show;
- distinguish, at a high level, between AI problems approached through **search/problem solving** and those approached through **learning from data**;
- represent a simple problem using **states, a goal, operators and constraints**;
- explain what the 2026 three-party Turing-test result actually measured.

> [!TIP]
> **Use this page as the closed Week 1 learning environment.**  
> The external links are there for primary sources, videos and interactive experiences. The examinable ideas are explained here.

## What is Artificial Intelligence?

The original CT319 lecture deliberately starts with **more than one definition of AI**. That is useful: there is no single sentence that captures every part of the field.

| Lens | Working definition | What it emphasises |
| --- | --- | --- |
| **Intelligence** | the ability to learn, solve problems and achieve goals | capability |
| **McCarthy** | AI is the *science and engineering of making intelligent machines* | building intelligent systems |
| **Intelligent-agent view** | a system perceives its environment and takes actions that increase its chance of success | perception, action and goals |
| **CT319 working view** | computational methods that allow systems to **search, reason, learn or act** in useful ways | the techniques we will study |

John McCarthy, who coined the term *artificial intelligence*, also stressed that AI does **not** have to copy biology. A machine can solve an intelligent task using a mechanism very different from the human brain [\[4\]](#references).

> [!IMPORTANT]
> ### AI is not ChatGPT
>
> ChatGPT is one example of **generative AI**. AI also includes:
>
> `search` · `planning` · `optimisation` · `robotics` · `computer vision` · `classification` · `prediction` · `recommendation` · `game playing` · `natural-language processing`
>
> CT319 covers several of these families. Modern LLMs are one part of the story, not the definition of the field.

### One useful distinction

A system can appear intelligent for very different reasons:

- it searches a very large space of possibilities efficiently;
- it follows encoded rules or knowledge;
- it learns patterns from examples;
- it optimises a numerical objective;
- it combines several of these.

That distinction matters because **similar-looking behaviour can be produced by very different mechanisms** — exactly the issue we will meet again with ELIZA and modern language models.

### Where AI appears

The original lecture uses applications to show that **different AI problems call for different techniques**.

| Application | Typical AI ingredients |
| --- | --- |
| **Games** | search, heuristics, optimisation, sometimes learning |
| **Route finding** | graph search and path planning |
| **Transport / scheduling** | search, constraints and optimisation |
| **Robot coordination / assembly** | planning, search, control and perception |
| **Face recognition** | machine learning and computer vision |
| **Autonomous vehicles** | perception, learning, planning and control |
| **Social-network analysis** | graph methods and machine learning |
| **Recommendation systems** | machine learning, similarity and ranking |
| **Fraud detection** | classification and anomaly detection |
| **Financial forecasting** | statistical and machine-learning models |

> [!TIP]
> **Do not memorise the table as if every application has one correct method.** Modern AI systems usually combine techniques. The point is to recognise the *kind of problem* being solved.

## The foundations of AI

AI grew out of several disciplines rather than appearing as an isolated branch of computer science.

```mermaid
flowchart TB
    AI["Artificial Intelligence"]
    P["Philosophy<br/>mind • knowledge • reasoning"]
    M["Mathematics<br/>logic • probability • optimisation"]
    C["Computer Science<br/>algorithms • computation • data"]
    PS["Psychology<br/>learning • cognition • perception"]
    L["Linguistics<br/>language • meaning"]
    E["Economics<br/>utility • decisions • games"]
    S["Social sciences<br/>people • interaction • society"]

    P --> AI
    M --> AI
    C --> AI
    PS --> AI
    L --> AI
    E --> AI
    S --> AI
```

| Foundation | What it contributes to AI |
| --- | --- |
| **Philosophy** | questions about knowledge, reasoning, mind, consciousness and what intelligence means |
| **Mathematics** | logic, probability, statistics, optimisation and formal models |
| **Computer science** | algorithms, data structures, programming, computation and scalable systems |
| **Psychology** | theories of learning, memory, perception, problem solving and cognition |
| **Linguistics** | syntax, semantics and models of language |
| **Economics** | decision-making, utility, incentives and game theory |
| **Social sciences** | how intelligent systems interact with people, institutions and society |

> [!NOTE]
> Different AI methods inherit different pieces of this foundation. Search leans heavily on algorithms and formal problem representation. Machine learning leans heavily on statistics and optimisation. Language models pull in linguistics, probability, large-scale computing and human-generated data.

## A selective history of AI

The lecture slides give a broad timeline. The version below keeps the milestones that help explain **how the field changed its idea of what “intelligent” computation looked like**.

```mermaid
timeline
    title Selected milestones in AI
    1943 : McCulloch & Pitts publish a simplified model of artificial neurons
    1950 : Turing publishes "Computing Machinery and Intelligence"
    1955 : Logic Theorist begins proving mathematical theorems
    1955 : Dartmouth proposal uses the term "artificial intelligence"
    1956 : Dartmouth summer project helps establish AI as a research field
    1966 : Weizenbaum publishes ELIZA
    1973 : WABOT-1 demonstrates early full-scale humanoid robotics
    1974 : First AI winter begins
    1980 : Expert-system boom
    1987 : Second AI winter begins
    1997 : Deep Blue defeats Garry Kasparov in a match
    2011 : IBM Watson wins Jeopardy!
    2012 : Deep-learning breakthrough era accelerates
    2016 : AlphaGo defeats Lee Sedol
    2017 : Transformer architecture is introduced
    2022 : ChatGPT brings generative AI to a mass audience
    2026 : Modern LLMs perform strongly in controlled Turing-style tests
```

### Four milestones worth knowing

**1943 — artificial neurons.** Warren McCulloch and Walter Pitts published a simplified mathematical model of neural activity. The Computer History Museum describes it as a foundational work in the development of artificial neural networks [\[5\]](#references).

**1955–56 — Dartmouth.** John McCarthy, Marvin Minsky, Nathaniel Rochester and Claude Shannon proposed a summer study based on the conjecture that aspects of learning and intelligence could be described precisely enough for a machine to simulate them [\[6\]](#references). The 1956 meeting became a symbolic starting point for AI as an academic field.

**1955 — Logic Theorist.** Allen Newell, Herbert Simon and J. C. Shaw began work on a program that eventually proved 38 theorems from *Principia Mathematica*. The Computer History Museum highlights its use of heuristics and the idea of **reasoning as search** — a direct bridge into the search topics that follow in CT319 [\[12\]](#references).

**1973 — WABOT-1.** Waseda University completed WABOT-1, a bipedal humanoid robot able to walk, grasp objects and conduct simple conversation. This corrects the 1972 date sometimes repeated in older AI timelines: Waseda dates the completed system to **1973** [\[13\]](#references).

**1997 — Deep Blue.** IBM's Deep Blue defeated reigning world chess champion Garry Kasparov in a six-game match. Deep Blue could evaluate enormous numbers of chess positions; it is an important reminder that spectacular intelligent-looking behaviour does not imply human-like cognition [\[7\]](#references).

**2011 onwards — from specialised systems to modern generative AI.** IBM Watson's 2011 *Jeopardy!* win showcased large-scale natural-language question answering [\[8\]](#references). AlphaGo's 2016 victory demonstrated the power of combining search and learning [\[9\]](#references). In 2017, the Transformer architecture provided the basis for much of today's large-scale generative AI [\[10\]](#references).

<details>
<summary><strong>Gem · What about the AI winters?</strong></summary>

An **AI winter** is a period when enthusiasm, investment and research funding fall after expectations outpace what the technology can actually deliver.

The standard historical shorthand used in the lecture is:

- **1974–1980** — first AI winter;
- **1987–1993** — second AI winter.

The dates are approximate, but the recurring lesson matters: **AI history repeatedly alternates between ambitious promises, impressive demonstrations, practical limits and renewed approaches.**

That is worth remembering whenever a current AI system is described as either *the solution to everything* or *completely useless*.

</details>

<details>
<summary><strong>Gem · Eugene Goostman, 2014</strong></summary>

The original lecture also mentions **Eugene Goostman**, a chatbot presented as a 13-year-old boy. At a 2014 University of Reading event, it was identified as human by **33% of judges** in five-minute conversations [\[11\]](#references).

The event was widely reported as the first machine to “pass the Turing Test”, but the claim was controversial. The persona itself mattered: a young non-native-English-speaking character gives plausible reasons for short answers, mistakes and gaps in knowledge.

That makes Eugene a useful precursor to the 2026 result later on this page: **the persona and experimental design are part of the system being evaluated.**

</details>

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
| **1 · The Imitation Game** | Starts from "Can machines think?", then replaces the definition problem with an observable game. | This is the move behind the Turing Test. It also raises a broader AI question: **what should count as evidence?** |
| **2 · Critique of the New Problem** | Defends the substitution. Turing knows that changing the question changes what is being measured. | Passing a behavioural test is not automatically the same thing as explaining intelligence. |
| **6 · Contrary Views on the Main Question** | Works through objections: consciousness, mathematical limits, creativity, mistakes, humour, originality and more. | Many arguments in today's LLM debates were already recognisable in 1950. |
| **6 · Turing's prediction** | Predicts that an average interrogator may have only about a **70% chance of correct identification after five minutes**. | A historical benchmark to compare with modern Turing-style experiments. |
| **7 · Learning Machines** | Suggests that instead of directly programming an adult mind, we might build something more like a **child machine** and educate it. | A surprisingly modern bridge from *programming intelligence* to *learning intelligence*. |

![READ](https://img.shields.io/badge/READ-595959?style=flat-square) [Turing, *Computing Machinery and Intelligence* (1950)](https://doi.org/10.1093/mind/LIX.236.433) [\[1\]](#references)

One useful way to read Turing: do not ask only *"Was he right?"* Ask *"Which part of the problem did he choose to make measurable, and what did that leave unresolved?"*

### Three objections Turing anticipated

#### The consciousness objection

A machine might behave convincingly without settling the question of whether it has an inner experience. That distinction is still central when people argue about whether an LLM "understands".

#### The "various disabilities" objection

Turing lists claims that machines will never be able to do things such as make mistakes, use humour, learn from experience or behave with human variety. Some of these claims look very different after decades of AI development.

#### Lady Lovelace's objection

The argument is that a machine can only do what we know how to order it to do. The modern version is easy to recognise: *can a generative model really create anything new, or is it merely rearranging what people put into it?*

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

## How AI solves problems

The original Week 1 material now changes gear. Once we stop asking only *“does this look intelligent?”*, we can ask a more engineering-oriented question:

> **What computational process produces useful intelligent behaviour?**

Two broad families appear throughout CT319.

| Family | Basic idea | Typical examples |
| --- | --- | --- |
| **Search / problem solving** | define possible states and actions, then explore possible paths towards a goal | route finding, puzzles, scheduling, game playing |
| **Learning from data** | expose a model to examples or observations so that useful patterns can be learned | face recognition, classification, fraud detection, recommendation, forecasting |

```mermaid
flowchart LR
    P["AI problem"] --> Q{"What do we have?"}
    Q -->|"Rules, actions, goal"| S["Search / reasoning"]
    Q -->|"Examples or observations"| ML["Machine learning"]
    S --> EX1["routes • puzzles • planning • games"]
    ML --> EX2["recognition • prediction • recommendation"]
```

> [!NOTE]
> **Real systems often combine both.**  
> AlphaGo, for example, combined learned neural networks with search. “Search” and “machine learning” are therefore not rival definitions of AI; they are different families of technique.

### Quick sort

Which family would you reach for first?

| Problem | Likely starting point |
| --- | --- |
| Find a path through a road network | **Search** |
| Decide which move to make in a puzzle | **Search** |
| Predict whether a transaction is fraudulent from past examples | **Learning** |
| Recommend a film from user behaviour | **Learning** |
| Schedule several jobs under constraints | **Search / optimisation** |
| Recognise a face in an image | **Learning** |

<details>
<summary><strong>Check · why is this distinction useful?</strong></summary>

Because the **representation of the problem determines the tools we can use**.

If we can describe a world using states, actions and goals, search becomes possible. If the useful pattern is not explicitly known but we have examples, machine learning may be more appropriate.

Later in CT319 we study both.

</details>

## Problem representation

A recurring idea in AI is that **solving the problem starts with representing the problem properly**.

The original lecture makes this point very directly:

1. define the problem precisely;
2. isolate and represent the knowledge needed to solve it;
3. choose an appropriate problem-solving technique.

A good representation should:

- make important objects and relationships explicit;
- suppress irrelevant detail;
- expose natural constraints;
- be **concise** enough to work with;
- be **complete** enough that nothing essential is missing.

> [!IMPORTANT]
> **Representation is part of intelligence.**
>
> A poor representation can make an easy problem look impossible. A good representation can turn a vague story into something an algorithm can manipulate.

### States, goals and operators

One useful representation is to describe the world in terms of **states**.

| Term | Meaning |
| --- | --- |
| **State** | a description of the relevant world at one point in time |
| **Start state** | where the problem begins |
| **Goal state** | what a successful solution looks like |
| **Operator / action** | a legal transformation from one state to another |
| **Constraint** | a rule that determines which states or actions are allowed |
| **Path** | a sequence of actions connecting states |

This gives us the language needed for the Farmer Jones puzzle.

## Farmer Jones and the river

Farmer Jones needs to move a **wolf, a goat and a cabbage** from the south bank of a river to the north bank.

His boat can carry Farmer Jones plus **one** of the three items.

The constraints are:

- leave the **wolf with the goat** without the farmer and the wolf eats the goat;
- leave the **goat with the cabbage** without the farmer and the goat eats the cabbage.

The names and story make the puzzle memorable, but for solving it most of those details are irrelevant.

### Strip the story down to a state

Represent a state as:

```text
(Farmer, Wolf, Goat, Cabbage)
```

Each object is either:

```text
S = south bank
N = north bank
```

So:

```text
Start state = (S, S, S, S)
Goal state  = (N, N, N, N)
```

That is already much easier for a computer to manipulate than the prose description.

### Operators

There are four possible kinds of move:

```text
Farmer-Takes-Self
Farmer-Takes-Wolf
Farmer-Takes-Goat
Farmer-Takes-Cabbage
```

An operator is only legal when the item being carried is on the **same bank as the farmer**, and the resulting state must be safe.

### Safe and unsafe states

```text
(N, N, S, S)   UNSAFE
Farmer + wolf north; goat + cabbage left south.

(N, S, S, N)   UNSAFE
Farmer + cabbage north; wolf + goat left south.
```

The important insight is that the algorithm does not need to understand that wolves are hungry or cabbages are edible. It only needs the **constraint** describing which combinations are forbidden.

### One valid solution

```mermaid
stateDiagram-v2
    [*] --> SSSS
    SSSS --> NSNS: Farmer takes goat
    NSNS --> SSNS: Farmer returns alone
    SSNS --> NNNS: Farmer takes wolf
    NNNS --> SNSS: Farmer returns with goat
    SNSS --> NNSN: Farmer takes cabbage
    NNSN --> SNSN: Farmer returns alone
    SNSN --> NNNN: Farmer takes goat
    NNNN --> [*]
```

Written as states:

```text
(S,S,S,S)
(N,S,N,S)
(S,S,N,S)
(N,N,N,S)
(S,N,S,S)
(N,N,S,N)
(S,N,S,N)
(N,N,N,N)
```

> [!TIP]
> **Notice what changed.**
>
> We started with a story about a farmer, a boat and hungry animals. We ended with tuples, constraints and operators.
>
> That transformation is **problem representation**.

<details>
<summary><strong>Try it yourself · Is there only one solution?</strong></summary>

No. Variations exist depending on which safe return moves you choose.

The more important question is not memorising one path. It is whether you can explain:

- what a state represents;
- which states are unsafe;
- what makes an operator legal;
- why a solution is a path through valid states.

</details>

## From a puzzle to state-space search

Once a problem has states and operators, we can imagine a **graph**:

```mermaid
flowchart LR
    S["Start state"] --> A["reachable state"]
    S --> B["reachable state"]
    A --> C["reachable state"]
    A --> D["reachable state"]
    B --> E["reachable state"]
    D --> G["Goal state"]
```

- each **node** is a state;
- each **edge** is an allowed operator;
- the complete collection of reachable states is the **state space**;
- solving the problem means finding a **path from the start state to a goal state**.

That leads directly into the next part of CT319:

> **If several paths are possible, how should an AI choose which state to explore next?**

That is the search problem.

> [!IMPORTANT]
> **Bridge to Week 2**
>
> Week 1 gives us the representation. Week 2 begins asking how to search that state space systematically and how to judge whether a search strategy is complete, efficient or optimal.

## Why this matters for the rest of CT319

Week 1 gives us **four** lenses that keep returning throughout the module:

| Lens | The question it asks |
| --- | --- |
| **Behaviour** | What does the system actually do? |
| **Mechanism** | How is that behaviour being produced? |
| **Representation** | How have we encoded the problem so that a machine can work with it? |
| **Evaluation** | What have we really shown when a system performs well? |

These lenses connect the whole module:

- **search** asks how we explore a represented problem space;
- **heuristics** ask how knowledge can guide that exploration;
- **optimisation** asks how we search for increasingly good solutions;
- **machine learning** asks how useful behaviour can be learned from data;
- **generative AI** forces us to separate fluent behaviour from the mechanism and evaluation underneath it.

So the Turing Test and Farmer Jones are not two unrelated Week 1 stories. They introduce the same habit from opposite ends:

> **do not stop at what the system appears to do — ask how the problem is represented, how the behaviour is produced, and what the evidence really shows.**

## Key terms

| Term | Meaning |
| --- | --- |
| **Artificial intelligence** | the broad field concerned with building computational systems capable of tasks associated with intelligent behaviour, such as search, reasoning, learning, perception, language and action |
| **Intelligent agent** | a system that perceives an environment and takes actions towards goals |
| **ELIZA effect** | the tendency to attribute understanding, intention or emotion to a system because of the responses it produces |
| **Imitation game** | Turing's substitution for “can machines think?”: a text-only game in which an interrogator must identify which hidden participant is human |
| **Indistinguishability** | the criterion for “passing”: judges cannot reliably tell the machine from the human; a narrower claim than “the machine is intelligent” |
| **PERSONA prompt** | a system prompt instructing a model to adopt a specific human character and style; in the 2026 study it moved GPT-4.5 from 36% to 73% |
| **State** | a representation of the relevant world at one point in time |
| **Start state / goal state** | where a problem begins / what counts as a successful solution |
| **Operator** | an action that transforms one state into another |
| **Constraint** | a rule limiting which states or actions are valid |
| **State space** | the set of states reachable through valid operators |
| **Search** | systematic exploration of a state space to find a path to a goal |
| **Human-likeness vs. intelligence** | the distinction that a system can appear human-like without the test settling every question about intelligence or understanding |
| **Counterfeit people** | systems that can convincingly stand in for humans in short interactions — a social and security concern independent of the intelligence question |

## Check yourself

These are the questions you should be able to answer **without searching elsewhere**.

<details>
<summary><strong>1 · Why is “AI = ChatGPT” a bad definition?</strong></summary>

Because ChatGPT is one generative-AI system inside a much broader field. AI also includes search, planning, optimisation, robotics, computer vision, recommendation, classification, prediction and many other approaches.

</details>

<details>
<summary><strong>2 · What did ELIZA demonstrate?</strong></summary>

That convincing conversational behaviour can emerge from a mechanism far simpler than a user may imagine. ELIZA therefore helps separate **observable behaviour** from **underlying mechanism**.

</details>

<details>
<summary><strong>3 · What did Turing replace “Can machines think?” with?</strong></summary>

A more operational problem: the **imitation game**, in which a human interrogator judges hidden participants through text-only conversation.

</details>

<details>
<summary><strong>4 · What does the 73% result mean?</strong></summary>

Under the specified experimental setup, GPT-4.5 with the PERSONA prompt was **selected as the human witness in 73% of the relevant games**. It does not mean “73% intelligent”.

</details>

<details>
<summary><strong>5 · What are the basic pieces of the Farmer Jones representation?</strong></summary>

A **state representation**, a **start state**, a **goal state**, and a set of legal **operators/actions**, together with constraints describing safe and unsafe states.

</details>

<details>
<summary><strong>6 · Why does representation matter?</strong></summary>

Because algorithms operate on the representation we give them. A good representation exposes relevant objects, relations and constraints while suppressing irrelevant detail.

</details>

<details>
<summary><strong>7 · What is a state space?</strong></summary>

The collection of states that can be reached through valid operators. Search algorithms explore that space in order to find a path from a start state to a goal.

</details>

<details>
<summary><strong>8 · Give one problem suited to search and one suited to learning.</strong></summary>

Examples: **route finding** or a constraint puzzle → search; **face recognition** or fraud prediction from examples → machine learning.

</details>

## If you remember only three things

1. **AI is broader than generative AI.** Systems can look intelligent through search, rules, optimisation, learning and combinations of these techniques.
2. **Behaviour, mechanism and evaluation are different questions.** ELIZA, Turing and the 2026 experiment show why convincing behaviour does not by itself tell us everything about how it was produced.
3. **Representation changes what can be solved.** Turning Farmer Jones from a story into states, goals, operators and constraints gives us a state space that an algorithm can search.

## One question to keep

> **If a machine behaves intelligently enough to convince us, how much should we care about what is happening underneath?**

There is no supplied answer. We keep returning to the tension between **behaviour, mechanism and evaluation** throughout CT319.

## Revision routes

The Wiki already contains the core material. Use the links below only to **experience, verify or go deeper**.

| Route | Time | What to do |
| --- | ---: | --- |
| ![CORE](https://img.shields.io/badge/CORE-1a1a1a?style=flat-square) | ~10 min | Re-read [What is AI?](#what-is-artificial-intelligence), [How AI solves problems](#how-ai-solves-problems), and [Problem representation](#problem-representation). |
| ![TRY](https://img.shields.io/badge/TRY-1a1a1a?style=flat-square) | 2–3 min | [Talk to ELIZA](https://www.masswerk.at/eliza/) and then return to [The ELIZA effect](#the-eliza-effect). |
| ![WATCH](https://img.shields.io/badge/WATCH-1a1a1a?style=flat-square) | ~5 min | [The Turing test: Can a computer pass for a human? — TED-Ed](https://www.youtube.com/watch?v=3wLqsRLvV-c). |
| ![PRACTISE](https://img.shields.io/badge/PRACTISE-1a1a1a?style=flat-square) | ~5 min | Hide [One valid solution](#one-valid-solution) and solve the Farmer Jones problem using state tuples. |
| ![READ](https://img.shields.io/badge/READ-595959?style=flat-square) | 10–15 min guided | Turing (1950) [\[1\]](#references) — use [the reading guide](#reading-turing-without-reading-all-27-pages). |
| ![READ](https://img.shields.io/badge/READ-595959?style=flat-square) | 5–8 min | Jones & Bergen (2026) [\[3\]](#references) — use [the selective route](#reading-the-paper-selectively). |

[![TED-Ed · The Turing test — Can a computer pass for a human?](https://img.youtube.com/vi/3wLqsRLvV-c/hqdefault.jpg)](https://www.youtube.com/watch?v=3wLqsRLvV-c)

**The five-minute paper route.** Read the abstract of Jones & Bergen, look at [the headline result](#the-headline-result), then read the paper's *Strategies & reasons* and *What does the Turing test measure?* sections. Those connect most directly back to our own experiment.

---

## Labels used on this page

Inline labels mark what kind of thing a link is, and how much of your attention it is asking for. The shade is the code:

- **Darkest** — ![TRY](https://img.shields.io/badge/TRY-1a1a1a?style=flat-square) ![WATCH](https://img.shields.io/badge/WATCH-1a1a1a?style=flat-square) ![DISCUSS](https://img.shields.io/badge/DISCUSS-1a1a1a?style=flat-square) ![LIVE](https://img.shields.io/badge/LIVE-1a1a1a?style=flat-square) — **do this.** Interactive, or something we run together in class.
- **Mid** — ![READ](https://img.shields.io/badge/READ-595959?style=flat-square) ![ARTEFACT](https://img.shields.io/badge/ARTEFACT-595959?style=flat-square) — **core material.** The primary sources this week is built on.
- **Lightest** — ![EXPLORE](https://img.shields.io/badge/EXPLORE-8c8c8c?style=flat-square) ![DATA](https://img.shields.io/badge/DATA-8c8c8c?style=flat-square) ![PREPRINT](https://img.shields.io/badge/PREPRINT-8c8c8c?style=flat-square) ![OPEN ACCESS](https://img.shields.io/badge/OPEN%20ACCESS-8c8c8c?style=flat-square) — **optional.** Depth, alternate access routes, raw data.

Paragraphs beginning **In class** describe what we do together in the session. If you are revising later, you can skip them and the page still reads straight through.

## References

### Primary sources used directly on this page

1. **Turing, A. M.** (1950). *Computing Machinery and Intelligence*. **Mind**, LIX(236), 433–460. [doi:10.1093/mind/LIX.236.433](https://doi.org/10.1093/mind/LIX.236.433)  
   ![ARTEFACT](https://img.shields.io/badge/ARTEFACT-595959?style=flat-square) [Computer History Museum copy + PDF](https://www.computerhistory.org/chess/doc-431614f68ed44/)

2. **Weizenbaum, J.** (1966). *ELIZA — A Computer Program for the Study of Natural Language Communication Between Man and Machine*. **Communications of the ACM**, 9(1), 36–45. [doi:10.1145/365153.365168](https://doi.org/10.1145/365153.365168)  
   ![ARTEFACT](https://img.shields.io/badge/ARTEFACT-595959?style=flat-square) [Original ELIZA source + DOCTOR script](https://commons.wikimedia.org/wiki/File:ORIGINAL_ELIZA_IN_MAD_SLIP.pdf) · ![EXPLORE](https://img.shields.io/badge/EXPLORE-8c8c8c?style=flat-square) [MIT archive record](https://dome.mit.edu/handle/1721.3/201699)

3. **Jones, C. R., & Bergen, B. K.** (2026). *Large language models pass a standard three-party Turing test*. **PNAS**, 123(21). [doi:10.1073/pnas.2524472123](https://doi.org/10.1073/pnas.2524472123)  
   ![OPEN ACCESS](https://img.shields.io/badge/OPEN%20ACCESS-8c8c8c?style=flat-square) [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC13214042/) · ![PREPRINT](https://img.shields.io/badge/PREPRINT-8c8c8c?style=flat-square) [arXiv:2503.23674](https://arxiv.org/abs/2503.23674) · ![DATA](https://img.shields.io/badge/DATA-8c8c8c?style=flat-square) [OSF data](https://osf.io/jk7bw) · ![TRY](https://img.shields.io/badge/TRY-1a1a1a?style=flat-square) [turingtest.live](https://turingtest.live/)

### Sources used to verify and extend the original lecture material

4. **McCarthy, J.** (2007 revision). *What Is Artificial Intelligence?* Stanford University. [PDF](https://www-formal.stanford.edu/jmc/whatisai.pdf)

5. **Computer History Museum.** *1943 — A Logical Calculus of the Ideas Immanent in Nervous Activity*. [Timeline entry](https://www.computerhistory.org/timeline/1943/)

6. **McCarthy, J., Minsky, M. L., Rochester, N., & Shannon, C. E.** (1955). *A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence*. [Stanford copy](https://www-formal.stanford.edu/jmc/history/dartmouth.pdf) · [Wikimedia Commons scan](https://commons.wikimedia.org/wiki/File:A_Proposal_for_the_Dartmouth_Summer_Research_Project_on_Artificial_Intelligence,_by_John_McCarthy_et_al,_1955.pdf)

7. **IBM.** *Deep Blue*. [IBM History](https://www.ibm.com/history/deep-blue)

8. **IBM.** *Watson, Jeopardy! champion*. [IBM History](https://www.ibm.com/history/watson-jeopardy)

9. **Google DeepMind.** *From games to biology and beyond: 10 years of AlphaGo's impact*. [DeepMind](https://deepmind.google/blog/10-years-of-alphago/)

10. **Vaswani, A., et al.** (2017). *Attention Is All You Need*. [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)

11. **University of Reading.** (2014). *Turing Test success marks milestone in computing history*. [Archive](https://archive.reading.ac.uk/news-events/2014/June/pr583836.html)

12. **Computer History Museum.** *1955 — Logic Theorist*. [Timeline entry](https://www.computerhistory.org/timeline/1955/)

13. **Waseda University.** (2026). *The Robots of Waseda: A 50-Year Journey in Humanoid Innovation*. [WABOT-1 history](https://www.waseda.jp/top/en/news/88080)

## Further reading

Start with one thing that interests you. This is **not another reading list to complete**.

| If you are curious about… | Go here |
| --- | --- |
| **How the Turing Test is interpreted philosophically** | [Stanford Encyclopedia of Philosophy — The Turing Test](https://plato.stanford.edu/entries/turing-test/) |
| **ELIZA, chatbots and their cultural history** | [Computer History Museum — Chatbots Decoded](https://computerhistory.org/stories/chatbots-decoded/) |
| **The history of AI and robotics** | [Computer History Museum — AI & Robotics Timeline](https://www.computerhistory.org/timeline/ai-robotics/) |
| **Why the term “artificial intelligence” was chosen** | [The Dartmouth proposal (1955)](https://www-formal.stanford.edu/jmc/history/dartmouth.pdf) |
| **A longer Turing Test explainer** | [Computerphile — The Turing Test](https://www.youtube.com/watch?v=Qbp3LJvcX38) |
| **Turing's wider legacy** | [Oxford Academic — The Alan Turing Collection](https://academic.oup.com/comjnl/pages/alan-turing-collection) |

## Formal lecture material

The formal **Week 1 lecture slides and notes are on Canvas**. This Wiki consolidates the Week 1 learning content, examples, experiment, guided readings and revision route so that you do not need to search for additional explanations elsewhere.

<sub>[↑ Contents](#contents) · [← Home](Home)</sub>
