# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3116 in / 1800 out
- **Latency:** 60779ms
- **Timestamp:** 2026-12-26 21:35:16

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

## Np Class

**Definition.** A *decision problem* asks a Yes/No question. It can be viewed as a language $L \subseteq \{0,1\}^*$, the set of all Yes-instances. $L$ is in **NP** if there are a polynomial $p$ and a polynomial-time algorithm $V$ (the *verifier*) such that

$$x \in L \iff \exists\, c \in \{0,1\}^* \text{ with } |c| \le p(|x|) \text{ and } V(x,c) = 1.$$

The string $c$ is a **certificate**, or proof. Every Yes-instance has at least one certificate that $V$ accepts, while no certificate can make $V$ accept a No-instance. NP stands for *nondeterministic polynomial time*, **not** "non-polynomial."

**Theorem.** $\mathrm{P} \subseteq \mathrm{NP}$.
*Proof.* If $L \in \mathrm{P}$, let $V(x,c)$ ignore $c$ and solve $x$ directly in polynomial time. $\qquad\blacksquare$

Whether $\mathrm{P} = \mathrm{NP}$ remains a major open problem.

**Worked example: Subset Sum.** Given integers $S = \{3, 34, 4, 12, 5, 2\}$ and target $t = 9$, does some subset sum to $t$?

- **Certificate:** the subset $\{4, 5\}$.
- **Verification:** check that each element belongs to $S$ and is used only once, then compute $4 + 5 = 9$. Accept.

For $n$ numbers of at most $b$ bits each, this check takes $O(n^2 + nb)$ time, even with a simple membership scan. This is polynomial in the input size, so Subset Sum is in NP. In contrast, brute-force search may examine all $2^n$ subsets ($2^6 = 64$ here). Verifying a solution and *finding* one are different tasks.

**Problem-solving application.** To prove a problem is in NP:

1. State the certificate.
2. Show its length is polynomial in the input size.
3. Give a verification algorithm.
4. Bound its running time.

Apply this to **Composite**: "Is the integer $N > 1$ composite?"

1. The certificate is a divisor $d$.
2. Since $d < N$, it needs at most about $\log_2 N$ bits.
3. Check that $1 < d < N$ and $N \bmod d = 0$.
4. Long division takes $O((\log N)^2)$ time.

So Composite is in NP. For $N = 91$, the certificate $d = 7$ works because $91 = 7 \times 13$.

Note that input size is $\log_2 N$, not $N$. Trying every divisor up to $\sqrt{N}$ takes about $2^{(\log_2 N)/2}$ divisions, which is exponential in the input size.

**Caution.** NP only requires short proofs for *Yes* answers. For "Does *no* subset sum to $t$?", listing one failing subset proves nothing. Such complements belong to the class **co-NP**, and whether $\mathrm{NP} = \text{co-NP}$ is also unknown.

---

## Karp Reduction

A **Karp reduction** (polynomial-time many-one reduction) from a language $A$ to a language $B$, written $A \le_p B$, is a function $f$ computable in polynomial time such that for every string $x$:

$$x \in A \iff f(x) \in B$$

It translates any question about $A$ into a single question about $B$ with the same yes/no answer. The reduction does not solve either problem. It only transforms the input.

**Theorem.** If $A \le_p B$ and $B \in P$, then $A \in P$.

**Proof.** On input $x$ with $|x| = n$, compute $f(x)$, then run the decider for $B$ on it. Suppose $f$ takes at most $p(n)$ steps and the decider takes at most $q(m)$ steps on inputs of length $m$, where $q$ is nondecreasing. Since $|f(x)| \le n + p(n)$, the total time is at most $p(n) + q(n + p(n))$, which is polynomial. Correctness follows from the "iff." $\blacksquare$

### Worked Example: Independent Set $\le_p$ Clique

An *independent set* is a set of vertices with no edges among them. A *clique* is a set with every possible edge among them.

**Reduction:** map $(G, k)$ to $(\overline{G}, k)$, where the complement $\overline{G}$ has the same vertices and exactly the edges missing from $G$.

Take $G$ with vertices $\{1,2,3,4\}$ and edges $\{12, 23, 34\}$. Then $\overline{G}$ has edges $\{13, 14, 24\}$. The set $\{1,3\}$ is independent in $G$ and is a clique in $\overline{G}$.

**Correctness:** $S$ is independent in $G$ exactly when every pair in $S$ is a non-edge of $G$, that is, an edge of $\overline{G}$. **Running time:** checking all vertex pairs takes $O(|V|^2)$.

### Problem-Solving Application

To design a reduction: (1) define $f$, (2) prove Yes maps to Yes, (3) prove No maps to No (often via the contrapositive: if $f(x) \in B$, then $x \in A$), and (4) bound the running time.

**Try it:** show Independent Set $\le_p$ Vertex Cover. A *vertex cover* touches every edge.

**Solution:** let $n = |V|$ and map $(G,k)$ to $(G, n-k)$. A set $S$ is independent exactly when no edge has both endpoints in $S$, meaning $V \setminus S$ covers every edge. An independent set of size at least $k$ therefore exists iff a vertex cover of size at most $n-k$ exists. If $k > n$, output a fixed No-instance instead.

**Watch the direction.** To prove a new problem $B$ is NP-hard, reduce a *known* NP-hard problem $A$ **to** $B$. Showing $B \le_p A$ only shows that $B$ is no harder than $A$.

---

## Np Hard

**Definition.** A problem $\Pi$ is **NP-hard** if a polynomial-time algorithm for $\Pi$ would imply a polynomial-time algorithm for every problem in NP. It is usually proved through **polynomial-time reductions**: $A \le_p \Pi$ means an algorithm for $\Pi$, plus polynomial extra work, solves $A$. So $\Pi$ is NP-hard if $A \le_p \Pi$ for every $A \in \text{NP}$.

Because reductions compose, you need only one known NP-hard problem $H$:

$$H \le_p \Pi \implies \Pi \text{ is NP-hard}.$$

NP-hard does not mean "in NP." A problem that is both NP-hard and in NP is **NP-complete**. The halting problem is NP-hard but not even decidable.

**Worked example.** *Subset Sum* asks whether some of the positive integers $a_1,\dots,a_n$ add to $t$. It is known to be NP-hard. *Partition* asks whether a list can be split into two halves of equal sum. Show that Partition is NP-hard.

*Reduction.* Let $S=\sum a_i$, with $0 \le t \le S$. Add two numbers, $b=S+t$ and $c=2S-t$. The new total is $4S$, so each half must equal $2S$.

*Correctness.*
- ($\Rightarrow$) If a subset $T$ sums to $t$, then $T \cup \{c\}$ sums to $t+(2S-t)=2S$.
- ($\Leftarrow$) In an equal split, $b$ and $c$ are on opposite sides, since $b+c=3S>2S$. The original numbers beside $c$ therefore sum to $2S-c=t$.

The construction takes polynomial time, so Subset Sum $\le_p$ Partition. $\blacksquare$

For $\{3,5,7\}$ with $t=8$: $S=15$, $b=23$, $c=22$. The split $\{22,3,5\}$ and $\{23,7\}$ gives $30=30$, revealing the solution $3+5=8$.

**Problem-solving application.** You must divide jobs with integer durations between two identical machines so that both finish as early as possible. A fast exact algorithm would also decide Partition: check whether the finishing time equals half the total duration. Your scheduling problem is therefore NP-hard.

This guides your design choices:

1. **Exploit small numbers.** Dynamic programming solves it in $O(nD)$ time, where $D$ is the total duration. This is *pseudo-polynomial*: $D$ can be exponential in the number of bits needed to write it.
2. **Approximate.** Assigning the longest remaining job to the less-loaded machine finishes within $7/6$ of optimal.
3. **Search exactly.** Use branch-and-bound when instances are modest.

**Common pitfall.** Reduce *from* the known hard problem *to* yours. Showing $\Pi \le_p H$ only says that $\Pi$ is no harder than $H$.

---

## Conjunctive Normal Form

**Definition.** A *literal* is a variable $x$ or its negation $\lnot x$. A *clause* is a disjunction (OR) of literals. A formula is in **conjunctive normal form (CNF)** if it is a conjunction (AND) of clauses:

$$F=\bigwedge_{i=1}^{m} C_i, \qquad C_i=\bigvee_{j=1}^{k_i} \ell_{ij}$$

To satisfy $F$, an assignment must make at least one literal true in *every* clause.

**Theorem.** Every Boolean formula has a logically equivalent CNF.

*Proof.* Build the truth table of $F$. For each row where $F$ is false, write the clause that is false on exactly that row: include $x$ if the row sets $x=0$, and $\lnot x$ if it sets $x=1$. The AND of these clauses is false precisely where $F$ is false. If there are no false rows, the empty conjunction (true) works. $\blacksquare$

**Worked example.** Convert $F = (p \to q) \to r$ using equivalences.

1. Eliminate implications with $a\to b \equiv \lnot a\lor b$: $\lnot(\lnot p\lor q)\lor r$
2. Push negations inward (De Morgan): $(p\land\lnot q)\lor r$
3. Distribute OR over AND: $(p\lor r)\land(\lnot q\lor r)$

The result has two clauses. Check: if $r$ is true, both clauses hold. If $r$ is false, we need $p$ true and $q$ false, which is exactly when $p\to q$ is false.

**Problem-solving application.** Three servers $A, B, C$ are subject to these rules: at least one of $A$ or $B$ runs; if $A$ runs, $C$ runs; $B$ and $C$ cannot both run. In CNF:

$$(A\lor B)\land(\lnot A\lor C)\land(\lnot B\lor\lnot C)$$

Solve by branching. If $A=1$, clause 2 forces $C=1$, and then clause 3 forces $B=0$. If $A=0$, clause 1 forces $B=1$, and clause 3 forces $C=0$. So there are exactly two valid configurations: $\{A,C\}$ or $\{B\}$.

This forcing step is called **unit propagation**, a core technique in SAT solvers. Deciding whether a CNF formula is satisfiable is NP-complete, even with three literals per clause (3-SAT).

**Caution.** Distribution can cause exponential blow-up: $\bigvee_{i=1}^{n}(x_i\land y_i)$ expands to $2^n$ clauses. The *Tseitin transformation* avoids this by introducing new variables for subformulas. It produces a CNF of linear size that is *equisatisfiable* with the original, though not logically equivalent to it.

---

## Reduction Proof Technique

A **polynomial-time reduction** from $A$ to $B$, written $A \le_p B$, is a function $f$, computable in polynomial time, that maps instances of $A$ to instances of $B$ such that

$$x \text{ is a YES instance of } A \iff f(x) \text{ is a YES instance of } B.$$

**Theorem.** If $A$ is NP-hard and $A \le_p B$, then $B$ is NP-hard.

**Proof.** Take any $L \in \text{NP}$. Since $A$ is NP-hard, $L \le_p A$ via some $g$. Then $f \circ g$ maps $L$ to $B$, preserves YES/NO answers, and runs in polynomial time, because $g$'s output has polynomial size. Hence $L \le_p B$. $\blacksquare$

Direction matters: to show a *new* problem is hard, reduce a *known* hard problem **to** it.

### Worked Example: 3-SAT $\le_p$ Independent Set

Independent Set asks whether a graph has $k$ vertices with no edges among them. Given a 3-CNF formula $\varphi$ with $m$ clauses:

1. **Construct.** For each clause, create a triangle with one vertex per literal. Join every pair of complementary vertices ($x_i$ and $\neg x_i$). Set $k = m$.
2. **Forward.** If $\varphi$ is satisfiable, pick one true literal per clause. These $m$ vertices are independent, since we take one per triangle and never both $x_i$ and $\neg x_i$.
3. **Backward.** An independent set of size $m$ has exactly one vertex per triangle. Make those literals true; no contradiction is possible. Every clause is then satisfied.
4. **Runtime.** The graph has $3m$ vertices and $O(m^2)$ edges, so construction is polynomial.

Therefore Independent Set is NP-hard.

### Problem-Solving Application

**Problem.** Prove that Vertex Cover is NP-hard. It asks whether some set of at most $t$ vertices touches every edge.

**Choose a source.** Independent Set is structurally close.

**Find the key fact.** In $G=(V,E)$, a set $S$ is independent exactly when no edge has both endpoints in $S$, which means every edge has an endpoint in $V \setminus S$.

**Reduce.** Map $(G, k)$ to $(G, |V|-k)$.

**Verify.** $G$ has an independent set of size at least $k$ if and only if it has a vertex cover of size at most $|V|-k$. The map takes polynomial time, so Vertex Cover is NP-hard.

**Checklist for your own proofs:** choose a known NP-hard problem, define $f$, prove both directions, and bound the running time. To conclude **NP-complete**, also show the problem is in NP by giving a polynomial-time verifier.

---

## Sat

**Definition.** The Boolean satisfiability problem (**SAT**) asks: given a Boolean formula $\varphi$ over variables $x_1,\dots,x_n$, is there an assignment of True/False values that makes $\varphi$ True? If so, $\varphi$ is *satisfiable*. Otherwise it is *unsatisfiable*.

SAT solvers usually expect **conjunctive normal form (CNF)**: an AND ($\land$) of *clauses*, each an OR ($\lor$) of *literals* (a variable or its negation $\neg x$). Every clause needs at least one true literal.

**Worked example.** Decide whether this formula is satisfiable:

$$\varphi=(x_1\lor x_2)\land(\neg x_1\lor x_3)\land(\neg x_2\lor\neg x_3)\land(x_1\lor\neg x_3)$$

Guess a value, then follow its forced consequences.

1. Try $x_1=\text{T}$. The second clause now forces $x_3=\text{T}$.
2. With $x_3=\text{T}$, the third clause forces $x_2=\text{F}$.
3. The first and fourth clauses contain $x_1$, so they are already true.

Thus $(x_1,x_2,x_3)=(\text{T},\text{F},\text{T})$ satisfies $\varphi$. Step-by-step forcing of this kind is called **unit propagation**. Combined with backtracking after contradictions, it forms the core of the DPLL algorithm.

**Complexity.** Checking a proposed assignment takes time linear in the formula's length, so SAT is in **NP**. Trying all assignments takes up to $2^n$ checks.

**Theorem (Cook–Levin).** SAT is NP-complete.

*Proof idea:* membership in NP follows from the fast check above. For hardness, take any NP problem and its polynomial-time verifier. One can build a polynomial-size formula whose variables describe each step of the verifier's computation. The formula is satisfiable exactly when some certificate makes the verifier accept.

Consequently, a polynomial-time algorithm for SAT would prove $\mathsf{P}=\mathsf{NP}$. No such algorithm is known.

**Problem-solving application.** Can exams $A$, $B$, and $C$ fit into two time slots if every pair shares a student?

Let $a$ mean "exam $A$ is in the morning," and define $b$ and $c$ similarly. Each conflicting pair must differ, so for $A$ and $B$:

$$(a\lor b)\land(\neg a\lor\neg b)$$

Add the matching clauses for pairs $(b,c)$ and $(a,c)$. The first two constraints give $a\neq b$ and $b\neq c$, which force $a=c$. This contradicts $a\neq c$, so the formula is **unsatisfiable**: a third slot is required.

The general strategy is to choose variables for decisions, write clauses for constraints, and let a solver search. Although SAT is hard in the worst case, modern solvers often handle very large, structured instances in hardware verification and planning.

---

## 3Sat

**Definition.** A *literal* is a Boolean variable $x$ or its negation $\neg x$. A formula is in **3CNF** if it is an AND of clauses, each an OR of exactly three literals. The decision problem is

$$\text{3SAT} = \{\varphi \mid \varphi \text{ is a satisfiable 3CNF formula}\}.$$

A formula is *satisfiable* if some true/false assignment makes every clause true.

**Worked example.** Consider

$$\varphi = (x_1 \lor x_2 \lor \neg x_3) \land (\neg x_1 \lor x_2 \lor x_3) \land (\neg x_1 \lor \neg x_2 \lor \neg x_3).$$

Try $x_1 = T$. The second clause now needs $x_2$ or $x_3$, so choose $x_2 = T$. The third clause then forces $x_3 = F$. The first clause is already true, so $(T, T, F)$ satisfies $\varphi$.

Checking an assignment against $m$ clauses takes $O(m)$ time, so 3SAT is in NP. Finding one by brute force may require trying all $2^n$ assignments of $n$ variables.

**Theorem.** 3SAT is NP-complete.

The key step is reducing SAT in CNF, which is NP-complete by the Cook–Levin theorem, to 3SAT in polynomial time.

**Problem-solving application: splitting a long clause.** Convert $C = (a \lor b \lor c \lor d \lor e)$ to 3CNF. Introduce fresh variables $y_1, y_2$ and chain the pieces:

$$C' = (a \lor b \lor y_1) \land (\neg y_1 \lor c \lor y_2) \land (\neg y_2 \lor d \lor e).$$

*Why it works:*

- If $C$ is true, some original literal is true. Set the $y_i$ to $T$ before the clause containing that literal and to $F$ from that clause onward. Every clause in $C'$ is then satisfied.
- If all of $a, \dots, e$ are false, $C'$ requires $y_1$, then $y_1 \rightarrow y_2$, then $\neg y_2$. This is a contradiction.

Thus $C'$ is satisfiable exactly when $C$ can be satisfied. The two formulas are *equisatisfiable*, not logically equivalent, because $C'$ has new variables.

In general, a clause with $k > 3$ literals becomes $k-2$ clauses using $k-3$ new variables, so the formula grows only linearly. Short clauses can be padded. For example, $(a \lor b)$ becomes

$$(a \lor b \lor z) \land (a \lor b \lor \neg z).$$

A one-literal clause can be padded the same way with two fresh variables, giving four clauses.

**Using the result.** To show that a new problem $B$ is NP-hard, reduce 3SAT *to* $B$, typically by building one "gadget" per variable and per clause. The fixed clause size keeps these gadgets simple. Note that the threshold matters: 2SAT is solvable in linear time, while 3SAT has no known polynomial-time algorithm.

---

## Reduction General Pattern

A **polynomial-time reduction** from problem $X$ to problem $Y$, written $X \le_P Y$, is a polynomial-time algorithm $f$ that turns any instance $I$ of $X$ into an instance $f(I)$ of $Y$ such that

$$I \text{ is a YES-instance of } X \iff f(I) \text{ is a YES-instance of } Y.$$

A reduction is built and justified in three steps:

1. **Transform:** define $f$ and show that it runs in polynomial time.
2. **Forward ($\Rightarrow$):** turn a certificate (solution) for $I$ into a certificate for $f(I)$.
3. **Backward ($\Leftarrow$):** turn a certificate for $f(I)$ into a certificate for $I$.

**Theorem.** If $X \le_P Y$ and $Y \in \mathsf{P}$, then $X \in \mathsf{P}$.

*Proof.* Compute $f(I)$, then run the algorithm for $Y$ on it. Since $f$ runs in polynomial time, $|f(I)|$ is polynomial in $|I|$, so the total time is polynomial. The equivalence above guarantees the answer is correct. $\blacksquare$

The contrapositive is how hardness spreads: if $X$ is NP-hard and $X \le_P Y$, then $Y$ is NP-hard.

### Worked example: Independent Set $\le_P$ Vertex Cover

An *independent set* contains no two adjacent vertices. A *vertex cover* touches every edge.

- **Transform:** map $(G, k)$ to $(G, |V|-k)$.
- **Forward:** if $S$ is independent with $|S| \ge k$, no edge has both ends in $S$. So $V \setminus S$ covers every edge and has size at most $|V|-k$.
- **Backward:** if $C$ is a cover with $|C| \le |V|-k$, no edge has both ends outside $C$. So $V \setminus C$ is independent and has size at least $k$.

### Problem-solving application: Vertex Cover $\le_P$ Set Cover

Set Cover asks whether at most $k$ of the given sets have union equal to a universe $U$.

**Transform:** let $U = E$. For each vertex $v$, create $S_v = \{\text{edges incident to } v\}$, and keep the same $k$. This takes $O(|V| \cdot |E|)$ time or less.

Take edges $e_1=ab,\ e_2=bc,\ e_3=cd,\ e_4=bd$ with $k=2$:

$$S_a=\{e_1\},\ S_b=\{e_1,e_2,e_4\},\ S_c=\{e_2,e_3\},\ S_d=\{e_3,e_4\}.$$

**Forward:** a cover $C$ of size at most $k$ gives the sets $\{S_v : v \in C\}$. Every edge has an endpoint in $C$, so their union is $E$.

**Backward:** if at most $k$ sets cover $E$, their vertices touch every edge.

Here the cover $\{b,c\}$ corresponds to $S_b \cup S_c = U$.

**Check your direction:** to prove a new problem $Y$ is hard, reduce a known hard problem *to* $Y$. Reducing $Y$ to a hard problem proves nothing about $Y$'s hardness.

---

## Min Vertex Cover

**Definition.** Given an undirected graph $G=(V,E)$, a **vertex cover** is a set $C \subseteq V$ such that every edge $\{u,v\}\in E$ has $u\in C$ or $v\in C$. A **minimum vertex cover** is a cover of smallest size, denoted $\tau(G)$. Finding one is NP-hard, so no polynomial-time algorithm for general graphs is known.

**Worked example.** Let $V=\{1,2,3,4,5\}$ and $E=\{12,13,23,34,45\}$.

To prove a cover is minimum, we need both a construction and a lower bound.

- **Construction:** $C=\{1,3,4\}$ touches all five edges, so $\tau(G)\le 3$.
- **Lower bound:** The triangle $1,2,3$ requires at least two of its vertices. Edge $45$ shares no vertex with the triangle, so it requires one more. Hence $\tau(G)\ge 3$.

Therefore $\tau(G)=3$.

**A fast approximation.** A **matching** is a set of edges with no shared endpoints. Repeatedly pick any uncovered edge, add *both* endpoints to $C$, and stop when every edge is covered. This takes $O(|V|+|E|)$ time.

**Theorem.** The result satisfies $|C|\le 2\,\tau(G)$.

*Proof.* The chosen edges form a matching $M$. Any cover needs a distinct vertex for each edge of $M$, so $\tau(G)\ge |M|$. Since $|C|=2|M|$, we get $|C|\le 2\tau(G)$. $\qquad\blacksquare$

In our graph, choosing $12$ and then $34$ gives $C=\{1,2,3,4\}$. Its size is $4$, within the guaranteed bound of $6$.

**Problem-solving application.** A museum wants guards at corridor junctions so that every corridor is watched from at least one end. Junctions are vertices and corridors are edges. Can $k$ guards suffice?

When $k$ is small, use a **branching search**. Pick an uncovered edge $uv$; one of its endpoints *must* be in the cover.

1. Try $u$: delete it and its edges, then recurse with $k-1$.
2. If that fails, try $v$ in the same way.
3. Succeed when no edges remain. Fail if edges remain and $k=0$.

The search tree has depth at most $k$ and two branches per node. With $O(|E|)$ work per node, the total time is $O(2^k|E|)$. This is exponential only in $k$, not in the size of the museum.

**Check the structure first.** In bipartite graphs, **Kőnig's theorem** states that $\tau(G)$ equals the size of a maximum matching, so the problem is solvable in polynomial time.

**Try it:** What is $\tau$ for a cycle on $n$ vertices? Each vertex covers only two of the $n$ edges, giving a lower bound of $\lceil n/2\rceil$. Now construct a cover that achieves it.

---

## Subset Sum

**Definition.** Given positive integers $a_1, \dots, a_n$ and a target $T$, the **subset sum problem** asks whether some index set $I \subseteq \{1,\dots,n\}$ satisfies $\sum_{i \in I} a_i = T$. Each number may be used at most once.

Brute force checks all $2^n$ subsets. Dynamic programming does better by recording only *which sums are reachable*. Let $R(i,t)$ be true if some subset of the first $i$ numbers sums to $t$. Then

$$R(i,t) = R(i-1,t) \;\lor\; \big[\,t \ge a_i \land R(i-1,\,t-a_i)\,\big],$$

with $R(0,0)$ true and $R(0,t)$ false for $t>0$.

**Why it is correct.** Any subset of the first $i$ numbers either omits $a_i$ (first term) or includes it, leaving $t-a_i$ to be formed from the earlier numbers (second term). These cases are exhaustive, so induction on $i$ proves the recurrence.

**Worked example.** Take $\{3,5,7,8\}$ with $T=15$.

| Number added | Reachable sums $\le 15$ |
|---|---|
| none | 0 |
| 3 | 0, 3 |
| 5 | 0, 3, 5, 8 |
| 7 | 0, 3, 5, 7, 8, 10, 12, **15** |

The answer is yes. To recover the subset, trace backward: 15 first appeared using 7, leaving 8. The sum 8 first appeared using 5, leaving 3. So $3+5+7=15$.

**Problem-solving application.** Can jobs lasting $8,5,6,7,2$ minutes be split between two machines so both finish simultaneously? The total is 28, so we need a subset summing to $T=14$. (An odd total would mean an immediate "no.")

```python
def subset_sum(nums, T):
    reach = [True] + [False] * T
    for a in nums:
        for t in range(T, a - 1, -1):  # downward: use a only once
            reach[t] = reach[t] or reach[t - a]
    return reach[T]

subset_sum([8, 5, 6, 7, 2], 14)  # True: {8, 6} and {5, 7, 2}
```

**Complexity.** The algorithm takes $O(nT)$ time and $O(T)$ space. This is **pseudo-polynomial**: writing $T$ takes only about $b = \log_2 T$ bits, so the running time $O(n \cdot 2^b)$ is exponential in $b$. Subset sum is NP-complete, and no algorithm polynomial in the input length is known. In practice, use dynamic programming when $T$ is moderate. When $T$ is huge but $n$ is small (about 40), split the numbers into halves, list each half's sums, and search for a matching pair in roughly $O(n \cdot 2^{n/2})$ time.

**Try it.** What goes wrong if the inner loop runs upward? Test $\{3\}$ with $T=6$.

---

## Pseudo Polynomial Hardness

**Definition.** Let an instance have input length $L$ bits and largest numeric value $M$. An algorithm is **polynomial** if its running time is bounded by a polynomial in $L$. It is **pseudo-polynomial** if its running time is bounded by a polynomial in $L$ and $M$. The difference matters because writing $M$ takes only about $\log_2 M$ bits, so $M$ can be exponential in $L$.

An NP-hard problem is **weakly NP-hard** if its hardness depends on large numbers, as when it has a pseudo-polynomial algorithm. It is **strongly NP-hard** if it remains NP-hard even when $M \le p(L)$ for some polynomial $p$.

**Theorem.** A strongly NP-hard problem has no pseudo-polynomial algorithm unless $\mathrm{P}=\mathrm{NP}$.

*Proof.* Suppose such an algorithm exists. On instances with $M \le p(L)$, its running time is polynomial in $L$ and $p(L)$, hence polynomial in $L$. It therefore solves an NP-hard problem in polynomial time, so $\mathrm{P}=\mathrm{NP}$. $\blacksquare$

**Worked example.** *Subset Sum* asks whether some of $n$ positive integers add to a target $T$. Track the set of reachable sums up to $T$, adding one item at a time. For items $\{3,5,7\}$ and $T=12$:

| Item added | Reachable sums |
|---|---|
| none | $\{0\}$ |
| 3 | $\{0,3\}$ |
| 5 | $\{0,3,5,8\}$ |
| 7 | $\{0,3,5,7,8,10,12\}$ |

Since 12 is reachable ($5+7$), the answer is yes. A table implementation takes $O(nT)$ time. This is *not* polynomial: $T$ needs $b \approx \log_2 T$ bits, so the cost is $O(n2^b)$. Adding one bit to $T$ can double the work. Subset Sum is therefore weakly NP-hard.

**Problem-solving application.** You must split jobs between machines.

* **Two identical machines, minimize finish time.** This is the Partition problem in optimization form. With integer durations totaling $S$, run the reachable-sums method up to $\lfloor S/2 \rfloor$, in $O(nS)$ time. For $n=200$ and $S=10^5$, that is about $10^7$ basic steps, which is very practical. For $S=10^{18}$, it is not.
* **Number of machines given as part of the input.** The problem is now strongly NP-hard (by reduction from 3-Partition). Rescaling or hoping for small durations will not yield a pseudo-polynomial exact algorithm unless $\mathrm{P}=\mathrm{NP}$. Use approximation, heuristics, or exponential search instead.

**Diagnostic habit:** when you see a bound such as $O(nW)$, ask whether $W$ is a *count of objects* in the input or a *value written in binary*. Only the latter makes the bound pseudo-polynomial.
```
