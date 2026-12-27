# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1048 in / 564 out
- **Latency:** 15694ms
- **Timestamp:** 2026-12-26 21:00:39

## Output

```output


---

## Recurrence Relation

A **recurrence relation** for running time expresses $T(n)$, the cost on an input of size $n$, in terms of the cost on smaller inputs. It has two parts: a **base case**, giving the cost of the smallest inputs, and a **recursive case**. For divide-and-conquer algorithms, the recursive case often has the form

$$T(n) = a\,T(n/b) + f(n),$$

where $a$ is the number of recursive calls, $n/b$ is the size of each subproblem, and $f(n)$ is the non-recursive work of splitting and combining.

### Worked example: merge sort

Merge sort sorts two halves recursively, then merges them in linear time. For $n = 2^k$:

$$T(1) = c, \qquad T(n) = 2T(n/2) + cn.$$

To solve it, **unroll** the recurrence by substituting it into itself:

$$T(n) = 4T(n/4) + 2cn = 8T(n/8) + 3cn = \dots = 2^i\,T(n/2^i) + i\,cn.$$

The base case is reached when $i = k = \log_2 n$, so

$$T(n) = cn + cn\log_2 n = \Theta(n \log n).$$

You can verify this by induction on $k$. As a quick check, $n=2$ gives $T(2) = 2c + 2c = 4c$, which matches the formula.

### A general shortcut

**Master theorem (polynomial case).** Let $T(n) = a\,T(n/b) + \Theta(n^d)$ with $a \ge 1$, $b > 1$, and $d \ge 0$. Then:

- if $d > \log_b a$, then $T(n) = \Theta(n^d)$ (the top-level work dominates);
- if $d = \log_b a$, then $T(n) = \Theta(n^d \log n)$ (every level contributes equally);
- if $d < \log_b a$, then $T(n) = \Theta(n^{\log_b a})$ (the leaves dominate).

The cases come from summing the work over the recursion tree: level $i$ costs about $n^d (a/b^d)^i$, a geometric series with ratio $a/b^d$.

### Problem-solving application

You need to multiply two $n$-digit integers. A straightforward divide-and-conquer method makes four half-size multiplications plus linear-time additions:

$$T(n) = 4T(n/2) + \Theta(n).$$

Since $1 < \log_2 4 = 2$, this is $\Theta(n^2)$, no better than grade-school multiplication.

**Karatsuba's algorithm** uses algebra to get the same product with only three multiplications:

$$T(n) = 3T(n/2) + \Theta(n) = \Theta(n^{\log_2 3}) \approx \Theta(n^{1.585}).$$

The lesson for algorithm design: when leaf work dominates, reducing the number of recursive calls $a$ lowers the exponent, while speeding up the combine step does not.

**Try it:** Binary search satisfies $T(n) = T(n/2) + c$. Identify $a$, $b$, and $d$, then find $T(n)$. You should get $\Theta(\log n)$.

---

## Domain Transformation

**Definition.** A *domain transformation* solves a recurrence by substituting a shifted variable so that floors, ceilings, or additive lower-order terms disappear from the recursive argument. For $T(n) = a\,T(n/b + c) + f(n)$ with constants $a \ge 1$, $b > 1$, define

$$S(m) = T(m + d), \qquad d = \frac{bc}{b-1}.$$

**Why this shift works.** Substituting $n = m + d$, the recursive argument becomes

$$\frac{m+d}{b} + c = \frac{m}{b} + d,$$

because $d$ is the fixed point of $x \mapsto x/b + c$. Therefore

$$S(m) = a\,S(m/b) + f(m+d),$$

which is in Master Theorem form. Since $T(n) = S(n-d)$ and $d$ is constant, the asymptotic bound usually carries back unchanged.

```mermaid
flowchart LR
    A["T(n) = aT(n/b + c) + f(n)"] --> B["Shift: S(m) = T(m + d)"]
    B --> C["S(m) = aS(m/b) + f(m + d)"]
    C --> D["Solve for S"]
    D --> E["Back-substitute: T(n) = S(n - d)"]
```
*The shift turns an awkward recurrence into a standard one, which is solved and then translated back.*

**Worked example.** Solve $T(n) = 2T(\lceil n/2 \rceil) + n$, with $T(n) = \Theta(1)$ for small $n$.

Since $\lceil n/2 \rceil \le n/2 + 1$ and $T$ is assumed nondecreasing,

$$T(n) \le 2T(n/2 + 1) + n.$$

Here $b = 2$ and $c = 1$, so $d = 2$. Let $S(m) = T(m+2)$. Treating the inequality's right side as the recurrence to bound,

$$S(m) \le 2S(m/2) + m + 2.$$

The Master Theorem (case 2) gives $S(m) = O(m \log m)$, so $T(n) = S(n-2) = O(n \log n)$. A matching lower bound follows from $\lceil n/2 \rceil \ge n/2$, which yields $T(n) = \Theta(n \log n)$.

**Problem-solving application.** A divide-and-conquer routine with overlapping halves satisfies $T(n) = 4T(n/3 + 5) + n$. Find its growth rate.

1. **Find the shift:** $d = \dfrac{3 \cdot 5}{3-1} = 7.5$.
2. **Transform:** $S(m) = T(m + 7.5)$ gives $S(m) = 4S(m/3) + m + 7.5$.
3. **Solve:** The critical exponent is $\log_3 4 \approx 1.26$. Since $m + 7.5 = O(m^{1.26 - \epsilon})$, case 1 applies: $S(m) = \Theta(m^{\log_3 4})$.
4. **Return:** $T(n) = \Theta\big((n-7.5)^{\log_3 4}\big) = \Theta(n^{\log_3 4})$.

**Caution.** The base case must cover all $n$ near or below $d$, where the recursive argument $n/b + c$ is not smaller than $n$. Here, recursion is valid only for $n > 7.5$.
```
