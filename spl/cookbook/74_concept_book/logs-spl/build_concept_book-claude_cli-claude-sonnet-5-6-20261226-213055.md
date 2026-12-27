# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3112 in / 1728 out
- **Latency:** 43452ms
- **Timestamp:** 2026-12-26 21:30:55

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

## Boolean Circuit

**Definition.** A **Boolean circuit** is a collection of AND, OR, and NOT gates connected by wires, with input wires carrying bits $x_1,\dots,x_n \in \{0,1\}$ and an output wire carrying the result. Wires never loop back, so the circuit forms a directed acyclic graph and computes a function $f:\{0,1\}^n \to \{0,1\}$. The gates compute $x \land y$ (1 only if both are 1), $x \lor y$ (1 if at least one is 1), and $\lnot x$ (flips the bit). A circuit's **size** is its number of gates. Its **depth** is the number of gates on the longest input-to-output path, which models signal delay.

**Worked example.** A hallway light has two switches, $a$ and $b$. It should be on exactly when the switches differ (exclusive OR):

$$f(a,b) = (a \lor b) \land \lnot(a \land b)$$

```mermaid
graph LR
    a((a)) --> OR[OR]
    b((b)) --> OR
    a --> AND1[AND]
    b --> AND1
    AND1 --> NOT[NOT]
    OR --> AND2[AND]
    NOT --> AND2
    AND2 --> out((output))
```
*A circuit for exclusive OR, with size 4 and depth 3.*

For $a=1, b=0$: OR gives 1, the lower AND gives 0, NOT gives 1, and the final AND gives $1 \land 1 = 1$. The light is on. Flipping either switch changes the output.

**Problem-solving application.** Can these three gate types build *any* truth table?

**Theorem.** Every function $f:\{0,1\}^n \to \{0,1\}$ is computed by some AND/OR/NOT circuit.

**Proof.** If $f$ is always 0, use $x_1 \land \lnot x_1$. Otherwise, for each input row where $f=1$, AND together all $n$ variables, negating those that are 0 in that row. This term is 1 on that row only. OR all the terms together. The result is 1 exactly where $f=1$. $\blacksquare$

**Apply it.** Design a majority vote for three switches. The output is 1 on rows $011, 101, 110, 111$, so

$$M = \bar{a}bc \lor a\bar{b}c \lor ab\bar{c} \lor abc.$$

This works but is wasteful. Since any two true inputs suffice,

$$M = (a \land b) \lor (a \land c) \lor (b \land c),$$

which uses only 5 two-input gates. The proof's method guarantees a correct circuit, not a small one: in the worst case it needs on the order of $n2^n$ gates. Finding small circuits is a central challenge in chip design and complexity theory.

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

## Circuit Satisfiability

**Definition.** A *Boolean circuit* is a directed acyclic graph of AND, OR, and NOT gates, with input nodes $x_1,\dots,x_n$ and one designated output. **Circuit satisfiability** (CIRCUIT-SAT) asks: given such a circuit $C$, is there an assignment $x \in \{0,1\}^n$ with $C(x) = 1$?

Trying all assignments of an $m$-gate circuit takes $O(2^n \cdot m)$ time. *Checking* one proposed assignment takes only $O(m)$: evaluate the gates in topological order. CIRCUIT-SAT is therefore in **NP**.

**Theorem (Cook–Levin).** CIRCUIT-SAT is NP-complete.

*Proof idea.* For any problem in NP, a polynomial-time verifier $V(I, w)$ checks a certificate $w$ for instance $I$. A computer running $V$ for polynomially many steps can be unrolled into a polynomial-size circuit. Hard-wire $I$ and leave $w$ as the inputs. The circuit is satisfiable exactly when $I$ is a yes-instance.

**Worked example.** Let $C = (x_1 \lor x_2) \land \lnot(x_1 \land x_2) \land \lnot x_2$.

```mermaid
graph LR
    x1((x1)) --> OR[OR]
    x2((x2)) --> OR
    x1 --> AND1[AND]
    x2 --> AND1
    AND1 --> N1[NOT]
    x2 --> N2[NOT]
    OR --> OUT[AND: output]
    N1 --> OUT
    N2 --> OUT
```
*The circuit for $C$: inputs feed gates that combine into a single output.*

The output gate needs all three of its inputs to be 1. $\lnot x_2 = 1$ forces $x_2 = 0$. Then $x_1 \lor x_2 = 1$ forces $x_1 = 1$, and $\lnot(x_1 \land x_2) = 1$ holds. So $(x_1,x_2) = (1,0)$ satisfies $C$.

**Problem-solving application.** Are two chip designs $A$ and $B$, with the same inputs, equivalent? Build a "miter" circuit:

$$M(x) = A(x) \oplus B(x), \quad \text{where } p \oplus q = (p \lor q) \land \lnot(p \land q).$$

$M(x)=1$ exactly when the designs disagree. So if $M$ is unsatisfiable, they are equivalent; any satisfying assignment is a concrete bug-revealing test.

For instance, take $A = \lnot(a \land b)$ and a proposed replacement $B = \lnot a \land \lnot b$. Setting $a=1, b=0$ gives $A=1$ and $B=0$, so $M=1$ and the replacement is wrong. The correct De Morgan form is $\lnot a \lor \lnot b$.

**Solving strategy.** Propagate forced values backward from the output, as in the worked example. When nothing is forced, guess a variable, propagate, and backtrack on contradiction. Modern SAT solvers refine this search and handle many large practical circuits, although their worst-case running time remains exponential.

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

## Cook Levin Theorem

**Definition.** A Boolean circuit is built from AND, OR, and NOT gates. **CircuitSAT** asks whether some input makes its output $1$. A problem is in **NP** if a "yes" answer has a certificate that can be checked in polynomial time.

**Theorem (Cook 1971; Levin 1973).** CircuitSAT is NP-hard: every $L \in$ NP satisfies $L \le_p$ CircuitSAT. Since CircuitSAT is also in NP, it is **NP-complete**. (Cook originally stated the result for formula satisfiability.)

**Proof idea.** Since $L \in$ NP, there is a verifier $V(x,y)$ running in polynomial time $T(n)$, where $n=|x|$, such that

$$x \in L \iff \exists y \; V(x,y)=1.$$

A computer running for $T(n)$ steps can be "unrolled" into $T(n)$ layers of circuitry, each computing the next machine state from the previous one. Each layer has polynomial size, so the whole circuit $C_x$ does too. Hard-wire $x$ into it and leave the bits of $y$ as inputs. Then $C_x$ is satisfiable exactly when $x \in L$. $\blacksquare$

**Worked example.** Does the path graph with edges $\{1,2\}$ and $\{2,3\}$ have an independent set (no two vertices adjacent) of size at least 2? Let $y_i=1$ mean "choose vertex $i$." The verifier becomes the circuit

$$C = \neg(y_1 \wedge y_2) \wedge \neg(y_2 \wedge y_3) \wedge \big[(y_1\wedge y_2)\vee(y_1\wedge y_3)\vee(y_2\wedge y_3)\big].$$

The first two parts forbid choosing both ends of an edge; the bracket demands at least two vertices. The input $(1,0,1)$ gives $C=1$, so the answer is yes: choose vertices 1 and 3.

**Problem-solving application.** To prove a new problem $B$ is NP-hard, you need not repeat the unrolling argument. Reduce a known NP-hard problem *to* $B$. For example, to show **3SAT** is NP-hard, give each gate output its own variable and encode the gate as clauses. For $z = x \wedge y$:

$$(\neg z \vee x)\wedge(\neg z \vee y)\wedge(z \vee \neg x \vee \neg y).$$

OR and NOT gates are handled similarly. Add one clause forcing the final output to be true, and pad short clauses to three literals if required. The formula grows linearly with circuit size and is satisfiable exactly when the circuit is. Therefore CircuitSAT $\le_p$ 3SAT.

**Consequence.** A polynomial-time algorithm for CircuitSAT (or 3SAT) would solve every NP problem in polynomial time, proving $\mathrm{P}=\mathrm{NP}$.
```
