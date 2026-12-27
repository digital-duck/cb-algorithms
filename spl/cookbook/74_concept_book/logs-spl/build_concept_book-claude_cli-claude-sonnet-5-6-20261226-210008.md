# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2095 in / 1164 out
- **Latency:** 30100ms
- **Timestamp:** 2026-12-26 21:00:08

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

## Recursion Tree

A **recursion tree** is a diagram of the calls made by a divide-and-conquer algorithm. Each node represents one subproblem and is labeled with its **non-recursive work**, the cost of dividing and combining, excluding the recursive calls. Summing these labels level by level gives the total running time.

For a recurrence $T(n) = a\,T(n/b) + f(n)$ with $a \ge 1$, $b > 1$, and $T(1) = \Theta(1)$, take $n$ to be a power of $b$. Then:

- level $i$ has $a^i$ nodes, each of size $n/b^i$;
- the leaves are at depth $\log_b n$, and there are $a^{\log_b n} = n^{\log_b a}$ of them;
- the total cost is

$$T(n) = \sum_{i=0}^{\log_b n - 1} a^i f\!\left(\frac{n}{b^i}\right) + \Theta\!\left(n^{\log_b a}\right).$$

### Worked example

Merge sort satisfies $T(n) = 2T(n/2) + cn$. Level $i$ has $2^i$ nodes, each costing $cn/2^i$, so **every level costs $cn$**. There are $\log_2 n$ internal levels, plus $n$ leaves costing $\Theta(n)$. Therefore

$$T(n) = cn\log_2 n + \Theta(n) = \Theta(n \log n).$$

### Problem-solving application

**Problem 1: Solve $T(n) = 3T(n/4) + cn^2$.**

Level $i$ costs

$$3^i \cdot c\left(\frac{n}{4^i}\right)^2 = \left(\frac{3}{16}\right)^i cn^2.$$

The level costs shrink geometrically, so their sum is at most $cn^2 \cdot \frac{1}{1 - 3/16} = \frac{16}{13}cn^2$. The leaves contribute $\Theta(n^{\log_4 3}) = o(n^2)$. Since the root alone costs $cn^2$, we conclude $T(n) = \Theta(n^2)$: the **root dominates**.

**Problem 2: Solve $T(n) = T(n/3) + T(2n/3) + cn$.**

The subproblem sizes at any node add up to the parent's size, so each complete level costs $cn$. Branches end at different depths: the shortest after about $\log_3 n$ levels, the longest after about $\log_{3/2} n$. The levels down to the shortest leaf give a lower bound of order $cn \log_3 n$. No level costs more than $cn$, giving an upper bound of order $cn \log_{3/2} n$. Both are $\Theta(n \log n)$.

**Strategy:** compare consecutive levels. If costs decrease geometrically, the root dominates. If they increase geometrically, the leaves dominate. If they stay equal, multiply the cost per level by the number of levels. When the tree is irregular or your sums are only estimates, treat the result as a guess and verify it by induction (the substitution method).
```
