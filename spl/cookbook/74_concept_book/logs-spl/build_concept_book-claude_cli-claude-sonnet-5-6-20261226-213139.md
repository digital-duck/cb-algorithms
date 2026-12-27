# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3110 in / 1829 out
- **Latency:** 48561ms
- **Timestamp:** 2026-12-26 21:31:39

## Output

```output


---

## Decision Problem

**Definition.** A *decision problem* is a computational problem whose output is a single boolean value, **Yes** or **No**. Formally, fix a finite alphabet $\Sigma$, and let $\Sigma^*$ be the set of all finite strings over it. A decision problem is a function $f: \Sigma^* \to \{\text{Yes}, \text{No}\}$. Equivalently, it is a **language** $L = \{x \in \Sigma^* : f(x) = \text{Yes}\}$, the set of all Yes-instances. Solving the problem means deciding membership in $L$.

An algorithm **decides** $L$ if it halts on *every* input and answers Yes exactly when $x \in L$. If such an algorithm exists, the problem is **decidable**. Some problems, such as the Halting Problem, are not.

**Worked example.** PRIMES: given an integer $n$, is $n$ prime?

Trial division tests each $d$ with $2 \le d \le \sqrt{n}$. This range suffices because if $n = ab$ with $1 < a \le b$, then $a \le \sqrt{n}$.

For $n = 91$, we test $d = 2, 3, \dots, 9$. Since $91 = 7 \times 13$, the answer is **No**. For $n = 97$, no $d$ in that range divides it, so the answer is **Yes**.

This takes $O(\sqrt{n})$ divisions. However, input size is the number of bits, $k \approx \log_2 n$, so the running time is $O(2^{k/2})$, which is *exponential* in the input length. PRIMES does have a polynomial-time algorithm (AKS, 2002), but trial division is not it.

**Problem-solving application.** Many practical problems ask for an optimum, not Yes or No. You can often convert them by adding a threshold.

* **Optimization:** What is the length of the shortest path from $s$ to $t$?
* **Decision:** Is there a path from $s$ to $t$ of length at most $B$?

A decision procedure can then recover the optimum. With nonnegative integer edge weights and $t$ reachable from $s$, the answer lies in $[0, W]$, where $W$ is the total edge weight. Binary search on $B$:

```python
def shortest_length(W, has_path_within):
    lo, hi = 0, W
    while lo < hi:
        mid = (lo + hi) // 2
        if has_path_within(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

This needs only $O(\log W)$ calls. So if the decision version is solvable in polynomial time, so is finding the optimal length. Conversely, if the decision version is hard, the optimization version is at least as hard. This is why complexity classes such as **P** and **NP** are defined using decision problems.

```mermaid
flowchart LR
    A["Input string x"] --> B["Decision algorithm"]
    B -->|"x in L"| C["Yes"]
    B -->|"x not in L"| D["No"]
```
*A decider halts on every input and sorts it into Yes-instances or No-instances.*

---

## Polynomial Time

An algorithm runs in **polynomial time** if there is a constant $c$ such that its worst-case running time satisfies $T(n) = O(n^c)$, where $n$ is the **size of the input**, measured in bits (or another reasonably compact encoding). Running times such as $O(n)$, $O(n \log n)$, and $O(n^3)$ qualify; $O(2^n)$ and $O(n!)$ do not.

Polynomial time is the standard *minimal* requirement for efficiency. It does not guarantee speed, since $n^{100}$ is hopeless in practice. It is useful because polynomial growth scales predictably: doubling $n$ multiplies $n^c$ by the constant $2^c$, while it *squares* $2^n$.

### Worked example

**Is there a duplicate among $n$ integers?** Comparing every pair takes at most

$$\binom{n}{2} = \frac{n(n-1)}{2} = O(n^2)$$

comparisons. If each integer has $b$ bits, each comparison costs $O(b)$, for a total of $O(n^2 b)$. This is polynomial in the input size $nb$.

**Is the integer $N$ prime?** Trial division tests divisors up to $\sqrt{N}$. This looks polynomial, but the input is only $n \approx \log_2 N$ bits long, so

$$\sqrt{N} \approx 2^{n/2}.$$

Trial division therefore takes **exponential** time. (A different method, the AKS algorithm, does test primality in polynomial time.)

### A key property: composition

**Claim.** Feeding the output of one polynomial-time algorithm into another gives a polynomial-time algorithm.

**Proof.** Let $A$ run in $O(n^a)$ and $B$ run in $O(m^b)$ on inputs of size $m$, with $a, b \ge 1$. In $O(n^a)$ steps, $A$ can write only $m = O(n^a)$ symbols of output. So $B$ takes $O\big((n^a)^b\big) = O(n^{ab})$, and the total is $O(n^{ab})$. $\blacksquare$

This lets you build efficient algorithms from efficient parts.

### Problem-solving application

A dynamic program solves Subset Sum (does some subset of $n$ positive integers total $W$?) in $O(nW)$ time. Is this polynomial?

1. **Measure the input.** Writing $W$ takes about $k = \log_2 W$ bits.
2. **Rewrite the bound.** $O(nW) = O(n \cdot 2^k)$.
3. **Conclude.** It is exponential in $k$, so it is not polynomial.

Such an algorithm is called **pseudo-polynomial**: it is fast when $W$ is small, such as $W \le n^2$, but impractical when $W$ has hundreds of bits. Always express running time in terms of input *length*, not numeric *value*.

---

## Pspace

**Definition.** $\mathsf{PSPACE}$ is the class of decision problems solvable by a deterministic Turing machine using $O(n^k)$ tape cells for some constant $k$, where $n$ is the input length:

$$\mathsf{PSPACE} = \bigcup_{k \ge 1} \mathsf{SPACE}(n^k)$$

Time is unrestricted. The key difference between the two resources is that space can be **reused**, while time cannot. A machine using $s(n) \ge n$ space has at most $2^{O(s(n))}$ distinct configurations (tape contents, head position, and state), and a halting computation never repeats one. Polynomial space therefore implies at most exponential time. We also have

$$\mathsf{P} \subseteq \mathsf{NP} \subseteq \mathsf{PSPACE},$$

although it is unknown whether $\mathsf{P} = \mathsf{PSPACE}$.

**Worked example.** Show that SAT is in $\mathsf{PSPACE}$.

Given a formula $\varphi$ with $m$ variables, try all $2^m$ assignments one at a time. Store only the current assignment ($m$ bits), evaluate $\varphi$, then overwrite it with the next one. Accept if any assignment satisfies $\varphi$. Time is exponential, but space is polynomial.

**Problem-solving application.** Now decide whether a fully quantified Boolean formula such as $\forall x\, \exists y\, (x \oplus y)$ is true. SAT asks only "does there exist an assignment?", but here "for all" and "there exists" can alternate. Recursion handles this:

```python
def solve(quants, phi, env={}):
    if not quants:
        return phi(env)
    (q, v), rest = quants[0], quants[1:]
    results = (solve(rest, phi, {**env, v: b}) for b in (False, True))
    return all(results) if q == "A" else any(results)

solve([("A","x"), ("E","y")], lambda e: e["x"] != e["y"])  # True
```

With $m$ variables, running time satisfies $T(m) = 2T(m-1) + \text{poly}(n)$, which can be exponential. Space satisfies $S(m) = S(m-1) + \text{poly}(n)$, which is polynomial, because the second branch reuses the first branch's memory.

**Strategy.** To show a problem is in $\mathsf{PSPACE}$, find a search whose recursion depth and per-level storage are both polynomial. Two-player games with polynomially many moves fit this pattern if positions can be stored and updated in polynomial space: "I have a winning move if there *exists* a move such that *for all* replies..."

```mermaid
graph TD
    A["∀x"] --> B["x=0: ∃y"]
    A --> C["x=1: ∃y"]
    B --> D["y=0: false"]
    B --> E["y=1: true"]
    C --> F["y=0: true"]
    C --> G["y=1: false"]
```
*Evaluation tree for $\forall x\, \exists y\, (x \oplus y)$: depth-first search keeps only one root-to-leaf path in memory.*

---

## Boolean Formula

**Definition.** A *Boolean formula* is an expression built from variables that take values in $\{\text{T}, \text{F}\}$, combined with the operators $\land$ (And), $\lor$ (Or) and $\lnot$ (Not). It is defined recursively:

1. Every variable $x$ is a formula.
2. If $\varphi$ and $\psi$ are formulas, then so are $\lnot\varphi$, $(\varphi \land \psi)$ and $(\varphi \lor \psi)$.

An *assignment* $\alpha$ gives each variable a truth value. The value of a formula under $\alpha$ follows the same recursion: $\lnot\varphi$ is true exactly when $\varphi$ is false, $\varphi\land\psi$ when both are true, and $\varphi\lor\psi$ when at least one is true. A formula is **satisfiable** if some assignment makes it true, and a **tautology** if every assignment does.

**Worked example.** Evaluate $\varphi = (x \lor y) \land \lnot(x \land z)$ under $x=\text{T}, y=\text{F}, z=\text{T}$.

Work from the innermost subformulas outward:

- $x \lor y = \text{T}$
- $x \land z = \text{T}$, so $\lnot(x \land z) = \text{F}$
- $\varphi = \text{T} \land \text{F} = \text{F}$

Changing only $z$ to $\text{F}$ makes $\varphi$ true, so $\varphi$ is satisfiable but not a tautology.

```mermaid
graph TD
    A["And: F"] --> B["Or: T"]
    A --> C["Not: F"]
    B --> D["x = T"]
    B --> E["y = F"]
    C --> F["And: T"]
    F --> G["x = T"]
    F --> H["z = T"]
```
*Parse tree of the formula; values are computed from the leaves up to the root.*

**Problem-solving application.** A server team has three rules: at least one of servers $A$ or $B$ runs; $A$ and $C$ never run together; $C$ must run. Encode them as

$$(a \lor b) \land \lnot(a \land c) \land c.$$

To solve it, look for forced values first. The clause $c$ forces $c=\text{T}$. Then $\lnot(a \land c)$ forces $a=\text{F}$, and $a \lor b$ forces $b=\text{T}$. The only valid configuration is therefore $B$ and $C$ running, with $A$ off.

Forced choices are not always available. A formula with $n$ variables has $2^n$ assignments, so exhaustive checking of a formula of length $m$ takes $O(2^n \cdot m)$ time. *Evaluating* one assignment takes only $O(m)$, but deciding whether *any* satisfying assignment exists (the SAT problem) is NP-complete (Cook–Levin theorem). No polynomial-time algorithm for it is known.

---

## Pspace Hard

**Definition.** A language $B$ is **PSPACE-hard** if every language $A \in \text{PSPACE}$ is polynomial-time reducible to $B$, written $A \le_p B$. This means there is a polynomial-time computable function $f$ such that

$$w \in A \iff f(w) \in B.$$

A PSPACE-hard problem is therefore at least as hard as everything in PSPACE. It need not belong to PSPACE itself. If it does, it is **PSPACE-complete**.

**Theorem.** If some PSPACE-hard language $B$ is in P, then $\text{P} = \text{PSPACE}$.

*Proof.* Take any $A \in \text{PSPACE}$. Given $w$, compute $f(w)$ in polynomial time, then run the polynomial-time decider for $B$. Since $|f(w)|$ is polynomial in $|w|$, the total time is polynomial. So $\text{PSPACE} \subseteq \text{P}$, and $\text{P} \subseteq \text{PSPACE}$ already holds. $\blacksquare$

Because $\text{NP} \subseteq \text{PSPACE}$, every PSPACE-hard problem is also NP-hard.

**Worked example.** The standard PSPACE-complete problem is TQBF: deciding whether a fully quantified Boolean formula is true. Consider

$$\forall x\, \exists y\; \big[(x \lor y) \land (\lnot x \lor \lnot y)\big].$$

The bracketed formula says $x \ne y$. For either value of $x$, we can choose $y = \lnot x$, so the statement is **true**. Reversing the quantifiers to $\exists y\, \forall x$ makes it **false**, since no single $y$ differs from both values of $x$. Quantifier order matters.

**Problem-solving application.** To prove a new problem $C$ is PSPACE-hard, you do not reduce every PSPACE language to it. Because $\le_p$ is transitive, it suffices to show $\text{TQBF} \le_p C$.

Let $C$ be the *formula game*. Players E and A assign variables $x_1, x_2, \ldots, x_n$ in order, strictly alternating, with E moving first. E wins if the final formula $\psi$ is true. Does E have a winning strategy?

**Reduction.** Start with any quantified formula whose body follows the quantifiers. Wherever two consecutive quantifiers belong to the same player, insert a dummy variable for the other player. If the first quantifier is $\forall$, add a dummy $\exists$ in front. For example:

$$\exists x\, \exists y\; \psi \;\longrightarrow\; \exists x\, \forall d\, \exists y\; \psi.$$

1. **Correctness:** $d$ does not appear in $\psi$, so truth is unchanged. E has a winning strategy exactly when the formula is true.
2. **Efficiency:** at most $n+1$ dummies are added, so the transformation takes polynomial time.

Hence the formula game is PSPACE-hard. This connection explains why many two-player games, where you must answer *every* opposing move, are PSPACE-hard when suitably generalized.

---

## Qbf

**Definition.** A *quantified boolean formula* (QBF) is a boolean formula in which variables are bound by quantifiers. It is *fully quantified* if every variable is bound, so the formula is simply True or False. In prenex form,

$$\Phi = Q_1x_1\,Q_2x_2\cdots Q_nx_n\;\varphi(x_1,\dots,x_n),\qquad Q_i\in\{\exists,\forall\}.$$

The decision problem **TQBF** asks whether $\Phi$ is True. SAT is the special case in which every $Q_i$ is $\exists$.

**Worked example.** Let $\varphi = (x\lor y)\land(\lnot x\lor\lnot y)$, which says $x\neq y$.

- $\forall x\,\exists y\,\varphi$ is **True**: whatever $x$ is, choose $y=\lnot x$.
- $\exists y\,\forall x\,\varphi$ is **False**: no single $y$ differs from both values of $x$.

Quantifier order matters because a variable's choice may depend only on the variables quantified before it.

**Algorithm.** Evaluate recursively: substitute $x_1=0$ and $x_1=1$, solve both subformulas, then combine them with OR for $\exists$ or AND for $\forall$. Time satisfies $T(n)=2T(n-1)+O(m)$, where $m$ is the formula length, giving $O(2^n m)$. Space is only $O(n+m)$, because the second branch reuses the first branch's memory.

**Theorem.** TQBF is PSPACE-complete.

*Proof sketch.* The algorithm above places TQBF in PSPACE. For hardness, take a machine using polynomial space $s$. It has at most $2^{O(s)}$ configurations. Let $R_t(a,b)$ mean "$b$ is reachable from $a$ in at most $t$ steps":

$$R_t(a,b)=\exists c\;\forall (u,v)\in\{(a,c),(c,b)\}\;R_{t/2}(u,v).$$

The $\forall$ reuses one copy of $R_{t/2}$ instead of writing two. Each of the $O(s)$ levels adds $O(s)$ symbols, so the formula has polynomial size $O(s^2)$. $\qquad\blacksquare$

**Problem-solving application: games.** Alice sets $x_1$, Bob sets $x_2$, then Alice sets $x_3$. Alice wins if this formula is satisfied:

$$\varphi=(x_1\lor x_2)\land(\lnot x_2\lor x_3)\land(\lnot x_1\lor\lnot x_3).$$

Does Alice have a winning strategy? This asks whether $\exists x_1\forall x_2\exists x_3\,\varphi$ is True.

- **Try $x_1=1$.** The third clause forces $x_3=0$. If Bob picks $x_2=1$, the second clause fails.
- **Try $x_1=0$.** The first clause needs $x_2=1$. Bob picks $x_2=0$ and wins.

Both openings fail, so the formula is **False** and Bob has the winning strategy.

**Strategy tip.** To model a planning or game problem, use $\exists$ for your choices and $\forall$ for the opponent's or environment's choices, in the order they occur.
```
