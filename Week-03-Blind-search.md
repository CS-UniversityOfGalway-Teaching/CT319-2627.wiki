# [WEEK 03] Blind search

## If the machine has no clue which direction is better, what should it try first?

Week 2 ended with a program that could describe a problem perfectly well.

Give it a maze state and it could tell us:

```text
Current state: (2, 3)

Legal next states:
  UP    -> (1, 3)
  LEFT  -> (2, 2)
  RIGHT -> (2, 4)
```

It knew the state, the goal, the legal actions and the transitions.

Then it stopped.

A human still had to choose:

```python
choice = input("\nMove: ")
```

Week 3 removes that human decision.

The problem is no longer **what moves are possible?**

It is:

**`WEEK 03 QUESTION`**

> **If the machine has no clue which direction is better, what should it try first?**

We work through four things.

* We begin with the [**frontier**](#wk-03-01-the-frontier--what-does-next-actually-mean). Once a problem branches, the machine needs somewhere to keep possibilities it has discovered but not explored. A search strategy is, at heart, a rule for deciding which of those possibilities gets attention next.

* We then use [**breadth-first search**](#wk-03-02-breadth-first-search--what-if-we-explore-everything-nearby-first), which refuses to go deeper while shallower possibilities remain. Its behaviour gives us a natural reason for the FIFO queue, rather than asking us to memorise one.

* [**Depth-first search**](#wk-03-03-depth-first-search--what-if-we-commit-to-one-possibility) makes the opposite commitment: follow one branch as far as possible, then backtrack. The LIFO stack, smaller frontier, repeated states and successor order all follow from that decision.

* Finally we [**run both strategies on the same Week 2 maze**](#wk-03-04-same-maze-different-rule--what-did-the-strategy-change). Holding the problem fixed lets us see what changed because of the strategy: how much was explored, how much had to be remembered, and what kind of path was returned.

## Three ideas for Week 3

Three ideas carry the page:

* **`FRONTIER`** — states we have discovered but have not yet explored
* **`STRATEGY`** — the rule that decides which frontier entry is expanded next
* **`TRADE-OFF`** — what that rule buys us, and what it costs

- The maze does not change this week.
- The start does not change.
- The goal does not change.
- `neighbours(state)` does not change.

Only the rule for handling unexplored possibilities changes.

That is why the comparison is useful.

---

## [WK-03-01] The frontier — What does “next” actually mean?

Return to the Week 2 program.

At a state such as `(2,3)`, `neighbours(state)` may produce several legal possibilities:

```text
UP    -> (1,3)
LEFT  -> (2,2)
RIGHT -> (2,4)
```

A human playing the maze can simply pick one.

A search algorithm cannot say:

> “Right feels promising.”

Nothing in the problem representation contains that judgement.

So instead of committing immediately to one move, a search algorithm can keep the possibilities it has discovered and decide systematically which one to examine next.

That collection is the **frontier**.

### Generated is not the same as explored

This distinction is small and essential.

Suppose we begin at `S`:

```mermaid
graph TD
    S((S)) --> A((A))
    S --> B((B))
    S --> C((C))
```

<sub><em>Figure 1. Expanding the start state generates three new possibilities. Diagram created for this Wiki; no external image licence is used.</em></sub>

Once `S` has been expanded:

```text
EXPLORED
S

FRONTIER
A, B, C
```

We **know that A, B and C exist**.

But we have not yet expanded any of them.

That is what the frontier means:

> **generated, but not yet expanded**

The distinction matters because a large search can know about thousands of possibilities while actively examining only one of them.

### What does “expand” mean?

To **expand** a state means:

1. select it for attention
2. ask the problem for its legal successors
3. add appropriate new possibilities to the frontier

In our Week 2 maze, the second step already exists:

```python
neighbours(state)
```

So Week 3 does not need a new problem definition.

It needs a rule for choosing which frontier state will be passed to `neighbours()` next.

```mermaid
flowchart LR
    F["FRONTIER<br/>discovered, not expanded"] --> P["Choose one"]
    P --> E["EXPAND<br/>call neighbours(state)"]
    E --> N["Generate legal successors"]
    N --> F
```

<sub><em>Figure 2. The basic search loop. The search strategy lives in the choice of which frontier entry is removed next. Diagram created for this Wiki; no external image licence is used.</em></sub>

### Return to the Week 2 maze

The small tree makes the frontier easy to name, but this is the problem we are actually searching:

![The CT319 Week 2 maze](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-02/maze-grid.svg)

<sub><em>Figure 3. The recurring CT319 maze: seven rows, nine columns, start at (0,0) and goal at (6,8). Week 3 keeps this problem definition unchanged and adds a frontier policy. Diagram created for this Wiki; no external image licence is used.</em></sub>

When the search expands `(2,3)`, it still calls the same `neighbours((2,3))` from Week 2. The three legal results are generated and placed on the frontier; the strategy decides which waiting state will later be removed.

### Why a state alone is sometimes not enough

The maze state itself is still only `(row, column)`.

That was enough in Week 2 to decide which actions are legal.

But once we search, we may need to remember more than the problem state.

Suppose the goal is eventually reached at `(6, 8)`.

Knowing that coordinate tells us **where** we finished.

It does not tell us **how we got there**.

A search record therefore often needs a **state**, **parent**, **action** and **depth**. One record might say that state `(2,3)` was reached from parent `(2,2)` by moving `RIGHT`, at depth `5`.

This is commonly called a **search node**.

> [!NOTE]
> **State and search node are not the same thing.**
>
> The **state** belongs to the problem.
>
> The **search node** is bookkeeping used by the search process.

The distinction becomes obvious when the same state can be reached along more than one path. The maze position may be identical, while the route used to reach it is different.

For this page, it is enough to know that a search record can remember which earlier state generated it. We will implement that parent bookkeeping in [Highlight 4](#reconstruct-the-solution), beside the code that uses it to reconstruct the final path. It does not change what a maze state is.

### The second collection: reached states

There is another problem waiting for us.

A maze contains cycles. If the agent can move from `A` to `B`, it can often move from `B` back to `A`. Without remembering anything, a search can keep rediscovering the sequence `A → B → A → B ...`.

So alongside the frontier, graph search normally records states that have already been reached.

```python
reached = {START}
```

When a neighbour is generated:

```python
if next_state not in reached:
    reached.add(next_state)
    ...
```

The distinction is that the **frontier** contains reached states still waiting to be expanded, while **reached** contains every state discovered so far.

- Everything on the frontier is reached.
- Not every reached state is still on the frontier, because some have already been expanded.

### Tree search and graph search

This gives us two ways of thinking about search.

- **Tree search** follows paths as if every newly generated path were a new branch, even when two branches lead to the same underlying state.
- **Graph search** notices that the state has already been reached and avoids needlessly expanding it again.

Our maze is a graph.

So the Week 3 implementation uses reached-state checking.

This is not an optimisation added for cleverness.

It prevents the algorithm from repeatedly solving the same subproblem.

### What makes the search “blind”?

The formal CT319 material divides search strategies into two broad families.

An **uninformed**, or **blind**, search strategy has no problem-specific information telling it that one non-goal state looks more promising than another.

For our maze, blind search knows `START`, `GOAL`, `WALLS`, `MOVES`, `neighbours(state)` and `is_goal(state)`. It does **not** know that one state looks closer to the goal or that one corridor seems more promising.

The strategy is therefore forced to organise the frontier using a rule that does not estimate progress towards the goal.

Two very simple rules produce very different behaviour.

---

### Why this matters this week

Week 2 gave us a state space.

The frontier turns that static structure into a process.

At any moment the machine has states already expanded and states discovered but still waiting.

The central Week 3 decision is therefore precise:

> **Which waiting state should be expanded next?**

Breadth-first search gives us one answer.

---

## [WK-03-02] Breadth-first search — What if we explore everything nearby first?

Breadth-first search makes one simple commitment:

> **Do not explore a deeper state while a shallower state is still waiting.**

Start from the root:

```mermaid
graph TD
    S((S)) --> A((A))
    S --> B((B))
    S --> C((C))

    A --> D((D))
    A --> E((E))

    B --> F((F))
    B --> G((G))

    C --> H((H))
```

<sub><em>Figure 4. A small search tree used to expose breadth-first behaviour. Diagram created for this Wiki; no external image licence is used.</em></sub>

Breadth-first search expands by depth:

```text
depth 0
S

depth 1
A B C

depth 2
D E F G H
```

With left-to-right successor order, the expansion sequence is `S, A, B, C, D, E, F, G, H`.

The important thing is not the letters. It is the shape: **wide first, deep later**.

### Watch the frontier, not the final order

Start:

```text
FRONTIER
[S]
```

Expand `S`, generating `A`, `B`, `C`:

```text
FRONTIER
[A, B, C]
```

Expand `A`, generating `D`, `E`:

```text
FRONTIER
[B, C, D, E]
```

Notice what did **not** happen.

`D` and `E` are children of the state we just expanded, but they do not jump ahead of `B` and `C`.

The older shallow possibilities keep their turn.

That behaviour is exactly what a **FIFO queue** provides.

### FIFO is the mechanism, not the definition

FIFO means **First In, First Out**.

The item that has been waiting longest leaves first.

```text
front                          back
  ↓                              ↓

[B] [C] [D] [E]
```

Remove `B` from the front and add newly generated states at the back.

That is why BFS spreads through the search space in layers.

> [!IMPORTANT]
> **BFS does not go level by level because somebody drew the tree that way.**
>
> It goes level by level because the frontier behaves as a FIFO queue.

The data structure explains the visible behaviour.

### The Week 2 maze under BFS

Nothing about the maze needs to change. We still have `START = (0,0)`, `GOAL = (6,8)` and the same `neighbours(state)`. The new part is the frontier:

```python
from collections import deque

frontier = deque([START])
state = frontier.popleft()
frontier.append(next_state)
```

`popleft()` removes the **oldest** waiting state, and newly discovered states go to the back. That one policy creates breadth-first behaviour.

### The search wave

On a maze, BFS is easiest to understand visually.

Imagine writing on every open cell the number of moves required to first reach it. BFS naturally discovers distance 0, then distance 1, then distance 2, and so on.

The explored region therefore looks like a wave spreading outward from the start.

It does not know where the goal is.

It is simply refusing to skip a shallower possibility in favour of a deeper one.

```mermaid
flowchart LR
    D0["Depth 0"] --> D1["Depth 1"]
    D1 --> D2["Depth 2"]
    D2 --> D3["Depth 3"]
    D3 --> MORE["..."]
```

<sub><em>Figure 5. Breadth-first search exhausts one depth before moving to the next. Diagram created for this Wiki; no external image licence is used.</em></sub>

The same pattern is visible on the real maze. After 18 expansions, the explored states have spread through several available corridors while three states at the edge of that wave remain on the frontier.

![Breadth-first search part-way through the CT319 maze](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-03/bfs-search-wave.png)

<sub><em>Figure 6. BFS after 18 expansions in the CT319 Search Lab. Grey cells have been explored, purple cells are waiting on the frontier, and the amber cell is the state just expanded. Screenshot created from the CT319 Search Lab for this Wiki; no external image licence is used.</em></sub>

### Why breadth can give us a guarantee

Suppose every move in the maze costs exactly one step.

A goal five moves away cannot be reached before BFS has dealt with every reachable state at depths 0, 1, 2, 3 and 4.

When BFS first reaches a goal at depth `5`, there cannot be an undiscovered goal at depth `3`.

If one existed, BFS would already have reached that level.

So with equal step costs:

> **BFS finds a solution using the fewest actions.**

For our maze, one legal move has one unit of cost, so “fewest actions” and “shortest path in number of grid moves” mean the same thing.

### Fewest actions is not automatically cheapest

Now change the problem. Suppose one route takes two actions costing 10 each, while another takes three actions costing 1 each.

BFS prefers the two-action route because it is shallower. It does not understand that a total cost of `20` is worse than `3`.

So the precise claim is:

> **BFS is optimal for minimum depth when action costs are equal.**

Not:

> BFS always finds the cheapest route.

The formal lecture material introduces **path cost** as part of a search problem. This distinction is why that concept matters.

> [!NOTE]
> **About the weighted graph in the formal notes**
>
> Standard BFS orders states by depth, not accumulated edge weight. Its minimum-path guarantee here assumes equal action costs. Finding the least-cost path when edge costs differ requires a cost-aware search strategy.

### Completeness

Another useful guarantee is **completeness**.

For a search space with finite branching and a reachable solution at finite depth, BFS will eventually reach the solution.

Why?

Because it cannot disappear forever down one branch.

Every shallow frontier state eventually gets its turn.

So in the kind of finite maze we are using:

> if a route exists, BFS will find one.

### What BFS pays for those guarantees

The problem is memory.

Suppose each expanded state produced roughly three genuinely new states.

The number of states at successive depths could grow roughly like:

```text
depth 0        1
depth 1        3
depth 2        9
depth 3       27
depth 4       81
depth 5      243
```

BFS may have to keep a large fraction of one level waiting while it finishes the previous one.

The frontier can therefore become enormous even when the final solution path is short.

This is its characteristic trade-off: systematic shallow exploration and a strong minimum-depth guarantee, at the price of a potentially large memory requirement.

### Search cost and solution cost

The formal CT319 lecture distinguishes two costs.

- **Search cost** asks how much work was required to find a solution. We can measure this with quantities such as **states expanded** and **maximum frontier size**.
- **Solution cost** asks how expensive the returned solution is. In our equal-cost maze, a simple measure is the **number of moves in the final path**.

These are not the same quantity.

BFS may explore many states to guarantee a short path.

The algorithm can therefore have a **high search cost** while returning a **low solution cost**.

That distinction becomes useful when we compare BFS with DFS.

---

### Why this matters this week

BFS gives the machine a mechanical answer to “what next?”:

> **expand the shallowest waiting possibility**

A FIFO queue is simply how we enforce that answer.

The reward is systematic exploration and, with equal action costs, a minimum-move solution.

The cost is that the frontier can become large.

Depth-first search makes almost the opposite bargain.

---

## [WK-03-03] Depth-first search — What if we commit to one possibility?

Depth-first search makes a different commitment:

> **Once you start down a branch, keep going until you cannot continue, then come back.**

Using the same small tree:

```mermaid
graph TD
    S((S)) --> A((A))
    S --> B((B))
    S --> C((C))

    A --> D((D))
    A --> E((E))

    B --> F((F))
    B --> G((G))

    C --> H((H))
```

<sub><em>Figure 7. The same search tree as Figure 4. Keeping the problem fixed lets us see what changes when only the frontier rule changes. Diagram created for this Wiki; no external image licence is used.</em></sub>

One possible depth-first expansion order is `S, A, D, E, B, F, G, C, H`.

The precise letters depend on successor order. The shape does not: **deep first, backtrack later**.

### Why a stack gives us depth

Suppose we discover `A, B, C` and then continue from `A`. When `A` generates `D, E`, DFS wants those new deeper possibilities considered before returning to the older siblings `B` and `C`.

That is **LIFO — Last In, First Out —** behaviour.

The most recently added possibility is the next one removed.

A stack naturally provides it.

In Python, an ordinary list can act as a stack:

```python
frontier = [START]

state = frontier.pop()
frontier.append(next_state)
```

The last one pushed is the first one popped.

### Backtracking is not a separate intelligence

DFS often looks as if it is saying:

> “That route failed. I should go back.”

But there is no special reasoning step called *realise this was a mistake*.

The stack already contains the unfinished alternatives. At a dead end, no new successors are pushed. The next `pop()` therefore exposes an earlier waiting alternative.

```mermaid
flowchart TB
    S["S"] --> A["A"]
    A --> D["D"]
    D --> DEAD["dead end"]
    A --> E["E"]
    S --> B["B"]

    DEAD -. "stack exposes earlier alternative" .-> E
```

<sub><em>Figure 8. DFS backtracking emerges from the stored alternatives on the stack. It does not require a separate judgement that the branch was a mistake. Diagram created for this Wiki; no external image licence is used.</em></sub>

On the real maze, DFS produces a narrow, order-sensitive trail. After 18 expansions with the Week 2 successor order, its frontier contains several earlier alternatives while the current branch has reached the top-right corridor.

![Depth-first search part-way through the CT319 maze](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-03/dfs-search-path.png)

<sub><em>Figure 9. DFS after 18 expansions in the CT319 Search Lab. The explored trail is much narrower than the BFS wave, and the frontier retains alternatives for later backtracking. Screenshot created from the CT319 Search Lab for this Wiki; no external image licence is used.</em></sub>

This is why DFS is so natural for:

- maze exploration
- puzzle search
- backtracking problems
- recursive tree processing

### DFS does not know that the branch is good

Suppose the goal is shallow on the right:

```mermaid
graph TD
    S((S)) --> A((A))
    S --> G((Goal))
    A --> B((B))
    B --> C((C))
    C --> D((D))
    D --> E((E))
```

<sub><em>Figure 10. A shallow goal can be ignored while DFS follows a deeper branch, depending on successor ordering. Diagram created for this Wiki; no external image licence is used.</em></sub>

If DFS chooses `A` first, it may explore `A → B → C → D → E` before returning to the goal sitting one move from the start.

Nothing has gone wrong.

DFS is doing exactly what its frontier rule says.

That is the important point:

> **deep does not mean promising**

The algorithm has no information saying that deeper is better.

It simply prefers recency.

### Why DFS can use much less frontier memory

BFS may keep a wide layer of alternatives waiting simultaneously. DFS usually has a much smaller **frontier** because it follows one branch while retaining only the alternatives needed for later backtracking.

That does not mean our graph-search DFS stores only the current path. Its global `reached` set also consumes memory, as does the parent information used to recover a solution. The classic DFS memory advantage concerns frontier and path storage compared with BFS's potentially very wide frontier.

This makes DFS attractive when:

- memory is limited
- solutions may be deep
- a suitable branch may be found early
- returning a minimum-depth solution is not required

The formal CT319 material emphasises this memory advantage.

### The danger of cycles

Now move from a tree back to a graph.

```mermaid
graph LR
    A((A)) --> B((B))
    B --> C((C))
    C --> A
    C --> G((Goal))
```

<sub><em>Figure 11. A cycle creates repeated states. Without reached-state checking, an unrestricted DFS can keep following the same loop. Diagram created for this Wiki; no external image licence is used.</em></sub>

A naive depth-first traversal could produce `A → B → C → A → B → C ...` forever.

This is exactly why the `reached` set from the first section matters.

```python
if next_state not in reached:
    reached.add(next_state)
    frontier.append(next_state)
```

The algorithm is not remembering the whole history for philosophical reasons.

It is refusing to rediscover states whose consequences it has already accounted for.

### “DFS is not complete” needs an assumption attached

You will often see the slogan:

> DFS is not complete.

That is useful shorthand but incomplete by itself.

For unrestricted tree search, DFS can indeed disappear forever:

- down an infinite branch
- around a cycle
- or into a region that never returns control to a shallower alternative

But our Week 2 maze is finite, searched as a graph and uses reached-state checking.

Under those conditions, DFS cannot generate endlessly many new states. It will eventually terminate, and if a reachable goal exists it will eventually encounter one.

The more robust statement is therefore:

> **DFS has no general completeness guarantee for unrestricted infinite-depth tree search. On a finite graph with proper repeated-state checking, it terminates.**

For the standard BFS/DFS comparison, DFS is **not complete in general**. Our finite maze with repeated-state checking is a restricted case in which it terminates.

That wording keeps the formal comparison exam-safe while preserving the assumptions that explain our demonstration.

### DFS is not optimal

Even when DFS finds a goal quickly, it has no reason to expect that the path is the shallowest one.

The first goal it encounters is simply the first goal on the branch ordering induced by the stack and the successor order.

So DFS does not guarantee the **fewest moves** or the **lowest path cost**.

It guarantees much less.

Sometimes that is fine.

If any valid solution is enough and memory matters, the trade-off can be worthwhile.

### Successor order can change the story completely

This is especially visible with DFS.

Suppose:

```python
MOVES = {
    "UP":    (-1, 0),
    "DOWN":  (+1, 0),
    "LEFT":  (0, -1),
    "RIGHT": (0, +1),
}
```

A stack removes the most recently appended successor first.

Change the order in which neighbours are generated, and DFS may follow a completely different branch.

Keep the maze, start, goal and DFS rule fixed; change only the successor order, and the traversal can change.

This is not a flaw.

It is a reminder that an algorithmic strategy may leave ties unresolved, and the implementation still needs a rule for breaking them.

BFS is affected by successor order too, but its broad level-by-level character remains.

DFS can look radically different.

---

### Why this matters this week

DFS gives the machine another mechanical answer to “what next?”:

> **expand the newest, deepest waiting possibility**

A LIFO stack creates that behaviour.

The benefit is low frontier memory and the possibility of reaching a deep solution quickly.

The cost is that the chosen branch may be terrible, the first solution need not be good, and unrestricted DFS needs care around repeated states and infinite depth.

Neither BFS nor DFS is “the intelligent one”.

They are two different rules for organising ignorance.

The useful comparison only appears when we run them on the same problem.

---

## [WK-03-04] Same maze, different rule — What did the strategy change?

Now return to the exact maze from Week 2.

Nothing about the problem definition changes: it is still the 7 × 9 grid with `START = (0,0)`, `GOAL = (6,8)`, and the same `WALLS`, `MOVES`, `is_legal(state)`, `neighbours(state)` and `is_goal(state)`.

Week 2 ended with:

```python
choice = input("\nMove: ")
```

A person looked at the legal neighbours and chose one.

Week 3 replaces that one human choice with a **frontier**.

### The shared search loop

Ignoring a few implementation details, BFS and DFS can use almost the same loop:

```python
frontier = ...
reached = {START}
parent = {START: None}

while frontier:
    state = remove_next(frontier)

    if is_goal(state):
        break

    for action, next_state in neighbours(state):
        if next_state not in reached:
            reached.add(next_state)
            parent[next_state] = state
            add(frontier, next_state)
```

The start, goal test, `neighbours()`, reached-state rule and parent bookkeeping are shared.

The conceptual difference is concentrated here:

```python
state = remove_next(frontier)
```

### BFS and DFS as two frontier policies

For BFS, `state = frontier.popleft()` removes the **oldest** waiting state. For DFS, `state = frontier.pop()` removes the **newest** waiting state.

Everything else can remain almost unchanged.

```mermaid
flowchart TB
    P["Week 2 problem<br/>same maze + neighbours()"] --> F["Frontier"]

    F --> BFS["BFS<br/>remove oldest"]
    F --> DFS["DFS<br/>remove newest"]

    BFS --> E1["Expansion pattern A"]
    DFS --> E2["Expansion pattern B"]
```

<sub><em>Figure 12. BFS and DFS can share the same problem representation and most of the same search machinery. The central difference is frontier policy. Diagram created for this Wiki; no external image licence is used.</em></sub>

This is why the Week 2 separation between **problem definition** and **controller** mattered.

We are changing the strategy without rewriting the maze.

### What should the class watch?

Do not watch only whether the goal was found.

Both algorithms may find it.

Watch the process.

For each run, record:

- **States expanded**

  How many states did the algorithm actually take from the frontier and examine?

- **Maximum frontier size**

  At its largest point, how many unexplored possibilities were waiting in memory?

- **Path length**

  How many moves are in the returned solution?

- **Goal found**

  Did the strategy eventually reach the goal under the conditions of the experiment?

These quantities expose different aspects of the algorithm. States expanded and maximum frontier describe **search cost**; path length or path cost describes **solution cost**.

The formal lecture distinguishes those two costs, and the visual comparison gives us something concrete to attach them to.

### Completeness and optimality are questions, not badges

The formal CT319 material compares search strategies using four concerns:

- **Time complexity**

  How much search work may be required? For our classroom visualisation, `states expanded` is more useful than timing a tiny Python program in milliseconds.

- **Space complexity**

  How much must the search remember? `maximum frontier size` makes this visible.

- **Completeness**

  If a solution exists under the stated conditions, will the strategy eventually find one?

- **Optimality**

  Does the returned solution minimise the solution cost we care about?

The important words are:

> **under the stated conditions**

For example, **BFS with equal action cost** supports a minimum-move guarantee.

Change the cost model and that statement changes.

Likewise, **DFS on a finite graph with reached-state checking** behaves differently from unrestricted DFS tree search on an infinite state space.

The assumptions are part of the claim.

### The result can reverse without either algorithm changing

Suppose DFS happens to choose a corridor that leads directly to the goal.

It may expand far fewer states than BFS.

On another maze, the first DFS branch may wander through most of the search space before returning to a shallow goal that BFS reaches quickly.

So the lesson cannot be simply “BFS is better” or “DFS is faster”.

A more useful question is:

> **What property of this problem makes this trade-off matter?**

- If a shallow solution is important and memory is available, BFS may be attractive.
- If memory is tight and any solution is acceptable, DFS may be attractive.
- If the first DFS branch happens to be good, DFS may look spectacular.

But “happens to be good” is not knowledge available to a blind strategy.

### Use the CT319 Search Lab

🧪 [**Open the CT319 Search Lab**](https://cs-universityofgalway-teaching.github.io/CT319-2627/search-lab/)

The lab is a browser version of the exact Week 2 maze, not a replacement example. It keeps the grid, start, goal, walls, move vectors, goal test and `neighbours(state)` behaviour together as one problem definition. BFS and DFS then supply two different frontier policies.

To use it:

1. Choose **BFS** and press **Step** several times. Watch the amber current state move while purple frontier states wait around the edge of the grey explored region.
2. Press **Reset**, choose **DFS**, and repeat. At a dead end, watch the next stack removal expose one of the earlier purple alternatives.
3. Choose **Race**. Each tick expands at most one state on each side, using the same maze and successor order. Compare states expanded, maximum frontier, path length and whether the goal was found.
4. Keep DFS selected and change **`neighbours()` order**. The control shows the order in which successors are generated; because the stack removes the newest entry, the rightmost legal successor is considered next. Run again and compare the trail and metrics.

The frontier list is displayed in removal order, **next first**, even though BFS and DFS store and remove entries differently. **Run**, **Pause**, **Reset** and the speed control change only how the process is viewed; they do not change the search result.

### Race mode

Race mode makes the controlled comparison explicit: same start, goal, walls, legal neighbours and animation ticks; FIFO on the BFS side and LIFO on the DFS side.

![BFS and DFS completed side by side in the CT319 Search Lab](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-03/search-lab-race.png)

<sub><em>Figure 13. Race mode on the default CT319 maze with the Week 2 successor order. BFS expands 41 states with a maximum frontier of 6; DFS expands 26 with a maximum frontier of 5. Both happen to return a 14-move path in this run. Screenshot created from the CT319 Search Lab for this Wiki; no external image licence is used.</em></sub>

The numbers are evidence about this maze and this ordering, not a universal winner. The two optional open-grid presets make that caution testable: one gives DFS a fortunate first branch; the other puts a shallow goal where the same DFS ordering reaches it late.

> [!NOTE]
> **Do not use wall-clock time as the headline measure on a tiny maze.**
>
> A few milliseconds mostly measure browser, machine and animation noise.
>
> Count the search work directly.

### A small coding step

The Week 3 code can remain close to Week 2.

A compact search routine might look like:

```python
from collections import deque

def search(mode):
    frontier = deque([START])
    reached = {START}
    parent = {START: None}

    while frontier:
        if mode == "BFS":
            state = frontier.popleft()
        else:
            state = frontier.pop()

        if is_goal(state):
            return parent

        for action, next_state in neighbours(state):
            if next_state not in reached:
                reached.add(next_state)
                parent[next_state] = state
                frontier.append(next_state)

    return None
```

This is intentionally not the most elaborate search framework we could write. Its teaching value is that the difference between `popleft()` and `pop()` is visible.

The maze, transitions, goal test and reached-state logic are shared.

> [!NOTE]
> The exact traversal also depends on the order returned by `neighbours(state)`.
>
> The Search Lab makes that ordering explicit rather than pretending BFS or DFS uniquely determines every tie.

### Reconstruct the solution

This is where the parent information introduced briefly in Highlight 1 becomes concrete. Start the dictionary with the start state, then record the state from which every newly reached state was generated:

```python
parent = {START: None}

# when next_state is first reached
parent[next_state] = state
```

When the goal is found, follow those links backwards:

```python
def reconstruct_path(parent):
    if GOAL not in parent:
        return []

    path = []
    state = GOAL

    while state is not None:
        path.append(state)
        state = parent[state]

    return list(reversed(path))
```

That returns the sequence `START → ... → GOAL`. The algorithm now produces an actual sequence of states that solves the problem, not merely the message “goal found”.

Week 2 defined what a solution path means.

Week 3 finally finds one systematically.

### Where blind search actually appears

The formal lecture lists applications such as:

- route finding
- robot navigation
- maze and puzzle solving
- graph/network exploration
- web crawling

These are useful examples of **state-space or graph exploration**, but do not confuse the simple BFS/DFS strategies on this page with an entire modern application.

A web search engine, for example, does far more than traverse links. Crawling a graph of pages is one component; indexing, query interpretation, ranking and learning are different problems.

The useful transferable idea is narrower:

> whenever a problem can be represented as states connected by legal transitions, a systematic exploration strategy becomes possible.

---

### Why this matters this week

Week 3 changes exactly one thing from Week 2:

> **who decides what gets attention next**

In Week 2, a human chooses. In Week 3, a frontier policy chooses.

BFS and DFS are simple enough that every consequence can be traced back to that policy.

- **`FRONTIER`** — stores discovered possibilities still waiting
- **`STRATEGY`** — BFS removes the oldest; DFS removes the newest
- **`TRADE-OFF`** — the choice changes expansion order, memory use and the kind of solution guarantee available

But both strategies share one striking limitation. Neither asks which state actually looks closer to the goal.

They do not know.

They are blind.

That missing information is the next step.

---

## Before Week 4

Run BFS and DFS, change the successor order, try another preset, and watch the traversal change. But notice what never appears anywhere in either strategy: distance to goal, estimated remaining cost or a promising direction.

Both algorithms can search systematically without any of that information.

So the next question is:

> **What if the machine had a useful hint about which states looked more promising?**

That is where **heuristics** begin.

---

## Quick revision

If you can answer these without reopening the page, you have the core of Week 3.

1. **[WK-03-01]** What is the frontier, and how is a generated state different from an expanded state?
2. What problem does a `reached` set solve, and why is it separate from the frontier?
3. **[WK-03-02]** Why does a FIFO queue produce breadth-first behaviour?
4. Under what condition does BFS guarantee a minimum-move solution?
5. **[WK-03-03]** Why does a LIFO stack produce depth-first behaviour and iterative backtracking?
6. Why can changing successor order alter DFS's traversal and returned path?
7. **[WK-03-04]** What is the difference between **search cost** and **solution cost** in the Search Lab metrics?
8. Why are BFS and DFS both described as **blind**, despite following systematic rules?

---

## Sources and licensing notes

### CT319 source material

The Week 3 terminology and formal comparison are aligned with the existing CT319 *Problem Solving using Search* lecture material on Canvas, particularly its treatment of:

- search as finding a path from an initial state to a goal state
- search strategy as the rule deciding which node is expanded next
- search cost and solution cost
- time complexity and space complexity
- completeness and optimality
- uninformed versus informed search
- breadth-first search
- depth-first search
- the memory trade-off between BFS and DFS
- the dependence of performance on the problem being searched

The Wiki deliberately develops only **BFS and DFS** as the Week 3 highlighted strategies. The formal slides list additional uninformed methods such as depth-limited, iterative-deepening, uniform-cost and bidirectional search; they are not made into Week 3 highlights here because the live teaching story is the direct comparison between breadth and depth.

Three technical statements are made more explicit in the Wiki than in the slides:

- BFS's minimum-path guarantee is stated as **minimum depth when action costs are equal**, rather than as an unrestricted claim about cheapest distance.
- The weighted graph in the formal notes is accompanied by a clarification that standard BFS does not minimise accumulated unequal edge weights.
- DFS completeness is stated with its assumptions: unrestricted infinite-depth tree search and finite graph search with reached-state checking are not the same case.

### Continuity from Week 2

The maze problem definition is inherited unchanged from Week 2: a 7 × 9 grid, `START = (0,0)`, `GOAL = (6,8)`, and the same `WALLS`, `MOVES`, `neighbours(state)` and `is_goal(state)`.

Week 3 changes the controller, not the problem representation.

The Search Lab preserves the same separation. `problems.js` holds the maze, legal moves, `neighbours()` behaviour and goal test; `search.js` supplies the shared graph-search process and the FIFO/LIFO policy; `app.js` handles only controls and presentation. No Week 4 search logic is included.

### Figures

Figures 1–13 were **created for this Wiki**. They use no external image licence.

The figures are intentionally structural rather than decorative: frontier generation, the recurring maze, breadth versus depth, backtracking, cycles, and shared frontier architecture. Figures 6, 9 and 13 are screenshots of the CT319 Search Lab.

No external images or videos are used on this page.

### Software

- 🧪 [**CT319 Search Lab**](https://cs-universityofgalway-teaching.github.io/CT319-2627/search-lab/) — written for this module using HTML, CSS and vanilla JavaScript. It has no framework, backend, API or build step. The default preset reproduces the Week 2 maze exactly.

### Formal source

The broader Week 3 lecture remains on Canvas.

The Wiki focuses on the particular question we spend time on live:

> **When several possibilities are waiting and the machine has no guidance, what rule should decide which one gets explored next?**

---

<sub>[← Home](Home) · [↑ Back to top](#week-03-blind-search)</sub>
