### CT319 Artificial Intelligence

[Home](Home)

---

**[Week 1 · What is AI?](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/)**

<sub>Can a machine appear intelligent without understanding anything?</sub>

- [ELIZA](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#eliza--when-a-machine-appears-to-listen)
- [What are we testing?](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#what-exactly-are-we-testing)
- [Turing's imitation game](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#turings-imitation-game)
- [The experiment](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#the-experiment-we-are-about-to-run)
- [Set up your machine](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#set-up-your-machine)
- [Run it, change one thing](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#run-it-change-one-thing-run-it-again)
- [What does it prove?](https://cs-universityofgalway-teaching.github.io/CT319-2627/weeks/week-01/#what-does-this-actually-prove)

---

**[Week 2 · Problems, states and search](Week-02-Problems-states-and-search)**

<sub>How do you turn a messy problem into something a machine can search?</sub>

- [Representation](Week-02-Problems-states-and-search#wk-02-01-representation--what-does-the-machine-actually-need-to-know)
- [Farmer Jones](Week-02-Problems-states-and-search#wk-02-02-farmer-jones--turning-a-story-into-states)
- [A maze](Week-02-Problems-states-and-search#wk-02-03-a-maze--the-same-idea-in-disguise)
- [Build a searchable problem](Week-02-Problems-states-and-search#wk-02-04-build-a-searchable-problem--but-do-not-solve-it-yet)
- [Quick revision](Week-02-Problems-states-and-search#quick-revision)

---

**[Week 3 · Blind search](Week-03-Blind-search)**

<sub>If the machine has no clue which direction is better, what should it try first?</sub>

- [The frontier](Week-03-Blind-search#wk-03-01-the-frontier--what-does-next-actually-mean)
- [Breadth-first search](Week-03-Blind-search#wk-03-02-breadth-first-search--what-if-we-explore-everything-nearby-first)
- [Depth-first search](Week-03-Blind-search#wk-03-03-depth-first-search--what-if-we-commit-to-one-possibility)
- [Same maze, different rule](Week-03-Blind-search#wk-03-04-same-maze-different-rule--what-did-the-strategy-change)
- [Quick revision](Week-03-Blind-search#quick-revision)

---

**[Week 4 · Heuristics](Week-04-Heuristics)**

<sub>Can a useful guess save us from searching everything?</sub>

- [A hint](Week-04-Heuristics#wk-04-01-a-hint--what-information-was-missing-from-blind-search)
- [The same maze, with a hint](Week-04-Heuristics#wk-04-02-the-same-maze-now-with-a-hint)
- [Hill climbing](Week-04-Heuristics#wk-04-03-hill-climbing--what-if-we-always-take-the-better-neighbour)
- [When a hint misleads](Week-04-Heuristics#wk-04-04-a-useful-hint-can-still-mislead)
- [Quick revision](Week-04-Heuristics#quick-revision)

---

**[Week 5 · Local search and getting stuck](Week-05-Local-search-and-getting-stuck)**

<sub>How can a local search escape when immediate improvement is not enough?</sub>

- [Getting stuck](Week-05-Local-search-and-getting-stuck#wk-05-01-getting-stuck--local-best-is-not-global-best)
- [Try somewhere else](Week-05-Local-search-and-getting-stuck#wk-05-02-try-somewhere-else--does-the-starting-point-decide-where-we-finish)
- [Change what "nearby" means](Week-05-Local-search-and-getting-stuck#wk-05-03-change-what-nearby-means--variable-neighbourhood-search)
- [Simulated annealing](Week-05-Local-search-and-getting-stuck#wk-05-04-sometimes-go-the-wrong-way--simulated-annealing)
- [Three ways to escape](Week-05-Local-search-and-getting-stuck#three-ways-to-escape)
- [Quick revision](Week-05-Local-search-and-getting-stuck#quick-revision)

---

**[Week 6 · Evolution and collective intelligence](Week-06-Evolution-and-collective-intelligence)**

<sub>What changes when the search stops betting on one solution?</sub>

- [More than one candidate](Week-06-Evolution-and-collective-intelligence#wk-06-01-more-than-one-candidate--why-search-with-a-population)
- [Evolve a solution](Week-06-Evolution-and-collective-intelligence#wk-06-02-evolve-a-solution--selection-crossover-and-mutation)
- [When evolution goes wrong](Week-06-Evolution-and-collective-intelligence#wk-06-03-when-evolution-goes-wrong--why-diversity-matters)
- [No leader required](Week-06-Evolution-and-collective-intelligence#wk-06-04-no-leader-required--how-can-a-colony-search)
- [The Population Lab](Week-06-Evolution-and-collective-intelligence#the-population-lab)
- [Quick revision](Week-06-Evolution-and-collective-intelligence#quick-revision)

---

**[Week 7 · Search checkpoint](Week-07-Search-checkpoint)**

<sub>Can you recognise the idea when the algorithm name is removed?</sub>

- [The story so far](Week-07-Search-checkpoint#wk-07-01-the-story-so-far--what-changed-each-week)
- [Algorithm detective](Week-07-Search-checkpoint#wk-07-02-algorithm-detective--what-clues-tell-you-what-is-happening)
- [Predict before you run](Week-07-Search-checkpoint#wk-07-03-predict-before-you-run--what-will-the-algorithm-do-next)
- [Final check](Week-07-Search-checkpoint#wk-07-04-final-check--what-are-the-traps-to-avoid)
- [After the checkpoint](Week-07-Search-checkpoint#after-the-checkpoint)

---

**[Week 8 · Learning from data](Week-08-Learning-from-data)**

<sub>What does it mean for a machine to learn?</sub>

- [From rules to learning](Week-08-Learning-from-data#wk-08-01-from-rules-to-learning--what-changes-when-the-machine-learns-from-experience)
- [Data becomes evidence](Week-08-Learning-from-data#wk-08-02-data-becomes-evidence--what-exactly-do-we-give-the-learner)
- [Learning from answers](Week-08-Learning-from-data#wk-08-03-learning-from-answers--what-does-supervised-learning-look-like)
- [Different feedback](Week-08-Learning-from-data#wk-08-04-different-feedback--what-does-the-learner-actually-receive)
- [Learning is not remembering](Week-08-Learning-from-data#wk-08-05-learning-is-not-remembering--how-do-we-know-the-model-learned-something-useful)
- [Quick revision](Week-08-Learning-from-data#quick-revision)

---

**[Week 9 · Classification](Week-09-Classification)**

<sub>How can a machine decide which category a new example belongs to?</sub>

- [From examples to categories](Week-09-Classification#wk-09-01-from-examples-to-categories--what-are-we-asking-the-machine-to-learn)
- [Ask the neighbours](Week-09-Classification#wk-09-02-ask-the-neighbours--how-does-knn-make-a-decision)
- [Learn the rules instead](Week-09-Classification#wk-09-03-learn-the-rules-instead--what-does-a-decision-tree-do-differently)
- [Good on what data?](Week-09-Classification#wk-09-04-good-on-what-data--did-the-classifier-actually-learn)
- [Representation first](Week-09-Classification#wk-09-05-representation-first--what-does-the-classifier-actually-see)
- [Live demo companion](Week-09-Classification-demo)

---

**[Week 10 · Clustering and recommendation](Week-10-Clustering-and-recommendation)**

<sub>Can a machine discover useful structure when nobody tells it the correct groups?</sub>

- [Remove the labels](Week-10-Clustering-and-recommendation#wk-10-01-remove-the-labels--what-can-the-machine-still-see)
- [Move the centres](Week-10-Clustering-and-recommendation#wk-10-02-move-the-centres--how-does-k-means-discover-groups)
- [When groups are not blobs](Week-10-Clustering-and-recommendation#wk-10-03-what-if-the-groups-are-not-blobs--does-every-algorithm-see-the-same-structure)
- [Where recommendations come from](Week-10-Clustering-and-recommendation#wk-10-04-people-who-liked-this-also-liked--where-do-recommendations-come-from)
- [Useful or misleading pattern](Week-10-Clustering-and-recommendation#wk-10-05-useful-pattern-or-misleading-pattern--what-can-go-wrong)

---

**[Week 11 · Trustworthy AI](Week-11-Trustworthy-AI)**

<sub>When should we trust an AI system?</sub>

- [Accurate, but trustworthy?](Week-11-Trustworthy-AI#wk-11-01-accurate-but-trustworthy--is-good-performance-enough)
- [Where unfairness enters](Week-11-Trustworthy-AI#wk-11-02-the-data-were-biased-before-the-model-arrived--where-can-unfairness-enter)
- [Just because we can collect it](Week-11-Trustworthy-AI#wk-11-03-just-because-we-can-collect-it--how-much-data-should-an-ai-system-use)
- [Why did the model say no?](Week-11-Trustworthy-AI#wk-11-04-why-did-the-model-say-no--what-does-transparency-actually-require)
- [Who is accountable?](Week-11-Trustworthy-AI#wk-11-05-from-principles-to-responsibility--who-is-accountable)
- [Final question](Week-11-Trustworthy-AI#final-question)

---

<sub>Formal slides and notes are on **Canvas**. This wiki is the companion material.</sub>

<sub>[Teaching pages](https://cs-universityofgalway-teaching.github.io/CT319-2627/) · [Search Lab](https://cs-universityofgalway-teaching.github.io/CT319-2627/search-lab/)</sub>
