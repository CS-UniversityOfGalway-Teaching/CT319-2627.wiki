# [WEEK 02] Problems, states and search

## How do you turn a messy problem into something a machine can search?

Humans are unusually good at looking at a problem and deciding, often without noticing, which parts matter.

A river, a wolf, a goat and a cabbage sound like a story. A maze looks like a picture. A journey from Galway to Dublin sounds like a planning problem.

A computer does not begin with any of those interpretations.

Before a machine can search for a solution, somebody has to decide:

- what counts as a **state**
- where the problem **starts**
- what counts as the **goal**
- which **actions** are possible
- which states or actions are **legal**
- and what information can safely be ignored

**`WEEK 02 QUESTION`**

> **How do you turn a messy problem into something a machine can search?**

We will examine four things in more depth.

* We begin with [**problem representation**](#wk-02-01-representation--what-does-the-machine-actually-need-to-know). The same real-world situation can become several different computational problems depending on what we choose to preserve and what we choose to ignore.

* We then take the [**Farmer Jones river-crossing puzzle**](#wk-02-02-farmer-jones--turning-a-story-into-states) and translate an ordinary English story into states, operators, constraints and a state space.

* Next we use [**a maze**](#wk-02-03-a-maze--the-same-idea-in-disguise) to show that two problems which look completely different to a person can have almost the same computational structure.

* Finally, we [**build a searchable problem**](#wk-02-04-build-a-searchable-problem--but-do-not-solve-it-yet). The program will know where it is, where it wants to go and which moves are legal — but it will deliberately **not** know which possible state to explore first.

> [!IMPORTANT]
> ### Week 2 stops before the search strategy
>
> We are **not** doing breadth-first search or depth-first search this week.
>
> By the end of Week 2, we want a problem that *can be searched*.
>
> Week 3 asks a different question:
>
> **once several next states are possible, which one should the machine explore first?**

## Three ideas for Week 2

We will keep three ideas visible throughout the topic:

* **`REPRESENTATION`** what information we choose to keep about the problem  
* **`TRANSITION`** how one valid state can become another  
* **`SEARCH SPACE`** the set of possibilities created by those states and transitions

These are connected.

A representation defines the states.  
The legal transitions connect them.  
Together they create a space in which a solution can be searched for.

> [!NOTE]
> ### From Week 1 to Week 2
>
> Week 1 asked us to be careful about what an AI system's behaviour allows us to conclude.
>
> Week 2 moves from **evaluation** to **problem solving**.
>
> Instead of asking whether a machine appears intelligent, we ask something more concrete:
>
> **what must a machine be given before intelligent problem solving is even possible?**

---

## [WK-02-01] Representation — What does the machine actually need to know?

Consider this problem:

> I need to get from Galway to Dublin tomorrow morning.  
> I have €30.  
> I do not want to drive.  
> I have a meeting at 11:00.  
> It might rain.  
> My phone battery is at 40%.  
> I have not had breakfast.

A human reader immediately begins sorting this information.

Some details feel important.

Some feel irrelevant.

But the answer depends on what problem we are actually trying to solve.

### Change the goal and the problem changes

Suppose the goal is:

> **Arrive in Dublin before 11:00.**

Then the important information probably includes:

- where we are starting
- where we need to go
- departure times
- journey durations
- available forms of transport

The phone battery may not matter.

Breakfast may not matter.

Now change the goal:

> **Reach Dublin for the lowest possible cost.**

Suddenly ticket prices matter more.

Now change it again:

> **Reach Dublin before 11:00 while minimising walking in bad weather.**

Weather and transfer locations may become relevant.

The physical world did not change.

Our **representation of the problem** did.

> [!IMPORTANT]
> **The real world is not the same thing as the representation.**
>
> A representation is a deliberately simplified model containing the information we think is necessary for the task we want to solve.

This is the first important idea of Week 2.

### Representation is a modelling decision

A computer cannot automatically know that:

```text
"annual cabbage show"
```

is irrelevant to a river-crossing puzzle while:

```text
"which bank is the goat on?"
```

is crucial.

Someone has to choose what the system will represent.

That means problem solving begins **before** the search algorithm.

```mermaid
flowchart LR
    W["Messy real-world situation"] --> Q["Choose the question"]
    Q --> R["Keep relevant information"]
    R --> P["Problem representation"]
    P --> S["States + actions + constraints"]
    S --> X["Searchable problem"]
```

<sub><em>Figure 1. Turning a real-world situation into a searchable computational problem. Diagram created for this Wiki; no external image licence is used.</em></sub>

The formal CT319 lecture material describes three broad jobs:

1. define the problem precisely
2. isolate and represent the knowledge required to solve it
3. choose an appropriate problem-solving technique

The order matters.

Choosing a clever technique before we know what the states and legal actions are is backwards.

### What makes a representation useful?

A useful representation usually does several things at once.

It makes the important objects and relationships **explicit**.

It suppresses detail that does not help solve the problem.

It exposes the **constraints** that determine which possibilities are legal.

It is concise enough to manipulate.

And it is complete enough that the information required for a solution has not been thrown away.

Those requirements can conflict.

A representation that keeps every possible detail may be complete but unusable.

A representation that throws away too much may be simple but incapable of distinguishing a valid solution from an invalid one.

### A representation is an abstraction

Suppose we represent a journey only as:

```text
Galway
   ↓
Dublin
```

That may be enough for the question:

> Can Dublin be reached from Galway?

It is not enough for:

> What is the cheapest route?

because there are no costs.

It is not enough for:

> Can I arrive before 11:00?

because there are no times.

It is not enough for:

> Which route uses the least fuel?

because there is no fuel model.

The same physical journey can therefore require different computational representations.

> [!NOTE]
> **Abstraction is not the same as simplification for its own sake.**
>
> We remove detail because it is irrelevant to the question being asked.
>
> If the question changes, the representation may need to change too.

### From representation to state

One common way to represent a problem is through **states**.

A state describes the parts of the system that matter **at one particular moment**.

For example, a very small route problem might represent the current state as:

```text
Galway
```

and later:

```text
Athlone
```

and finally:

```text
Dublin
```

A puzzle may need a richer state.

A game may need a board configuration.

A robot may need a position and orientation.

A scheduling problem may need the assignments already made.

There is no universal state format.

The representation depends on the problem.

### Initial state

The **initial state** describes where the problem begins.

```text
initial state = Galway
```

or:

```text
initial state = (0, 0)
```

or, as we will shortly see:

```text
initial state = (S, S, S, S)
```

### Goal and goal test

The **goal** describes what counts as success.

Sometimes there is one exact goal state:

```text
goal = Dublin
```

Sometimes many states satisfy the objective.

For example:

```text
any timetable in which
all jobs have been scheduled
without clashes
```

In that case it is more useful to think about a **goal test**:

```text
does this state satisfy the objective?
```

### Actions and operators

An **action** describes something the problem allows us to do.

For a route problem:

```text
travel from Galway to Athlone
```

For a maze:

```text
move UP
move DOWN
move LEFT
move RIGHT
```

For Farmer Jones:

```text
farmer takes goat across the river
```

In the formal search language, we often call these **operators**.

An operator changes one state into another.

```mermaid
flowchart LR
    A["State A"] -->|"legal operator"| B["State B"]
```

<sub><em>Figure 2. An operator transforms one valid state into another. Diagram created for this Wiki; no external image licence is used.</em></sub>

### Preconditions and constraints

Not every action is legal in every state.

A maze move is invalid if it crosses a wall.

A chess move is invalid if the piece cannot move that way.

Farmer Jones cannot take the wolf across the river if the wolf is on the opposite bank.

A **precondition** says what must already be true before an action may be applied.

A **constraint** describes a condition that must not be violated.

This is important because a problem representation does not merely describe what is possible.

It also describes what is **forbidden**.

### The same world, several possible state representations

Imagine a delivery robot on a grid.

If we only care about navigation, a state might be:

```text
(row, column)
```

If the robot also has to deliver a parcel, we might need:

```text
(row, column, carrying_parcel)
```

If battery use matters:

```text
(row, column, carrying_parcel, battery_level)
```

Each extra variable makes the representation richer.

It also creates more possible states.

That trade-off will matter throughout AI:

> **represent enough to solve the problem, but do not represent detail merely because it exists.**

### A useful question to ask

Whenever you see an AI problem, ask:

> **What information would have to be present in a state for the machine to decide what can happen next?**

That question usually exposes the representation.

---

### Why this matters this week

Search algorithms do not search the real world directly.

They search **representations** of problems.

If important information is missing, the machine cannot reason about it.

If irrelevant information is included, the search space can become unnecessarily large.

Before we ask *how* to search, we therefore need to understand **what is being searched**.

Farmer Jones gives us a complete example.

---

## [WK-02-02] Farmer Jones — Turning a story into states

Farmer Jones owns:

- a wolf
- a goat
- a prize cabbage
- and a small boat

He needs to move everything from the **south bank** of a river to the **north bank**.

The boat can carry Farmer Jones and **at most one** of the other three objects.

There are two problems:

- if the wolf is left with the goat without the farmer, the wolf eats the goat
- if the goat is left with the cabbage without the farmer, the goat eats the cabbage

The question is:

> **How can Farmer Jones move everything safely to the north bank?**

### Solve it as a human first

Do not formalise anything yet.

Try to solve the puzzle.

While solving it, notice what you are mentally keeping track of.

You probably care about:

- which bank the farmer is on
- which bank the wolf is on
- which bank the goat is on
- which bank the cabbage is on

You probably do **not** care about:

- the name of the boat
- the colour of the cabbage
- the age of the wolf
- why there is an annual cabbage show

That is the representation problem from the previous section appearing in a much smaller world.

### Strip the story down

We can represent the entire relevant situation using four positions:

```text
(Farmer, Wolf, Goat, Cabbage)
```

Each position contains only one of two values:

```text
S = south bank
N = north bank
```

So the opening situation becomes:

```text
(S, S, S, S)
```

and the desired situation becomes:

```text
(N, N, N, N)
```

The English story has become a compact symbolic representation.

```mermaid
flowchart LR
    STORY["Farmer + wolf + goat + cabbage + boat + river"] --> KEEP["Keep only object locations"]
    KEEP --> TUPLE["(Farmer, Wolf, Goat, Cabbage)"]
    TUPLE --> START["Start = (S,S,S,S)"]
    TUPLE --> GOAL["Goal = (N,N,N,N)"]
```

<sub><em>Figure 3. The Farmer Jones story reduced to the information required by the problem. Diagram created for this Wiki from the CT319 Farmer Jones example; no external image licence is used.</em></sub>

### What does a tuple actually mean?

Consider:

```text
(N, S, N, S)
```

Read it position by position:

```text
Farmer  = N
Wolf    = S
Goat    = N
Cabbage = S
```

So:

- farmer and goat are on the north bank
- wolf and cabbage are on the south bank

The tuple is not a code we memorise.

It is simply a compact state description.

### How many raw configurations are possible?

There are four objects.

Each can be on either the south or north bank.

So before we apply any safety constraints, there are:

```text
2 × 2 × 2 × 2 = 16
```

possible configurations.

That does **not** mean all 16 are safe.

Representation tells us what states can be described.

Constraints tell us which of those states are valid.

### Define the operators

There are four basic ways Farmer Jones can cross:

```text
Farmer-Takes-Self
Farmer-Takes-Wolf
Farmer-Takes-Goat
Farmer-Takes-Cabbage
```

But the name of an operator is not enough.

An operator needs at least two ideas:

```text
PRECONDITION
+
EFFECT
```

Take:

```text
Farmer-Takes-Goat
```

A useful informal definition is:

```text
PRECONDITION

Farmer and Goat are on the same bank,
and moving them does not create an unsafe state.

EFFECT

Farmer and Goat move to the opposite bank.
Wolf and Cabbage remain where they are.
```

So:

```text
(S, S, S, S)
```

can become:

```text
(N, S, N, S)
```

by applying:

```text
Farmer-Takes-Goat
```

### Why the precondition matters

Consider:

```text
(S, N, S, S)
```

Farmer is south.

Wolf is north.

The operator:

```text
Farmer-Takes-Wolf
```

cannot be applied because the farmer and wolf are not on the same bank.

This is not a bad solution.

It is an **illegal action**.

That distinction matters.

Search should consider legal possibilities, not every transformation we can imagine.

### Safe and unsafe states

Now consider:

```text
(N, N, S, S)
```

The farmer and wolf are north.

The goat and cabbage are south.

The goat is therefore alone with the cabbage.

Unsafe.

Now consider:

```text
(N, S, S, N)
```

The farmer and cabbage are north.

The wolf and goat are south.

Unsafe again.

```mermaid
flowchart LR
    A["(N,N,S,S)"] --> A1["Goat + Cabbage alone"]
    B["(N,S,S,N)"] --> B1["Wolf + Goat alone"]
```

<sub><em>Figure 4. Two unsafe Farmer Jones states. The tuple order is Farmer, Wolf, Goat, Cabbage. Diagram created for this Wiki from the CT319 example; no external image licence is used.</em></sub>

The safety rule can be stated more precisely:

> If the farmer is absent, the wolf may not share a bank with the goat, and the goat may not share a bank with the cabbage.

### Not every tuple is a state we should search

All 16 tuples are syntactically possible.

Only 10 satisfy the safety constraint.

The safe states are:

```text
(S,S,S,S)
(S,S,S,N)
(S,S,N,S)
(S,N,S,S)
(S,N,S,N)

(N,S,N,S)
(N,S,N,N)
(N,N,S,N)
(N,N,N,S)
(N,N,N,N)
```

This is already a useful reduction.

The problem is not:

> search every imaginable arrangement of four things.

It is:

> search the safe state space produced by our representation and constraints.

### From states to a graph

Now comes the important shift.

Treat every safe state as a **node**.

Draw an **edge** when one legal operator can transform one state into another.

The story becomes a graph.

```mermaid
graph LR
    SSSS["SSSS"] ---|"Goat"| NSNS["NSNS"]

    NSNS ---|"Self"| SSNS["SSNS"]
    SSNS ---|"Wolf"| NNNS["NNNS"]
    SSNS ---|"Cabbage"| NSNN["NSNN"]

    NNNS ---|"Goat"| SNSS["SNSS"]
    NSNN ---|"Goat"| SSSN["SSSN"]

    SNSS ---|"Cabbage"| NNSN["NNSN"]
    SSSN ---|"Wolf"| NNSN

    NNSN ---|"Self"| SNSN["SNSN"]
    SNSN ---|"Goat"| NNNN["NNNN"]
```

<sub><em>Figure 5. Complete safe state space for the Farmer Jones puzzle. Nodes use the order Farmer, Wolf, Goat, Cabbage; S and N denote the two river banks. An edge represents a legal crossing. Diagram created for this Wiki from the CT319 problem definition; no external image licence is used.</em></sub>

This graph is the **state space**.

The start node is:

```text
SSSS
```

The goal node is:

```text
NNNN
```

A solution is now a **path through the graph**.

That is the point at which a human story becomes a search problem.

### One valid solution

One path is:

```text
(S,S,S,S)
    ↓ Farmer takes Goat
(N,S,N,S)
    ↓ Farmer returns alone
(S,S,N,S)
    ↓ Farmer takes Wolf
(N,N,N,S)
    ↓ Farmer takes Goat back
(S,N,S,S)
    ↓ Farmer takes Cabbage
(N,N,S,N)
    ↓ Farmer returns alone
(S,N,S,N)
    ↓ Farmer takes Goat
(N,N,N,N)
```

The solution has seven crossings.

The important thing is not memorising this sequence.

It is noticing what the formal representation has given us.

We can now ask computational questions such as:

- which states are reachable?
- which moves are legal?
- is the goal reachable?
- are there several valid paths?
- which state should be considered next?

The first four questions are now well-defined.

The final question is deliberately left open until Week 3.

### The story has disappeared — and that is useful

At this point, the machine does not need to know what a wolf is.

It does not need to know what a cabbage tastes like.

It does not need a concept of rivers.

The relevant problem has become:

```text
start state
+
goal state
+
valid states
+
legal transitions
```

That abstraction is what makes general search algorithms possible.

A search algorithm can operate on the graph without caring whether the nodes describe:

- farmers
- robot positions
- puzzle pieces
- game boards
- routes
- or something else entirely

> [!IMPORTANT]
> **The algorithm sees structure, not story.**
>
> The story matters when we design the representation.
>
> Once the representation is correct, the same search machinery can potentially operate on many very different domains.

---

### Why this matters this week

Farmer Jones gives us the whole Week 2 idea in one example:

**`REPRESENTATION`**  
The story becomes `(Farmer, Wolf, Goat, Cabbage)`.

**`TRANSITION`**  
Operators define which legal state changes can occur.

**`SEARCH SPACE`**  
Safe states and legal transitions form a graph.

The puzzle is no longer merely something a human can reason about.

It is now something a machine **could search**.

The maze makes that generalisation easier to see.

---

## [WK-02-03] A maze — The same idea in disguise

A maze looks nothing like Farmer Jones.

There is:

- no wolf
- no goat
- no cabbage
- no boat
- no river

Yet computationally, the structure is extremely similar.

That is why a maze is useful here.

### Start with the picture

Consider this small grid:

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

Legend:

```text
S = start
G = goal
# = wall
. = open cell
```

The human sees a maze.

What should the machine see?

### Represent the current state

If the only thing that matters is the agent's position, a state can be:

```text
(row, column)
```

So:

```text
start = (0, 0)
goal  = (6, 8)
```

If the agent is currently here:

```text
(2, 3)
```

that tuple is the complete state.

We do not need to store:

- what colour the agent is
- how long it has been in the maze
- which direction it is looking

unless one of those details changes what actions are possible or what counts as a solution.

Again, the representation follows the question.

### Define the actions

The available actions are:

```text
UP
DOWN
LEFT
RIGHT
```

Each action proposes a transition.

For example:

```text
(2, 3)
   ↓ RIGHT
(2, 4)
```

### Define the constraints

A move is legal only if:

1. the destination remains inside the grid
2. the destination is not a wall

So from:

```text
(0, 0)
```

we cannot move:

```text
LEFT
```

because that leaves the grid.

We cannot move:

```text
DOWN
```

because `(1,0)` is a wall.

We can move:

```text
RIGHT
```

to `(0,1)`.

The maze image has now become the same ingredients we used for Farmer Jones:

```text
STATE
START
GOAL
ACTIONS
CONSTRAINTS
TRANSITIONS
```

### The same computational shape

Farmer Jones:

```text
state
    = locations of Farmer, Wolf, Goat, Cabbage

start
    = (S,S,S,S)

goal
    = (N,N,N,N)

actions
    = legal river crossings

constraints
    = unsafe combinations cannot occur
```

Maze:

```text
state
    = current grid coordinate

start
    = (0,0)

goal
    = (6,8)

actions
    = UP, DOWN, LEFT, RIGHT

constraints
    = no walls, no leaving the grid
```

The stories are completely different.

The computational structure is not.

```mermaid
flowchart TB
    F["Farmer Jones story"] --> FS["states + legal transitions"]
    M["Maze picture"] --> MS["states + legal transitions"]
    FS --> G["State-space graph"]
    MS --> G
```

<sub><em>Figure 6. Two very different problem domains reduced to the same state-space structure. Diagram created for this Wiki; no external image licence is used.</em></sub>

### Where is the graph in the maze?

We do not need to draw every grid cell as a graph node to use the graph interpretation.

Every open cell is a state.

Every legal move between neighbouring open cells is an edge.

So this:

```text
. . .
  #
. . .
```

can be interpreted as a small graph of reachable positions.

The picture is simply a convenient way of displaying that graph.

### A subtle point: the maze itself is not the state

For our simple maze, the walls never move.

So the map is part of the **problem definition**, not part of the current state.

The current state only needs to tell us:

```text
where is the agent now?
```

But change the problem and the state may need to become richer.

Suppose the maze contains a locked door and a key.

Now:

```text
(row, column)
```

may not be enough.

We might need:

```text
(row, column, has_key)
```

because arriving at the same cell **with** the key and **without** the key can produce different future actions.

That gives us a useful test:

> If two situations allow different actions or lead to different outcomes, should they really be represented as the same state?

Often, the answer is no.

### Representation changes the size of the search space

With only position:

```text
state = (row, column)
```

there is at most one state per open cell.

Add:

```text
has_key = True / False
```

and many positions can now correspond to two distinct states.

Add:

```text
battery_level
```

and the number grows again.

This is one reason good representation matters.

More detail may make the model more accurate.

It can also make the state space much larger.

### This maze is going to stay with us

The maze is not a one-week example.

We will keep the same problem and change what the machine does with it.

**Week 2**

```text
What is a state?
What is legal?
What states can come next?
```

**Week 3**

```text
Which state should be explored first?

BFS versus DFS
```

**Week 4**

```text
What if the machine has a hint about
which states look closer to the goal?
```

Keeping the problem fixed lets us see what changes when the **search method** changes.

---

### Why this matters this week

Farmer Jones and the maze demonstrate why state-space methods are general.

The search algorithm does not need a special concept of:

```text
wolf
cabbage
river
wall
```

It needs a problem that can provide:

```text
current state
legal next states
goal test
```

Once we have those pieces, the problem is searchable.

Now we can build exactly that interface in code.

---

## [WK-02-04] Build a searchable problem — But do not solve it yet

The aim of the Week 2 build is deliberately modest.

We are **not** building a path-finding algorithm.

We are building a problem representation that a path-finding algorithm could use later.

By the end, the program should be able to answer:

```text
Where am I?
Where is the goal?
Which moves are legal from here?
What state does each legal move produce?
Have I reached the goal?
```

It should **not** answer:

```text
Which possible state should I explore first?
```

That missing decision is Week 3.

### Step 1 · Represent the maze

Use the same maze from the previous section.

```python
ROWS = 7
COLS = 9

START = (0, 0)
GOAL = (6, 8)

WALLS = {
    (0, 2),
    (1, 0), (1, 2), (1, 4), (1, 5), (1, 6), (1, 8),
    (2, 6),
    (3, 1), (3, 2), (3, 3), (3, 4), (3, 6), (3, 7),
    (4, 4),
    (5, 0), (5, 1), (5, 2), (5, 4), (5, 5), (5, 6), (5, 8),
}
```

The maze is now data.

The picture is no longer essential.

### Step 2 · Define the actions

```python
MOVES = {
    "UP":    (-1, 0),
    "DOWN":  (1, 0),
    "LEFT":  (0, -1),
    "RIGHT": (0, 1),
}
```

Each move describes a change in coordinates.

It does not yet say whether the move is legal.

### Step 3 · Test whether a state is legal

```python
def is_legal(state):
    row, col = state

    inside_grid = (
        0 <= row < ROWS
        and 0 <= col < COLS
    )

    return inside_grid and state not in WALLS
```

This function contains two of the maze constraints:

```text
stay inside the grid
do not enter a wall
```

### Step 4 · Generate possible next states

```python
def neighbours(state):
    row, col = state
    result = []

    for action, (dr, dc) in MOVES.items():
        next_state = (row + dr, col + dc)

        if is_legal(next_state):
            result.append((action, next_state))

    return result
```

This function is the important interface.

Give it:

```text
a state
```

and it returns:

```text
the legal transitions from that state
```

For example:

```python
print(neighbours((2, 3)))
```

might produce:

```text
[
    ('UP', (1, 3)),
    ('LEFT', (2, 2)),
    ('RIGHT', (2, 4))
]
```

The function does not tell us which one is best.

It only tells us what is possible.

### Step 5 · Define the goal test

```python
def is_goal(state):
    return state == GOAL
```

Now the problem has:

```text
START
GOAL
ACTIONS
CONSTRAINTS
TRANSITIONS
GOAL TEST
```

That is enough structure for a search algorithm.

But we are still missing the search algorithm itself.

### Step 6 · Render the current state

A tiny renderer makes the representation visible.

```python
def render(state):
    for row in range(ROWS):
        line = []

        for col in range(COLS):
            cell = (row, col)

            if cell == state:
                line.append("@")
            elif cell == GOAL:
                line.append("G")
            elif cell in WALLS:
                line.append("#")
            else:
                line.append(".")

        print(" ".join(line))
```

Use:

```text
@ = current state
G = goal
# = wall
. = open cell
```

The machine's internal state is still only:

```text
(row, column)
```

The renderer simply turns it into something humans can inspect.

### Step 7 · Let a human choose the transitions

This is where we deliberately **do not** automate the search.

```python
def play():
    state = START

    while not is_goal(state):
        print()
        render(state)
        print()

        options = neighbours(state)

        for action, next_state in options:
            print(f"{action:5} -> {next_state}")

        choice = input("\nMove: ").strip().upper()

        valid_moves = dict(options)

        if choice not in valid_moves:
            print("That move is not legal.")
            continue

        state = valid_moves[choice]

    print()
    render(state)
    print("\nGoal reached.")
```

Then:

```python
play()
```

Now we have a complete manual problem-solving system.

The **computer** supplies:

```text
representation
constraints
legal next states
goal test
```

The **human** supplies:

```text
which legal state to choose next
```

That division is exactly what we want at the end of Week 2.

```mermaid
flowchart LR
    S["Current state"] --> N["Generate legal next states"]
    N --> H["Human chooses one"]
    H --> S2["New state"]
    S2 --> G{"Goal?"}
    G -->|"No"| N
    G -->|"Yes"| DONE["Stop"]
```

<sub><em>Figure 7. Week 2 stops with the human selecting between legal successor states. In Week 3, the human choice will be replaced by explicit search strategies. Diagram created for this Wiki; no external image licence is used.</em></sub>

### What have we actually built?

We have built something more important than it may first appear.

The program can now describe a **search problem**.

It has a computational representation of:

- the state
- the initial state
- the goal
- the available actions
- the constraints
- the transition function
- the goal test

If a later algorithm asks:

```text
What can I do from this state?
```

the Week 2 code already knows how to answer.

### What have we deliberately not built?

There is no:

```text
BFS
DFS
queue
stack
heuristic
```

There is not even a rule saying which neighbour should be preferred.

That omission is deliberate.

Look at:

```python
options = neighbours(state)
```

Suppose it returns:

```text
UP    -> (1, 3)
LEFT  -> (2, 2)
RIGHT -> (2, 4)
```

The problem representation says:

> these three choices are legal.

It does **not** say:

> choose RIGHT.

That is a separate problem.

### A useful software-design point

This separation is useful beyond teaching.

The maze representation should not care whether it is eventually searched using:

- breadth-first search
- depth-first search
- a heuristic method
- or a human pressing keys

The problem definition and the search strategy can be separate pieces of software.

That means the same Week 2 maze can survive into later weeks.

Week 3 can replace:

```python
choice = input(...)
```

with explicit frontier-management strategies.

Week 4 can reuse the same states again and add information about which states appear closer to the goal.

The problem stays the same.

The strategy changes.

### Try changing the representation

Before adding any search algorithm, make one structural modification.

For example:

- move a wall
- change the goal
- enlarge the maze
- add another blocked cell

Then ask:

> Which parts of the code changed?

The answer should mostly be the **problem data**, not the machinery that generates neighbours.

That is evidence that the representation has been separated reasonably well from the operations performed on it.

### A more interesting extension · add a key

If we later add:

```text
K = key
D = locked door
```

the state probably cannot remain:

```text
(row, column)
```

because:

```text
standing beside the door without the key
```

and:

```text
standing beside the door with the key
```

lead to different legal actions.

The representation may need to become:

```text
(row, column, has_key)
```

This is an excellent test of whether we understand the state rather than merely the picture.

> [!NOTE]
> **Do not add the key during the first build unless the basic representation is already clear.**
>
> It is an extension for probing the concept, not a reason to make the starter example complicated.

---

### Why this matters this week

The build makes one distinction concrete:

> **a problem representation is not a search strategy.**

Our program can tell us every legal state that can come next.

It cannot yet decide which one deserves attention first.

So we have reached the exact boundary we wanted for Week 2:

**`REPRESENTATION`**  
the maze exists as data

**`TRANSITION`**  
`neighbours(state)` generates legal next states

**`SEARCH SPACE`**  
repeated transitions define all of the positions the agent could potentially reach

The missing piece is no longer vague.

It is visible in one line of the program:

```python
choice = input("\nMove: ")
```

Right now, a human chooses.

Next week, the machine will.

---

## The three ideas, as a reference

All four sections have been building the same structure.

**`REPRESENTATION`**

What information about the problem is present in a state?

Farmer Jones uses:

```text
(Farmer, Wolf, Goat, Cabbage)
```

The maze uses:

```text
(row, column)
```

**`TRANSITION`**

Which legal action can turn one state into another?

Farmer Jones uses river-crossing operators.

The maze uses:

```text
UP
DOWN
LEFT
RIGHT
```

**`SEARCH SPACE`**

What possibilities exist when those legal transitions are connected together?

For Farmer Jones we drew the graph explicitly.

For the maze, every open cell and legal move implicitly creates the same kind of graph.

> [!IMPORTANT]
> **Week 2 is not about finding the cleverest path.**
>
> It is about constructing a problem in which the idea of a path is computationally meaningful.

---

## Before Week 3

Our Week 2 program now reaches a point like this:

```text
Current state: (2, 3)

Legal next states:

UP    -> (1, 3)
LEFT  -> (2, 2)
RIGHT -> (2, 4)
```

The problem representation has done its job.

But the machine still has no basis for deciding which legal option to explore.

So the Week 3 question is:

> **If the machine has no hint about which direction is better, which state should it try first?**

That is where **blind search** begins.

We will run **breadth-first search and depth-first search on the same maze** and watch how two simple choices about exploration produce very different behaviour.

---

## Quick revision

If you can answer these without reopening the page, you have the core of Week 2.

1. **[WK-02-01]** Why is the real-world problem not the same thing as its computational representation?
2. What information must usually be defined before a problem can be searched?
3. **[WK-02-02]** Why is `(S,S,S,S)` a useful representation of the Farmer Jones start state?
4. What is the difference between an **operator**, its **precondition**, and its **effect**?
5. Why are some of the 16 possible Farmer Jones tuples excluded from the searchable state space?
6. What does an edge mean in the Farmer Jones state-space graph?
7. **[WK-02-03]** Why can Farmer Jones and a maze be treated as the same kind of computational problem?
8. Why might adding a key to a maze force us to change the state from `(row, column)` to `(row, column, has_key)`?
9. **[WK-02-04]** What does `neighbours(state)` provide — and what decision does it deliberately not make?
10. What exactly is missing at the end of Week 2 that Week 3 will supply?

---

## Sources and development notes

### CT319 source material

The Week 2 representation terminology and Farmer Jones example are aligned with the existing CT319 *Introduction to AI* lecture material on Canvas, particularly its sections on:

- intelligent problem solving
- problem representation and reasoning
- properties of a useful representation
- states and operators
- Farmer Jones / river crossing
- safe and unsafe states
- state-space search

The Wiki develops only the parts we want to highlight in the live class rather than reproducing the whole formal lecture.

### Diagrams

Figures 1–7 are diagrams **created for this Wiki**. They use no external image licence.

The Farmer Jones state-space diagram is reconstructed from the problem definition and legal state transitions rather than copied from the Canvas slides.

### Week 2 build

The maze and Python example are **CT319 teaching artefacts created for this Wiki**.

The maze is deliberately intended to survive into:

- **Week 3** — BFS versus DFS
- **Week 4** — heuristic guidance

The code stops before any search strategy is implemented.

---

<sub>[← Home](Home) · [↑ Back to top](#week-02-problems-states-and-search)</sub>
