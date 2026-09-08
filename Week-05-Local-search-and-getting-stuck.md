# [WEEK 05] Local search and getting stuck

## What if the best route to a better solution begins by getting worse?

Week 4 ended with a machine that had not run out of legal moves.

It had run out of moves it was willing to accept.

At `(4,8)` in the CT319 maze:

```text
Current state: (4,8)
Heuristic: 2

Legal neighbours:
UP    -> h = 3
LEFT  -> h = 3
```

Strict hill climbing says:

```text
STOP
```

Not because the goal is unreachable.

Not because the state has no neighbours.

Because every legal move looks worse than the current one.

That creates the central problem for Week 5:

> **What if reaching a better solution requires us to leave the local best behind?**

The formal CT319 material calls the methods in this family **local search**, or sometimes **trajectory methods**. They keep working from a current solution, examine nearby alternatives, and decide where to move next.

This week we use four ideas to understand how local search can escape the limitations of strict hill climbing.

* [**Getting stuck**](#wk-05-01-getting-stuck--local-best-is-not-global-best) — why “no better neighbour” does not mean “no better solution”.
* [**Try somewhere else**](#wk-05-02-try-somewhere-else--does-the-starting-point-decide-where-we-finish) — why different starting points can lead to different answers.
* [**Change what nearby means**](#wk-05-03-change-what-nearby-means--variable-neighbourhood-search) — how a larger neighbourhood can expose improvements that a smaller one cannot see.
* [**Sometimes go the wrong way**](#wk-05-04-sometimes-go-the-wrong-way--simulated-annealing) — why accepting a worse move can be useful rather than irrational.

**`WEEK 05 QUESTION`**

> **What if the best route to a better solution begins by getting worse?**

## Three ideas for Week 5

Three ideas carry the page:

* **`LOCAL`** — local search judges candidates using the neighbourhood around the current solution
* **`NEIGHBOURHOOD`** — what counts as “nearby” is something we define, and that choice changes the search
* **`ESCAPE`** — escaping a local optimum usually means changing where we start, what we inspect, or what moves we are willing to accept

The week begins exactly where Week 4 stopped.

---

## [WK-05-01] Getting stuck — Local best is not global best

Strict hill climbing has a simple rule:

> move only to a better neighbour

That rule is fast and easy to understand.

It also creates a very specific failure mode.

Suppose the current solution is better than every solution immediately around it.

Strict hill climbing stops.

But that tells us only something about the **local neighbourhood**.

It tells us nothing about the entire search space.

### Local best versus global best

A **local optimum** is a solution that is better than the candidates immediately around it.

A **global optimum** is the best solution in the complete search space.

Those are not the same claim.

```mermaid
flowchart LR
    S["Start"] --> L["Local optimum"]
    L -. "better solutions exist elsewhere" .-> G["Global optimum"]
```

<sub><em>Figure 1. A local optimum can be the best solution in one neighbourhood while a better solution exists elsewhere in the search space. Diagram created for this Wiki; no external image licence is used.</em></sub>

The key sentence for this week is:

> **“No better neighbour exists” is not the same statement as “no better solution exists.”**

### Return to the Week 4 maze

At `(4,8)`:

```text
current h = 2
```

The two legal neighbours both have:

```text
h = 3
```

So under our rule:

```text
smaller h = better
```

the current state is a **local minimum of the heuristic function**.

Strict hill climbing refuses to leave it.

Yet a route to the goal still exists.

The goal has:

```text
h = 0
```

but getting there requires temporarily moving from:

```text
h = 2
```

to:

```text
h = 3
```

The failure is therefore not that the search space contains no better state.

The failure is that the algorithm cannot reach the better region while obeying its current rule.

> [!IMPORTANT]
> **Local search gets stuck because its decisions are local.**
>
> It can only act on the candidates it is willing to inspect and accept.

### A landscape makes the problem visible

It is useful to imagine candidate solutions as points on a landscape.

```text
quality
  ^
  |
  |                           GLOBAL
  |                             /\
  |            LOCAL           /  \
  |             /\            /    \
  |        ____/  \__________/      \____
  |
  +--------------------------------------> candidate solution
```

A strict hill climber moves uphill while an uphill move exists.

Once it reaches the first peak, it stops.

From that position every immediate move looks worse.

The algorithm cannot “see” that a larger peak exists further away because reaching it requires first moving down.

### But what counts as local?

This question matters more than it first appears.

In the maze, a neighbour is one legal move away.

For knapsack, the formal CT319 notes use a binary representation such as:

```text
A B C D E
0 0 1 0 1
```

where each bit tells us whether an item is selected.

A simple neighbourhood can be defined as:

> **all candidates produced by changing one bit**

From:

```text
0 0 1 0 1
```

one neighbour might be:

```text
0 1 1 0 1
```

Another might be:

```text
0 0 1 0 0
```

The neighbourhood is not something nature gives us.

We chose it.

That means the sentence:

> this candidate is locally optimal

really means:

> this candidate is locally optimal **under this neighbourhood definition**

Change the neighbourhood and the conclusion may change.

### Local optimum depends on the lens

Suppose no one-bit change improves a knapsack solution.

Strict hill climbing stops.

But perhaps changing two bits at the same time reveals a better solution.

Then the candidate was locally optimal only with respect to the one-bit neighbourhood.

This gives us a more precise view of hill-climbing failure:

```text
current solution
+
neighbourhood definition
+
evaluation function
+
acceptance rule
```

together determine what the algorithm can see and where it can move.

A failure is therefore not always repaired by changing the evaluation function.

Sometimes the search needs a different neighbourhood.

Sometimes it needs a different starting point.

Sometimes it needs a different rule for accepting moves.

Those are the three repair ideas used in the formal Lecture 4 material.

### Why this matters this week

Week 4 showed us a heuristic-guided method getting trapped.

Week 5 asks why.

The answer is not simply:

> hill climbing is bad

The deeper answer is:

> **a local method can only make decisions using the local possibilities and acceptance rules we give it**

That gives us three possible escape routes.

The first is the simplest.

What if we start somewhere else?

---

## [WK-05-02] Try somewhere else — Does the starting point decide where we finish?

The formal CT319 notes give one immediate response to hill climbing's local-optimum problem:

> **run hill climbing several times from different initial solutions**

Why might that help?

Because the starting point determines which part of the search landscape the algorithm encounters first.

### Same algorithm, different start

Imagine two hills.

```text
quality
  ^
  |
  |       LOCAL                           GLOBAL
  |        /\                               /\
  |       /  \                             /  \
  |  X___/    \___________________________/    \__
  |
  +------------------------------------------------> candidate solution
```

Starting near the first hill makes strict hill climbing climb towards the local optimum.

Now move the starting point.

```text
quality
  ^
  |
  |       LOCAL                           GLOBAL
  |        /\                               /\
  |       /  \                 X__________/  \
  |  ____/    \_______________/               \__
  |
  +------------------------------------------------> candidate solution
```

The algorithm has not changed.

The evaluation has not changed.

The neighbourhood has not changed.

Only the starting solution changed.

The endpoint can therefore change too.

```mermaid
flowchart TB
    A["Same local-search rule"] --> B["Start A"]
    A --> C["Start B"]
    B --> D["Local optimum 1"]
    C --> E["Local optimum 2"]
```

<sub><em>Figure 2. The same deterministic local-search rule can reach different local optima when it begins from different initial solutions. Diagram created for this Wiki; no external image licence is used.</em></sub>

### One run gives local evidence

A single hill-climbing run tells us:

> this is where the algorithm ends from this starting point

That is much weaker than:

> this is the best solution in the entire search space

Multiple starts give us evidence from more than one region.

Conceptually:

```text
start 1 -> local optimum A
start 2 -> local optimum B
start 3 -> local optimum A
start 4 -> better optimum C
```

Then we can keep the best result seen across the runs.

### Why not try every starting point?

Because that destroys the reason we used local search in the first place.

If the search space contains millions or billions of possible starting solutions, exhaustively restarting from all of them is simply another expensive search.

So again there is a trade-off:

> **more starts increase coverage, but also increase computation**

Local search does not remove search cost.

It lets us decide where to spend it.

### Random does not mean careless

In optimisation problems, initial candidates are often generated randomly.

That does not mean the algorithm itself becomes “random nonsense”.

The randomness is used to sample different regions of the search space.

Each individual hill-climbing run can still follow a completely deterministic improvement rule.

The randomness changes:

```text
where we begin
```

not necessarily:

```text
how we climb
```

This is a useful general pattern in AI and optimisation.

Randomness can be a mechanism for **exploration**.

### A small classroom experiment

Imagine a landscape with several peaks.

Choose five starting points.

Run strict hill climbing from each.

Record:

```text
start
final solution
final score
number of moves
```

Then ask:

> Did the same algorithm always return the same answer?

If not, the starting point is part of the experiment.

The result of a local-search method should never be discussed without considering how the initial solution was chosen.

### Why this matters this week

Changing the starting point is one way to avoid trusting a single local optimum too much.

But each run still uses the same neighbourhood.

If the better solution lies just beyond what our neighbourhood can see, restarting may still waste time.

The next idea changes something more fundamental:

> **what counts as nearby?**

---

## [WK-05-03] Change what “nearby” means — Variable neighbourhood search

The formal CT319 Local Search lecture returns to knapsack for this idea.

Previously, a small neighbourhood was defined by changing one item at a time.

With five items:

```text
A B C D E
```

starting from:

```text
0 0 0 0 0
```

the one-bit neighbourhood contains five candidates:

```text
1 0 0 0 0
0 1 0 0 0
0 0 1 0 0
0 0 0 1 0
0 0 0 0 1
```

Five possible one-item changes.

### Make a bigger move

Now change two bits at a time.

Examples include:

```text
1 1 0 0 0
1 0 1 0 0
1 0 0 1 0
1 0 0 0 1
0 1 1 0 0
0 1 0 1 0
...
```

For five items there are:

```text
10
```

different two-item combinations.

So the larger neighbourhood exposes more candidate solutions.

The formal notes use exactly this comparison:

```text
small neighbourhood
change 1 item
-> 5 candidates

large neighbourhood
change 2 items
-> 10 candidates
```

The larger neighbourhood costs more to inspect.

But it may reveal an improvement that no single-bit move can reach.

### The better solution may not be one move away

Suppose the current solution is:

```text
0 1 1 1 1
```

and every one-bit change is worse.

Strict hill climbing using the one-bit neighbourhood says:

```text
STOP
```

But suppose this two-bit change is better:

```text
0 1 1 1 1
      ↓   ↓
1 1 0 1 1
```

The better candidate was always in the search space.

The algorithm simply did not classify it as a neighbour.

That gives us the central idea:

> **Sometimes the escape is not to accept a worse nearby solution. It is to change what “nearby” means.**

### Small versus large neighbourhoods

A small neighbourhood has an obvious advantage:

- fewer candidates to evaluate
- cheaper iteration
- simpler search

But it also has an obvious weakness:

- fewer ways to escape a local optimum

A large neighbourhood reverses the trade-off:

- more candidates
- more expensive iteration
- more chances to expose a useful move

```mermaid
flowchart LR
    C["Current solution"] --> S["Small neighbourhood<br/>few candidates"]
    C --> L["Large neighbourhood<br/>more candidates"]
    S -->|"cheap"| A["May miss improvements"]
    L -->|"expensive"| B["May reveal new improvements"]
```

<sub><em>Figure 3. Enlarging the neighbourhood increases the number of candidate solutions examined. This costs more computation but can reveal improvements invisible to a smaller neighbourhood. Diagram created for this Wiki; no external image licence is used.</em></sub>

### Variable Neighbourhood Search

The formal notes introduce **Variable Neighbourhood Search (VNS)** as an adaptation of hill climbing.

The core idea is simple:

1. search the small neighbourhood
2. if a better solution exists, move there
3. continue using the small neighbourhood
4. if the small neighbourhood gives no improvement, inspect a larger neighbourhood
5. if the larger neighbourhood finds an improvement, move there
6. return to the small neighbourhood

In pseudocode:

```python
current = initial_solution

while True:
    better = best_improvement(current, neighbourhood="small")

    if better is not None:
        current = better
        continue

    better = best_improvement(current, neighbourhood="large")

    if better is not None:
        current = better
        continue

    break
```

This is deliberately simplified to match the CT319 idea.

The important change is not the Python.

It is the search behaviour:

```text
small move first
        ↓
no improvement?
        ↓
try a larger move
```

### Why return to the small neighbourhood?

Suppose the large neighbourhood lets us escape into a new region.

Once we arrive there, small changes may again be useful and cheap.

So VNS does not simply say:

> always use the biggest neighbourhood possible

It says:

> **change neighbourhood when the current one stops being useful**

That is a more economical strategy.

### A neighbourhood is a design decision

This also returns us to Week 2.

Representation determines what a candidate solution looks like.

Neighbourhood determines what a nearby candidate looks like.

Evaluation determines which candidates are better.

These decisions are connected.

For a different representation, the one-bit/two-bit idea may make no sense at all.

In a route problem, a neighbourhood could mean changing part of a route.

In scheduling, it might mean swapping two jobs.

In a game, it might mean all legal moves from the current board.

> [!NOTE]
> **“Neighbourhood” is a computational definition, not a universal physical idea.**
>
> The algorithm can only inspect the moves our representation and neighbourhood operator make available.

### Why this matters this week

VNS escapes some local optima by changing what the algorithm is allowed to inspect.

But there is another possibility.

What if the right escape is already in the small neighbourhood — and it simply looks worse right now?

That takes us back to `(4,8)` in the maze.

There are legal exits.

Strict hill climbing just refuses them.

What happens if we sometimes say yes?

---

## [WK-05-04] Sometimes go the wrong way — Simulated annealing

At `(4,8)` in the maze:

```text
current h = 2
```

and both legal exits have:

```text
h = 3
```

Strict hill climbing says:

```text
worse -> reject
```

That is exactly why it remains trapped.

Simulated annealing changes the rule.

```text
better move
-> accept

worse move
-> maybe accept
```

The crucial word is:

> **maybe**

### Why accept a worse move?

Because local improvement and global improvement are not the same thing.

A temporary decrease in quality may be the only route out of a local optimum.

In our maze:

```text
(4,8) h=2
   ↓ worse
(4,7) h=3
```

looks like a step backwards.

But from `(4,7)` the agent can choose the other branch:

```text
(5,7) h=2
(6,7) h=1
(6,8) h=0
```

So the worse move can reopen access to the goal.

```mermaid
flowchart LR
    L["Local trap<br/>h = 2"] -->|"accept worse move"| W["h = 3"]
    W --> B["better region"]
    B --> G["goal<br/>h = 0"]
```

<sub><em>Figure 4. A temporary worsening can allow local search to leave a trap and enter a region containing better solutions. Diagram created for this Wiki; no external image licence is used.</em></sub>

### But accepting every worse move would be pointless

Suppose the algorithm accepts every candidate regardless of quality.

Then the heuristic stops guiding the search.

The method can wander.

So simulated annealing uses **controlled willingness** to accept worse moves.

Early in the search it is more adventurous.

Later it becomes increasingly conservative.

This behaviour is controlled by a value called **temperature**.

### Temperature as search behaviour

At high temperature:

> the search is more willing to accept a worse solution

At low temperature:

> the search is less willing to accept a worse solution

As the temperature falls:

```text
high T
more exploration
more willingness to move downhill

        ↓

medium T
some risk remains

        ↓

low T
mostly accepts improvements
behaves more greedily
```

The formal CT319 notes motivate this using the physical process of slowly cooling metal.

At the beginning, substantial decreases in quality can be tolerated.

Over time, the acceptable decrease becomes smaller.

Near the end, almost no decrease is accepted.

### The probability rule

A common form of the rule is:

```text
P(accept worse move) = exp(-Δ / T)
```

where:

- `Δ` is how much worse the candidate is
- `T` is the current temperature

For a minimisation problem such as our maze heuristic:

```text
Δ = h(candidate) - h(current)
```

A worse move gives:

```text
Δ > 0
```

You do not need to memorise the exponential expression to understand the behaviour.

The important relationships are:

```text
small penalty
-> easier to accept

large penalty
-> harder to accept

high temperature
-> easier to accept

low temperature
-> harder to accept
```

### One probability, four situations

Suppose two worse moves are available.

Move A is only slightly worse.

Move B is much worse.

At high temperature, both may occasionally be accepted.

At low temperature, B becomes very unlikely and A may still occasionally pass.

This creates a search that gradually changes character:

```text
early
explore widely

late
settle down
```

That is where the word **annealing** becomes computationally useful.

### Randomness is doing a specific job

Simulated annealing uses randomness.

But again, random does not mean uncontrolled.

The random draw decides whether a worse move is accepted under a probability determined by:

```text
how bad the move is
+
current temperature
```

So the method mixes:

```text
evaluation
+
controlled randomness
```

The randomness exists to make escape possible.

### Can simulated annealing still fail?

Yes.

It can cool too quickly.

It can spend too long in poor regions.

It can accept an unhelpful sequence of moves.

It can finish without reaching the global optimum.

The important claim is not:

> simulated annealing always solves local-search problems

The important claim is:

> **allowing occasional worse moves gives the search a mechanism strict hill climbing does not have**

That mechanism can help it escape local optima.

### The cooling schedule matters

The sequence of temperature values is called the **cooling schedule**.

Conceptually:

```text
T0 > T1 > T2 > ... > 0
```

Cool very quickly:

> the search becomes greedy early and may still get trapped

Cool slowly:

> the search explores longer, but costs more computation

Again we find a familiar CT319 pattern:

> better search behaviour usually comes with a cost

There is no single cooling schedule that is automatically best for every problem.

### Local search as a family

The formal lecture closes by grouping these methods under **local search**, sometimes also called **trajectory methods**.

They share a broad pattern:

```text
start with one current solution
        ↓
inspect nearby alternatives
        ↓
decide whether to move
        ↓
repeat
```

The variations change how that movement works.

**Strict hill climbing**

```text
better neighbour?
yes -> move
no  -> stop
```

**Multiple starts**

```text
repeat the search from different initial solutions
```

**Variable Neighbourhood Search**

```text
small neighbourhood fails?
try a larger neighbourhood
```

**Simulated annealing**

```text
worse move?
maybe accept it
```

They are different answers to the same basic problem:

> **How much freedom should a local search have when immediate improvement is not enough?**

### Why this matters this week

Week 5 began with a local-search algorithm trapped by its own strictness.

We now have three ways to change that behaviour:

**`LOCAL`**  
reminds us that local search sees only the region around the current candidate

**`NEIGHBOURHOOD`**  
reminds us that “nearby” is a design choice and can be changed

**`ESCAPE`**  
reminds us that leaving a local optimum may require a different start, a different neighbourhood, or a temporarily worse move

The algorithms differ.

The problem they are trying to solve is the same.

---

## Before Week 6

Everything we have done so far keeps one **current solution** at the centre of the search.

Hill climbing:

```text
one current solution
```

Variable Neighbourhood Search:

```text
one current solution
different neighbourhood sizes
```

Simulated annealing:

```text
one current solution
more flexible acceptance
```

Even multiple-start hill climbing normally runs one trajectory at a time.

So there is another obvious question:

> **What if we searched with many candidate solutions at the same time?**

That changes the structure of the search completely.

Instead of one trajectory:

```text
solution -> solution -> solution -> solution
```

we can maintain a **population**.

That is where Week 6 begins.

---

## Quick revision

If you can answer these without reopening the page, you have the core of Week 5.

1. **[WK-05-01]** Why does “no better neighbour exists” not prove that the current solution is globally optimal?
2. How can changing the neighbourhood definition change whether a candidate appears locally optimal?
3. **[WK-05-02]** Why can the same hill-climbing rule return different results from different starting solutions?
4. What is the computational cost of using more restarts?
5. **[WK-05-03]** Why can a larger neighbourhood escape a local optimum that a smaller neighbourhood cannot?
6. What trade-off does Variable Neighbourhood Search make when it inspects larger neighbourhoods?
7. **[WK-05-04]** Why can accepting a worse move help a local-search method?
8. In simulated annealing, how do the size of the penalty and the temperature affect the chance of accepting a worse move?

---

## Sources and licensing notes

### CT319 source material

The Week 5 progression follows the existing CT319 *Lecture 4: Local Search* material on Canvas.

The formal lecture:

- reviews hill climbing and its tendency to become stuck in local optima
- proposes running hill climbing from multiple initial solutions
- introduces larger neighbourhoods as an escape mechanism
- compares one-item and two-item knapsack neighbourhoods
- introduces Variable Neighbourhood Search
- introduces accepting worse solutions through Simulated Annealing
- explains the cooling idea using the metal-annealing analogy
- groups these approaches as local-search or trajectory methods

The Wiki develops those ideas through the same conceptual thread used in Weeks 2–4 rather than reproducing every slide.

### Wiki highlights

The live Wiki concentrates on:

- local versus global quality
- the effect of the starting solution
- neighbourhood size as a design decision
- Variable Neighbourhood Search
- accepting worse moves
- temperature and controlled exploration in Simulated Annealing
- the transition from single-solution trajectory methods to population-based search

The formal Canvas slides remain the broader lecture reference.

### Examples

The knapsack neighbourhood examples follow the representation used in the formal CT319 material:

```text
A B C D E
0/1 selection
```

The Wiki uses these examples to show why a larger neighbourhood creates more candidate solutions.

The maze example reuses the same CT319 problem from Weeks 2–4:

```text
START = (0,0)
GOAL  = (6,8)
```

The Week 4 hill-climbing trap at `(4,8)` is reused to explain why temporarily accepting a worse move can be useful.

### Figures

Figures 1–4 were **created for this Wiki** and use no external image licence.

No external images, videos or papers are required for this starting version.

### Classroom artefact

The Week 5 live demonstration should continue the same CT319 Search Lab used in previous weeks.

The key classroom behaviours are:

- demonstrate the Week 4 hill-climbing trap
- change starting points on a simple landscape
- compare small and large neighbourhoods
- allow a controlled worse move
- show how decreasing temperature changes simulated-annealing behaviour

The artefact should remain a teaching visualisation rather than a production optimiser.

---

<sub>[← Home](Home) · [↑ Back to top](#week-05-local-search-and-getting-stuck)</sub>
