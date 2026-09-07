# [WEEK 04] Heuristics

## Can a useful guess save us from searching everything?

Week 3 gave the machine two systematic ways to organise ignorance.

Breadth-first search could prefer the oldest, shallowest frontier state.

Depth-first search could prefer the newest, deepest frontier state.

But neither strategy could look at two waiting states and say:

> **That one looks more promising.**

Nothing in blind search tells the machine which state appears closer to the goal.

Week 4 adds exactly that missing ingredient.

Not the answer.

Not a guarantee.

A **hint**.

**`WEEK 04 QUESTION`**

> **Can a useful guess save us from searching everything?**

We work through four things.

* We begin with [**heuristic information**](#wk-04-01-a-hint--what-information-was-missing-from-blind-search). A heuristic gives the machine a cheap way to judge how promising a state appears, without already knowing the real answer.

* We then return to [**the same CT319 maze**](#wk-04-02-the-same-maze-now-with-a-hint) from Weeks 2 and 3. The walls, start, goal and transitions stay unchanged. We add one number, `h(state)`, and watch the problem acquire direction.

* [**Hill climbing**](#wk-04-03-hill-climbing--what-if-we-always-take-the-better-neighbour) turns that evaluation into a strict decision rule: inspect the legal neighbours, select one with a strictly lower `h`, break an equal-best tie by successor order, and stop when no improving neighbour exists.

* Finally we deliberately [**let the heuristic fail**](#wk-04-04-a-useful-hint-can-still-mislead). The same maze contains a state only two rows from the goal where hill climbing can stop even though a valid route still exists.

## Three ideas for Week 4

Three ideas carry the page:

* **`HEURISTIC`** — problem-specific information used to estimate how promising a state appears
* **`EVALUATION`** — turning that information into a score that lets us compare possibilities
* **`IMPERFECT`** — useful guidance can reduce search without being guaranteed to tell the truth

The important change from Week 3 is small:

```text
Week 3
Which state is oldest?
Which state is newest?

Week 4
Which state looks better?
```

That word — **looks** — matters.

---

## [WK-04-01] A hint — What information was missing from blind search?

Suppose the search frontier contains three states: `A`, `B` and `C`.

Breadth-first search may choose the oldest.

Depth-first search may choose the newest.

Neither asks whether `A`, `B` or `C` appears to be closer to the goal.

That is what made them **uninformed**, or **blind**, search strategies.

### Blind search is systematic, not directionless

Blind does not mean random.

BFS and DFS follow exact rules.

They know:

- the initial state
- the goal test
- the legal actions
- the transition model
- the states already reached
- the states waiting on the frontier

What they do not have is **problem-specific information that ranks non-goal states by how promising they seem**.

That is the gap Week 4 fills.

### Add information before the answer is known

Suppose we attach a number, `h(state)`, to every state and interpret smaller values as:

> **this state appears closer to the goal**

Then instead of seeing three undifferentiated states, the machine may see:

- `A`, with `h = 9`
- `B`, with `h = 4`
- `C`, with `h = 7`

Now there is a reason to prefer `B`.

The number did not come from BFS or DFS.

It came from knowledge about the particular problem.

That is why this is called **informed search**.

The formal CT319 notes describe the same move as adding specific information in advance and using an evaluation function to guide the search.

```mermaid
flowchart LR
    P["Problem representation"] --> S["Possible states"]
    S --> H["Heuristic information"]
    H --> E["Evaluation"]
    E --> C["Prefer some states<br/>over others"]
```

<sub><em>Figure 1. Informed search adds problem-specific information that helps distinguish between otherwise legal possibilities. Diagram created for this Wiki; no external image licence is used.</em></sub>

### What is a heuristic?

For this module, a useful working definition is:

> **A heuristic is a cheaply computed estimate or rule of thumb that helps us decide which state appears more promising.**

There are three important parts to that sentence.

**Cheaply computed.**  
If finding the heuristic value costs as much as solving the whole problem, it has not helped us.

**Estimate.**  
The heuristic is not required to know the real remaining cost.

**Helps us decide.**  
The point is not merely to attach numbers to states. The score must influence what the algorithm does next.

### Heuristic estimate versus actual answer

Keep three ideas separate:

- **goal test** — the exact question, “have we finished?”
- **true remaining cost** — what it will actually take to reach the goal
- **heuristic estimate `h(state)`** — our cheap estimate of how promising the state looks

The goal test can be exact while the heuristic is imperfect.

For example:

```python
def is_goal(state):
    return state == GOAL
```

tells us with certainty whether the maze is solved.

A heuristic such as distance-to-goal is trying to answer a different question:

> **How good does this unfinished state look?**

That answer may be wrong.

### A human analogy — useful, but only an analogy

The original lecture describes heuristics as rules of thumb used to make quick judgements rather than exhaustively considering every possibility.

That is useful intuition.

If a restaurant menu has fifty options, you might choose a dish you have enjoyed before rather than compare every ingredient, price and review.

The shortcut saves effort.

It does not guarantee the best dinner.

The same tension matters computationally: **less search versus a stronger guarantee**.

A heuristic can make a difficult problem manageable precisely because it is willing to use imperfect guidance.

> [!IMPORTANT]
> **A heuristic is not hidden knowledge of the correct solution.**
>
> It is information that may help the machine spend its search effort more selectively.

### Where does the heuristic come from?

The answer depends on the problem.

In a route problem, it might be geometric distance.

In a game, it might be a score based on board position.

In a scheduling problem, it might estimate lateness or remaining work.

In an optimisation problem, it may be the value of the current candidate solution.

There is no universal heuristic that works for every problem.

That is another difference from BFS and DFS.

The frontier rules in Week 3 were general.

A useful heuristic normally depends on the domain.

### The formal-notes example

The original Lecture 3 uses the Galway hospital route example to make the same broad point.

With uninformed search, many nodes are considered.

Then additional information is used to **delimit the search area**, reducing what has to be explored.

The exact mechanism differs from the maze heuristic we use here, but the teaching idea is the same:

> **problem-specific information can reduce unnecessary search**

On this page, that information is an explicit score, so its effect on the machine's decisions is visible.

### Why this matters this week

Week 2 defined what a problem looks like to the machine.

Week 3 defined systematic ways to explore it without guidance.

Week 4 introduces information that can distinguish one legal state from another.

The question is no longer only:

> **Which state is waiting next?**

It becomes:

> **Which state looks worth trying?**

Now we need a heuristic simple enough to see.

---

## [WK-04-02] The same maze, now with a hint

We keep the exact CT319 maze from Weeks 2 and 3.

```text
    0 1 2 3 4 5 6 7 8

0   S . # . . . . . .
1   # . # . # # # . #
2   . . . . . . # . .
3   . # # # # . # # .
4   . . . . # . . . .
5   # # # . # # # . #
6   . . . . . . . . G
```

Nothing in the problem definition changes:

- `START = (0, 0)`
- `GOAL = (6, 8)`
- the same walls
- the same legal moves
- the same `neighbours(state)` function

The only new thing is a way to score a state.

### A simple idea — count how far away the goal looks

Our agent can move only `UP`, `DOWN`, `LEFT` or `RIGHT`.

Suppose we temporarily ignore the walls and ask:

> **How many horizontal and vertical moves separate this cell from the goal?**

For a state `(row, column)` and goal `(goal_row, goal_column)`, `h(state) = |row - goal_row| + |column - goal_column|`.

This is **Manhattan distance**.

In Python:

```python
def heuristic(state):
    row, col = state
    goal_row, goal_col = GOAL

    return abs(row - goal_row) + abs(col - goal_col)
```

For our goal `(6,8)`:

| State | `h(state)` |
|---|---:|
| `(6,8)` | 0 |
| `(6,7)` | 1 |
| `(4,8)` | 2 |
| `(4,7)` | 3 |
| `(2,3)` | 9 |
| `(0,0)` | 14 |

Smaller means:

> **closer according to this estimate**

### What the heuristic knows

Manhattan distance knows:

- the current row
- the current column
- the goal row
- the goal column

It knows nothing about:

- walls
- dead ends
- corridors
- whether a visually close route is actually reachable

That is not an accident.

It is what makes the example useful.

The heuristic is cheap precisely because it ignores part of the problem.

```mermaid
flowchart LR
    S["State<br/>(row, column)"] --> H["Manhattan<br/>distance"]
    G["Goal<br/>(6,8)"] --> H
    H --> V["h(state)"]
    W["Walls"] -. "ignored by h" .-> H
```

<sub><em>Figure 2. The Manhattan heuristic uses the current position and goal position while deliberately ignoring walls. This makes it cheap and informative, but imperfect. Diagram created for this Wiki; no external image licence is used.</em></sub>

[![The CT319 maze with Manhattan h values overlaid on every open cell](assets/week-04/heuristic-overlay.png)](assets/week-04/heuristic-overlay.png)

<sub><em>Figure 3. The Search Lab overlays Manhattan `h` on the unchanged CT319 maze. The start is `h = 14`, the goal is `h = 0`, and walls receive no value. Screenshot created for this Wiki from the CT319 Search Lab; no external image licence is used.</em></sub>

### A heuristic creates an ordering

Return to the Week 2 example state `(2,3)` and evaluate its legal neighbours:

| Action | Neighbour | `h` |
|---|---|---:|
| `UP` | `(1,3)` | 10 |
| `LEFT` | `(2,2)` | 10 |
| `RIGHT` | `(2,4)` | 8 |

Week 2 could tell us all three were legal.

Week 3 could put all three on a frontier.

Week 4 can say:

> **RIGHT looks better under this heuristic.**

That is the new information.

### Run the old algorithms again

There is a useful experiment here.

Run BFS on the maze with the heuristic numbers displayed.

Nothing changes.

Run DFS with the same display.

Nothing changes.

Why?

Because neither algorithm reads `h(state)`.

The information exists, but the strategy ignores it.

> [!NOTE]
> **Adding information to the screen does not make an algorithm informed.**
>
> The information must actually influence the decision rule.

This is an important distinction.

A program can calculate a heuristic and still behave exactly like blind search if it never uses the value.

### The Search Lab progression

Open the [CT319 Search Lab](https://cs-universityofgalway-teaching.github.io/CT319-2627/search-lab/) and keep the default maze selected.

- **Week 2:** inspect a state and its legal neighbours; a human chooses.
- **Week 3:** expose the frontier; BFS or DFS chooses systematically.
- **Week 4:** show the heuristic overlay; hill climbing uses `h(state)` to compare legal neighbours.

Turn **Show Manhattan h** on and switch between BFS and DFS. Their runs remain exactly the same because neither strategy consults the displayed values.

Holding the maze fixed gives us a controlled experiment.

The representation did not become smarter.

The transitions did not become smarter.

We added one new source of information.

### Why Manhattan distance is not the answer

At first glance, Manhattan distance may look suspiciously powerful.

The start has `h = 14`.

The goal has `h = 0`.

A move that reduces `h` seems to be taking us in the right direction.

But remember what the calculation threw away: the walls.

A state can be physically close to the goal and still sit behind a barrier.

That means a lower heuristic value is not the same thing as a guaranteed better route.

The trap at `(4,8)` exposes that weakness.

### Why this matters this week

The maze now contains information Week 3 did not have.

Each state can be evaluated.

The machine can say, “this neighbour looks better than that one.”

But a score alone is still not a search method.

We need a rule that acts on the score.

The simplest one is almost impossible not to invent:

> **if one neighbour looks better, move there**

That is hill climbing.

---

## [WK-04-03] Hill climbing — What if we always take the better neighbour?

Hill climbing uses a very local idea.

> [!IMPORTANT]
> **Hill climbing on this page is strict.** It inspects every legal neighbour, selects a neighbour with a strictly lower `h`, uses successor order to break an equal-best tie, and stops if no improving neighbour exists.

At the current state:

1. generate the neighbours
2. evaluate them
3. select the lowest strictly improving value, keeping the first generated state when values tie
4. repeat
5. stop when no neighbour improves the current state

The original CT319 notes describe the same process using three ingredients:

- a representation of the solution
- an evaluation function
- a neighbourhood around the current solution

Those three pieces should now look familiar.

### We already built most of it

From Week 2 we already have `neighbours(state)`. From this week we now have `heuristic(state)`.

So the basic hill-climbing decision is:

```python
def best_improving_neighbour(state):
    options = neighbours(state)

    better = [
        next_state
        for _, next_state in options
        if heuristic(next_state) < heuristic(state)
    ]

    if not better:
        return None

    return min(better, key=heuristic)
```

Then:

```python
current = START

while current != GOAL:
    next_state = best_improving_neighbour(current)

    if next_state is None:
        break

    current = next_state
```

The important word is **improving**.

Hill climbing is not simply choosing any neighbour.

It is refusing to move unless the evaluation says the move is better.

### Why “hill climbing” when our number gets smaller?

The name comes from an optimisation analogy.

Imagine a landscape where higher positions represent better solutions.

```mermaid
flowchart LR
    A["current solution"] --> B["better neighbour"]
    B --> C["better neighbour"]
    C --> D["higher-quality solution"]
```

<sub><em>Figure 4. Hill climbing repeatedly replaces the current candidate with a better neighbour. Diagram created for this Wiki; no external image licence is used.</em></sub>

In our maze, we defined smaller `h(state)` as better because smaller means closer to the goal.

So mathematically we are moving **down** the heuristic value.

Conceptually the rule is still the same:

> move towards a better evaluation

Whether “better” means larger or smaller depends on what the evaluation function represents.

### Local information only

Hill climbing does not maintain the broad frontier from BFS.

It does not preserve every alternative route for later.

It looks at the neighbourhood of the current state and makes a local decision.

That is why it can be very cheap.

It is also why it can get into trouble.

At each step it asks:

> **Which nearby option looks best now?**

It does not ask:

> **Which complete path will eventually be best?**

Those are different questions.

### A small trace on the maze

From `(2,3)`, where `h = 9`:

| Action | Neighbour `h` | Decision |
|---|---:|---|
| `UP` | 10 | reject |
| `LEFT` | 10 | reject |
| `RIGHT` | 8 | select `(2,4)` |

From `(2,4)`, where `h = 8`, `LEFT` returns to `h = 9` while `RIGHT` reaches `(2,5)` with `h = 7`. Hill climbing selects `RIGHT` again.

This can feel much more intelligent than BFS or DFS because the algorithm appears to move with purpose.

But all of that apparent purpose comes from one crude formula: `abs(row - goal_row) + abs(col - goal_col)`.

The machine has not discovered the structure of the maze.

It is following a score.

### Hill climbing beyond maps

The formal lecture uses the knapsack problem to show that “neighbour” does not need to mean a physically adjacent location.

Suppose a five-item candidate solution is `0 0 1 0 1`, where a `1` means take the item and a `0` means leave it.

One possible neighbourhood is:

> all solutions formed by changing one bit

So neighbours might include `0 1 1 0 1` or `0 0 1 0 0`.

The evaluation function now has nothing to do with distance.

It might consider total value, subject to `weight <= capacity`.

> [!NOTE]
> **Heuristic versus evaluation function.** In the maze, `h(state)` is an estimate of remaining distance and lower is better. In knapsack, the evaluation function scores the quality of a complete candidate—typically value while respecting capacity—and higher is better. Both guide a local comparison, but they do not mean the same thing.

Then hill climbing again asks:

> which neighbouring candidate is better than the current one?

The surface story changed. The computational pattern did not:

1. start with the current candidate
2. generate its neighbourhood
3. evaluate the neighbours
4. move to an improvement

### The representation still matters

This connects all the way back to Week 2.

For knapsack, a representation such as `0 0 1 0 1` determines what candidate solutions look like.

The neighbourhood definition determines what counts as one nearby change.

The evaluation determines what “better” means.

Change any one of those and the hill-climbing behaviour changes.

> [!IMPORTANT]
> **A heuristic method is not only an algorithm.**
>
> Its behaviour depends on the representation, the neighbourhood and the evaluation function we give it.

That is why heuristic methods can perform very differently on apparently similar problems.

### What hill climbing buys us

The attraction is obvious.

It can:

- use very little search memory
- avoid exploring large parts of the state space
- move quickly towards an apparently good region
- be simple to implement

The formal notes make the same point: hill climbing is easy to apply and often produces a satisfactory solution.

But they also emphasise the catch.

It may stop at a solution that is only **locally** good.

Our maze contains exactly that failure.

### Why this matters this week

Hill climbing turns a heuristic estimate into behaviour.

Week 4 has now moved from “this state looks better” to “move to the better-looking state.”

That can save enormous amounts of search.

But it also introduces a new failure mode:

> **what if every nearby move looks worse, even though a real solution still exists?**

We do not need a new example to answer that.

The CT319 maze is already waiting.

---

## [WK-04-04] A useful hint can still mislead

Move through the maze until we reach `(4,7)`. The goal is `(6,8)`, so Manhattan distance gives `h(4,7) = 3`.

Two legal moves improve the score equally:

- `DOWN → (5,7)`, with `h = 2`
- `RIGHT → (4,8)`, with `h = 2`

Both look good.

Both reduce the heuristic.

Only one is safe for hill climbing.

[![Strict hill climbing at state 4,7, showing DOWN and RIGHT tied at h equals 2](assets/week-04/hill-decision-4-7.png)](assets/week-04/hill-decision-4-7.png)

<sub><em>Figure 5. At `(4,7)`, the Search Lab shows `DOWN` and `RIGHT` as equal-best improving neighbours. The default successor order lists `DOWN` first. Screenshot created for this Wiki from the CT319 Search Lab; no external image licence is used.</em></sub>

### One tie, two outcomes

Choose `DOWN` first and the run succeeds: `(4,7) → (5,7) → (6,7) → (6,8)`, with `h` falling `3 → 2 → 1 → 0`.

Choose `RIGHT` first and the run enters `(4,8)`, with `h` falling from `3` to `2`.

Now inspect the legal neighbours of `(4,8)`.

The cell below, `(5,8)`, is a wall.

The remaining legal moves are `UP → (3,8), h = 3` and `LEFT → (4,7), h = 3`.

Every legal move makes the heuristic worse.

Strict hill climbing refuses them.

So it stops with **`NO IMPROVING NEIGHBOUR`**.

| `DOWN` first — successful run | `RIGHT` first — trapped run |
|---|---|
| [![Hill climbing reaches the goal when DOWN wins the tie](assets/week-04/hill-success.png)](assets/week-04/hill-success.png) | [![Hill climbing stops at 4,8 when RIGHT wins the tie](assets/week-04/hill-trapped.png)](assets/week-04/hill-trapped.png) |

<sub><em>Figure 6. Two Search Lab runs differ only in successor order at the equal-best tie. `DOWN` first reaches the goal; `RIGHT` first stops at `(4,8)` with legal neighbours still available. Screenshots created for this Wiki from the exact CT319 maze; no external image licence is used.</em></sub>

### The machine is two rows from the goal

This is what makes the example useful.

At `(4,8)`, the goal remains `(6,8)`.

The goal looks almost trivial.

A valid path still exists.

The machine still has legal moves.

The problem is not “no route exists.” The problem is “no move is acceptable under the current decision rule.”

That is a very different failure.

> [!IMPORTANT]
> **Hill climbing has not run out of legal moves.**
>
> **It has run out of moves it is willing to accept.**

To reach the goal from this position, the algorithm would first have to make a move that looks worse according to its heuristic.

Strict hill climbing refuses to do that.

### The heuristic was useful and still failed

It would be easy to conclude:

> Manhattan distance is a bad heuristic.

That is too simple.

For most of the route it gives excellent guidance.

It points towards the goal.

It is cheap.

It dramatically reduces indecision.

The failure happens because one local region violates the simplifying assumption built into the heuristic.

The heuristic sees geometry.

The maze contains walls.

Both statements can be true:

> **the heuristic is useful**

and:

> **the heuristic can mislead us**

That tension is the point of heuristic search.

### Tie-breaking suddenly matters

At `(4,7)`, both `DOWN` and `RIGHT` have `h = 2`.

The evaluation function cannot distinguish them.

So some other rule has to break the tie.

If successor order considers `DOWN` first, strict hill climbing succeeds.

If it considers `RIGHT` first, it gets trapped.

The maze, start, goal, heuristic and hill-climbing rule stay the same. Only the tie-breaking order changes.

You can reproduce both outcomes in the [Search Lab](https://cs-universityofgalway-teaching.github.io/CT319-2627/search-lab/):

- choose **Hill climb** with the default `UP → DOWN → LEFT → RIGHT` order and run to reach the goal through `(5,7)` and `(6,7)`
- change the order to `UP → RIGHT → DOWN → LEFT` and run again to stop at `(4,8)` with **`NO IMPROVING NEIGHBOUR`**

This connects directly to Week 3, where successor order could dramatically alter DFS.

Algorithm names do not uniquely determine every observed run.

Implementation details matter whenever the strategy leaves a tie unresolved.

### Local optimum

The formal CT319 notes use the term **local optimum** for this kind of problem.

A local optimum is a state that looks best compared with its immediate neighbourhood, even though a better solution exists elsewhere.

Our maze example is slightly unusual because the evaluation is distance-to-goal rather than a traditional optimisation landscape, but the behaviour is the same: the current state looks better than every legal neighbour, so the algorithm stops.

In this maze, `(4,8)` is a **local minimum of `h`** and, more broadly, a **local optimum**. The goal with `h = 0` is still reachable, but reaching it from `(4,8)` first requires accepting a worse value of `h = 3`.

A landscape makes the distinction visible:

```mermaid
flowchart LR
    S["start"] --> L["local optimum"]
    L -. "worse move required" .-> V["lower-quality region"]
    V --> G["global optimum"]
```

<sub><em>Figure 7. A local optimum can trap a method that accepts only immediate improvements. Reaching a better region may require temporarily moving in a worse direction. Diagram created for this Wiki; no external image licence is used.</em></sub>

### This is where Week 4 should stop

There are obvious questions now.

What if we:

- allow a worse move?
- try a different neighbourhood?
- restart somewhere else?
- occasionally take a risk?
- remember more than one candidate?

Those are good questions.

They are deliberately not answered here.

The next CT319 topic is local search, and the formal material takes exactly this weakness of hill climbing as its starting point.

The failure is therefore not something to repair before the lecture ends.

It is the lecture ending.

### Why this matters this week

Week 4 began by asking whether a useful guess could save us from searching everything.

The answer is:

> **yes — but guidance changes the trade-off rather than removing it**

**`HEURISTIC`**  
gives the machine problem-specific information about which states appear promising

**`EVALUATION`**  
turns that information into a score the algorithm can act on

**`IMPERFECT`**  
reminds us that a useful estimate can still point us into a trap

Blind search spent effort because it knew too little.

Heuristic search can save effort because it assumes more.

Those assumptions can be wrong.

---

## Before Week 5

At `(4,8)` the machine is stuck:

```text
Current state: (4,8)
Heuristic: 2

Goal: (6,8)

Legal neighbours:
  UP    h = 3
  LEFT  h = 3

No improving move.
Hill climbing stops.
```

The goal is close.

A route exists.

The algorithm has legal moves available.

But every legal move initially looks worse.

So the next question is unavoidable:

> **What if reaching a better solution sometimes requires making a worse move first?**

That is where Week 5 begins.

---

## Quick revision

If you can answer these without reopening the page, you have the core of Week 4.

1. **[WK-04-01]** What makes a search strategy informed rather than blind?
2. Why is a heuristic estimate not the same thing as the true remaining cost?
3. **[WK-04-02]** What information does Manhattan distance use, and what important part of the maze does it ignore?
4. Why does displaying `h(state)` not change BFS or DFS unless the algorithm actually uses it?
5. **[WK-04-03]** What three ingredients does hill climbing need: representation, neighbourhood and evaluation?
6. Why can hill climbing use much less search effort than exhaustive exploration?
7. **[WK-04-04]** Why can the move `(4,7) -> (4,8)` trap strict hill climbing even though the heuristic value improves?
8. What does the failure at `(4,8)` tell us about local improvement versus finding the best overall solution?

---

## Sources and licensing notes

### CT319 source material

The Week 4 terminology and formal progression follow the existing CT319 *Informed (Heuristic) Search* lecture material on Canvas.

**Highlighted on this Wiki:**

- the move from uninformed to informed search
- heuristic rules of thumb and evaluation
- Manhattan distance on the recurring CT319 maze
- strict hill climbing using representation, neighbourhood and evaluation
- a short knapsack bridge showing that evaluation need not mean distance
- the strengths and weaknesses of local improvement
- local versus global quality

**Additional examples in the formal Canvas material:**

- the Galway hospital example, where extra information delimits the search area
- the travelling-salesman example
- the fuller knapsack treatment and formal lecture detail

The Wiki uses the recurring maze to make the central change from Week 3 visible:

```text
blind search
        ↓
add problem-specific information
        ↓
evaluate states
        ↓
act on the evaluation
```

The Wiki does not reproduce the complete lecture; the additional examples and formal treatment remain on Canvas.

### Continuity from Weeks 2 and 3

The maze problem definition is unchanged:

- `7 × 9` grid
- `START = (0,0)`
- `GOAL = (6,8)`
- the same walls and moves
- the same `neighbours(state)` and `is_goal(state)` functions

Week 4 adds only the heuristic:

```python
def heuristic(state):
    row, col = state
    goal_row, goal_col = GOAL
    return abs(row - goal_row) + abs(col - goal_col)
```

The hill-climbing trap at `(4,7)` / `(4,8)` is derived from the same maze rather than introduced as a separate artificial example.

### Figures

Figures 1–7 were **created for this Wiki**. They use no external image licence.

Figures 3, 5 and 6 are Search Lab screenshots rendered from the exact CT319 maze and the Manhattan-distance calculation described on this page.

No external images, videos or papers are required for this page.

### Software

The [CT319 Search Lab](https://cs-universityofgalway-teaching.github.io/CT319-2627/search-lab/) is the same classroom artefact used in Week 3, extended with:

- a show/hide control for Manhattan values on open maze cells
- strict hill-climbing mode
- visible legal-neighbour evaluation and successor-order tie-breaking
- successful and trapped runs on the unchanged default maze

The problem definition remains separate from BFS, DFS and hill climbing. No mechanism for accepting sideways or worse moves is included.

---

<sub>[← Home](Home) · [↑ Back to top](#week-04-heuristics)</sub>
