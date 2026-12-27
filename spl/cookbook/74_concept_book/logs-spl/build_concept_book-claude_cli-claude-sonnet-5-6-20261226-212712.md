# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 4246 in / 2520 out
- **Latency:** 52573ms
- **Timestamp:** 2026-12-26 21:27:12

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

## P Class

**Definition.** Recall that a *decision problem* asks a yes/no question about each input. The class $\mathbf{P}$ contains every decision problem that a deterministic algorithm can solve in polynomial time. Here $n$ is the length of the encoded input in bits. A problem is in $\mathbf{P}$ if some algorithm *always* answers correctly within $c\cdot n^k$ steps, for fixed constants $c$ and $k$. In other words, its worst-case running time is $O(n^k)$.

Polynomial time is the standard model of "efficiently solvable". It is robust across reasonable computing models, and polynomials remain polynomials when composed, so efficient subroutines combine into efficient programs.

**Worked example.** PATH: given a directed graph $G$ and vertices $s,t$, is there a path from $s$ to $t$?

*Claim:* $\text{PATH}\in\mathbf{P}$.

*Proof:* Run breadth-first search from $s$. Mark $s$, then repeatedly take a marked, unprocessed vertex and mark its unmarked neighbors. Answer "yes" exactly when $t$ gets marked. Each vertex is processed at most once and each edge examined at most once, giving $O(|V|+|E|)$ time with adjacency lists. This is polynomial in the input length. $\blacksquare$

Trying every simple path would also be correct, but there can be exponentially many. Membership in $\mathbf{P}$ requires only *one* polynomial algorithm.

```mermaid
flowchart LR
    A["Input of length n"] --> B["Deterministic algorithm"]
    B --> C{"At most c·n^k steps"}
    C --> D["Yes"]
    C --> E["No"]
```

*A problem in P has a deterministic algorithm that returns yes or no within a polynomial step bound.*

**Problem-solving application.** To show a problem is in $\mathbf{P}$: (1) give an algorithm, (2) argue it is correct, (3) bound its running time in terms of the input *length*.

Step 3 hides a common trap. Consider PRIMES: is the integer $N$ prime? Trial division up to $\sqrt{N}$ looks fast, but $N$ takes only $n\approx\log_2 N$ bits, so it costs about $\sqrt{N}\approx 2^{n/2}$ divisions, which is **exponential**. PRIMES is nevertheless in $\mathbf{P}$, but proving it requires a far cleverer algorithm.

*Try it:* Can the vertices of an undirected graph $G$ be colored with two colors so that every edge joins different colors? Is this problem in $\mathbf{P}$?

Use BFS in each component: color the starting vertex, then give each newly reached vertex the color opposite to its parent's. Finally, check every edge. If all edges join different colors, answer "yes". If any edge does not, answer "no": once the starting color was chosen, every other color was forced, and swapping the two starting colors cannot remove the conflict. The total time is $O(|V|+|E|)$, so the problem is in $\mathbf{P}$.
```
