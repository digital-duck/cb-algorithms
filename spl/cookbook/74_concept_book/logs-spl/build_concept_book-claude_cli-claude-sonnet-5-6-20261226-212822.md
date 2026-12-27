# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2085 in / 1332 out
- **Latency:** 36192ms
- **Timestamp:** 2026-12-26 21:28:22

## Output

```output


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

## Turing Machine

**Definition.** A (deterministic, single-tape) **Turing machine** is a finite-state controller with a read/write head on an unbounded tape. Formally, it is a tuple

$$M = (Q, \Sigma, \Gamma, \delta, q_0, q_{\text{acc}}, q_{\text{rej}})$$

where $Q$ is a finite set of states, $\Sigma$ is the input alphabet, $\Gamma \supset \Sigma$ is the tape alphabet (including the blank $\sqcup$), and $\delta: (Q \setminus \{q_{\text{acc}}, q_{\text{rej}}\}) \times \Gamma \to Q \times \Gamma \times \{L, R\}$ is the transition function. Each step reads a symbol, writes a symbol, moves the head, and changes state.

A **language** is a set of strings $L \subseteq \Sigma^*$. $M$ **decides** $L$ if it halts on every input, accepting exactly the strings in $L$.

**Worked example.** Decide $L = \{0^n1^n : n \ge 0\}$. The strategy is to cross off matching pairs, marking each $0$ as $X$ and each $1$ as $Y$. Unlisted cases reject.

| State | Read → action |
|---|---|
| $q_0$ | $0$: write $X$, R, $q_1$; $Y$: R, $q_3$; $\sqcup$: accept |
| $q_1$ (find a 1) | $0, Y$: R; $1$: write $Y$, L, $q_2$ |
| $q_2$ (return) | $0, Y$: L; $X$: R, $q_0$ |
| $q_3$ (verify) | $Y$: R; $\sqcup$: accept |

On input $0011$, the tape evolves $0011 \to X0Y1 \to XXYY$, and $M$ accepts. On $001$, the second search for a $1$ reaches $\sqcup$, so $M$ rejects.

**Running time.** For input length $m$, there are at most $m/2$ passes of $O(m)$ steps each, giving $O(m^2)$. Hence $L \in \mathsf{P}$, the class of languages decided in polynomial time.

**Problem-solving application.** $\mathsf{NP}$ contains the languages whose "yes" instances have polynomial-length certificates checkable in polynomial time:

$$x \in L \iff \exists c,\ |c| \le p(|x|),\ V(x,c) \text{ accepts.}$$

Also, $\mathsf{co\text{-}NP} = \{L : \overline{L} \in \mathsf{NP}\}$.

*Problem:* Let $\text{COMPOSITE}$ be the set of binary encodings of composite integers. Show that it is in $\mathsf{NP}$.

*Solution:* Use a divisor $d$ of $N$ as the certificate. $V$ checks that $1 < d < N$ and that $N \bmod d = 0$. The certificate has at most as many bits as $N$, and long division takes polynomial time. Therefore $\text{COMPOSITE} \in \mathsf{NP}$, and its complement (primes, together with $0$ and $1$) is in $\mathsf{co\text{-}NP}$.

Note that trying every $d$ up to $\sqrt{N}$ is *not* polynomial: an $m$-bit number requires about $2^{m/2}$ trials. Always measure running time against input **length**, not numeric value.

**Theorem.** $\mathsf{P} \subseteq \mathsf{NP} \cap \mathsf{co\text{-}NP}$.

*Proof.* If $M$ decides $L$ in polynomial time, let $V$ ignore $c$ and run $M$, so $L \in \mathsf{NP}$. Swapping $q_{\text{acc}}$ and $q_{\text{rej}}$ decides $\overline{L}$, so $\overline{L} \in \mathsf{P} \subseteq \mathsf{NP}$. $\blacksquare$

---

## Turing Reduction

**Definition.** A problem $A$ is *polynomial-time Turing reducible* to a problem $B$, written $A \le_T^p B$, if some algorithm solves $A$ in polynomial time while calling a solver for $B$ as a black box. The solver is called an **oracle**, and each call counts as one step. The algorithm may call it many times, choose later queries based on earlier answers, and process the answers however it likes. This is also called a *Cook reduction*. A *many-one (Karp) reduction* is more restrictive: it makes one transformed query and must return the oracle's answer unchanged.

**Theorem.** If $A \le_T^p B$ and $B \in P$, then $A \in P$.

*Proof.* On input size $n$, the reduction runs for at most $p(n)$ steps, so it makes at most $p(n)$ queries, each of length at most $p(n)$. If $B$ is solvable in time $q(m)$, for a nondecreasing polynomial $q$, replacing each oracle call with that solver gives total time at most $p(n) + p(n)\,q(p(n))$, which is polynomial. $\blacksquare$

**Worked example.** A SAT oracle answers only *yes* or *no*. Can it help us *find* a satisfying assignment? Take

$$\varphi = (x_1 \lor x_2) \land (\lnot x_1 \lor x_2) \land (\lnot x_1 \lor \lnot x_2).$$

1. Query $\varphi$. The answer is **yes**, so an assignment exists.
2. Set $x_1 = T$. The formula becomes $x_2 \land \lnot x_2$. The answer is **no**, so fix $x_1 = F$.
3. With $x_1 = F$, set $x_2 = T$. The answer is **yes**.

The result is $(x_1, x_2) = (F, T)$. In general, $n$ variables require only $n+1$ queries instead of testing up to $2^n$ assignments.

```mermaid
flowchart TD
    A["Query φ"] -->|yes| B["Try x1 = T"]
    A -->|no| C["Report unsatisfiable"]
    B -->|"oracle: no"| D["Fix x1 = F"]
    D --> E["Try x2 = T"]
    E -->|"oracle: yes"| F["Output x1 = F, x2 = T"]
```
*The reduction uses each oracle answer to decide what to do next.*

**Problem-solving application.** Suppose an oracle $\text{CLIQUE}(G,k)$ reports whether graph $G$ has a clique of at least $k$ vertices. To find a maximum clique in an $n$-vertex graph:

- **Find its size.** Binary search on $k$ finds the largest successful value $k^*$ using $O(\log n)$ queries.
- **Find its members.** For each vertex $v$, ask whether $\text{CLIQUE}(G - v, k^*)$ is true. If so, delete $v$ permanently; otherwise, keep it. The surviving vertices form a maximum clique, after $n$ queries.

When designing such a reduction, check three things: the answers are used correctly, the number of queries is polynomial, and every query has polynomial size.
```
