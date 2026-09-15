# [WEEK 09] Classification

## How can a machine decide which category a new example belongs to?

Week 8 introduced learning from data and experience. Week 9 narrows that idea to **labelled examples**: how do known answers become category predictions for new cases?

This Wiki concentrates on five highlights.

* [**From examples to categories**](#wk-09-01-from-examples-to-categories--what-are-we-asking-the-machine-to-learn) — what a supervised task asks for when the training examples already carry answers.
* [**Ask the neighbours**](#wk-09-02-ask-the-neighbours--how-does-knn-make-a-decision) — how KNN predicts by consulting the labelled examples nearest to a new case.
* [**Learn the rules instead**](#wk-09-03-learn-the-rules-instead--what-does-a-decision-tree-do-differently) — how a decision tree learns a sequence of decisions instead of keeping the examples.
* [**Good on what data?**](#wk-09-04-good-on-what-data--did-the-classifier-actually-learn) — why scoring well on the training examples does not establish that anything was learned.
* [**Representation first**](#wk-09-05-representation-first--what-does-the-classifier-actually-see) — what the algorithm actually receives once a customer, an email or a photograph becomes features.

**`WEEK 09 QUESTION`**

> **How can a machine decide which category a new example belongs to?**

## Three ideas for Week 9

* **`EXAMPLES`** — the learner sees cases we already know something about
* **`DECISIONS`** — a classifier must assign a new case to one of a set of categories
* **`GENERALISATION`** — doing well on examples it has already seen is not enough; the real question is what happens next

---

## [WK-09-01] From examples to categories — What are we asking the machine to learn?

Classification is a **supervised learning** task.

That means the training examples come with answers.

Suppose we have a set of previous customers and already know whether each customer eventually repaid a loan.

| Income (€k) | Savings (€k) | Repaid? |
|---:|---:|:---|
| 31 | 4 | No |
| 36 | 7 | No |
| 48 | 14 | Yes |
| 55 | 18 | Yes |
| 63 | 24 | Yes |

Each row is an **example**.

`Income` and `Savings` are **features**: measurements we choose to represent each example.

`Repaid?` is the **class label** or **target**: the answer we want the learner to predict.

Now a new customer arrives.

| Income (€k) | Savings (€k) | Repaid? |
|---:|---:|:---|
| 46 | 12 | ? |

The classifier does not know the answer.

That is the point.

It must use what it learned from the previous examples to predict the label of the new one.

```text
known examples + known labels
             ↓
          training
             ↓
            model
             ↓
         new example
             ↓
      predicted label
```

### Binary and multiclass classification

Sometimes there are only two possible classes:

```text
spam / not spam
fraud / not fraud
disease / no disease
approve / reject
```

That is **binary classification**.

Other problems have more than two possible classes:

```text
cat / dog / rabbit
red / amber / green
apple / pear / orange
```

That is **multiclass classification**.

The structure is the same:

> given the features of a new example, predict its class.

### From the example to the live dataset

The loan example gives us the vocabulary: examples, features and labels. For the live experiment, we switch to one deterministic two-dimensional dataset so that the geometry is easy to see.

The script creates 140 points with `make_moons(n_samples=140, noise=0.23, random_state=2)`. Its two numerical features use comparable scales; every point has class `A` or `B`; and one diamond marks the unknown point `[-0.4, 0.15]`.

Run the opening state:

```bash
python scripts/week-09/classification_demo.py --mode data
```

Before moving on, predict the diamond's class by eye. Then ask what evidence your prediction used.

[Open the complete runnable script](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/scripts/week-09/classification_demo.py).

---

## [WK-09-02] Ask the neighbours — How does KNN make a decision?

**k-nearest neighbours**, usually written **KNN**, makes a prediction by looking at labelled examples near the new example.

The idea is deliberately simple:

```text
new example
     ↓
find nearby labelled examples
     ↓
look at their classes
     ↓
use their votes
     ↓
predict a class
```

Suppose `k = 3`.

The classifier finds the three nearest labelled examples.

```text
       ●
   ●       ●

         ?

             ○
                  ○
```

If two of those three neighbours belong to `●`, and one belongs to `○`, the majority vote is:

> **●**

No large rule book was written in advance.

The decision comes from the labelled examples around the new point.

### What does *nearest* mean?

The examples must first be represented using features.

If our two features are numerical, each example becomes a point:

```text
customer A = [income, savings]
customer B = [income, savings]
```

KNN needs a way to measure the distance between those points.

For two-dimensional numerical data, a familiar choice is **Euclidean distance**: ordinary straight-line distance.

We do not need to spend the lecture doing arithmetic by hand.

The important idea is:

> **KNN relies on the geometry of the representation we chose.**

If two examples are close in feature space, KNN treats them as similar.

That immediately creates an important design question.

### Is distance always meaningful?

Suppose we represent a customer using:

```text
age        = 37
income     = 75000
```

The numerical scale of `income` is enormously larger than the scale of `age`.

A distance calculation can therefore be dominated by income simply because of the units we used.

That does not automatically mean income is more important.

Feature representation matters.

For today's live dataset, the two features deliberately use comparable scales. With distance-based methods such as KNN, feature scale can change which examples count as nearest.

### What does `k` change?

`k` tells KNN how many neighbours to consult.

With `k = 1`, one nearby example decides the answer. With `k = 3`, three nearby examples vote. With `k = 9` or `k = 15`, progressively larger regions influence the decision.

Before running anything, predict:

> **Will changing `k` always leave the prediction unchanged?**

No. A very small `k` can make the classifier highly sensitive to individual examples. A larger `k` can smooth out those local effects.

Making `k` larger and larger is not automatically better. Eventually, very distant examples can influence what should have been a local decision.

### The scikit-learn version

In Python, the important part is remarkably small:

```python
from sklearn.neighbors import KNeighborsClassifier

model = KNeighborsClassifier(n_neighbors=3)
model.fit(X_train, y_train)

prediction = model.predict(X_new)
```

Read the code conceptually:

```text
choose KNN with k = 3
        ↓
learn from the labelled training examples
        ↓
predict the class of something new
```

The Python is not the interesting part.

The behaviour is.

### Live experiment — one change at a time

Use the same data and change only `k`:

```bash
python scripts/week-09/classification_demo.py --mode knn --k 1
python scripts/week-09/classification_demo.py --mode knn --k 3
python scripts/week-09/classification_demo.py --mode knn --k 9
python scripts/week-09/classification_demo.py --mode knn --k 15
```

Before each run, predict what the boundary and diamond prediction will do. Then use the same sequence each time:

> **predict → run → observe → explain**

The data, train/test split, axes and unknown point remain fixed. The measured results are:

| `k` | Training accuracy | Test accuracy | Diamond predicted as |
|---:|---:|---:|:---|
| 1 | 100.0% | 81.0% | A |
| 3 | 93.9% | 92.9% | A |
| 9 | 93.9% | 95.2% | B |
| 15 | 93.9% | 95.2% | B |

The score is part of the evidence, but the visual comparison is the experiment: where did the decision region change, and why did the diamond change class?

---

## [WK-09-03] Learn the rules instead — What does a decision tree do differently?

KNN keeps the training examples and consults them when a new example arrives.

That is not the only way to classify.

A **decision tree** learns a sequence of decisions from the training data.

Imagine a simple model:

```text
income > 45?
    ├── no  → HIGH RISK
    └── yes
          ↓
       savings > 10?
          ├── no  → HIGH RISK
          └── yes → LOW RISK
```

A new example enters at the top.

The model follows the branches until it reaches a prediction.

That feels quite different from KNN.

```text
KNN
training examples remain important at prediction time
        ↓
compare a new example with nearby examples


DECISION TREE
learn decision rules during training
        ↓
apply the learned rules to a new example
```

### Lazy and eager learning

The original classification terminology describes this distinction as **lazy** versus **eager** learning.

KNN is a classic **lazy learner**.

It stores the training examples and delays much of the work until a prediction is requested.

A decision tree is an **eager learner**.

It builds a model during training and then uses that model for later predictions.

Neither label means better.

They describe *when and how* the learning work is organised.

### Where does the tree come from?

We do not manually write:

```text
income > 45?
savings > 10?
```

The learning algorithm examines the training data and searches for splits that separate the classes usefully.

The result is a model we can inspect.

That is one attraction of decision trees: the path to a prediction can often be shown directly.

But there is a catch.

### What if we let the tree keep growing?

Suppose a shallow tree gets most training examples correct.

Then we allow more and more branches.

Eventually the tree may create very specific rules that deal with individual training examples.

Training accuracy may improve.

Is that automatically good?

No.

The tree may be learning peculiar details of the training data rather than a pattern that will survive on new examples.

That connects directly to the Week 8 distinction:

> **learning is not remembering.**

### A second scikit-learn classifier

The basic workflow is almost identical:

```python
from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier(max_depth=2, random_state=42)
model.fit(X_train, y_train)

prediction = model.predict(X_new)
```

The data can remain unchanged.

The learning algorithm changes.

That gives us a useful experiment:

```text
same training data
        ↓
     KNN
        ↓
prediction / decision boundary

same training data
        ↓
decision tree
        ↓
prediction / decision boundary
```

Ask:

> **If the data are identical, why might the two models disagree?**

Because the algorithms make different assumptions about how useful structure should be extracted from those examples.

The dataset does not uniquely determine one possible model.

### Live experiment — let the tree grow

Keep the dataset, split, axes and unknown point fixed. Change only the depth:

```bash
python scripts/week-09/classification_demo.py --mode tree --depth 2
python scripts/week-09/classification_demo.py --mode tree --depth 5
python scripts/week-09/classification_demo.py --mode tree --depth none
```

The learned structure changes visibly:

| Maximum depth | Nodes | Leaves |
|:---|---:|---:|
| 2 | 7 | 4 |
| 5 | 23 | 12 |
| unrestricted | 33 | 17 |

Before each run ask: **Does a more complex model necessarily perform better on unseen data?**

---

## [WK-09-04] Good on what data? — Did the classifier actually learn?

Suppose we train a classifier on 100 examples.

Then we ask it to predict those same 100 examples.

It gets:

```text
100 / 100 correct
```

Excellent classifier?

Not enough information.

Those are the examples it already learned from.

The more important question is:

> **What happens on examples it did not see during training?**

### Training data and test data

A standard approach is to hold some labelled examples back.

```text
ALL LABELLED DATA
       ↓
 ┌───────────────┬───────────────┐
 │ TRAINING SET  │   TEST SET    │
 │               │               │
 │ learn here    │ check here    │
 └───────────────┴───────────────┘
```

The training set is used to fit the model.

The test set is kept separate and used afterwards.

```text
training set
     ↓
   model
     ↓
test examples the model has not seen
     ↓
predictions
     ↓
compare with their known labels
```

Now the test set gives us evidence about **generalisation**.

### Why not train on everything?

Because then we lose our clean check on unseen examples.

If we train and evaluate on the same data, the result can be misleadingly optimistic.

This is especially obvious when a flexible model memorises details from its training set.

### Overfitting

A model **overfits** when it fits its training data too closely and does not generalise well to new data.

Here is the measured pattern from our deterministic dataset:

| Decision tree | Training accuracy | Test accuracy |
|:---|---:|---:|
| `max_depth=2` | 90.8% | 90.5% |
| `max_depth=5` | 96.9% | 85.7% |
| unrestricted | 100.0% | 76.2% |

As the tree grows, its training performance keeps improving while its performance on the held-back test examples gets worse. The unrestricted tree has learned every training label, but it is the weakest of the three on unseen examples.

Run the comparison directly:

```bash
python scripts/week-09/classification_demo.py --mode compare
```

### A fair split

scikit-learn gives us a simple way to create separate training and test sets:

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.30,
    random_state=42,
    stratify=y
)
```

Conceptually:

```text
70% → learn from these examples
30% → keep these examples unseen until evaluation
```

`random_state=42` makes the random split reproducible for our classroom experiment.

`stratify=y` helps preserve the class proportions in the two subsets. With 140 examples, this produces 98 training examples and 42 test examples.

Again, the code is secondary.

The reasoning matters:

> **keep some evidence outside the training process.**

### Accuracy

For a simple classification problem, one obvious measure is **accuracy**:

> what proportion of predictions were correct?

If the classifier gets 18 of 20 test examples correct:

```text
accuracy = 18 / 20 = 90%
```

Useful.

But not automatically the whole story.

Imagine detecting a rare event where 99 of every 100 examples belong to the same class.

A system that always predicts the majority class would score `99 / 100 = 99%` accuracy while detecting zero of the rare events we care about.

So for today:

> **accuracy is a useful starting measure, not a universal definition of a good classifier.**

We will not turn this week into a catalogue of evaluation metrics.

The more important lesson is that evaluation must match the problem.

---

## [WK-09-05] Representation first — What does the classifier actually see?

There is a deeper problem hiding underneath every classifier we have used.

The algorithm does not see:

```text
a customer
an email
a photograph
a patient
```

It sees the representation we give it.

That takes us back to Week 2.

### An email is not automatically a feature vector

Suppose the message is:

> **FREE tickets available in Galway tomorrow**

A traditional classifier cannot work directly with the meaning of that sentence. We first need a representation it can use.

One simple approach is to count whether particular words occur:

```text
free        1
tickets     1
galway      1
tomorrow    1
invoice     0
meeting     0
```

The message has become a numerical representation.

That allows a learning algorithm to work with it.

### Bag of words

A simple **bag-of-words** representation records words while largely ignoring their original order.

That can work surprisingly well for some tasks.

But consider:

```text
good
```

and:

```text
not good
```

If we treat each word independently, the presence of `good` is visible in both.

The phrase structure is not.

One response is to represent short sequences of neighbouring words as features too.

For example:

```text
"not good"
```

is a **bigram**.

More generally, sequences of neighbouring terms are called **n-grams**.

We do not need to build a full text classifier today.

The point is more fundamental:

> **changing the representation can change what the classifier is capable of learning.**

### Similarity changes too

For some representations, ordinary Euclidean distance is not the most useful notion of similarity.

Text represented as word-count vectors is often sparse: most entries are zero.

Measures such as **cosine similarity** compare the direction of those vectors rather than simply their straight-line distance.

Again, the formula is not today's target.

The design question is:

> **What should count as similar for this problem?**

That is not something the classifier can answer independently of the representation we created.

### A callback to the search block

In Week 2, search required us to decide:

- what a state looked like
- what actions were possible
- what counted as a goal

Machine learning does not remove that responsibility.

For classification we still decide, among other things:

- what an example is
- which features represent it
- what the labels mean
- which data are used for learning
- how success is evaluated

The learning algorithm operates inside those choices.

---

# Run the live sequence

The [live demo companion](Week-09-Classification-demo) gives the teaching sequence and the verified results. The complete script is at [`scripts/week-09/classification_demo.py`](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/scripts/week-09/classification_demo.py).

Install the three dependencies, then start the complete sequence:

```bash
python -m pip install numpy matplotlib scikit-learn
python scripts/week-09/classification_demo.py
```

Predict first. Use **Space**, the **right-arrow key**, or the on-screen button to advance. The dataset and axes stay fixed while KNN's `k`, the classifier and the tree depth change.

---

# What should you leave Week 9 knowing?

You should be able to explain the following without relying on the algorithm names alone.

**Classification**

> Use labelled examples to learn how to assign a category to a new example.

**KNN**

> Predict from nearby labelled examples.

**Decision tree**

> Learn a sequence of decision rules from the training examples.

**Training set**

> Examples used to fit the model.

**Test set**

> Separate examples used to examine how the trained model behaves on unseen data.

**Generalisation**

> The ability to remain useful beyond the examples used for training.

**Overfitting**

> Fitting the training data so closely that performance on new data suffers.

**Representation**

> The features given to the learner determine what information it can use.

---

# Final question

Every classifier this week learned from examples with a correct label attached.

> **What happens if nobody gives us the labels?**

That is the boundary for Week 10: **clustering**.

---

## Sources and licensing notes

### CT319 source material

Week 9 follows selected material from the formal CT319 *Classification* material on Canvas.

The formal slides remain the broader lecture reference. This page does not reproduce every slide; it develops a smaller number of highlights in more depth.

### Wiki highlights

The live Wiki concentrates on:

- classification as a supervised task, where the training examples arrive with known answers
- k-nearest neighbours as a decision reached by consulting nearby labelled examples
- the effect of `k` on the decision boundary, and on the prediction for a single unknown case
- decision trees as a learned sequence of decisions, and the effect of depth
- training accuracy against held-out accuracy, and why the first alone establishes nothing
- the blind spot in accuracy when one class is rare
- representation: features, numerical scale, and what the classifier actually receives

### Continuity from Week 8

Week 8 introduced supervised learning and used `KNeighborsClassifier` only to expose the scikit-learn workflow of `fit(...)` followed by prediction. Week 9 teaches k-nearest neighbours in its own right, adds decision trees, and turns the Week 8 remarks on generalisation and overfitting into a measured train/test comparison.

### Classroom demonstrations

The [runnable classification demonstration](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/scripts/week-09/classification_demo.py) uses Python, NumPy, Matplotlib and scikit-learn. Nothing is downloaded at run time.

One fixed dataset and one fixed split serve every stage, so that each visible change is attributable to the classifier or parameter that changed:

```python
make_moons(n_samples=140, noise=0.23, random_state=2)
train_test_split(test_size=0.30, random_state=42, stratify=y)
```

The sequence covers KNN at `k = 1, 3, 9, 15`, decision trees at `max_depth = 2`, `5` and unrestricted, and a direct comparison of the two. The [live demo companion](Week-09-Classification-demo) gives the teaching order and the same measured results.

From the repository root:

```bash
python -m pip install numpy matplotlib scikit-learn
python scripts/week-09/classification_demo.py
```

To export every stage as SVG without opening a window:

```bash
python scripts/week-09/classification_demo.py --save-dir assets/week-09
```

Because the dataset, the split and the estimators are all seeded, the accuracy, node and leaf counts quoted on this page are **reproducible rather than illustrative**. They were last reproduced with scikit-learn 1.9.1 on **15 September 2026**.

### Software references

- scikit-learn User Guide — [nearest neighbours](https://scikit-learn.org/stable/modules/neighbors.html) and [decision trees](https://scikit-learn.org/stable/modules/tree.html)
- scikit-learn documentation — [`KNeighborsClassifier`](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html)
- scikit-learn documentation — [`DecisionTreeClassifier`](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)
- scikit-learn documentation — [`train_test_split`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html)
- scikit-learn documentation — [`make_moons`](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.make_moons.html)

The Python examples use the current scikit-learn estimator pattern: create an estimator, call `fit(...)`, then use the fitted model for prediction or evaluation.

scikit-learn and NumPy are distributed under the BSD 3-Clause licence, and Matplotlib under the Python Software Foundation licence. They are used here as tools; no library code is reproduced in these pages.

### Figures

This page uses **no external images**. Every diagram is a text diagram, table or code block **created for this Wiki**, and the decision-boundary plots used in class are generated at run time by the demonstration script from the fixed dataset above.

No external image or video licence applies.

---

<sub>[← Home](Home) · [↑ Back to top](#week-09-classification)</sub>
