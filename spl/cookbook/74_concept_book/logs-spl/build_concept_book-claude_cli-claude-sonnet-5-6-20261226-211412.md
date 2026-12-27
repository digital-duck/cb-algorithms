# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1046 in / 585 out
- **Latency:** 20024ms
- **Timestamp:** 2026-12-26 21:14:12

## Output

```output


---

## Edge Weight

An **edge weight** is a number attached to an edge of a graph, representing a quantity such as distance, cost, or time. Formally, a weighted graph $G=(V,E)$ comes with a function $w: E \to \mathbb{R}$. The weight of a path $P = (v_0, v_1, \dots, v_k)$ is the sum of the weights of its edges:

$$w(P) = \sum_{i=1}^{k} w(v_{i-1}, v_i)$$

A **shortest path** between two vertices is one that minimizes $w(P)$. "Shortest" refers to total weight, not the number of edges. Weights may be negative (a refund, or energy recovered), but if a cycle with negative total weight can be reached on the way to the destination, no shortest path exists, because each extra lap lowers the total.

### Worked Example

An undirected road network has travel times in minutes: $AB=4$, $AC=2$, $CB=1$, $BD=5$, $CD=8$. Find the fastest route from $A$ to $D$.

List the paths that repeat no vertex:

| Path | Weight |
|---|---|
| $A \to B \to D$ | $4+5=9$ |
| $A \to C \to D$ | $2+8=10$ |
| $A \to C \to B \to D$ | $2+1+5=8$ |
| $A \to B \to C \to D$ | $4+1+8=13$ |

The fastest route is $A \to C \to B \to D$, at 8 minutes, even though it uses more edges than $A \to B \to D$.

Listing every path becomes impractical for large graphs. Algorithms such as Dijkstra's (for nonnegative weights) and Bellman–Ford (which also handles negative weights) solve the problem efficiently.

### Problem-Solving Application

**Modeling delays.** Suppose each road ends in a 2-minute stop. Add 2 to every weight. Now $A \to C \to B \to D$ costs $8 + 3(2) = 14$, while $A \to B \to D$ costs $9 + 2(2) = 13$. The optimal route changes, because adding a constant to every edge penalizes paths with more edges.

**Turning products into sums.** A network link succeeds with probability $p$, and links fail independently. A path's reliability is the *product* of its probabilities, but path weights are *sums*. Define $w = -\ln p$. Since

$$-\ln(p_1 p_2) = (-\ln p_1) + (-\ln p_2),$$

minimizing total weight maximizes reliability. Also, $0 < p \le 1$ gives $w \ge 0$, so Dijkstra's algorithm applies.

For instance, two links with $p=0.9$ have total weight about $0.211$. One direct link with $p=0.8$ has weight about $0.223$. The two-link route is therefore more reliable $(0.81 > 0.80)$.

---

## Shortest Path

**Definition.** Let $G=(V,E)$ be a graph with a weight function $w:E\to\mathbb{R}$. The weight of a path $p=(v_0,v_1,\dots,v_k)$ is $w(p)=\sum_{i=1}^{k} w(v_{i-1},v_i)$. A **shortest path** from $s$ to $t$ is a path achieving the minimum weight

$$\delta(s,t)=\min\{w(p) : p \text{ is a path from } s \text{ to } t\}.$$

If $t$ is unreachable, $\delta(s,t)=\infty$. "Shortest" refers to total weight, not number of edges.

**Key property (optimal substructure).** Every subpath of a shortest path is itself shortest. *Proof:* if some segment from $u$ to $v$ could be replaced by a cheaper route, the whole path would get cheaper. With no negative cycles, any repeated vertex in the resulting walk can be cut out without raising the cost, contradicting minimality. Consequently,

$$\delta(s,v)=\min_{(u,v)\in E}\big[\delta(s,u)+w(u,v)\big] \quad (v\neq s).$$

**Worked example.** Dijkstra's algorithm, valid for nonnegative weights, repeatedly finalizes the unvisited vertex with the smallest tentative distance, then *relaxes* its outgoing edges: $d[v]\leftarrow\min(d[v],\,d[u]+w(u,v))$.

```mermaid
graph LR
    S((S)) -->|4| A((A))
    S -->|1| B((B))
    B -->|2| A
    A -->|1| T((T))
    B -->|5| T
```
*A weighted directed graph with source S and target T.*

| Finalized | $d[A]$ | $d[B]$ | $d[T]$ |
|---|---|---|---|
| S | 4 | 1 | ∞ |
| B | 3 | 1 | 6 |
| A | 3 | 1 | 4 |

Thus $\delta(S,T)=4$, via $S\to B\to A\to T$. This path uses three edges, yet beats both two-edge routes (costs 5 and 6). With a binary heap, the running time is $O((|V|+|E|)\log|V|)$.

**Problem-solving application.** A delivery robot may make at most one "free ride" on a conveyor, reducing one edge's cost to 0. What is its cheapest route?

Model the choice as part of the state. Make two copies of the graph: layer 0 (ride unused) and layer 1 (ride used). Keep the original edges within each layer. For each edge $(u,v)$, add a zero-weight edge from $u_0$ to $v_1$. Run Dijkstra from $s_0$, and take $\min(d[t_0],d[t_1])$.

In the example, using the ride on $S\to A$ costs $0+1=1$, the optimum. The new graph has $2|V|$ vertices and $3|E|$ edges, so the asymptotic running time is unchanged.

**Takeaway:** many constrained problems become ordinary shortest-path problems once the state is defined well. If weights can be negative, use Bellman–Ford, which also detects reachable negative cycles.

---

## Bellman Ford Dp Recurrence

**Definition.** Let $G=(V,E)$ be a directed graph with edge weights $w(u,v)$, possibly negative, and source $s$. Define $d_i(v)$ as the minimum weight of any walk from $s$ to $v$ using **at most $i$ edges** ($\infty$ if none exists). Then

$$d_0(s)=0,\qquad d_0(v)=\infty \ \ (v\ne s),$$

$$d_i(v)=\min\Big(d_{i-1}(v),\ \min_{(u,v)\in E}\big[d_{i-1}(u)+w(u,v)\big]\Big).$$

**Why it is correct.** A best walk to $v$ with at most $i$ edges either uses at most $i-1$ edges (the first term) or uses exactly $i$ edges and ends with some edge $(u,v)$. In the second case, the part before that edge must be a cheapest walk to $u$ with at most $i-1$ edges; otherwise, substituting a cheaper one would improve the whole walk. Induction on $i$ completes the proof.

If no negative cycle is reachable from $s$, some shortest walk to each reachable vertex repeats no vertex, so it has at most $|V|-1$ edges. Hence $d_{|V|-1}(v)$ is the true shortest distance.

**Worked example.** Take edges $s\to a\,(4)$, $s\to b\,(5)$, $b\to a\,(-3)$, and $a\to t\,(3)$.

| $i$ | $s$ | $a$ | $b$ | $t$ |
|---|---|---|---|---|
| 0 | 0 | ∞ | ∞ | ∞ |
| 1 | 0 | 4 | 5 | ∞ |
| 2 | 0 | 2 | 5 | 7 |
| 3 | 0 | 2 | 5 | 5 |

For instance, $d_2(a)=\min(4,\;0+4,\;5-3)=2$. The improvement reaches $t$ one round later: $d_3(t)=\min(7,\;2+3)=5$.

**Problem-solving application.**

*Edge budgets.* Suppose edges are flights and you allow at most one stop, meaning at most two edges. The answer is $d_2(t)=7$, not the unrestricted optimum of $5$. Compute each row only from the previous row. Updating a single array in place can let one round chain several edges and break the budget.

```python
def bellman_ford(V, edges, s, k):
    d = {v: float('inf') for v in V}
    d[s] = 0
    for _ in range(k):
        prev = d.copy()
        for u, v, w in edges:
            d[v] = min(d[v], prev[u] + w)
    return d
```

*Negative-cycle detection.* Run one extra round. A negative cycle is reachable from $s$ exactly when $d_{|V|}(v)<d_{|V|-1}(v)$ for some $v$. This can signal, for example, a currency arbitrage loop when weights are $-\log(\text{exchange rate})$.

*Cost.* Each round examines every vertex and edge, so $k$ rounds take $O(k(|V|+|E|))$ time. The full algorithm is $O(|V|\,|E|)$ when $|E|\ge|V|$. Keeping only two rows uses $O(|V|)$ space.
```
