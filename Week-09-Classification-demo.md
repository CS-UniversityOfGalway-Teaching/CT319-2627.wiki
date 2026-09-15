# Week 9 — Classification live demo

This companion supports the live sequence in [Week 9 — Classification](Week-09-Classification). It uses one fixed dataset so students can attribute each visual change to the classifier or parameter that changed.

> **predict → run → observe → explain**

## Setup

The complete script is at [`scripts/week-09/classification_demo.py`](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/scripts/week-09/classification_demo.py).

From the wiki repository root:

```bash
python -m pip install numpy matplotlib scikit-learn
python scripts/week-09/classification_demo.py
```

Press **Space**, the **right-arrow key**, or **Next →** to advance. Every stage includes its prompt and measured result on the figure.

To open one stage directly, use `--mode data`, `--mode knn`, `--mode tree` or `--mode compare`. Add `--save-dir figures/week-09` to export all nine figures as SVG files.

## The fixed evidence

The script generates:

```python
make_moons(n_samples=140, noise=0.23, random_state=2)
```

It then creates one reproducible, stratified 70/30 split with `random_state=42`: **98 training examples** and **42 test examples**. Classes are labelled `A` and `B`. The unknown diamond remains at `[-0.4, 0.15]`. Both features use comparable numerical scales.

Keep the axes fixed throughout. Solid circles show training examples, hollow circles show held-back test examples, and the diamond is the unknown point.

## Teaching sequence

### 1. See the data

```bash
python scripts/week-09/classification_demo.py --mode data
```

Before revealing a model, ask:

> Which class do you predict for the diamond, and what evidence did you use?

### 2. Change only KNN's `k`

```bash
python scripts/week-09/classification_demo.py --mode knn --k 1
python scripts/week-09/classification_demo.py --mode knn --k 3
python scripts/week-09/classification_demo.py --mode knn --k 9
python scripts/week-09/classification_demo.py --mode knn --k 15
```

| `k` | Training accuracy | Test accuracy | Diamond predicted as |
|---:|---:|---:|:---|
| 1 | 100.0% | 81.0% | A |
| 3 | 93.9% | 92.9% | A |
| 9 | 93.9% | 95.2% | B |
| 15 | 93.9% | 95.2% | B |

Before each run ask what the decision region will do. After each run ask which examples now influence the diamond and why the prediction changes between `k=3` and `k=9`.

### 3. Change the learner and tree depth

Use the same data and split:

```bash
python scripts/week-09/classification_demo.py --mode tree --depth 2
python scripts/week-09/classification_demo.py --mode tree --depth 5
python scripts/week-09/classification_demo.py --mode tree --depth none
```

| Maximum depth | Nodes | Leaves | Training accuracy | Test accuracy |
|:---|---:|---:|---:|---:|
| 2 | 7 | 4 | 90.8% | 90.5% |
| 5 | 23 | 12 | 96.9% | 85.7% |
| unrestricted | 33 | 17 | 100.0% | 76.2% |

Before each run ask:

> **Does a more complex model necessarily perform better on unseen data?**

The increasingly fragmented regions make tree complexity visible. The falling test score supplies evidence of overfitting.

### 4. Put the evidence side by side

```bash
python scripts/week-09/classification_demo.py --mode compare
```

Ask students to identify:

- the setting that memorises all training examples;
- the setting with the strongest measured test accuracy;
- why training accuracy alone cannot answer which model generalises best.

## Feature-scale reminder

The visual dataset deliberately keeps its two feature scales comparable. KNN uses distances, so changing units can change which examples count as nearest even when the underlying cases have not changed. The demo keeps scale fixed to isolate the effect of `k`.

---

<sub>[← Week 9](Week-09-Classification) · [← Home](Home)</sub>
