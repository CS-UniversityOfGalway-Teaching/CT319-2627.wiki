# [WEEK 07] Search checkpoint

## Can you recognise the idea when the algorithm name is removed?

Week 7 is a short recap of Weeks 1–6. There is no new search algorithm to learn. We reconnect the story, recognise familiar mechanisms and predict what the labs will do before running them.

Start from memory, discuss your prediction, then explain or revise it using the behaviour on screen.

**`WEEK 07 QUESTION`**

> **Can you recognise the idea when the algorithm name is removed?**

This week we work through four activities.

* [**The story so far**](#wk-07-01-the-story-so-far--what-changed-each-week) — reconnect Weeks 1–6 as one progression rather than six separate topics.
* [**Algorithm detective**](#wk-07-02-algorithm-detective--what-clues-tell-you-what-is-happening) — identify a method from what it actually does.
* [**Predict before you run**](#wk-07-03-predict-before-you-run--what-will-the-algorithm-do-next) — use the Search Lab and Population Lab to connect a decision rule with an observed result.
* [**Final check**](#wk-07-04-final-check--what-are-the-traps-to-avoid) — correct the misconceptions that blur those mechanisms together.

## Three ideas for Week 7

* **`RECOGNISE`** — identify the mechanism from its behaviour, not from a memorised definition
* **`PREDICT`** — work out what an algorithm will do before running it
* **`CONNECT`** — explain how representation, information and search strategy influence one another

---

## [WK-07-01] The story so far — What changed each week?

Each week changed one part of the same problem-solving story.

### Week 1 — behaviour is not the same thing as mechanism

ELIZA and Turing's imitation game separated **behaviour** — what a system does — from **mechanism** — how it produces that behaviour — and **evaluation** — what the evidence actually establishes.

An impressive conversation does not reveal its internal mechanism. An impressive search run likewise does not establish that the method always succeeds or always finds the best solution. Keep that distinction as we reconnect the later weeks.

### Week 2 — representation

Farmer Jones and the maze became states, legal transitions and constraints. In the maze, `state = (row, column)` records where the agent is; `neighbours(state)` reports the legal next states.

The change was **representation**: deciding what the machine can describe. Missing relevant information makes some decisions impossible; unnecessary information can enlarge the state space. Generating legal options still leaves the choice between them unresolved.

### Week 3 — blind search

BFS removes the oldest waiting frontier state; DFS removes the newest. Both explore systematically without estimating which state is nearer the goal.

The change was the **exploration rule**, not the maze. The frontier keeps alternatives available, and its removal policy determines when they receive attention. DFS may spend a long time exploring an unhelpful branch before returning to alternatives.

### Week 4 — heuristic information

The maze, legal moves and goal stayed fixed. We added `h(state)`: Manhattan distance, a cheap estimate of remaining cost that ignores walls.

The change was **additional information**. A lower value means a state looks closer under that estimate. It influences behaviour only when the strategy reads it. Strict hill climbing supplied a local rule that acted on the comparison.

### Week 5 — local movement and escape

Hill climbing was already local search. Week 5 broadened what a search following one current candidate could do when strict improvement stopped.

The changes were **start**, **neighbourhood** and **acceptance**: begin elsewhere, inspect different nearby candidates, or sometimes accept a worse move. VNS changes the neighbourhood; Simulated Annealing changes acceptance. Neither needs to change the underlying objective.

> **“No better neighbour exists” does not mean “no better solution exists.”**

### Week 6 — one candidate becomes many

A Genetic Algorithm keeps a population of candidates and transforms it through selection, crossover and mutation. Ant Colony Optimisation uses many route-building agents and a shared pheromone signal.

The change was **search organisation**: many candidates or agents contribute, rather than one current candidate carrying the search. Diversity and shared information now matter, but more participants alone do not guarantee a better result.

### The whole search block

![Weeks 2–6: representation, blind search, heuristic, local search and population](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-06/search-recap.svg)

<sub><em>Figure 1. The search progression from Weeks 2–6, with the modelling choices that recur throughout. The Week 6 summary diagram is reused here to reconnect the same ideas. Diagram created for this Wiki; no external image licence is used.</em></sub>

### One problem, several possible questions

Read the progression as a sequence of changes, not a ranking from weak to strong algorithms. A representation defines the possibilities. A search rule decides what receives attention. A heuristic supplies guidance. A neighbourhood and acceptance rule govern local movement. Population operators or shared signals organise contributions from many candidates or agents.

Explain one transition: **what became available that was missing before?** Use the maze, knapsack or route graph.

### Why this matters this week

The progression connects the methods. Now remove their names and recognise them from behaviour.

---

## [WK-07-02] Algorithm detective — What clues tell you what is happening?

Read all eight cases before checking the explanations. For each, name the method or idea and identify the decision that gives it away. Compare your reasoning with someone else's before moving down the page.

### Case 1

> The algorithm always removes the state that has been waiting on the frontier the longest. Newly discovered states join behind the waiting ones.

### Case 2

> The algorithm expands the most recently added frontier state. Newly generated successors receive attention before older alternatives.

### Case 3

> Each maze state receives a cheap estimate of remaining distance, `h(state)`. A smaller value looks more promising, although walls may require a detour.

### Case 4

> The algorithm inspects every legal neighbour and selects the best strictly improving value. Successor order breaks an equal-best tie. With no strict improvement, it stops.

### Case 5

> The search uses a small neighbourhood while improvements are available. When that fails, it checks a larger neighbourhood, returning to the small one after a successful move.

### Case 6

> A proposed worse candidate may be accepted. Acceptance depends on how much worse it is and a temperature that decreases during the run.

### Case 7

> Several bit strings are evaluated. Fitter candidates receive more selection probability, parents are combined, and occasional bit changes introduce variation.

### Case 8

> Many agents construct routes probabilistically. Values stored on edges influence later choices, receive reinforcement from completed routes and gradually evaporate.

### Check your answers

1. **Breadth-first search.** The clue is a **FIFO frontier**: first in, first out. New discoveries wait behind older entries.
2. **Depth-first search.** The clue is a **LIFO frontier**: last in, first out. Older alternatives remain available while newer ones are explored.
3. **Heuristic information.** `h(state)` supplies a problem-specific estimate. This is information, not a complete algorithm or a guarantee about the route.
4. **Strict hill climbing.** Our version takes the best strict local improvement, resolves ties by successor order and stops when none exists.
5. **Variable Neighbourhood Search.** The clue is changing what counts as nearby. The CT319 version returns to the cheaper neighbourhood after improvement.
6. **Simulated Annealing.** The clue is controlled, probabilistic acceptance of worse moves. Higher temperature permits more exploration for the same worsening.
7. **Genetic Algorithm.** The combination is **population + selection + crossover + mutation**. Each operator has a different job.
8. **Ant Colony Optimisation.** The shared signal is **artificial pheromone**. Reinforcement and evaporation change future route probabilities; edge costs remain properties of the problem.

### The clues that matter

Ask what is stored, what information is read and what decides the next change. Randomness can select a parent, propose a move or influence route choice; its presence alone does not identify the algorithm.

> [!NOTE]
> **Do not identify an algorithm from one vague word.**
>
> “Random”, “best”, “population” and “distance” can appear in many methods. Identify the actual decision rule.

### Why this matters this week

Recognising the mechanism explains why a name fits. The next activity goes further: use that mechanism to predict a visible decision, then compare the prediction with the run.

---

## [WK-07-03] Predict before you run — What will the algorithm do next?

Use the existing [**Search Lab**](https://cs-universityofgalway-teaching.github.io/CT319-2627/search-lab/) and [**Population Lab**](https://cs-universityofgalway-teaching.github.io/CT319-2627/population-lab/). For each scenario, follow the same sequence:

> **Predict → run or step → observe → explain.**

Say what you expect before pressing the control. Afterwards, name the rule that caused the result.

### Which waiting state gets attention next?

In the Search Lab, keep the default maze and successor order. Step **BFS** until several states are waiting. Predict the next expansion from the frontier, then step once. Reset, select **DFS** and repeat.

Explain the difference using oldest versus newest, not closeness to the goal. The lab displays each frontier in **removal order, next first**; DFS's display already accounts for the stack. Compare how new successors join the waiting alternatives rather than assuming both panels show insertion order.

### Does showing a heuristic change BFS?

Keep **BFS** selected and turn **Show Manhattan h** on. Predict whether a waiting state with a lower value will jump ahead. Run from the same start and successor order, then compare with the run without the overlay.

Explain why the traversal is unchanged: BFS does not read `h` when selecting its next state. The number is visible, but the queue still decides. Information in a program affects a strategy only when its decision rule uses it.

### What happens at the strict hill-climbing trap?

Select **Hill climb**, set **neighbours() order** to `UP → RIGHT → DOWN → LEFT`, and step to `(4,7)`. Predict which equal-best neighbour wins, then continue to `(4,8)`.

At that cell, pause before the next step:

```text
current (4,8): h = 2
UP   → (3,8): h = 3
LEFT → (4,7): h = 3
```

Predict the outcome, then step. Explain the stopping message using **acceptable moves**, not legal moves. The goal remains reachable through `(4,7) → (5,7) → (6,7) → (6,8)`: four moves remain, although the heuristic estimates two.

### Can the same worse-looking exit be accepted?

Select **Anneal**, restore `UP → DOWN → LEFT → RIGHT`, and use seed `743`. After fourteen steps the run is at `(4,8)`. Predict what the acceptance rule permits, then inspect the next two proposals.

The first is rejected; the second accepts `LEFT → (4,7)`, increasing `h` from `2` to `3`. Read the probability and random draw together. A worse proposal is possible to accept, not certain to be accepted; temperature influences its probability. One step can reject a proposal without moving the agent.

Explain what changed from the strict rule. The wall and distance estimate are unchanged. The run now has a way to leave the local minimum, although that possibility is not a guarantee for every seed or cooling schedule.

### What can crossover do when everyone looks alike?

In the Population Lab's **Evolution** view, keep seed `39`. Predict how population similarity will change with **Mutation rate = 0**, then reset and run. Read **distinct candidates** and **mean pairwise Hamming distance** alongside best fitness.

Repeat from the same seed with mutation `0.06`. Predict whether variation can reappear, then compare the population and traces. Keep the other settings fixed so the mutation rate is the change you are explaining.

In the zero-mutation run, the population becomes copies of `01101`: best fitness is `14`, one distinct candidate remains and mean pairwise Hamming distance is `0`. With mutation `0.06`, this seeded run reaches fitness `15` and retains variation. These are observations from these settings, not universal promises about mutation rates.

Explain why identical parents produce identical children under this crossover. Similar parents leave fewer differences to recombine; mutation can introduce missing variation. A small non-zero rate offers that possibility without replacing the whole candidate with a random one.

### Why this matters this week

The explanation should identify **what changed**: frontier policy, information used, acceptance or population variation. Keep that separate from what remained fixed. This connects a visible outcome to a mechanism instead of treating one successful run as proof of general superiority.

---

## [WK-07-04] Final check — What are the traps to avoid?

> [!NOTE]
> **Keep the conditions attached to the claim.** A method's name, a low score or one successful run does not establish a general guarantee.

- **“BFS finds the cheapest route.”** BFS finds a minimum-depth route. That is minimum cost when action costs are equal; BFS does not optimise unequal edge weights.
- **“DFS always finds a reachable goal.”** DFS is not complete in general: infinite branches or unchecked cycles can prevent it returning to alternatives. On our finite maze, reached-state checking makes it terminate and find a reachable goal.
- **“The heuristic tells us the work actually left.”** It estimates remaining cost. At `(4,8)`, Manhattan distance is `2`, but the shortest remaining route costs `4` moves.
- **“Hill climbing stopped, so there is no solution.”** Stopping means no strictly improving neighbour is available under the chosen neighbourhood and evaluation. Legal routes can remain.
- **“A larger neighbourhood is automatically better.”** It may expose an escape, but evaluating more candidates costs more. The CT319 VNS version returns to the smaller neighbourhood after improvement.
- **“Simulated Annealing accepts worse moves.”** It may accept them, with a probability controlled by worsening and temperature. It does not accept every worse proposal.
- **“Crossover makes better children.”** It recombines parent material. Children still need evaluation and may be worse or infeasible; identical bit-string parents provide no variation to recombine.
- **“Mutation simply randomises the solution.”** It introduces controlled random variation through an operator such as bit flipping. Too little can leave useful variation missing; too much can disrupt useful structure.
- **“Pheromone is route cost.”** Cost belongs to the problem. Pheromone is accumulated search information that influences probabilistic choices and changes through reinforcement and evaporation.

### Why this matters this week

These corrections all separate what a mechanism does from what we are entitled to conclude. That returns us to Week 1: describe the behaviour, identify the mechanism and make only the claim the evidence supports.

---

## After the checkpoint

The first search block is complete. We supplied representations, legal transitions, evaluations and rules for choosing what happens next. The machine searched within the structure we designed.

Week 8 changes the question:

> **What if, instead of specifying every decision rule ourselves, we gave the machine data or experience and asked it to improve from it?**

**Week 8 — What does it mean for a machine to learn?**

---

## Sources and licensing notes

### CT319 source material

This recap draws on the existing CT319 material covered in Weeks 1–6: behaviour and mechanism; representation; BFS and DFS; heuristics; local search; and evolution and collective intelligence. The earlier week pages carry the worked explanations and their source notes.

### Figures

Figure 1 reuses the original CT319 [Week 6 summary diagram](https://raw.githubusercontent.com/wiki/CS-UniversityOfGalway-Teaching/CT319-2627/assets/week-06/search-recap.svg). It was created for this Wiki and uses no external image licence.

### Classroom artefacts

- [**CT319 Search Lab**](https://cs-universityofgalway-teaching.github.io/CT319-2627/search-lab/) — frontier decisions, heuristic overlay, strict hill climbing and seeded annealing on the recurring maze.
- [**CT319 Population Lab**](https://cs-universityofgalway-teaching.github.io/CT319-2627/population-lab/) — the five-bit knapsack population and the colony's shared pheromone signal. The live comparison here uses its Evolution view.

Both are existing CT319 teaching artefacts. Week 7 adds no application or external media.

---

<sub>[← Home](Home) · [↑ Back to top](#week-07-search-checkpoint)</sub>
