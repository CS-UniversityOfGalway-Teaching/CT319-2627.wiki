# [WEEK 11] Trustworthy AI

## When should we trust an AI system?

Over the last three weeks, we asked whether a machine can learn from data, classify new examples, discover structure and make recommendations.

This week the question changes.

Suppose the system works.

Suppose its accuracy is high.

Suppose people actually use it.

> **Is that enough?**

This Wiki concentrates on five highlights.

* [**Accurate, but trustworthy?**](#wk-11-01-accurate-but-trustworthy--is-good-performance-enough) — why a headline accuracy figure does not settle whether a system should be relied on.
* [**The data were biased before the model arrived**](#wk-11-02-the-data-were-biased-before-the-model-arrived--where-can-unfairness-enter) — where unfairness enters the sequence of choices that builds a system.
* [**Just because we can collect it**](#wk-11-03-just-because-we-can-collect-it--how-much-data-should-an-ai-system-use) — how much data a system should use, rather than how much it could.
* [**Why did the model say no?**](#wk-11-04-why-did-the-model-say-no--what-does-transparency-actually-require) — what transparency actually requires of an explanation.
* [**From principles to responsibility**](#wk-11-05-from-principles-to-responsibility--who-is-accountable) — who remains accountable, worked through a fictional university system.

**`WEEK 11 QUESTION`**

> **When should we trust an AI system?**

## Three ideas for Week 11

* **`FAIRNESS`** — a system can perform well overall while treating groups very differently
* **`PRIVACY`** — more data are not automatically better data
* **`ACCOUNTABILITY`** — someone must remain responsible for how an AI system is designed, deployed and used

---

## [WK-11-01] Accurate, but trustworthy? — Is good performance enough?

Imagine a machine-learning system that helps decide whether loan applications should be approved.

Its test accuracy is:

```text
94%
```

That sounds impressive.

Now look at another result:

```text
approval rate

Group A    78%
Group B    42%
```

A difference in outcomes does not by itself prove unfairness. It tells us that overall accuracy is not enough and that the difference needs investigation.

Does the 94% accuracy still tell us everything we need to know?

No.

It tells us something important about predictive performance.

It does not tell us:

- whether the data were representative
- whether particular groups are disadvantaged
- whether sensitive information was used appropriately
- whether people understand how the decision was made
- whether a human can challenge the result
- who is responsible when something goes wrong

This gives us a useful distinction:

```text
ACCURATE
    ≠
TRUSTWORTHY
```

A trustworthy system still needs to work.

But performance alone is not enough.

### How does performance vary across the people affected?

In Week 9, we asked:

> **Does the classifier generalise to unseen data?**

Now add another question:

> **How does performance vary across the people who will actually be affected?**

Suppose a classifier achieves:

| Group | Test examples | Correct |
|---|---:|---:|
| A | 800 | 768 |
| B | 200 | 160 |

Overall:

```text
928 / 1000 = 92.8% accuracy
```

But:

```text
Group A accuracy = 96%
Group B accuracy = 80%
```

The overall number hides a difference. Generalisation does not require identical performance in every subgroup, but this gap needs investigation.

That does not, by itself, prove unlawful discrimination or tell us why the gap exists.

It tells us that **one aggregate score is not enough to understand system behaviour**.

### What does “trustworthy” mean?

The 2019 [Ethics Guidelines for Trustworthy AI](https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai), presented by the Commission's High-Level Expert Group on AI, describe trustworthy AI as:

```text
LAWFUL
ETHICAL
ROBUST
```

The guidelines then identify seven requirements:

1. human agency and oversight
2. technical robustness and safety
3. privacy and data governance
4. transparency
5. diversity, non-discrimination and fairness
6. societal and environmental wellbeing
7. accountability

This week focuses on selected requirements rather than treating the seven as a checklist to memorise. Fairness, privacy, transparency and accountability are part of the framework, not its whole scope.

For any AI system:

```text
Does it work?
Who does it work for?
What data does it use?
Can people understand or challenge it?
Who remains responsible?
```

Those questions are much harder than asking for one accuracy score.

---

## [WK-11-02] The data were biased before the model arrived — Where can unfairness enter?

It is tempting to describe bias as though the model suddenly becomes unfair by itself.

But an AI system is built through a sequence of choices.

```text
PURPOSE
  ↓
DATA
  ↓
LABELS
  ↓
FEATURES
  ↓
MODEL
  ↓
THRESHOLD / DECISION RULE
  ↓
USE
```

Unfairness can enter at more than one point.

### Who appears in the data?

Suppose a recruitment model is trained mainly on previous successful employees.

That sounds sensible.

But what if the organisation's previous hiring process strongly favoured one type of candidate?

The historical data may encode that history.

The learner sees:

```text
past examples
        ↓
patterns associated with past outcomes
```

It does not automatically know which patterns are appropriate to preserve.

### Who decided the labels?

Imagine a dataset where previous employees are labelled:

```text
successful
unsuccessful
```

What does `successful` mean?

- stayed for three years?
- received high manager ratings?
- earned promotion?
- sold the most products?
- worked the longest hours?

Labels are not facts simply because they appear in a spreadsheet.

Someone decided what the target should represent.

A questionable label can produce a questionable learning objective.

### Which features are allowed to matter?

Suppose a model receives:

```text
education
experience
assessment score
postcode
```

Even if a protected characteristic is removed, another feature may still correlate strongly with it.

Removing one column does not automatically remove all possibility of unfair treatment.

The design question is broader:

> **Why is this feature relevant to the decision we are making?**

That connects directly to Week 8:

> **available data are not automatically appropriate data.**

### What happens after the model produces a score?

Suppose two applicants receive:

```text
Applicant A    0.71
Applicant B    0.69
```

Then someone chooses:

```text
interview if score >= 0.70
```

The model produced scores.

The threshold turns those scores into consequences.

That threshold is also a design decision.

### A useful audit

When looking for possible unfairness, ask:

```text
DATA
Who is represented?

LABELS
What counts as the "correct" outcome?

FEATURES
Why should these variables matter?

MODEL
Does performance differ across relevant groups?

DECISION RULE
How are scores converted into actions?

USE
What happens to the person affected?
```

Fairness is not a checkbox applied after training.

It has to be considered across the system.

---

## [WK-11-03] Just because we can collect it — How much data should an AI system use?

Imagine a university wants to identify students who may need additional academic support.

Which data should it collect?

```text
attendance
assessment history
LMS activity
library use
postcode
family income
browser history
medical information
social-media activity
```

Would using every available source necessarily produce a better system?

Not necessarily.

There are at least two separate questions:

> **Would this information improve the prediction?**

and:

> **Should the system be using this information at all?**

Those are not the same question.

### Data minimisation

Under the GDPR, **data minimisation** means that personal data should be adequate, relevant and limited to what is necessary for the intended purpose. See the [Commission’s guidance on GDPR principles](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en).

The principle is deliberately restrictive:

```text
not:
collect everything now
decide what is useful later

instead:
define the purpose
        ↓
identify what is necessary
        ↓
collect only what is justified
```

Using assessment information may be easier to justify for the stated support purpose than collecting unrelated browsing behaviour, but every use still needs an appropriate purpose and basis. Having collected data for one academic purpose does not automatically permit reuse for another.

### More data can create more risk

Collecting unnecessary personal information increases what can be:

- exposed in a breach
- misused
- misunderstood
- retained for too long
- combined with other information
- used for purposes people did not expect

So:

```text
MORE DATA
    ≠
BETTER SYSTEM
```

### Removing identifiers is not the same as anonymisation

Deleting names reduces direct identifiability; it does not automatically make records anonymous. A combination of age, programme, postcode and a rare medical condition may still identify someone, particularly when linked with outside information.

**Pseudonymisation** can replace direct identifiers with codes and keep the identifying information separately. It is useful protection, but data that can still be linked back to a person remain personal data.

**Genuine anonymisation** means the individual is no longer identifiable; such data are not personal data under the GDPR. The distinction is whether identification remains possible, not whether the name column was deleted. See the [Commission’s explanation of personal data](https://commission.europa.eu/law/law-topic/data-protection/data-protection-explained_en).

### What about synthetic data?

```text
SYNTHETIC
≠ automatically private
≠ automatically unbiased
≠ automatically safe
```

These properties depend on how the data were generated and what information or patterns they preserve.

---

## [WK-11-04] Why did the model say no? — What does transparency actually require?

Return to the loan example.

Suppose the decision is produced by a small decision tree:

```text
income (€k) > 45?
   ├── no  → REVIEW
   └── yes
          ↓
     debt ratio < 0.40?
          ├── no  → REVIEW
          └── yes → APPROVE
```

If an applicant asks:

> **Why was I sent for review?**

we can inspect the route through the tree.

Now compare this:

```text
MODEL
  ↓
0.83
  ↓
REJECT
```

What would the affected person reasonably want to know?

Perhaps:

```text
What data were used?
What factors mattered?
What does 0.83 mean?
How reliable is the model?
Was a human involved?
Can the decision be challenged?
```

That takes us beyond simply publishing source code.

### Interpretability, explainability and transparency

These terms are used somewhat differently across the literature; for this week, we use them in the following practical sense.

**Interpretability**

> The model itself is understandable enough that we can inspect how its inputs relate to its output.

A small decision tree is a useful example.

**Explainability**

> We use additional methods or information to help explain why a model produced a particular output.

For more complicated models, tools such as **LIME** and **SHAP** can estimate or attribute how different features contributed to a prediction.

These methods can help describe model behaviour; they do not establish that a feature causally produced the real-world outcome. We do not need their mathematics this week.

The useful idea is the kind of output they try to provide. This is a schematic contribution display, not a measured LIME or SHAP result:

```text
prediction: REJECT

high debt          ███████   pushes towards reject
missed payments    █████     pushes towards reject
income             ███       pushes towards approve
```

**Transparency**

> The wider system communicates relevant information about how AI is being used, what data or processes matter, its limitations and who is responsible.

A system can provide an explanation for one prediction while still being poorly governed or poorly communicated overall.

### Explanation is not the same as justification

Suppose an explanation says:

```text
postcode strongly influenced the decision
```

That tells us something about the model.

It does not tell us that postcode **should** have influenced the decision.

This distinction matters:

```text
EXPLANATION
What influenced the output?

JUSTIFICATION
Was that influence appropriate?
```

An explanation can reveal a problem rather than excuse it.

### Transparency in 2026

The [EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) uses a risk-based regulatory approach.

At a high level, it distinguishes:

```text
UNACCEPTABLE RISK
        ↓
some practices prohibited

HIGH RISK
        ↓
stronger obligations

TRANSPARENCY RISK
        ↓
specific disclosure duties

MINIMAL OR NO RISK
        ↓
no additional AI Act duties for this risk category alone
```

The Act applies in stages. **Article 50 transparency obligations generally apply from 2 August 2026**, including duties concerning disclosure of direct AI interaction, machine-readable marking of certain AI-generated content and disclosure of deepfakes, subject to the relevant conditions and exceptions.

Limited transitional arrangements may apply to certain pre-existing systems. The Commission's FAQ identifies a narrow grace period until **2 December 2026** for the Article 50(2) content-marking and detection obligations of systems placed on the market before 2 August 2026. This is not a delay to every transparency duty. See the [Commission’s Article 50 FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act).

The teaching point is that **trustworthy-AI principles are increasingly accompanied by concrete deployment obligations**. The law supports this discussion; it does not replace judgement about whether a particular system is appropriate.

---

## [WK-11-05] From principles to responsibility — Who is accountable?

Consider this fictional system, revealing one part at a time:

> **University X proposes an AI system to identify students who may need academic support.**

Use six questions throughout: **PURPOSE → DATA → FAIRNESS → TRANSPARENCY → OVERSIGHT → ACCOUNTABILITY**. Decide what further evidence or changes you would require before deployment.

### PURPOSE

What exactly is the system trying to achieve?

```text
predict dropout?
identify students who need support?
prioritise scarce staff time?
trigger automatic intervention?
```

Those are different purposes.

A vague purpose makes everything that follows harder to justify.

### DATA

The proposed dropout model uses:

```text
attendance
grades
postcode
library use
LMS activity
```

Which features are necessary for the support purpose, and which would you remove? What purpose and basis support this use of the records?

Would postcode improve prediction?

Perhaps.

Should it therefore be used?

Not automatically.

Ask:

> **What does this feature contribute, and why is that contribution appropriate?**

### FAIRNESS

Suppose the system performs:

```text
overall accuracy       88%

Group A                91%
Group B                72%
```

Should it still be deployed unchanged?

That result should trigger investigation, not an automatic verdict of discrimination. Which groups or situations need closer examination, and how much evidence supports each score?

Perhaps Group B is under-represented in the training data.

Perhaps a feature behaves differently for that group.

Perhaps the labels themselves are weaker.

The aggregate number cannot answer those questions.

### TRANSPARENCY

Now reveal how the prediction becomes action:

```text
risk score: 0–100
        ↓
score above 75
        ↓
automatic intervention message + flag to programme staff
```

The threshold and automatic contact are deployment choices. Should students know:

```text
that AI is being used?
what data are included?
what the score is used for?
whether a human reviews it?
how to challenge incorrect information?
```

If the system affects students, hiding its existence would make meaningful oversight difficult.

### OVERSIGHT

Suppose the model says:

```text
risk = 82
```

Should that automatically determine what happens next?

A risk score may be useful evidence.

It does not have to become the final decision-maker.

Human oversight can mean different things depending on the system:

```text
human reviews before action
human monitors automated action
human can override or stop the system
```

The meaningful question is:

> **Does the human actually have enough information, authority and time to intervene?**

A nominal “human in the loop” who simply clicks **Approve** is not meaningful oversight. Ask what they can review, override or stop in practice.

### ACCOUNTABILITY

Now suppose the system causes harm.

Who is responsible?

```text
the developer?
the data team?
the university as the deploying organisation?
the staff member who acted on the score?
the vendor?
```

**“The AI did it” is not an acceptable accountability model.**

AI systems are designed, purchased, configured, deployed and acted upon by people and organisations.

Responsibility exists across that chain. Who monitors the deployed system, investigates complaints and has authority to change or withdraw it?

### Would your judgement change?

Keep the same case and change one deployment condition:

> **Instead of contacting students automatically, the system only gives academic advisers a ranked list of students who may need support.**

Does your judgement change? Consider whether advisers can inspect and challenge the ranking, and whether it still determines who receives attention.

Now change another condition:

> **Overall accuracy falls from 88% to 76%, but the performance gap between demographic groups becomes much smaller.**

Is the lower-accuracy system automatically worse? Is the smaller gap enough to justify it? Consider the remaining errors, their consequences and the support purpose before deciding.

There is no single correct verdict supplied here. Explain which evidence and deployment conditions your judgement depends on, using the same six questions.

---

## What should you leave Week 11 knowing?

- **Fairness:** investigate who benefits or is harmed across purpose, data, labels, features, decisions and use. A subgroup gap calls for investigation; it is not automatic proof of discrimination.
- **Privacy and data minimisation:** define the purpose and use only necessary personal data. Removing identifiers does not establish anonymity or permission for reuse.
- **Transparency:** communicate how AI is used, its limitations and responsibilities. Interpretability helps inspect a model; explainability methods help describe outputs. Neither makes an influence appropriate by itself.
- **Human oversight:** people need information, authority and time to review, intervene or override.
- **Accountability:** responsibility remains with the people and organisations that design, deploy and use the system, including after deployment.

> **A technically successful AI system can still be badly designed, badly governed or inappropriate to deploy.**

---

## Final question

Weeks 8–11 have given us a progression:

```text
LEARN FROM DATA
      ↓
CLASSIFY
      ↓
DISCOVER STRUCTURE
      ↓
RECOMMEND
      ↓
QUESTION THE SYSTEM
```

Carry one question forward:

> **What evidence and safeguards would justify trusting this system for this purpose, with these people affected?**

---

## Sources and licensing notes

### CT319 source material

Week 11 follows selected material from the formal CT319 *Lecture 10: AI Ethics* material on Canvas — fairness across the development process, privacy and data minimisation, synthetic data, transparency and responsibility.

The formal slides remain the broader lecture reference. This page develops selected requirements rather than the whole framework.

### Wiki highlights

The live Wiki concentrates on:

- why a single accuracy figure does not settle whether a system should be relied on
- where unfairness can enter the sequence of choices that builds a system
- data minimisation, and why genuine anonymisation is not the same as dropping a name column
- what transparency actually requires of an explanation, and the AI Act's risk-based approach
- accountability, worked through one fictional institutional case

### External sources

- European Commission — [Ethics Guidelines for Trustworthy AI](https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai)
- European Commission — [Principles of personal data processing under the GDPR](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en)
- European Commission — [Data protection explained](https://commission.europa.eu/law/law-topic/data-protection/data-protection-explained_en)
- European Commission — [AI Act — regulatory framework and risk-based approach](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- European Commission — [Guidelines on transparency obligations for providers and deployers of AI systems](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems)
- European Commission — [Transparency obligations under Article 50 of the AI Act](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act)

The Commission sources were checked on **10 September 2026**. The regulatory overview is deliberately limited to the teaching context and the staged application of Article 50.

### Quotation and licensing

The Commission material is **linked, not reproduced**.

Where the Ethics Guidelines are drawn on, this page cites short factual labels — the lawful/ethical/robust framing, and the names of the seven requirements — with attribution to the source. The surrounding text is not reproduced. The AI Act and GDPR material is summarised in the page's own words for teaching, not quoted.

### Fictional teaching material

The University X case, the loan-approval example and every numerical value used in them are **fictional teaching examples**, constructed for this Wiki.

They are not findings, measurements or claims about any actual institution, lender or deployed system, and the accuracy and contribution figures in them are chosen to make a teaching point rather than measured from data.

### Figures

This page uses **no external images**. Every diagram, decision tree and contribution display is a text diagram or table **created for this Wiki**.

No external image or video licence applies.

---

<sub>[← Home](Home) · [↑ Back to top](#week-11-trustworthy-ai)</sub>
