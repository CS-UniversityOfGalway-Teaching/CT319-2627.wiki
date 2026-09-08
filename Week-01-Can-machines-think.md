# [WEEK 01] What is AI?

## Can a machine appear intelligent without understanding anything?

> ### 📖 Week 1 has moved to the teaching pages
>
> **[Open Week 1 — Can machines think?](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/)**
>
> The page opens as an outline and expands one section at a time, so it works as a live class and as revision notes. Use **Expand all** for the full text, or [open every section directly](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/?open=all).

Week 1 asks what we are entitled to conclude from a machine's behaviour, and then tests it. We keep three words apart all week:

* **`BEHAVIOUR`** — what the system does
* **`MECHANISM`** — how that behaviour is produced
* **`EVALUATION`** — what a particular test actually establishes

## The class, section by section

1. [**ELIZA — when a machine appears to listen**](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#eliza--when-a-machine-appears-to-listen) — how little machinery is enough to look intelligent
2. [**What exactly are we testing?**](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#what-exactly-are-we-testing) — why "Can machines think?" is a trap, and what Turing put in its place
3. [**Turing's imitation game**](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#turings-imitation-game) — the original three-person game, and what it can and cannot establish
4. [**The experiment we are about to run**](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#the-experiment-we-are-about-to-run) — question, hypothesis, what we measure, and the controls
5. [**Set up your machine**](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#set-up-your-machine) — Ollama, the model, and the experiment code
6. [**Run it, change one thing, run it again**](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#run-it-change-one-thing-run-it-again) — the experiment itself
7. [**What happened when researchers ran this properly**](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#what-happened-when-researchers-ran-this-properly) — Jones and Bergen, *PNAS*, 2026
8. [**What does this actually prove?**](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#what-does-this-actually-prove) — the claim you are entitled to make, and the ones you are not

## Before class

The experiment runs on your own machine, and the model is a large download. Work through [**Set up your machine**](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#set-up-your-machine) beforehand on a decent connection.

* 📦 [**Download the module materials as a ZIP**](https://github.com/CS-UniversityOfGalway-Teaching/CT319-2627/archive/refs/heads/main.zip) — the experiment is `experiments/week-01/ct319_turing_test.py`. Python standard library only; nothing to install.
* 🔗 [**Ollama**](https://ollama.com/download) — runs the language model locally. No account, key or payment at any stage.

## Sources

The full source and licensing list lives on the [teaching page](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#sources-and-licensing). The three papers behind the week are:

* 📄 [***Computing Machinery and Intelligence***](https://doi.org/10.1093/mind/LIX.236.433) — A. M. Turing, *Mind*, LIX(236), 433–460, 1950.
* 📄 [***ELIZA — A Computer Program for the Study of Natural Language Communication Between Man and Machine***](https://doi.org/10.1145/365153.365168) — Joseph Weizenbaum, *Communications of the ACM*, 9(1), 36–45, 1966.
* 📄 [***Large language models pass a standard three-party Turing test***](https://doi.org/10.1073/pnas.2524472123) — Cameron R. Jones and Benjamin K. Bergen, *PNAS*, 123(21), e2524472123, 2026. Open access under **CC BY 4.0**.

---

<sub>[← Home](Home) · Weeks 2–4 remain on this wiki.</sub>
