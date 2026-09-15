# [WEEK 10] Clustering and recommendation

## Can a machine discover useful structure when nobody tells it the correct groups?

Week 9 used labelled examples to predict a category. Week 10 removes those labels: the points remain, but their class names disappear.

What structure can the machine still justify?

This Wiki concentrates on five highlights.

* [**Remove the labels**](#wk-10-01-remove-the-labels--what-can-the-machine-still-see) — what remains visible to the machine once the class names are taken away.
* [**Move the centres**](#wk-10-02-move-the-centres--how-does-k-means-discover-groups) — how K-means turns a chosen `k` into groups by repeatedly reassigning points and moving centroids.
* [**What if the groups are not blobs?**](#wk-10-03-what-if-the-groups-are-not-blobs--does-every-algorithm-see-the-same-structure) — what happens when the data do not form compact regions around centres.
* [**People who liked this also liked...**](#wk-10-04-people-who-liked-this-also-liked--where-do-recommendations-come-from) — how patterns of similarity and preference turn into recommendations.
* [**Useful pattern or misleading pattern**](#wk-10-05-useful-pattern-or-misleading-pattern--what-can-go-wrong) — why a clustering is an output to interpret, and what cold start costs a recommender.

**`WEEK 10 QUESTION`**

> **Can a machine discover useful structure when nobody tells it the correct groups?**

## Three ideas for Week 10

* **`STRUCTURE`** — useful patterns can exist even when no labels are supplied
* **`SIMILARITY`** — how we define “similar” changes the groups we discover
* **`PREFERENCE`** — patterns across people and items can be used to make recommendations

---

## [WK-10-01] Remove the labels — What can the machine still see?

In Week 9, examples arrived with labels:

```text
● ● ●                 ○ ○
 ● ●                 ○ ○ ○

● = class A
○ = class B
```

Now remove them:

```text
• • •                 • •
 • •                 • • •
```

> **Do you still see groups?**

Probably. But no answer was supplied, so a harder question follows:

> **Who decided how many groups there are?**

### What changed?

In **supervised learning**, examples include a target or class label. In **unsupervised learning**, the algorithm receives examples without supplied class labels and looks for structure in their features.

```text
labelled examples                 unlabelled examples
       ↓                                  ↓
learn a prediction rule           look for structure
```

One important unsupervised task is **clustering**: organising examples into groups using some notion of similarity.

A useful starting point is:

> **examples within a cluster should be more similar to one another than to examples in other clusters.**

The difficult word is *similar*.

### Similarity still has to be designed

Suppose we represent customers using age, location, purchase frequency, average spend and products viewed. Two customers may be close in age but far apart in buying behaviour, or live far apart while buying nearly identical products.

The algorithm sees the representation we provide. The recurring question from Weeks 2 and 9 returns:

> **What should count as similar for this problem?**

Clustering can help group customers, organise documents, divide images into regions or identify unusual observations. Those uses do not make a cluster an automatic real-world category.

Names such as `Cluster 0`, `Cluster 1` and `Cluster 2` identify an algorithm's output. We still have to interpret whether those groups mean anything useful.

---

## [WK-10-02] Move the centres — How does K-means discover groups?

Suppose unlabelled points appear in three compact regions. We can see a possible grouping, but the algorithm has not been given those groups.

**K-means** begins with a choice we make:

> **choose `k`, the number of clusters to request.**

For `k = 3`, it starts with three candidate centres called **centroids**. A centroid is the mean position of the points currently assigned to a cluster.

K-means then repeats two steps:

```text
assign every point to its nearest centroid
                    ↓
move each centroid to the mean of its assigned points
                    ↓
repeat
```

In scikit-learn, fitting stops when centroid movement becomes sufficiently small or the maximum number of iterations is reached. The final centroids represent the centres of the discovered clusters.

### Predict before running

If a centroid begins too far to the right, where should it move after nearby points are assigned? What happens if a distant point is assigned to it?

The mean moves towards the assigned points, including the distant one. K-means therefore works most naturally when groups form reasonably compact regions around centres.

### The scikit-learn operation

```python
from sklearn.cluster import KMeans

model = KMeans(
    n_clusters=3,
    random_state=42,
    n_init=10
)
labels = model.fit_predict(X)
centroids = model.cluster_centers_
```

The output values `0`, `1` and `2` are identifiers for discovered clusters. They are not supervised class names and have no meaning until we interpret the groups.

### Live experiment — change only `k`

The runnable demo uses 180 deterministic points generated with `make_blobs(..., random_state=42)`. The data and axes remain fixed; only `k` changes. Black stars mark the fitted centroids.

```bash
python scripts/week-10/clustering_demo.py --mode blobs --k 2
python scripts/week-10/clustering_demo.py --mode blobs --k 3
python scripts/week-10/clustering_demo.py --mode blobs --k 5
```

Before each run ask:

> **What grouping and centroid positions do you expect?**

Then use the familiar sequence:

> **predict → run → observe → explain**

In this dataset, `k=2` merges two visible regions, `k=3` follows the three compact regions, and `k=5` subdivides two of them. The points did not change; the requested number of groups did.

[Open the complete runnable script](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/scripts/week-10/clustering_demo.py).

This should make us cautious about claiming that K-means discovered the one true grouping. It produced a grouping under the representation, value of `k`, initialisation and centre-based assumptions we supplied.

---

## [WK-10-03] What if the groups are not blobs? — Does every algorithm see the same structure?

K-means works naturally when groups look like compact regions around centres. Data are not required to have that shape.

The second live dataset uses the same deterministic two moons for every comparison:

```python
make_moons(n_samples=220, noise=0.08, random_state=7)
```

Start with the unlabelled points:

```bash
python scripts/week-10/clustering_demo.py --mode moons
```

> **What groups do you see? Trace their shapes before choosing an algorithm.**

Now request two K-means clusters:

```bash
python scripts/week-10/clustering_demo.py --mode moons-kmeans
```

K-means creates two centre-based regions, but its boundary cuts across the curved structures. It did not break; its assumptions do not match the visible shape particularly well.

### Density instead of centres

**DBSCAN** looks for dense, connected regions rather than organising every point around a centroid.

Two parameters give the necessary intuition:

**`eps`** → the neighbourhood radius around a point  
**`min_samples`** → the local density requirement

For this fixed classroom dataset, the tested values are:

```python
from sklearn.cluster import DBSCAN

model = DBSCAN(eps=0.18, min_samples=5)
labels = model.fit_predict(X)
```

These values are specific to the scale and density of these moons; `eps=0.18` is not a universal setting.

Run the reveal:

```bash
python scripts/week-10/clustering_demo.py --mode moons-dbscan
```

DBSCAN recovers two curved groups and marks four isolated observations as noise. The plot uses the same 220 points and axes as the K-means view.

The point is not that DBSCAN is always better:

> **different clustering algorithms encode different assumptions about what a group should look like.**

### A third view — hierarchy

Hierarchical clustering records groups within groups. An **agglomerative** approach begins with small groups and repeatedly merges them; a **divisive** approach begins with a large group and repeatedly splits it.

A **dendrogram** displays that history:

![A small dendrogram showing examples joining progressively larger groups](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-10/hierarchical-dendrogram.svg)

<sub><em>Figure 1. Read from the examples upwards: nearby examples join first, then those groups merge into larger groups. Diagram created for this Wiki; no external image licence is used.</em></sub>

Keep the contrast simple:

```text
K-means                 groups around centroids
DBSCAN                  dense connected regions, with possible noise
hierarchical clustering nested groups and their merge/split history
```

There is more than one reasonable definition of structure.

---

## [WK-10-04] People who liked this also liked... — Where do recommendations come from?

Clustering asks which examples appear similar. Recommendation asks whether patterns of similarity and preference can help predict what someone may want next.

> **Recommendation can use similarity without first clustering users or items into groups.**

Suppose five people rate five films:

|  | Film A | Film B | Film C | Film D | Film E |
|---|---:|---:|---:|---:|---:|
| Aoife | 5 | 4 | ? | 1 | ? |
| Ben | 5 | 5 | 4 | 1 | 2 |
| Carla | 4 | 4 | 5 | 2 | 1 |
| Darragh | 2 | 1 | 2 | 5 | 4 |
| Eimear | 1 | 2 | 1 | 4 | 5 |

> **What would you recommend to Aoife?**

Ben and Carla share Aoife's high ratings for Films A and B and low rating for Film D. Both prefer Film C to Film E, providing evidence for recommending Film C.

This is one intuitive form of **collaborative filtering**: use patterns in collective behaviour to estimate a preference we have not yet observed.

### A simple user-based approach

```text
target user
     ↓
find users with similar observed behaviour
     ↓
inspect items those users liked
     ↓
recommend an unseen item
```

In plain language:

> **people who behaved like you also liked this.**

The evidence comes from ratings, viewing, purchases or other interactions rather than a detailed description of each film.

### A simple item-based approach

We can instead compare items using their interaction patterns across users:

```text
items the user already liked
        ↓
find items with similar behaviour across users
        ↓
recommend an unseen item
```

The question changes from “Who behaves like Aoife?” to “Which films behave like the films Aoife likes?” User-based and item-based methods are two classical collaborative strategies; they do not define every possible collaborative-filtering method.

### Content and combined signals

If item features such as genre, director, actors, release year or language are available, a **content-based recommender** can identify items related to those a user already prefers.

```text
COLLABORATIVE   relationships from behaviour across users and items
CONTENT-BASED   relationships from features describing items
HYBRID          combine signals
```

Recommendation remains a prediction problem—will this user click, watch, buy or rate the item highly? It also changes which items the user has an opportunity to see. That consequence becomes the final issue for this week.

---

## [WK-10-05] Useful pattern or misleading pattern — What can go wrong?

### Clustering recap — assumptions remain visible

A clustering is an output to interpret, not proof that natural categories exist. Features, numerical scale, parameters and algorithmic assumptions all shape the grouping. K-means and DBSCAN can reasonably disagree because they look for different structures.

Keep asking:

> **Which assumptions make sense for this problem?**

### Cold start

A new user may have no ratings, purchases or viewing history. A collaborative approach therefore has little evidence about their preferences. A new item creates the corresponding problem because nobody has interacted with it yet.

This is the **cold-start problem**. Item content or a small set of initial preference questions can provide other evidence, but the missing history remains real.

### Preferences and context change

Old behaviour can become stale as interests change. An account can also represent more than one person or situation. A household profile containing children's programmes, crime dramas, football and documentaries may not describe one stable preference.

Observed behaviour has a time and context. Treating every past interaction as an equally current expression of one person's taste can mislead the recommender.

### Recommendations change future data

A recommender participates in the process that creates its next evidence:

```text
system recommends item
        ↓
user sees item
        ↓
user clicks / watches / buys
        ↓
interaction becomes new data
        ↓
system learns from that data
        ↓
future recommendations
```

> **If recommendations influence what people see, is the next dataset completely independent of the system that created the recommendations?**

No. The next dataset records behaviour after the system helped decide what was visible. A recommendation can therefore affect the evidence used for later recommendations.

---

# What should you leave Week 10 knowing?

**Unsupervised learning**

> Look for useful structure without supplied class labels.

**Clustering**

> Group examples using a chosen notion of similarity.

**K-means**

> Request `k` clusters, assign points to nearby centroids, move each centroid to its assigned mean and repeat until the stopping condition is reached.

**DBSCAN**

> Use local density to find connected groups and allow some observations to remain noise.

**Collaborative filtering**

> Use patterns of behaviour across users and items to estimate preferences.

**Content-based recommendation**

> Use item features to find things related to what a user already prefers.

**Cold start**

> New users and items have little or no interaction history.

Also recognise a **dendrogram** as a record of nested hierarchical grouping.

The lasting questions are:

> **What counts as similar, which assumptions produced the pattern, and how will the system's output influence its next data?**

---

# Final question

Across Weeks 8–10, we moved from learning from data, to classification with labels, to clustering without labels and preference prediction.

The algorithms changed, but the same discipline remained: inspect the representation, identify the assumptions and ask what the evidence supports.

> **Next week we move from these classical learning ideas into the next part of the module.**

---

## Sources and licensing notes

### CT319 source material

Week 10 follows selected material from the formal CT319 *Clustering & Recommender Systems* material on Canvas.

The formal slides remain the broader lecture reference. This page does not reproduce every slide; it develops a smaller number of highlights in more depth.

### Wiki highlights

The live Wiki concentrates on:

- what remains available to an algorithm once the class labels are removed
- K-means as a repeated cycle of assignment and centroid movement, driven by a chosen `k`
- the visible consequences of choosing `k` badly, shown on one fixed dataset
- density-based clustering as a different set of assumptions, with noise as a legitimate output
- hierarchical clustering as a nested alternative that does not require `k` in advance
- recommendation from patterns of similarity and preference, without first clustering
- a clustering as an output to interpret, and cold start as a structural limit

### Continuity from Week 9

Week 9 predicted a category from labelled examples. Week 10 removes the labels and asks what structure can still be justified.

Both weeks use scikit-learn's two-moons generator, but with **different settings** — Week 9 uses `n_samples=140, noise=0.23, random_state=2`, Week 10 uses `n_samples=220, noise=0.08, random_state=7`. The shape is familiar from Week 9 while each page keeps its own fixed data.

### Classroom artefacts

The [runnable clustering demonstration](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/scripts/week-10/clustering_demo.py) uses Python, NumPy, Matplotlib and scikit-learn. Nothing is downloaded at run time.

Two fixed datasets serve every stage:

```python
make_blobs(n_samples=180,
           centers=((-3.0, -1.0), (0.0, 2.8), (3.0, -0.8)),
           cluster_std=(0.75, 0.80, 0.85),
           random_state=42)
make_moons(n_samples=220, noise=0.08, random_state=7)
```

It contains all three K-means settings (`k = 2, 3, 5`), the moon K-means/DBSCAN comparison at `eps=0.18, min_samples=5`, and an SVG export mode.

From the repository root:

```bash
python -m pip install numpy matplotlib scikit-learn
python scripts/week-10/clustering_demo.py
```

Use **Space**, the **right-arrow key**, or the on-screen button to advance through the complete prediction-and-reveal sequence.

Because the datasets and the estimators are seeded, the counts quoted on this page are **reproducible rather than illustrative**: the DBSCAN comparison recovers two clusters and marks four of the 220 points as noise. Last reproduced with scikit-learn 1.9.1 on **15 September 2026**.

### Software references

- scikit-learn User Guide — [clustering](https://scikit-learn.org/stable/modules/clustering.html)
- scikit-learn documentation — [`KMeans`](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)
- scikit-learn documentation — [`DBSCAN`](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.DBSCAN.html)
- scikit-learn documentation — [`make_blobs`](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.make_blobs.html) and [`make_moons`](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.make_moons.html)

scikit-learn and NumPy are distributed under the BSD 3-Clause licence, and Matplotlib under the Python Software Foundation licence. They are used here as tools; no library code is reproduced in these pages.

### Figures

Figure 1, the dendrogram, was **created for this Wiki** and uses no external image licence. It is the only stored image on this page; every other diagram is a text diagram, table or code block created for this Wiki.

The live plots used in class are generated at run time by the demonstration script from the datasets and fitted models above.

No external image or video licence applies.

---

<sub>[← Home](Home) · [↑ Back to top](#week-10-clustering-and-recommendation)</sub>
