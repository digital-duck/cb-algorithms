# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1030 in / 604 out
- **Latency:** 16793ms
- **Timestamp:** 2026-12-26 21:28:05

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

## Co Np Class

**Definition.** A decision problem is a language $L \subseteq \{0,1\}^*$, the set of inputs whose answer is Yes. The class **coNP** consists of all languages whose complement $\overline{L}$ is in NP. Equivalently, $L \in \text{coNP}$ if there are a polynomial-time verifier $V$ and a polynomial $p$ such that

$$x \in L \iff \forall c \in \{0,1\}^{\le p(|x|)} : V(x,c) = \text{reject}.$$

A string $c$ that $V$ accepts is a **counterexample**: a short, efficiently checkable proof that the answer is No. Yes answers need not have short proofs. Note that coNP is *not* the complement of NP; the two classes overlap, and both contain P.

**Worked example.** TAUTOLOGY asks whether a Boolean formula $\varphi$ is true under *every* assignment. To show it is in coNP:

1. **Certificate:** an assignment $a$ of truth values to the $n$ variables.
2. **Verifier:** evaluate $\varphi(a)$ and accept if the result is False.
3. **Cost:** evaluation is linear in the length of $\varphi$.

For $\varphi = (x \lor y) \land (\lnot x \lor y)$, the certificate $x=1, y=0$ gives $(1) \land (0) = 0$. This single row proves the answer is No. Proving Yes by truth table would require checking all $2^n$ rows.

**Problem-solving application.** To classify a problem, ask which answer has a short witness. "Does this graph have a Hamiltonian cycle?" has a Yes witness (the cycle), so it is in NP. "Does this graph have *no* Hamiltonian cycle?" has a No witness (the same cycle), so it is in coNP.

A key result tells us what *not* to expect.

**Theorem.** If some NP-complete problem $A$ is in coNP, then $\text{NP} = \text{coNP}$.

**Proof.** Take any $B \in \text{NP}$. Since $B \le_p A$, the same reduction gives $\overline{B} \le_p \overline{A}$. Because $A \in \text{coNP}$, we have $\overline{A} \in \text{NP}$, so $\overline{B} \in \text{NP}$. Hence $B \in \text{coNP}$, giving $\text{NP} \subseteq \text{coNP}$. Taking complements of both classes gives $\text{coNP} \subseteq \text{NP}$. $\blacksquare$

**Using it.** Integer factorization, phrased as "does $N$ have a factor $d$ with $1 < d \le k$?", is in both NP and coNP. A factor certifies Yes, and the full prime factorization certifies No (check primality, check the product equals $N$, and check that every prime exceeds $k$). Therefore factoring is not NP-complete unless $\text{NP} = \text{coNP}$, which is widely believed to be false but remains unproven.
```
