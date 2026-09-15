# [WEEK 08] Learning from data

## What does it mean for a machine to learn?

Week 7 closed the first search block with a simple observation.

Across Weeks 2–6, we designed the machinery ourselves.

We specified things such as:

```text
representation
legal actions
search rule
heuristic
neighbourhood
fitness
population operators
```

The machine followed the structure we gave it.

Week 8 changes the question.

Instead of asking:

> **How should the machine search?**

we ask:

> **What if we gave the machine data or experience and asked it to improve from it?**

That is the starting point for **machine learning**.

The formal CT319 Machine Learning material introduces this transition through data analytics, the growth of available data, different kinds of learning and a worked loan-approval example.

This Wiki concentrates on five highlights.

* [**From rules to learning**](#wk-08-01-from-rules-to-learning--what-changes-when-the-machine-learns-from-experience) — what changes when part of the behaviour is learned from data rather than specified case by case.
* [**Data becomes evidence**](#wk-08-02-data-becomes-evidence--what-exactly-do-we-give-the-learner) — how examples, features, labels, data types and preparation shape what can be learned.
* [**Learning from answers**](#wk-08-03-learning-from-answers--what-does-supervised-learning-look-like) — supervised learning, classification and regression, with a small classification teaser.
* [**Different feedback**](#wk-08-04-different-feedback--what-does-the-learner-actually-receive) — distinguish supplied labels, unlabelled examples and reward from interaction, with a small clustering teaser.
* [**Learning is not remembering**](#wk-08-05-learning-is-not-remembering--how-do-we-know-the-model-learned-something-useful) — generalisation, overfitting and why good-looking results can still mislead us.

**`WEEK 08 QUESTION`**

> **What does it mean for a machine to learn?**

## Three ideas for Week 8

Three ideas carry the page:

* **`DATA`** — learning depends on examples or experience that contain useful information about the problem
* **`MODEL`** — a learning algorithm uses that information to build or adjust something that can make predictions or decisions
* **`GENERALISATION`** — the real test is whether what was learned remains useful on new cases

Machine learning does not remove design decisions.

It changes where some of those decisions happen.

---

## [WK-08-01] From rules to learning — What changes when the machine learns from experience?

Imagine we want to separate unwanted email from legitimate email.

One approach is to write rules ourselves.

```text
IF subject contains "FREE MONEY"
THEN spam
```

Then perhaps:

```text
IF message contains 5 or more links
THEN spam
```

Then:

```text
IF sender is unknown AND message contains "urgent"
THEN spam
```

The problem appears quickly.

Real behaviour is messy.

A legitimate email can contain the word `urgent`.

A spammer can avoid the phrase `FREE MONEY`.

As the world changes, our hand-written rules can become brittle.

### Replace some hand-written rules with examples

Suppose instead we have previous email messages with known outcomes:

```text
message 1 -> spam
message 2 -> not spam
message 3 -> not spam
message 4 -> spam
...
```

We give those examples to a learning algorithm. The **model** is the resulting representation used to make predictions or decisions; the learning algorithm is the procedure that fits or adjusts it.

```mermaid
flowchart LR
    D["Past examples"] --> L["Learning algorithm"]
    L --> M["Model"]
    N["New example"] --> M
    M --> P["Prediction or decision"]
```

<sub><em>Figure 1. Machine learning uses past data or experience to build or adjust a model that can be applied to new cases. Diagram created for this Wiki; no external image licence is used.</em></sub>

The important change is this:

> **part of the decision behaviour is learned from data rather than specified case by case by the programmer**

That does **not** mean the computer has been given no rules.

We still decide things such as:

- what problem we are trying to solve
- what data to collect
- how to represent it
- which learning algorithm to use
- what counts as success
- when the resulting model is safe or useful enough to deploy

Machine learning changes the source of some of the behaviour.

It does not remove engineering judgement.

### Search and learning are different questions

The first half of CT319 asked us to specify how a machine explores possibilities.

For example:

```text
BFS
-> expand the oldest frontier state

hill climbing
-> move to a better neighbour

Genetic Algorithm
-> select, recombine and mutate a population
```

In machine learning, we often provide examples and ask the system to infer a useful pattern.

```text
SEARCH
we specify how to explore

LEARNING
we provide data or experience
and a method that adjusts a model
```

The boundary is not absolute.

Learning algorithms can use optimisation internally, and search methods can appear inside larger learning systems.

For this part of CT319, the useful distinction is simpler:

> **search asks how to explore possible solutions; machine learning asks how behaviour can improve from data or experience**

### AI, machine learning and deep learning

The formal material also separates three terms that are often used as if they meant the same thing.

```text
ARTIFICIAL INTELLIGENCE
    |
    +-- MACHINE LEARNING
            |
            +-- DEEP LEARNING
```

**Artificial Intelligence** is the broader field.

It includes the search and optimisation methods we have already studied, as well as learning, reasoning and other approaches.

**Machine Learning** is a family of methods in which performance can improve through data or experience rather than relying only on explicitly programmed case-by-case rules.

**Deep Learning** is a family of machine-learning techniques based on multi-layer neural networks.

So:

```text
deep learning is machine learning
machine learning is part of AI
AI is not only machine learning
```

That last line matters in CT319.

Weeks 2–6 were AI too.

### Why did machine learning become so prominent?

One reason is the amount and variety of data now produced by everyday systems:

- transactions
- sensors
- websites
- mobile devices
- images and video
- text
- location traces
- industrial systems
- scientific instruments

The formal CT319 material introduces this through the language of **Big Data**.

The useful idea is not simply:

> big data = lots of rows

The common “Vs” describe different pressures:

| Idea | Question |
| --- | --- |
| **Volume** | How much data is there? |
| **Variety** | What forms does it take? |
| **Velocity** | How quickly does it arrive or change? |
| **Veracity** | How trustworthy is it? |
| **Value** | Does it contain information useful for the problem? |

A million poor-quality records are not automatically more useful than ten thousand relevant ones.

A fast stream of inaccurate data is still inaccurate.

A dataset can be enormous and still contain very little information for the decision we care about.

> [!IMPORTANT]
> **More data is not the same thing as better learning.**
>
> Data must also be relevant, usable and trustworthy enough for the task.

### Why this matters this week

Week 8 is not asking us to forget search.

It adds another way of building intelligent behaviour.

Instead of writing every decision ourselves, we can let patterns in data influence a model.

That immediately creates another question:

> **What exactly counts as data for a learning system?**

---

## [WK-08-02] Data becomes evidence — What exactly do we give the learner?

Start with the formal lecture's loan-approval example. A bank has historical applications and knows whether each loan was later repaid:

| Income | Savings | Existing debt | Loan later repaid? |
| ---: | ---: | ---: | --- |
| €34,000 | €3,500 | €7,000 | Yes |
| €61,000 | €21,000 | €2,000 | Yes |
| €28,000 | €800 | €14,000 | No |
| €47,000 | €5,500 | €18,000 | No |

Each **row** is an example or instance. Income, savings and existing debt are **features**, recorded at application time. Whether that loan was later repaid is the **target**; its Yes/No value is a class **label**.

```text
raw application → features recorded at application time
                               +
                    repayment label observed later
                               ↓
                       labelled examples
                               ↓
                            learning
                               ↓
                 prediction for a new applicant
```

A repayment prediction can inform a loan decision; it is not itself an approval rule. The input features must be available when the new application is considered, before its outcome is known.

### What forms can the examples take?

The formal material introduces four useful contrasts:

- **Numerical:** salary or temperature is a measurement; number of missed payments is a count.
- **Categorical:** payment type or product category records membership, not a measured amount.
- **Time series:** hourly demand or daily sales carries an order in time that matters.
- **Text:** an email or review needs a representation of its content.

These descriptions can overlap: a time series may contain numerical measurements. Images, audio and graphs need representations too. Week 2's question remains: **what must we record for this task?**

### Raw data is rarely ready to learn from

Return to the loan table. `€35k` and `35000` may mean the same income; `N/A` is missing information, not zero. Repeated applications and incorrect dates can distort the evidence.

Preparation means inspecting records, correcting errors, deciding how to handle missing values, representing categories and selecting relevant features. Scaling or transforming values may also be needed. These choices change what reaches the learner.

The formal lecture presents a fuller data-analysis lifecycle based on CRISP-DM/KDD.

For this week, the important flow is:

```mermaid
flowchart LR
    Q["Question"] --> G["Gather"]
    G --> P["Prepare"]
    P --> M["Model"]
    M --> V["Validate"]
    V --> C["Communicate / decide"]
    V -. "not good enough" .-> P
```

<sub><em>Figure 2. Data analysis is iterative. A model sits inside a larger process that begins with a question and includes data preparation, validation and interpretation. Diagram created for this Wiki; no external image licence is used.</em></sub>

### Is an available feature an appropriate feature?

The loan example raises a useful question: a lender might have shopping, location, phone or social-media records as well as financial information.

> **If a feature is available, should the model use it?**

Check four things: **relevance** to the question, **quality** of the measurement, **potential bias** or sensitive proxies, and **appropriateness** of collecting and using it. An apparently predictive feature may still be invasive, outdated or unavailable for future applicants.

> **Available data is not automatically appropriate data.**

Keep that principle here; the broader ethical questions return later in CT319.

### The tool landscape

The formal lecture introduces tools with different roles:

| Tool | Useful for |
| --- | --- |
| **Python** | general programming, data processing, machine learning and automation |
| **scikit-learn** | classical machine-learning algorithms and a consistent Python modelling API |
| **R** | statistics, data analysis and visualisation |
| **Excel** | small-scale tabular exploration, calculation and visualisation |
| **Weka** | GUI-based experimentation with classical machine-learning algorithms |

**Weka appears in the original CT319 material as a GUI-based machine-learning tool. CT319 2026/27 practical demonstrations use Python + scikit-learn; Weka is not a required installation.** R and Excel remain useful parts of the broader analytics landscape.

The first choice is the question, not the software. The lecture's analytics categories give a compact contrast:

```text
DESCRIPTIVE   What happened?
DIAGNOSTIC    Why might it have happened?
PREDICTIVE   What is likely to happen?
PRESCRIPTIVE What action should we consider?
```

Machine learning can contribute to prediction or pattern discovery. A summary, chart or spreadsheet may answer another question without a learned model.

### Why this matters this week

We now have the raw ingredients:

```text
examples
features
sometimes labels
```

The next question is about the information supplied to the learner.

Sometimes we know the correct outcome for past examples.

Sometimes we do not.

That distinction creates the first major division in machine learning.

---

## [WK-08-03] Learning from answers — What does supervised learning look like?

Suppose we have historical email messages.

For each one, somebody already knows the answer:

```text
email 1 -> spam
email 2 -> not spam
email 3 -> spam
email 4 -> not spam
```

The learner receives both:

```text
input features
+
known target
```

This is **supervised learning**.

The word “supervised” does not mean a person watches every prediction.

It means the training examples include the outcomes the learner is supposed to model.

### Classification and regression

The formal Week 8 material introduces two important supervised-learning tasks.

**Classification** predicts a category.

Examples:

```text
spam / not spam
fraud / not fraud
cat / dog / bird
low / medium / high risk
```

**Regression** predicts a numerical value.

Examples:

```text
house price
tomorrow's temperature
energy demand
expected delivery time
```

A useful recognition rule is:

```text
category -> classification
numerical quantity -> regression
```

That is enough for Week 8.

Week 9 will concentrate on classification properly.

### A classification teaser — which class would you predict?

Six labelled examples have two numerical features. The diamond marked **?** is a new example at `(2.4, 1.8)`, not one of the six labelled points.

![Six labelled points and an unknown diamond at 2.4, 1.8, before prediction](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-08/classification-before.svg)

<sub><em>Figure 3a. Supplied classes A and B, plus a visible unknown point. Its answer has not been supplied to the learner. Plot created for this Wiki from the demonstration's synthetic data; no external image licence is used.</em></sub>

> **Would you expect the unknown point to be A or B? What in the picture supports your prediction?**

These two toy features use comparable scales; with distance-based methods such as KNN, feature scale can affect which examples count as “nearest”, which we return to in Week 9.

Run the [**small Python demonstration**](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/scripts/week-08/learning_demo.py). After downloading it, install its two direct dependencies and open the classification view:

```sh
python -m pip install scikit-learn matplotlib
python learning_demo.py --mode classification
```

The window opens on the unknown point. Make your prediction, then click **Run and reveal** or press **Space**. The fitted classifier's prediction appears on that same point.

The key operation is only:

```python
from sklearn.neighbors import KNeighborsClassifier

model = KNeighborsClassifier(n_neighbors=3)
model.fit(X, y)
prediction = model.predict(unknown)
```

The linked script defines `X` once as the six coordinate pairs, `y` as their supplied A/B labels and `unknown` as the separate query point. `fit(X, y)` gives the algorithm labelled examples; `predict(unknown)` applies the fitted model to the new example. The plotting code stays in the script.

![The same labelled examples with the unknown point now displaying predicted class A](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-08/classification-after.svg)

<sub><em>Figure 3b. The classifier predicts A for the diamond. The supplied labels and the model's prediction are different sources of information. Plot created for this Wiki by the scikit-learn demonstration; no external image licence is used.</em></sub>

**Explain the reveal:** the new example is assigned one of the supplied classes. That is classification. This one plausible prediction says nothing yet about performance on other cases. K-nearest neighbours itself belongs to Week 9.

### What did the machine actually learn?

Be careful with the language.

The model did not learn that `A` is “good” or that `B` is “bad”.

Its prediction uses the relationship between feature values and supplied labels under a particular algorithm. KNN retains training examples and uses them when predicting; fitting a model need not mean discovering an explicit equation.

Change the data and the result can change.

Change the features and the result can change.

Change the algorithm and the result can change.

Change the labels and the result can change.

Machine learning therefore gives us a new dependency chain:

```text
data
+
representation
+
learning algorithm
        ↓
model
        ↓
predictions
```

The model is not independent of the choices that produced it.

### The loan example becomes supervised learning

Return to the bank data.

If historical records contain:

```text
borrower features
+
repaid / did not repay
```

we can formulate a supervised classification problem.

The target might be:

```text
REPAID
NOT REPAID
```

The learner tries to use previous labelled examples to make predictions about new applicants.

But that creates an immediate question.

Suppose the model reproduces every historical label perfectly.

Is it good?

Not necessarily.

We will return to that in the final highlight.

### Why this matters this week

Supervised learning is powerful because the examples tell the learner what outcome matters.

But labelled data can be difficult or expensive to obtain.

Millions of images may exist.

That does not mean millions of trustworthy labels exist.

Millions of customer records may exist.

That does not mean somebody has already divided them into the groups we care about.

So what can a learning system do when the answers are missing?

---

## [WK-08-04] Different feedback — What does the learner actually receive?

So far the learner received examples and supplied answers. Other settings provide different information:

| Learning setting | What the learner receives | Typical question |
| --- | --- | --- |
| **Supervised** | examples + supplied targets or labels | Can I predict the target for a new example? |
| **Unsupervised** | examples without supplied labels | Is there useful structure in the data? |
| **Reinforcement learning** | actions + consequences and reward from interaction with an environment | Which actions lead to better long-term reward? |

> **What feedback is available: an answer for an example, no supplied label, or a consequence of an action?**

Unsupervised learning is not given class labels. Reinforcement learning receives reward through interaction; it is not simply another case of unlabelled data.

### Remove the labels — what remains?

Take exactly the same six examples used to fit the classifier. Remove `y`, keeping every coordinate unchanged. The separate classification query is left out: it was never one of those six examples.

![The same six example coordinates drawn neutrally, with no supplied labels](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-08/clustering-before.svg)

<sub><em>Figure 4a. The six example points from Figure 3a with their labels removed. No positions change. Plot created for this Wiki from the same synthetic data; no external image licence is used.</em></sub>

> **Can you still see structure? What grouping would you expect without being told A or B?**

**Clustering** groups examples using patterns or similarities in their features. This question asks for structure in the examples, rather than the class of a new point.

### A clustering teaser — run, then reveal the groups

Open the unlabelled view of the same demonstration:

```sh
python learning_demo.py --mode clustering
```

Predict a grouping, then click **Run and reveal**. The six neutral points acquire group colours and markers. The key code uses `X` but no `y`:

```python
from sklearn.cluster import KMeans

model = KMeans(n_clusters=2, random_state=42, n_init=10)
groups = model.fit_predict(X)
```

Here we **ask for two clusters**; the model does not discover the number of groups for us. The fixed settings make the small demonstration reproducible. Their mechanics belong to Week 10.

![The same six points assigned to two clusters, using group identifiers rather than A or B](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-08/clustering-after.svg)

<sub><em>Figure 4b. K-means groups the same six examples without receiving their class labels. Group numbers are identifiers, not supplied meanings. Plot created for this Wiki by the scikit-learn demonstration; no external image licence is used.</em></sub>

**Explain the reveal:** three points fall in each group. The numeric identifiers could be exchanged without changing the grouping. The separation matches the labelled example here because this toy dataset was chosen to make the contrast visible; clustering need not recover known classes in general.

```text
classification: X + y → fit → predict a class for the unknown point
clustering:     X only → fit → group the six examples
```

Running `python learning_demo.py` without a mode presents both demonstrations in sequence, pausing before each reveal.

### Same data, different question

Customer features with `churned / did not churn` labels support supervised prediction. The same features without labels can support clustering: finding groups with similar recorded behaviour. The choice depends on the question and information available.

A result with four clusters does not prove there are four objective types of customer. Features, algorithms and settings influence the grouping, and interpretation determines whether it is useful. Week 10 returns to that question.

### A third kind of feedback — reinforcement learning

In **reinforcement learning**, an **agent** chooses actions in an **environment**. The consequences include feedback through **reward**.

```mermaid
flowchart LR
    A["Agent"] -->|"action"| E["Environment"]
    E -->|"new state + reward"| A
```

<sub><em>Figure 5. Reinforcement learning uses interaction. An agent acts in an environment and receives feedback that can influence future behaviour. Diagram created for this Wiki; no external image licence is used.</em></sub>

The learner is not normally given the correct action for every situation.

Instead, it must discover behaviour that leads to better long-term reward.

A simple game illustrates the difference.

**Supervised learning** might receive:

```text
board position -> best move
```

for many labelled examples.

**Reinforcement learning** might instead receive:

```text
move
-> game continues
-> eventually win / lose / score
```

and learn from those consequences.

Return to the comparison at the start of this highlight. A labelled board position supplies an example of a move; a game outcome supplies a consequence, possibly much later. Reward guides learning but does not normally specify the correct action at every step.

### Why this matters this week

The word “learning” covers very different mechanisms.

A classifier learns from labelled examples.

A clusterer looks for structure without those labels.

A reinforcement-learning agent learns from consequences over interaction.

But all three raise the same uncomfortable question:

> **How do we know the resulting behaviour is actually useful?**

---

## [WK-08-05] Learning is not remembering — How do we know the model learned something useful?

Suppose we train a model on 100 historical examples.

It gets all 100 correct.

```text
training examples
100 / 100 correct
```

That sounds excellent.

But imagine the model has effectively memorised those examples.

Now give it 20 new examples.

```text
new examples
9 / 20 correct
```

Was the 100% training result evidence of useful learning?

It is evidence of fit to those 100 cases, not evidence that the model will work on unseen cases.

### The point is generalisation

A useful model should capture something that transfers beyond the examples it saw directly.

That ability is called **generalisation**.

```text
training data
      ↓
learn pattern
      ↓
new unseen data
      ↓
useful behaviour?
```

That is why the target of machine learning is not simply:

> perform perfectly on the data used to fit the model

It is:

> **learn enough useful structure to perform well on new cases drawn from the problem we care about**

### Overfitting

**Overfitting** occurs when a model captures details or noise specific to the training examples that do not transfer well to new cases. A very close training fit alongside poor performance on comparable unseen data is a warning sign.

A simple analogy is studying by memorising the answers to ten known questions.

If the real task presents the same ten questions, memorisation looks brilliant.

Change the questions slightly and the weakness becomes visible.

Machine learning can suffer from the same problem. Retaining examples, as KNN does, is not by itself overfitting; the question is whether the resulting predictions generalise.

```text
MEMORISE TRAINING EXAMPLES
        ≠
GENERALISE TO NEW EXAMPLES
```

Week 9 will make this concrete by separating training data from test data when we build classifiers.

### What if the learning signal is wrong?

The loan example shows why successful fitting is not enough. A repayment label may be wrong; a dataset may omit whole groups of applicants; historical approval decisions may reflect unfair treatment. Learning to reproduce those records does not establish that the learned pattern is useful or appropriate.

```text
poor labels or biased historical examples → misleading evidence
weak evaluation → misleading confidence in the result
badly designed rewards → the wrong behaviour encouraged
```

For clustering, a visually neat grouping is not proof that it is meaningful. For reinforcement learning, rewarding speed alone may encourage behaviour that neglects accuracy. The learner can improve against its signal while missing the purpose we intended.

> **A system can technically learn, yet learn the wrong thing.**

This is a reason to inspect the data, feedback and evidence of usefulness. The broader treatment belongs later in CT319.

### Why this matters this week

We can now extend the CT319 progression.

```text
Week 2
REPRESENTATION
What does the machine need to know?

        ↓

Week 3
BLIND SEARCH
How can it explore without guidance?

        ↓

Week 4
HEURISTIC
What if some states look more promising?

        ↓

Week 5
LOCAL SEARCH
What if immediate improvement gets stuck?

        ↓

Week 6
POPULATION
What if many candidates search at once?

        ↓

Week 8
LEARNING
What if behaviour can improve from data or experience?
```

The new words are different.

The underlying habit is the same.

Ask what information the system receives.

Ask how that information changes behaviour.

Ask what evidence tells us the result is useful.

---

## Before Week 9

Week 8 has introduced the landscape.

We have seen:

```text
supervised learning
unsupervised learning
reinforcement learning
```

and two tiny examples:

```text
classification
-> learn from labelled examples

clustering
-> look for structure without labels
```

Week 9 now slows down and examines one of those properly.

> **If we know the classes of previous examples, how can a machine decide the class of a new one?**

That takes us to:

**Week 9 — Classification**

---

## Quick revision

If you can answer these without reopening the page, you have the core of Week 8.

1. **[WK-08-01]** What changes when part of a system's decision behaviour is learned from data rather than specified case by case?
2. How do AI, machine learning and deep learning relate to one another?
3. Why is “more data” not automatically the same thing as “better learning”?
4. **[WK-08-02]** What is the difference between an example, a feature and a target or label?
5. Why is data preparation part of machine learning rather than an unrelated housekeeping step?
6. **[WK-08-03]** What distinguishes classification from regression?
7. What information makes a learning problem supervised?
8. **[WK-08-04]** What information is missing in an unsupervised-learning problem?
9. Why do cluster identifiers not automatically correspond to real-world class labels?
10. What feedback does a reinforcement-learning agent receive?
11. **[WK-08-05]** Why does perfect performance on training examples not prove that a model will work on new examples?
12. What does generalisation mean in machine learning?

---

## Sources and licensing notes

### CT319 source material

Week 8 follows selected material from the formal CT319 *Lecture 7: Machine Learning* material on Canvas.

The formal lecture develops:

- the transition from search algorithms to data analytics and machine learning
- the growth and variety of available data
- the 3 Vs, 5 Vs and extended Big Data descriptions
- descriptive, diagnostic, predictive and prescriptive analytics
- numerical, categorical, time-series and text data
- the data-analysis lifecycle and CRISP-DM/KDD framing
- Python, R, Excel and Weka as data-analysis tools
- a loan-approval example from data gathering through representation and modelling
- the relationship between AI, machine learning and deep learning
- supervised learning
- classification and regression
- unsupervised learning
- clustering and association rules
- limitations of supervised and unsupervised learning
- reinforcement learning

The Wiki does not reproduce every slide or every Big Data “V”.

### Wiki highlights

The live Wiki concentrates on:

- the conceptual transition from explicitly specified search behaviour to learning from data or experience
- data, examples, features and targets
- data quality and preparation
- the broader tool landscape, with Python and scikit-learn used for CT319 demonstrations
- supervised, unsupervised and reinforcement learning
- classification and clustering as short teasers for Weeks 9 and 10
- generalisation and overfitting as the key question behind whether learning is useful

The formal Canvas slides remain the broader lecture reference.

### Classroom demonstrations

The classification teaser uses `sklearn.neighbors.KNeighborsClassifier` only to expose the basic scikit-learn workflow:

```text
fit labelled examples
-> predict a new example
```

K-nearest neighbours itself is taught in Week 9.

The clustering teaser uses `sklearn.cluster.KMeans` only to expose the contrast:

```text
same feature data
-> no supplied labels
-> discover a grouping
```

K-means and clustering are taught properly in Week 10.

The [runnable demonstration](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/scripts/week-08/learning_demo.py) uses Python, scikit-learn and matplotlib. Both views share one tiny synthetic two-dimensional dataset, with no data download. The classification query is separate and is never supplied during fitting.

The script opens on the inputs and runs the model only when the reveal is requested. To regenerate the four Wiki plots from the repository root:

```sh
python scripts/week-08/learning_demo.py --save-dir assets/week-08
```

This export mode produces the before/after figures without opening a window.

### Software references

- [scikit-learn — KNeighborsClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html)
- [scikit-learn — KMeans](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)
- [scikit-learn documentation](https://scikit-learn.org/stable/)
- [Python](https://www.python.org/)
- [R](https://www.r-project.org/)
- [Weka](https://www.cs.waikato.ac.nz/ml/weka/)

### Figures

Figures 1–5 were **created for this Wiki** and use no external image licence. Figures 1, 2 and 5 are conceptual diagrams. Figures 3a–b and 4a–b are plots generated from the single dataset in the Python demonstration, including its actual classifier prediction and cluster assignments.

No external images or videos are used.

---

<sub>[← Home](Home) · [↑ Back to top](#week-08-learning-from-data)</sub>
