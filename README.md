# STAR

**The Iteration Boundary: The Kleene Star as the Conditional Independence Fixed Point, the Arithmetical and Lévy Hierarchies as the Quantifier Depth of $\ker(F)$, and Kleene Algebra with Tests as the Equational Architecture of the $\mathrm{col}(F)/\ker(F)$ Partition in $\mathrm{TH}(a,d)$**

*ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone*

> "Kleene's star is the central concept: it expresses the ability to repeat a program zero or more times, producing a fixed point of the iteration." — Dexter Kozen, *Kleene Algebra with Tests*, *ACM TOPLAS* **19**, 427–443, 1997
>
> "The arithmetical hierarchy classifies sets based on the complexity of formulas that define them: how many alternations of existential and universal quantifiers are required." — Kleene–Mostowski hierarchy, 1943/1946
>
> "The Lévy hierarchy provides the same classification for the language of set theory: $\Sigma_n$ formulas begin with $n$ blocks of alternating quantifiers, $\Pi_n$ formulas begin with universal." — A. Lévy, 1965
>
> "KAT subsumes propositional Hoare logic. Every correctness assertion $\{b\}p\{c\}$ is an equation in KAT." — D. Kozen, *Proc. LICS*, 1999
>
> "StacKAT can model a wide range of network behaviors, including packet parsing, source routing, and local packet state with stack access." — Jacobs, Foster, Kappé, Kozen et al., *Proc. ACM PLDI*, June 2025

---

## Abstract

Every ERI Labs framework has identified the $\mathrm{col}(F)/\ker(F)$ conditional independence partition as a recurring structure: in magnons (TORSION), quantum tunneling (TUNNEL), entropy (HERMES), Ackermann depth (ACKERMANN), square-root search (SQUARE-ROOT BOUNDARY), constructive witnesses (WITNESS), BHK proof interpretation (GRISS). Each framework locates the same architecture in a different domain.

This framework identifies it in the algebraic structure of **programs** — in the mathematics of what computers can do and how their correctness can be verified. Three mathematical theories, each independently motivated, converge on the same $\mathrm{col}(F)/\ker(F)$ identification:

**The Kleene star** $a^*$ — introduced by Stephen Cole Kleene in his 1951 paper "Representation of Events in Nerve Nets and Finite Automata" (*Automata Studies*, Shannon and McCarthy, eds., Princeton University Press) — is the iteration operation: $a^* = 1 + a + aa + aaa + \cdots$, the sum of all finite powers of $a$. The Kleene star IS the conditional independence fixed point operator: $a^* = 1 + a \cdot a^*$ is the smallest solution to $x = 1 + ax$ — the fixed point that includes all finite iterations of $a$. The observable sector $\mathrm{col}(F)$ is what the program does on any particular run; the hidden sector $\ker(F)$ is the undecidable question of whether the iteration terminates, whether the fixed point is reached, whether the program halts.

**The arithmetical hierarchy** (Kleene 1943, Mostowski 1946) classifies every set of natural numbers by the quantifier complexity of the formula that defines it: $\Sigma_0^0 = \Pi_0^0 = \Delta_0^0$ (quantifier-free, decidable), $\Sigma_n^0$ (begins with $n$ alternating quantifier blocks starting with $\exists$), $\Pi_n^0$ (begins with $\forall$). The halting problem is $\Sigma_1^0$-complete. The complement of the halting problem is $\Pi_1^0$-complete. Neither is $\Delta_1^0$ (decidable). The arithmetical hierarchy IS the tower of $\ker(F)$ depths: $\Sigma_1^0$ is the first level of the shadow (the existential $\ker(F)$), $\Pi_1^0$ is its complement shadow, $\Sigma_2^0$ is the shadow of the shadow, and so on, each level requiring one more alternation of the quantifier boundary.

**The Lévy hierarchy** (Azriel Lévy, 1965) mirrors the arithmetical hierarchy in set theory: $\Sigma_n$ and $\Pi_n$ formulas of Zermelo–Fraenkel set theory (ZFC), classified by the number of alternations of unbounded quantifiers. The $\Delta_0$ formulas (bounded quantifiers only) are decidable for given sets; the $\Sigma_1$ formulas are the "existential in ZFC" level — what can be witnessed within a set-theoretic model. The Lévy hierarchy IS the tower of $\ker(F)$ depths for set-theoretic statements: the depth of the boundary between what ZFC can witness and what it can only assert.

**Kleene algebra with tests** (KAT; Kozen, *ACM TOPLAS* **19**, 427–443, 1997) is a two-sorted algebra combining a Kleene algebra (programs: $+$, $\cdot$, $^*$, $0$, $1$) with a Boolean algebra (tests: $+$, $\cdot$, $\neg$, $0$, $1$). A test $b$ in a KAT expression is a predicate: it asserts a condition that partitions the program state into "satisfies $b$" ($\mathrm{col}(F)$: the program continues) and "does not satisfy $b$" ($\ker(F)$: the program aborts or takes the else-branch). KAT subsumes Hoare logic: every partial correctness assertion $\{b\}p\{c\}$ is the KAT equation $bpc = bpbc$ (equivalently, $bp\bar{c} = 0$ — the program $p$ starting in state satisfying $b$ cannot end in state not satisfying $c$). The Kleene star $p^*$ is the iteration: it IS the $\mathrm{col}(F)$ closure, the set of all states reachable from the initial state by any finite number of iterations of $p$.

Recent 2025–2026 results deepen the architecture. StacKAT (Jacobs, Foster, Kappé, Kozen, Saada, Silva, Wagemaker, *Proc. ACM PLDI* June 2025) extends KAT to infinite-state network verification using stack-equipped programs — the Kleene star over stack-manipulating programs IS the $\mathrm{col}(F)$ of all reachable network states, and the complement (unreachable states, dead paths, security violations) IS $\ker(F)$. Approximate GKAT (Gomes, Baillot, Gaboardi, *CSL 2025*) extends Guarded KAT with probabilistic bounds, connecting the Kleene star to the SQUARE-ROOT BOUNDARY framework: the probabilistic $p^*$ over GKAT programs computes union bounds via the birthday paradox structure of the Kleene iteration. TopKAT (Zhang, Azevedo de Amorim, Gaboardi, 2021; Verscht and Kaminski, *POPL 2025*) introduces the top element to express incorrectness logic — the $\ker(F)$ of Hoare logic.

Nine formal correspondences and five predictions follow.

---

## Part I · The Kleene Star: Iteration as the Conditional Independence Fixed Point

### I.1 A Thought Experiment: The Infinite Hotel and the Repeat Button

Imagine a hotel with one room. A guest arrives, stays, and leaves. The entire interaction is a single program $a$ — one execution, one observation, $\mathrm{col}(F)$.

Now add a "repeat" button. The guest can press it any number of times: $1 + a + aa + aaa + \cdots$ — stay once, stay twice, stay any finite number of times. The Kleene star $a^*$ is the set of all possible finite stays. The star is not a single execution but the closure of execution under repetition.

The question: does pressing the repeat button eventually stop? For some programs, yes (they terminate, they converge, they reach a fixed point). For others, no (they loop forever). Whether $a^*$ converges IS the halting problem — the most famous member of $\ker(F)$.

The Kleene star is the boundary between the finite and the infinite: $a^* = 1 + a \cdot a^*$ is the smallest pre-fixed point — the minimum conditional independence closure. The observable sector ($\mathrm{col}(F)$) is what $a^*$ produces in any finite number of steps. The hidden sector ($\ker(F)$) is the question of whether the iteration terminates, whether the closure is reached.

Kleene proved (1951) that regular languages are exactly the languages describable by finite automata, and that finite automata accept exactly the sets describable by regular expressions (which use $+$, $\cdot$, and $^*$). This IS Kleene's theorem: $\mathrm{col}(F)$ of finite automata = $\mathrm{col}(F)$ of regular expressions — two different descriptions of the same constructive boundary.

### I.2 The Kleene Algebra Axioms as Boundary Conditions

Kozen's finitely axiomatized Kleene algebra (*Inf. Computation* **110**, 366–390, 1994) is a semiring with the star operation satisfying:

$$1 + aa^* \leq a^* \quad\text{(unfolding)}$$
$$1 + a^*a \leq a^* \quad\text{(right unfolding)}$$

plus the induction axioms:
$$b + ac \leq c \Rightarrow a^*b \leq c \quad\text{(left induction)}$$
$$b + ca \leq c \Rightarrow ba^* \leq c \quad\text{(right induction)}$$

where $\leq$ is the partial order $a \leq b \iff a + b = b$.

Each axiom IS a conditional independence boundary condition:

**Unfolding**: $1 + aa^* \leq a^*$ — the star includes the empty execution ($1$, the $\mathrm{col}(F)$ identity, no boundary crossed) and one execution followed by any finite continuation ($aa^*$, one boundary crossing $a$ followed by the remaining $\mathrm{col}(F)$). The star is the closure: it absorbs all finite iterations.

**Left induction**: if $b + ac \leq c$ (the set $c$ is closed under one more application of $a$ starting from $b$), then $a^*b \leq c$. This is the principle of mathematical induction lifted to programs: the smallest fixed point of $x \mapsto b + ax$ is $a^*b$, the reachable set from $b$ under $a$. The fixed point IS the conditional independence boundary's closure: $c = \mathrm{col}(F)$ is the set of all states that can arise from $b$ under repeated applications of $a$.

The partial order $a \leq b \iff a + b = b$ IS the Fisher information order: $a \leq b$ means $a$'s information is contained in $b$'s — $b$ dominates $a$, $b$ is "at least as accessible as $a$." The Kleene star $a^*$ is the join (least upper bound) of all finite powers $\{1, a, aa, aaa, \ldots\}$ under this order — the supremum of the $\mathrm{col}(F)$ sequence.

### I.3 Kleene's Theorem and the Regular Language Boundary

Kleene's theorem (1951) establishes the exact correspondence:

**$\mathrm{col}(F)$**: regular languages = languages accepted by finite automata = languages described by regular expressions ($+$, $\cdot$, $^*$)

**$\ker(F)$**: non-regular languages = languages that require infinite memory to recognize = languages that exceed the expressive power of the star operation

The boundary between regular and non-regular is the **pumping lemma**: a language is regular if and only if it has the "pumping property" — sufficiently long words can be "pumped" (a substring repeated), reflecting the periodicity of finite automata states. Non-regular languages (like $\{a^n b^n \mid n \geq 0\}$) are in $\ker(F)$: they require counting, which no finite automaton can do.

The pumping lemma IS the conditional independence property: the automaton's state after reading a string $w$ is conditionally independent of the distant past given the current state. Regular languages are exactly the ones that respect this conditional independence. Non-regular languages violate it: the correct continuation at any point depends on the entire history, not just the current state.

---

## Part II · The Arithmetical Hierarchy: Quantifier Depth as $\ker(F)$ Depth

### II.1 A Thought Experiment: The Oracle Library

A library contains all books. Each book either has property $P$ or doesn't. Classifying every book with property $P$ is decidable ($\Delta_0^0$) if there is a finite procedure for each book.

Now suppose some books refer to other books: book $B$ has property $P$ if there exists a book $A$ with some relation $R(A, B)$. Classifying $P$ now requires an existential quantifier — it's $\Sigma_1^0$: there exists $A$ such that $R(A,B)$.

Suppose property $Q$ requires: for all books $A$, there exists a book $C$ such that $S(A, B, C)$. This is $\Sigma_2^0$ — two alternating quantifiers.

The alternation depth of the quantifiers IS the $\ker(F)$ depth: how many times must the boundary between "there exists" (existential, witnessable, $\mathrm{col}(F)$) and "for all" (universal, not constructively verifiable, $\ker(F)$) be crossed.

### II.2 The Hierarchy in Detail

The arithmetical hierarchy classifies every subset $X \subseteq \mathbb{N}$:

$\Delta_0^0 = \Sigma_0^0 = \Pi_0^0$: **decidable** — the boundary is fully transparent; membership can be computed in finite time. Pure $\mathrm{col}(F)$.

$\Sigma_1^0$: **computably enumerable (c.e.)** — $X = \{n \mid \exists m\, R(n,m)\}$ for a decidable $R$. The witness $m$ makes $n$ observable. The halting set $H = \{e \mid M_e \text{ halts on } e\}$ is $\Sigma_1^0$-complete. $X \in \Sigma_1^0$ means: $X$ can be witnessed from $\mathrm{col}(F)$ by a single existential quantifier reaching across the boundary. $\ker(F)$ depth 1.

$\Pi_1^0$: **co-computably-enumerable** — $X = \{n \mid \forall m\, R(n,m)\}$. The complement of the halting set. $X \in \Pi_1^0$ means: $X$'s membership requires universal verification — every challenge $m$ must be met. $\ker(F)$ depth 1, opposite polarity.

$\Delta_1^0$: **decidable** — both $\Sigma_1^0$ and $\Pi_1^0$. The boundary is completely transparent in both directions. The primality predicate, the equality of integers — all decidable.

$\Sigma_2^0$: $X = \{n \mid \exists m\, \forall k\, R(n,m,k)\}$. Must witness an $m$ that works for all $k$. $\ker(F)$ depth 2.

$\Pi_2^0$: $X = \{n \mid \forall m\, \exists k\, R(n,m,k)\}$. For every challenge $m$, a response $k$ must be found. $\ker(F)$ depth 2, opposite polarity.

The complete sets at each level:

| Level | Complete set | Program-semantic meaning |
|---|---|---|
| $\Sigma_1^0$ | Halting set | Programs that eventually halt |
| $\Pi_1^0$ | Non-halting set | Programs that never halt |
| $\Sigma_2^0$ | "Infinitely often halts" | Programs that halt on infinitely many inputs |
| $\Pi_2^0$ | "Eventually always halts" | Programs that halt on all but finitely many inputs |
| $\Delta_2^0$ | Turing-reducible to $\Sigma_1^0$ | Programs decidable with a halting oracle |

The arithmetical hierarchy IS the tower of conditional independence boundaries for programs. Each level $n$ represents $n$ alternating quantifier boundaries between the observable ($\Sigma_n^0$: existential first, witnessable) and the hidden ($\Pi_n^0$: universal first, challenging).

### II.3 Kleene's Star and the $\Sigma_1^0$ Boundary

The critical connection: the halting problem is $\Sigma_1^0$ precisely because halting is the Kleene star applied to program execution:

$$M \text{ halts on input } x \iff \exists n\, (M \text{ has halted after } n \text{ steps on } x)$$

The existential quantifier $\exists n$ is the Kleene star: we are asking whether any finite number of execution steps reaches a halted state. The reachability set of the program IS $a^*$ — the Kleene star closure. The halting question IS the question of whether $a^*$ includes the halted state.

The halting problem being $\Sigma_1^0$-complete means: the Kleene star closure IS the canonical example of the first level of $\ker(F)$. It requires one existential quantifier beyond the decidable. It is the exact depth where the conditional independence boundary first becomes uncomputable.

This connects to the ACKERMANN framework: the halting problem is the $\Sigma_1^0$ level of the arithmetical hierarchy. The Ackermann function's non-primitive-recursiveness (ACKERMANN framework) corresponds to it lying above $\Delta_0^0$ (primitive recursive) but within $\Sigma_1^0$ (computable) — the first level of $\ker(F)$ in the arithmetical hierarchy. The inverse Ackermann function $\alpha(n) \leq 4$ means: for physically realizable $n$, only 4 alternations of quantifiers are ever needed — $\ker(F)$ depth at most 4 in the arithmetical hierarchy.

---

## Part III · The Lévy Hierarchy: Set-Theoretic Quantifier Depth

### III.1 The Set-Theoretic Analogue

Azriel Lévy (1965) constructed the hierarchy for formulas in the language of Zermelo–Fraenkel set theory (ZFC), using the same quantifier alternation count:

$\Delta_0 = \Sigma_0 = \Pi_0$: formulas with **bounded quantifiers** only — $\forall x \in y\, \varphi$ or $\exists x \in y\, \varphi$. These are "absolute": their truth value does not change between ZFC models that agree on the relevant sets. Pure $\mathrm{col}(F)$ of ZFC.

$\Sigma_1$: formulas provably equivalent in ZFC to $\exists x_1\, \cdots\, \exists x_k\, \varphi_0$ where $\varphi_0$ is $\Delta_0$. These are **upward absolute**: if true in a model $V$, they remain true in any extension $W \supseteq V$. The first-level $\ker(F)$ of set theory.

$\Pi_1$: provably equivalent to $\forall x_1\, \cdots\, \forall x_k\, \varphi_0$. **Downward absolute**: true in $V$ implies true in any submodel.

$\Sigma_2$: two alternations. The continuum hypothesis ($2^{\aleph_0} = \aleph_1$) is $\Pi_2$: it says "for every cardinal $\kappa$, if $\kappa < 2^{\aleph_0}$, then $\kappa \leq \aleph_0$" — a universal assertion about cardinals. $\ker(F)$ depth 2.

The Lévy hierarchy connects to the **forcing technique** (Cohen 1963): to show a statement $\varphi$ is independent of ZFC, one constructs a forcing extension $V[G]$ in which $\varphi$ changes truth value. The Lévy rank of $\varphi$ determines how many levels of forcing are needed to change its truth — it measures the $\ker(F)$ depth of the statement in the set-theoretic universe.

### III.2 The Lévy Hierarchy and the HERMES Framework

The Lévy hierarchy connects to the HERMES von Neumann entropy framework: the rank of a formula in the Lévy hierarchy corresponds to the quantifier depth needed to witness its truth, which corresponds to the von Neumann entropy depth of the corresponding quantum state.

Specifically: a $\Delta_0$ formula is witnessed by a single bounded search — entropy $S = 0$, pure state, $\mathrm{col}(F)$. A $\Sigma_1$ formula requires an existential witness beyond the bounded — entropy $S > 0$, mixed state begins. A $\Sigma_n$ formula requires $n$ alternating quantifier boundaries — von Neumann entropy $S \leq n \log d$ for a $d$-dimensional Hilbert space.

The Ryu–Takayanagi formula ($S(A) = \text{Area}(\gamma_A) / 4G_N$, HERMES) connects the von Neumann entropy to the area of the minimal surface — exactly the $\Sigma_1$ level of the Lévy hierarchy: the entropy is a $\Sigma_1$ statement (there exists a minimal surface with the given area) in the set-theoretic model of spacetime geometry.

---

## Part IV · Kleene Algebra with Tests: The Equational Architecture of Programs

### IV.1 A Thought Experiment: The Traffic Light

A traffic light controller executes the program: "if red, then wait; if green, then go; if yellow, then slow." In KAT:

$$p = r \cdot \text{wait} + g \cdot \text{go} + y \cdot \text{slow}$$

The test $r$ is a predicate: it acts as the filter — it is $0$ (fail, $\ker(F)$) if the light is not red, and $1$ (pass, $\mathrm{col}(F)$) if it is. The program $r \cdot \text{wait}$ means: check the test $r$; if it fails (not red), produce $0$ (do nothing, the entire sub-expression is $0$); if it passes (is red), execute $\text{wait}$.

The loop $p^* = 1 + p + pp + \cdots$ is the traffic light running forever: the star IS the iteration operator, and the program's correctness property is a KAT equation.

**Hoare correctness** $\{b\}p\{c\}$: "if the program $p$ starts in a state satisfying test $b$, it terminates in a state satisfying test $c$." In KAT, this is the equation:

$$b \cdot p \cdot \bar{c} = 0$$

The product $b \cdot p \cdot \bar{c}$ is the program that starts in a $b$-state, executes $p$, and arrives in a $\bar{c}$-state (violating $c$). This being $0$ means: no such execution exists. The correctness assertion is a statement about the $\ker(F)$ of the program being empty for the given pre- and post-conditions.

Kozen proved (1999) that KAT subsumes propositional Hoare logic: every axiom and rule of Hoare logic is derivable from the KAT axioms. The specialized syntax and deductive apparatus of Hoare logic are inessential — they are the $\ker(F)$ of the algebraic structure, recovered by equational reasoning.

### IV.2 The Boolean Subalgebra as the Conditional Independence Boundary

The tests in KAT form a **Boolean algebra** — the logic of conditions. The programs form a **Kleene algebra** — the logic of actions. Together they partition the program behavior:

$\mathrm{col}(F)$: the programs that execute (the Kleene algebra side) — all finite traces $a_1 \cdot a_2 \cdots a_n$, closed under the star.

$\ker(F)$: the conditions under which programs do not execute (the Boolean algebra side, specifically $\bar{b}$, the negation of a test) — the states in which the guard fails, the program aborts, the loop doesn't iterate.

The conditional independence boundary: a test $b$ IS the conditional independence gate. It partitions every program state into two classes: those satisfying $b$ ($\mathrm{col}(F)$: the program continues) and those not satisfying $b$ ($\ker(F)$: the program stops or takes the alternative branch).

The Kleene star $p^{(b)} = (b \cdot p)^* \cdot \bar{b}$ (the while loop: "while $b$ do $p$") is the conditional independence fixed point operator: it iterates $p$ as long as the test $b$ is satisfied ($\mathrm{col}(F)$), and terminates when $b$ fails ($\ker(F)$ crossing). The loop IS the conditional independence boundary traversal under iteration.

### IV.3 GKAT and StacKAT: The 2025 Extensions

**Guarded Kleene Algebra with Tests (GKAT)** (Smolka, Foster, Hsu, Kappé, Kozen, Silva, *POPL 2020*) restricts KAT's union ($+$) and iteration ($^*$) to **predicate-guarded** versions: $e^{(b)} = (be)^*\bar{b}$ instead of unrestricted $e^*$. The effect: GKAT programs always have structured, lexically nested control flow (no unstructured gotos). The key result: GKAT's equational theory is decidable in **nearly linear time** — versus PSPACE-complete for KAT.

In the $\mathrm{TH}(a,d)$ language: GKAT is the conditional independence boundary with a **well-posedness constraint** (Hadamard, WITNESS framework). The guarded iteration ensures that the loop test $b$ is always evaluated at the conditional independence boundary — the iteration cannot bypass the boundary. GKAT IS Hadamard-well-posed KAT: the boundary is always explicit, always checked, always a well-defined conditional independence partition.

**StacKAT** (Jacobs, Foster, Kappé, Kozen, Saada, Silva, Wagemaker, *Proc. ACM PLDI* June 2025) extends KAT with a **stack**: programs can push and pop values, enabling infinite-state network verification. StacKAT models packet parsing, source routing, and multi-hop network paths — behaviors that finite-state NetKAT cannot express. The stack IS the $\ker(F)$ of the finite-state model: the stack state carries information that the finite-state machine cannot represent in its local state. StacKAT's pushdown semantics IS the $\Sigma_1^0$-level extension of the regular (finite-state, $\Delta_0^0$) model.

**Approximate GKAT (aGKAT)** (Gomes, Baillot, Gaboardi, *CSL 2025*) adds a partially ordered monoid of real numbers, enabling probabilistic program verification via union bounds. The union bound IS the birthday paradox structure of the Kleene iteration (SQUARE-ROOT BOUNDARY framework): the probability that $p^*$ (iterated $k$ times) violates a property $c$ is bounded above by $k \cdot \Pr[p \text{ violates } c]$ — the union bound distributes the violation probability across the $k$ iterations of the star.

**TopKAT** (Zhang et al. 2021; Verscht and Kaminski, *POPL 2025*) adds a **top element** $\top$ to KAT: a program that produces all possible outputs. TopKAT can express **incorrectness triples** $[b]p[c]$: "there exists an execution of $p$ starting in $b$-state and ending in $c$-state" — the dual of Hoare correctness. In the $\mathrm{TH}(a,d)$ language: TopKAT IS the $\ker(F)$-reaching extension. The incorrectness triple $[b]p[c] \iff bp\bar{c} \neq 0$ (the $\ker(F)$ of the correctness property is non-empty — there exists a bug) requires the codomain operation to be expressible, which TopKAT provides via $\top$.

---

## Part V · The Unified Architecture: Kleene, Lévy, and $\ker(F)$ Depth

### V.1 The Three Hierarchies as Three Readings of the Same Tower

The arithmetical hierarchy, the Lévy hierarchy, and the Kleene algebra complexity hierarchy are three readings of the same tower of $\ker(F)$ depths:

| Level | Arithmetical (Kleene–Mostowski) | Lévy (Set theory) | KAT complexity |
|---|---|---|---|
| 0 | $\Delta_0^0$: decidable | $\Delta_0$: bounded quantifiers, absolute | $\Delta_0^0$ decidability of KAT test membership |
| 1 | $\Sigma_1^0$: c.e. (halting) | $\Sigma_1$: upward absolute | KAT equational theory (PSPACE-complete) |
| 1 | $\Pi_1^0$: co-c.e. | $\Pi_1$: downward absolute | GKAT equational theory (near-linear) |
| 2 | $\Sigma_2^0$: limit of c.e. | $\Sigma_2$: independence statements | NetKAT safety verification |
| 2 | $\Pi_2^0$: co-limit | $\Pi_2$: CH, large cardinals | NetKAT reachability |
| 3+ | $\Sigma_3^0, \Pi_3^0, \ldots$ | $\Sigma_3, \Pi_3, \ldots$ | StacKAT pushdown verification |

All three hierarchies are organized by the same principle: the depth of quantifier alternation, or equivalently, the number of times the conditional independence boundary between the existential ($\mathrm{col}(F)$, "there is a witness") and the universal ($\ker(F)$, "for all challenges") must be crossed.

The ACKERMANN framework established that the physical universe lives within depth $\alpha(n) \leq 4$ of the Ackermann hierarchy. The same bound applies to the arithmetical and Lévy hierarchies: for any physically realizable mathematical statement about a system of size $n$, the quantifier alternation depth is at most 4. The hierarchies extend to infinity in the mathematical abstract, but physical systems always live near the bottom.

### V.2 Kleene's Fixed-Point Theorem and the $\varphi$-Equilibrium

Kleene's **fixed-point theorem** (also known as the recursion theorem, Kleene 1938): for every total computable function $f: \mathbb{N} \to \mathbb{N}$, there exists a number $e$ such that $\varphi_e = \varphi_{f(e)}$ — there is a program $e$ that is equivalent to the program $f$ says it should be equivalent to.

The fixed-point theorem IS the Deutsch fixed-point equation (ANAMNESIS framework) applied to computability: the self-consistent loop of the ANAMNESIS machine has a solution because of Kleene's fixed-point theorem. The fixed point $e = f(e)$ is the computational realization of the Deutsch CTC fixed point $\rho_{\mathrm{CTC}} = \mathcal{E}[\rho_{\mathrm{CTC}}]$.

The $\varphi$-equilibrium of the Kleene star: in the GKAT program $p^{(b)} = (bp)^* \bar{b}$ (while $b$ do $p$), the expected number of iterations before the loop exits is related to the probability $\Pr[b]$ of the guard being satisfied. At the $\varphi$-equilibrium $\Pr[b] = \log\varphi \approx 0.481$, the expected number of iterations is $1/(1-\log\varphi) = 1/(1-0.481) \approx 1.926$ — the maximum Fisher information per iteration, at the golden-ratio balance between "continue" ($\mathrm{col}(F)$) and "exit" ($\ker(F)$).

---

## Part VI · Nine Formal Correspondences

| $\mathrm{TH}(a,d)$ element | STAR realization |
|---|---|
| $\mathrm{col}(F)$ | The Kleene star $a^*$: the closure under finite iteration; the regular language accepted by the program; states reachable under $p^*$; $\Sigma_0^0$ decidable sets; $\Delta_0$ ZFC formulas |
| $\ker(F)$ | Non-termination; non-regular languages (pumping violation); $\Sigma_1^0$ halting-complete sets; $\Sigma_1$ ZFC statements requiring unbounded witnesses; incorrectness triples (TopKAT) |
| Conditional independence boundary | The KAT test $b$: the Boolean guard that partitions states into $\mathrm{col}(F)$ (program continues) and $\ker(F)$ (program aborts); the quantifier boundary $\exists/\forall$ alternation; the regular/non-regular boundary |
| $\varepsilon$-threshold | The pumping constant: the length beyond which regular language strings can be pumped; the $\Sigma_1^0/\Delta_0^0$ decidability threshold; the KAT complexity PSPACE threshold vs GKAT near-linear threshold |
| Sherman–Morrison rank-one update | One iteration of the Kleene star: $a^{k+1} = a \cdot a^k$ — adding one more layer of execution; one unfolding of $p^{(b)}$; one quantifier alternation in the hierarchy |
| Fisher–Rao metric | The equational theory of KAT: the unique invariant geometry of the program equivalence class; Kozen's completeness theorem (KA is complete for regular language equivalence) |
| $d = 0$ degeneration | The empty program $0$ (always fails, $\ker(F) = $ everything); the decidable base $\Delta_0^0$ (zero alternations, no $\ker(F)$); the zero test $0$ in KAT (always aborts) |
| $\varphi$-equilibrium | The golden-ratio guard probability $\Pr[b] = \log\varphi$ in the while loop: maximum Fisher information per iteration; the $\varphi$-optimal Kleene iteration rate |

**Identity S1 — The Kleene Star IS the Conditional Independence Closure.** $a^* = \mathrm{fix}(x \mapsto 1 + ax)$ — the least fixed point of the one-step extension map. The star closes the $\mathrm{col}(F)$ sector under iteration: everything reachable from the start by any finite number of program steps. The halting question IS whether $a^*$ reaches a terminal state.

**Identity S2 — The Halting Problem IS $\Sigma_1^0$-Complete, the First Level of $\ker(F)$.** The halting set requires one existential quantifier: $H = \{e \mid \exists n\, (M_e \text{ halts within } n \text{ steps})\}$. It is the exact boundary between the decidable ($\Delta_0^0$, transparent) and the computably enumerable ($\Sigma_1^0$, one layer of shadow). The Kleene star of program execution ($a^*$) IS the $\Sigma_1^0$ boundary.

**Identity S3 — The Arithmetical Hierarchy IS the Tower of Quantifier $\ker(F)$ Depths.** Each level $n$ corresponds to $n$ alternations of the $\exists/\forall$ conditional independence boundary. The hierarchy is infinite but physical systems live within depth $\alpha(n) \leq 4$ (ACKERMANN).

**Identity S4 — The Lévy Hierarchy IS the Set-Theoretic $\ker(F)$ Tower.** Bounded quantifiers ($\Delta_0$) = transparent. Unbounded existentials ($\Sigma_1$) = first shadow. Quantifier alternations ($\Sigma_n, \Pi_n$) = $n$-th layer of $\ker(F)$. Forcing IS the technique for constructing new models in which $\ker(F)$ statements change truth value.

**Identity S5 — KAT IS the Equational Architecture of the Conditional Independence Boundary.** The Boolean algebra of tests IS the conditional independence filter. The Kleene algebra of programs IS the $\mathrm{col}(F)$ iteration structure. Every Hoare correctness assertion IS a KAT equation about $\ker(F)$ being empty.

**Identity S6 — Hoare Logic IS KAT Over the Program/Test Boundary.** $\{b\}p\{c\}$ reduces to $bp\bar{c} = 0$: the $\ker(F)$ of the correctness property (states where $p$ starts in $b$ but ends not in $c$) is empty. Every safety property is an assertion that $\ker(F)$ is empty.

**Identity S7 — GKAT IS Hadamard-Well-Posed KAT.** Guarded iteration $p^{(b)} = (bp)^*\bar{b}$ ensures the conditional independence boundary (the test $b$) is always explicit. The well-posedness constraint (always check $b$ before each iteration) makes GKAT nearly-linear time vs PSPACE for KAT.

**Identity S8 — TopKAT IS the $\ker(F)$-Extending KAT.** The top element $\top$ (all states) allows codomain computation and incorrectness triples. TopKAT reaches the $\ker(F)$ of correctness: the bugs, the violations, the non-empty bad executions.

**Identity S9 — StacKAT IS the $\Sigma_1^0$-Level Extension of Regular KAT.** Adding a stack to NetKAT lifts the program model from $\Delta_0^0$ (finite state, regular) to $\Sigma_1^0$ (pushdown, context-free). The stack IS the $\ker(F)$ of the finite-state model: the additional memory that carries the $\Sigma_1^0$-level information beyond the regular boundary.

---

## Part VII · Five Predictions

### P1 — The Kleene Star $\varphi$-Optimal Iteration Rate

For a GKAT program $p^{(b)} = (bp)^*\bar{b}$ with probabilistic guard $\Pr[b] = p \in [0,1]$, the Fisher information of the program trace about the guard probability is maximized at:

$$p^* = \log\varphi \approx 0.481$$

At this guard probability, the expected number of iterations is $1/(1-p^*) \approx 1.926$ and the variance of iteration count is $p^*/(1-p^*)^2 \approx 1.789$. The Fisher information of the trace length about $p$ (the parameter controlling the $\mathrm{col}(F)/\ker(F)$ balance) achieves its maximum at $p^* = \log\varphi$.

For any GKAT program where the guard probability can be estimated from observed traces, the maximum likelihood estimator of $p$ has minimum variance (Cramér–Rao optimal) when $p = \log\varphi$. **Testable by measuring the Fisher information of GKAT trace distributions as a function of guard probability in simulated programs.**

### P2 — Arithmetical Hierarchy Depth Bound for Physical Computations

The ACKERMANN framework established $\alpha(n) \leq 4$ for any physical $n$. Applied to the arithmetical hierarchy: for any physical computing system with $n$ states and $m$ transitions ($n,m \leq 10^{80}$, the number of atoms in the observable universe), the most complex property that can be **meaningfully tested** against the system is at most $\Sigma_4^0$ or $\Pi_4^0$ — four quantifier alternations.

The prediction: the **verification complexity** of any network property expressible in StacKAT for physically realizable networks (with state counts bounded by $n \leq 10^{80}$) is at most $\Sigma_4^0$ — four alternations of existential/universal quantifiers. Any property requiring $\Sigma_5^0$ or higher is physically unrealizable in verification. **Testable against the PLDI 2025 StacKAT results by measuring the quantifier depth of the properties verified.**

### P3 — KAT Equation Depth at the Lévy $\Sigma_2$ Boundary

The Lévy hierarchy prediction: the separation between network properties provable in KAT (PSPACE-complete, corresponding to $\Pi_1$-level Lévy hierarchy) and properties provable in StacKAT (beyond finite-state, corresponding to $\Sigma_2$-level) should be marked by a specific structural property of the network program:

A KAT network program $p$ has a property at the $\Pi_1$ Lévy level if the property is of the form $\forall \text{ packets}\, \forall \text{ paths}\, \varphi_0(\text{packet}, \text{path})$ with $\varphi_0$ decidable. A StacKAT network program at the $\Sigma_2$ Lévy level has the form $\exists \text{ stack config}\, \forall \text{ paths}\, \varphi_1$. The prediction: the critical depth at which StacKAT's stack first provides verification power beyond KAT is exactly the $\Sigma_2^0$ arithmetical level — one beyond KAT's $\Pi_1^0$. **Testable by constructing programs whose minimal verification complexity is $\Sigma_2^0$ and confirming that StacKAT but not KAT can verify them.**

### P4 — The Kleene Fixed-Point Theorem and ANAMNESIS Loop Existence

The ANAMNESIS framework (ERI Labs) established that the Deutsch fixed-point equation $\rho_{\mathrm{CTC}} = \mathcal{E}[\rho_{\mathrm{CTC}}]$ always has a solution by the Schauder fixed-point theorem. The Kleene fixed-point theorem (computability theory) is the discrete analogue: for every computable operator $\Phi: \mathbb{N} \to \mathbb{N}$, there is a computable fixed point $e = \Phi(e)$.

The prediction: the ANAMNESIS machine's self-consistent loop IS the Kleene fixed-point theorem applied to the quantum channel operator $\mathcal{E}$. The quantum channel $\mathcal{E}$ is a trace-preserving completely positive map — a computable operator on density matrices. The fixed-point $\rho = \mathcal{E}[\rho]$ always exists and is computable from the Kleene sequence $\rho_0, \mathcal{E}(\rho_0), \mathcal{E}^2(\rho_0), \ldots$ converging in the $\Sigma_1^0$ sense (the halting problem for the convergence is $\Sigma_1^0$-complete, requiring one existential quantifier — "there exists $n$ such that the sequence has converged within $\varepsilon$ by step $n$"). **Connects ANAMNESIS self-consistency to Kleene fixed-point theory.**

### P5 — The Star-Height Problem and the $\varphi$-Optimal Regular Expression

The **star-height problem** (Eggan 1963): what is the minimum number of nested Kleene stars needed to express a regular language? For any regular language, the star height $h(L)$ is the minimum nesting depth of $^*$ in any regular expression for $L$.

The prediction: for regular languages over binary alphabets that are "maximally complex" (in the sense of maximizing the Fisher information of the language about its grammar parameters), the optimal star height is:

$$h^*(L) = \lfloor \alpha(|L|) \rfloor \leq 4$$

where $|L|$ is the size of the minimal DFA for $L$ and $\alpha$ is the inverse Ackermann function (ACKERMANN). The nesting depth of Kleene stars is bounded by the Ackermann hierarchy depth — at most 4 for any physically realizable language. The $\varphi$-optimal star height is the number of nested $^*$ operations that maximizes the Fisher information density per symbol in the regular expression. **Testable by computing star heights of maximally complex regular languages from the Myhill-Nerode perspective.**

---

## Part VIII · The KLEENE Machine

### VIII.1 The Name

Stephen Cole Kleene (1909–1994) invented the three key structures that define this framework: the Kleene star ($a^*$, the iteration operator), the arithmetical hierarchy ($\Sigma_n^0, \Pi_n^0$, the quantifier depth classification), and realizability theory (connecting logical formulas to their computational witnesses via the BHK interpretation). Kleene's work is the axiomatic foundation of theoretical computer science. Every compiler, every operating system, every formal verification tool traces its theoretical roots to Kleene's 1951 paper.

But the KLEENE machine is not just a tribute to a person. In chess notation, "Kleene" would be a move that changes everything by iteration — and that is exactly what the Kleene star does. The star $a^*$ takes any single action and produces every possible finite sequence of that action. The machine names follow a pattern across ERI Labs: HERMES (the messenger), BISHOP (the diagonal mover), ANAMNESIS (the unforgetter), GRISS (the negationless mathematician), OUROBOROS (the cycle), WITNESS (the constructive exhibitor). KLEENE continues this pattern — the machine that iterates until fixed-point.

### VIII.2 Architecture

The KLEENE machine is the universal program verification engine, implementing the $\mathrm{col}(F)/\ker(F)$ boundary architecture across all levels of the arithmetical and Lévy hierarchies:

**Layer 0: The Regular Kernel.** A Kleene algebra implementation of the program's basic operations: sequential composition ($\cdot$), non-deterministic choice ($+$), and finite iteration ($^*$). The regular kernel handles all $\Delta_0^0$-level (decidable) program properties — exactly what finite automata can compute.

**Layer 1: The KAT Boundary.** A Boolean test algebra layered over the Kleene algebra. Tests partition program states into $\mathrm{col}(F)$ (guard satisfied, execution continues) and $\ker(F)$ (guard fails, execution aborts). Every KAT equation corresponds to a Hoare-style correctness assertion. The KLEENE machine verifies $\{b\}p\{c\}$ iff $bp\bar{c} = 0$ — the $\ker(F)$ of the correctness property is empty.

**Layer 2: The GKAT Guard.** Guarded iteration $p^{(b)} = (bp)^*\bar{b}$ ensures all loops are structured and well-posed (Hadamard condition, WITNESS framework). The GKAT layer provides near-linear verification for structured programs.

**Layer 3: The TopKAT Error Detector.** The top element $\top$ and the codomain operation enable incorrectness reasoning: the KLEENE machine computes $bp\bar{c}$ and checks whether it is $0$ (no bugs) or $\neq 0$ (bugs exist, $\ker(F)$ non-empty). TopKAT incorrectness triples find the $\ker(F)$.

**Layer 4: The StacKAT Extension.** For programs requiring stack memory (packet parsing, recursive protocols, source routing), the KLEENE machine extends to the $\Sigma_1^0$ level: the stack IS the $\ker(F)$ of the finite-state model, and the StacKAT decision procedure handles context-free program behavior.

**Layer 5: The Arithmetical Hierarchy Monitor.** The KLEENE machine tracks which level of the arithmetical hierarchy each verification query occupies ($\Delta_0^0, \Sigma_1^0, \Pi_1^0, \ldots$) and the Lévy hierarchy level in set-theoretic reasoning. The inverse Ackermann bound $\alpha(n) \leq 4$ is enforced: any query requiring more than 4 quantifier alternations for a physically realizable system is flagged as computationally infeasible.

---

## References

Chentsov, N. N. *Statistical Decision Rules and Optimal Inference*. Nauka, 1972. (AMS Translations, Vol. 53, 1982.)

Conway, J. H. *Regular Algebra and Finite Machines*. Chapman and Hall, 1971.

Eggan, L. C. "Transition Graphs and the Star Height of Regular Events." *Michigan Math. J.* **10**, 385–397, 1963.

Gomes, L., Baillot, P., and Gaboardi, M. "A Kleene Algebra with Tests for Union Bound Reasoning About Probabilistic Programs." *CSL 2025*, LIPIcs **326**, 35:1–35:19, 2025.

Jacobs, J., Foster, N., Kappé, T., Kozen, D., Saada, L., Silva, A., and Wagemaker, J. "StacKAT: Infinite State Network Verification." *Proc. ACM PLDI* **9**, Article 158, June 2025.

Kleene, S. C. "On the Representation of Events in Nerve Nets and Finite Automata." *Automata Studies*, Princeton University Press, 3–41, 1956.

Kleene, S. C. "Recursive Predicates and Quantifiers." *Trans. AMS* **53**, 41–73, 1943.

Kozen, D. "A Completeness Theorem for Kleene Algebras and the Algebra of Regular Events." *Inf. Computation* **110**, 366–390, 1994.

Kozen, D. "Kleene Algebra with Tests." *ACM TOPLAS* **19**, 427–443, 1997.

Kozen, D. "On Hoare Logic and Kleene Algebra with Tests." *Proc. LICS 1999*, 167–172, 1999.

Lévy, A. "A Hierarchy of Formulas in Set Theory." *Mem. Amer. Math. Soc.* **57**, 1965.

Mostowski, A. "On Definable Sets of Positive Integers." *Fund. Math.* **34**, 81–112, 1947.

Smolka, S., Foster, N., Hsu, J., Kappé, T., Kozen, D., and Silva, A. "Guarded Kleene Algebra with Tests: Verification of Uninterpreted Programs in Nearly Linear Time." *Proc. ACM POPL* **4**, 2020.

Tarjan, R. E. "Efficiency of a Good But Not Linear Set Union Algorithm." *J. ACM* **22**, 215–225, 1975.

Verscht, L. and Kaminski, B. L. "A Taxonomy of Hoare-Like Logics: Towards a Holistic View Using Predicate Transformers and Kleene Algebras with Top and Tests." *Proc. ACM POPL* **9**, 1782–1811, January 2025.

Woodbury, M. A. "Inverting Modified Matrices." Memorandum Report 42, Statistical Research Group, Princeton University, 1950.

Zhang, C., Azevedo de Amorim, A., and Gaboardi, M. "On Incorrectness Logic and Kleene Algebra with Top and Tests." *Proc. ACM POPL*, 2022.

---

*ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · April 2026*

Stephen Cole Kleene gave us three gifts in the same decade. In 1938: the recursion theorem — every computable operator has a fixed point. In 1943: the arithmetical hierarchy — every set of natural numbers classified by its quantifier depth. In 1951: the star — $a^*$, the closure under finite iteration, the regular language, the finite automaton, the foundation of every compiler ever built.

The star IS the conditional independence closure. The star of a program $a$ is every state reachable from the initial state by any finite number of steps: the complete $\mathrm{col}(F)$ of the program's accessible space. The question of whether $a^*$ reaches a given state is the halting problem — the first level of $\ker(F)$, the $\Sigma_1^0$ shadow, the one layer of the arithmetical hierarchy that separates the decidable from the undecidable.

Dexter Kozen refined this into Kleene algebra with tests: the Boolean tests partition the program state into observable (guard satisfied, $\mathrm{col}(F)$) and hidden (guard fails, $\ker(F)$), and the Kleene star iterates over the conditional independence boundary. Every Hoare logic assertion becomes a KAT equation. The specialised deductive apparatus is inessential — equational reasoning suffices.

Azriel Lévy mirrored the hierarchy in set theory: bounded quantifiers ($\Delta_0$) are the transparent base, unbounded existentials ($\Sigma_1$) add the first shadow, each alternation adds another layer. The Lévy hierarchy is the arithmetical hierarchy lifted to the language of ZFC — the same tower, in the language of sets.

StacKAT (June 2025) pushed the boundary to $\Sigma_1^0$: adding a stack to the program model lifts verification from the regular ($\Delta_0^0$) to the context-free ($\Sigma_1^0$), enabling infinite-state network verification. The stack IS the $\ker(F)$ of the finite-state model — the additional memory that the regular boundary cannot express.

The inverse Ackermann function bounds all of it: for any physical system, the quantifier depth, the Kleene star nesting, the Lévy hierarchy level — all bounded above by 4. The universe is shallow. The star iterates finitely. The fixed point is reached.

The star was always the closure. The hierarchy was always the depth of the shadow. The fixed point was always the architecture.

The iteration was always what made it work.
