# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 6467 in / 3754 out
- **Latency:** 78344ms
- **Timestamp:** 2026-12-26 21:28:59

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

## Exp Class

**Definition.** The class $\mathsf{EXP}$ (or EXPTIME) contains every decision problem that a deterministic Turing machine can solve in at most $2^{p(n)}$ steps, where $n$ is the input length and $p$ is a polynomial:

$$\mathsf{EXP} = \bigcup_{c \ge 1} \mathsf{DTIME}\!\left(2^{n^c}\right)$$

It sits at the top of this chain:

$$\mathsf{P} \subseteq \mathsf{NP} \subseteq \mathsf{PSPACE} \subseteq \mathsf{EXP}$$

It is proven that $\mathsf{P} \neq \mathsf{EXP}$, so at least one of these inclusions is strict. Which one remains unknown. Some problems in $\mathsf{EXP}$ are provably outside $\mathsf{P}$, such as deciding the winner in generalized $n \times n$ chess (without the fifty-move rule).

```mermaid
flowchart TD
    subgraph EXP
        subgraph PSPACE
            subgraph NP
                P["P"]
            end
        end
    end
```
*Nested complexity classes: each inner class is contained in the one around it.*

**Worked example.** Show that SUBSET-SUM is in $\mathsf{EXP}$: given integers $a_1,\dots,a_k$ and a target $t$, does some subset sum to $t$?

1. **Algorithm:** try every subset, add its elements, and compare the sum with $t$.
2. **Count:** there are $2^k$ subsets, and each takes time polynomial in the input length $n$.
3. **Bound:** since $k \le n$, the total is $2^k \cdot \text{poly}(n) \le 2^{O(n)} \subseteq 2^{O(n^2)}$.

Therefore SUBSET-SUM $\in \mathsf{EXP}$. This is only an upper bound. The problem is also in $\mathsf{NP}$, so membership in $\mathsf{EXP}$ does not mean a problem *requires* exponential time.

**Problem-solving application.** To prove that any $L \in \mathsf{NP}$ lies in $\mathsf{EXP}$, use brute force over certificates. By definition, there is a polynomial-time verifier $V(x, w)$ with $|w| \le |x|^k$.

```python
def decide(x, V, k):
    for w in all_bitstrings(max_length=len(x)**k):
        if V(x, w):
            return True
    return False
```

The loop runs at most $2^{n^k+1}$ times, and each call to $V$ costs $\text{poly}(n)$. The total is $2^{O(n^k)}$, so $L \in \mathsf{EXP}$.

**Your turn.** An algorithm runs in $n!$ steps. Does it place its problem in $\mathsf{EXP}$? Since $n! \le n^n = 2^{n \log_2 n} \le 2^{n^2}$, it does. By contrast, a bound of $2^{2^n}$ exceeds $2^{n^c}$ for every constant $c$ and does not establish membership.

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

## Complexity Class Hierarchy

**Definition.** A complexity class collects the decision problems solvable within a given resource bound. Let $\exp_1(m)=2^m$ and $\exp_{k+1}(m)=2^{\exp_k(m)}$. Then

$$k\text{-EXP}=\bigcup_{c}\text{DTIME}\big(\exp_k(n^c)\big),\qquad \text{ELEMENTARY}=\bigcup_{k\ge1}k\text{-EXP}.$$

NEXP is nondeterministic time $2^{n^c}$, and EXPSPACE is deterministic space $2^{n^c}$. These extend the familiar chain:

$$\text{P}\subseteq\text{NP}\subseteq\text{PSPACE}\subseteq\text{EXP}\subseteq\text{NEXP}\subseteq\text{EXPSPACE}\subseteq 2\text{-EXP}\subseteq 3\text{-EXP}\subseteq\cdots\subseteq\text{ELEMENTARY}$$

Each inclusion follows from simulation. A machine using time $t$ touches at most $t$ cells. A machine using space $s\ge\log n$ has only $2^{O(s)}$ configurations, so it can be simulated deterministically in $2^{O(s)}$ time.

**Which inclusions are strict?** The hierarchy theorems show that substantially more of the *same* resource solves strictly more problems. Hence $\text{P}\subsetneq\text{EXP}$, $\text{NP}\subsetneq\text{NEXP}$, $\text{PSPACE}\subsetneq\text{EXPSPACE}$, and $k\text{-EXP}\subsetneq(k{+}1)\text{-EXP}$. Whether any single adjacent step from P through EXPSPACE is strict remains open.

```mermaid
flowchart LR
  P --> NP --> PSPACE --> EXP --> NEXP --> EXPSPACE --> E2["2-EXP"] --> E3["3-EXP"] --> EL["ELEMENTARY"]
```
*Each arrow means "is contained in"; it does not by itself mean the containment is strict.*

**Worked example.** *Place a problem that a deterministic algorithm solves using $3^n$ space.*

Since $3^n=2^{n\log_2 3}\le 2^{n^2}$ for $n\ge 2$, the problem is in EXPSPACE. Counting configurations gives time $2^{O(3^n)}\le 2^{2^{n^2}}$ for large $n$, so it is also in $2$-EXP. This upper bound does not show that the problem needs that much time or space.

**Problem-solving application.** *Can every EXPSPACE-complete problem (under polynomial-time reductions) be solved in polynomial space?*

1. Suppose an EXPSPACE-complete problem $L$ is in PSPACE.
2. Every $A\in\text{EXPSPACE}$ reduces to $L$ in polynomial time, producing an instance of size at most $n^c$.
3. Deciding that instance uses space polynomial in $n^c$, which is still polynomial in $n$.
4. So $\text{EXPSPACE}\subseteq\text{PSPACE}$, contradicting the space hierarchy theorem.

Therefore $L\notin\text{PSPACE}$. Equivalence of regular expressions extended with a squaring operator is such a problem, so it provably has no polynomial-space algorithm, and hence no polynomial-time one.

ELEMENTARY is not the ceiling of computability. Some decidable problems, such as equivalence of regular expressions with complementation, require a tower of exponentials whose height grows with $n$, placing them outside ELEMENTARY.
```
