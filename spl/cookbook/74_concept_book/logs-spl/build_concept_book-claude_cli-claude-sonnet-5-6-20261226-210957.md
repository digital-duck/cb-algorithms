# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 4256 in / 2400 out
- **Latency:** 58373ms
- **Timestamp:** 2026-12-26 21:09:57

## Output

```output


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

## Sssp Problem

**Definition.** Let $G=(V,E)$ be a directed graph with edge weights $w:E\to\mathbb{R}$, and let $s\in V$ be a source. The weight of a path is the sum of its edge weights. The **single-source shortest paths (SSSP) problem** asks for the distance $\delta(s,v)$, the minimum weight of any path from $s$ to $v$, for *every* $v\in V$, usually with a path achieving it. If $v$ is unreachable, $\delta(s,v)=\infty$. If a negative-weight cycle lies on some route from $s$ to $v$, no minimum exists and $\delta(s,v)=-\infty$.

**Key property.** When distances are finite, every edge $(u,v)$ obeys the triangle inequality

$$\delta(s,v)\le \delta(s,u)+w(u,v),$$

because a shortest path to $u$ followed by that edge is one way to reach $v$.

This also gives a test for a proposed answer. Suppose each value $d[v]$ is the weight of an actual path from $s$ to $v$, with $d[s]=0$, and $d[v]\le d[u]+w(u,v)$ holds on every edge leaving a reachable vertex. Then $d[v]=\delta(s,v)$. To see why, add the inequality along any path from $s$ to $v$: the intermediate terms cancel, showing that $d[v]$ is at most that path's weight.

**Worked example.** Take edges $s\to a\,(4)$, $s\to b\,(1)$, $b\to a\,(2)$, $a\to c\,(1)$, and $b\to c\,(5)$.

| Target | Path weights | Distance |
|---|---|---|
| $a$ | $s\to a$: 4; $s\to b\to a$: 3 | 3 |
| $b$ | $s\to b$: 1 | 1 |
| $c$ | $s\to a\to c$: 5; $s\to b\to c$: 6; $s\to b\to a\to c$: 4 | 4 |

The distances from $s$ to $(s,a,b,c)$ are $(0,3,1,4)$, and all five edges pass the test. The shortest path to $c$ is $s\to b\to a\to c$. It uses more edges than the alternatives, yet has the smallest total weight.

**Problem-solving application.** Each network link $(u,v)$ works independently with probability $p(u,v)\in(0,1]$. Find the most reliable route from $s$ to every reachable node.

We want to maximize a product $\prod p$. Set $w(u,v)=-\ln p(u,v)$. Then, along a route,

$$\sum w=-\ln\prod p,$$

so minimizing total weight maximizes reliability. This turns the task into an SSSP problem. Since $p\le 1$, every $w\ge 0$, so there are no negative-weight cycles. For instance, a route with link probabilities $0.9$ and $0.8$ has reliability $0.72$, which beats a direct link of $0.7$. The final reliability to $v$ is $e^{-\delta(s,v)}$.

The lesson is to identify the vertices, edges, source, and additive cost before attempting to solve a shortest-path problem.

---

## Shortest Path Tree

**Definition.** Let $G=(V,E)$ be a directed graph with edge weights $w(u,v)$, a source $s$, and no negative-weight cycle reachable from $s$. Let $\delta(s,v)$ denote the shortest-path distance from $s$ to $v$. A **shortest path tree** (SPT) is a tree rooted at $s$, using edges of $G$, that contains every reachable vertex $v$ and whose unique path from $s$ to $v$ has weight exactly $\delta(s,v)$.

Each vertex $v \neq s$ needs only one **parent** $\pi(v)$, so the tree stores all the chosen routes in $O(|V|)$ space. When shortest paths tie, several SPTs may exist.

**Optimality theorem.** Let $T$ be a tree rooted at $s$ that spans the reachable vertices, and let $d(v)$ be the distance to $v$ within $T$. Then $T$ is an SPT if and only if every edge $(u,v)$ leaving a reachable vertex satisfies
$$d(v) \le d(u) + w(u,v).$$

*Proof.* Necessity: if an edge violated this, it would give a path shorter than $d(v)$. Sufficiency: add the inequality over the edges of any path $P$ from $s$ to $v$. The intermediate terms cancel, leaving $d(v) \le w(P)$. Since $T$ itself contains a path of weight $d(v)$, that weight is the minimum. $\blacksquare$

**Worked example.** With nonnegative weights, Dijkstra's algorithm builds an SPT. In the graph below, it finalizes $s\,(0)$, $b\,(1)$, $a\,(3)$, then $c\,(4)$. Vertex $a$'s parent is $b$, because $1+2<4$.

```mermaid
flowchart LR
    s((s: 0)) -->|4| a((a: 3))
    s ==>|1| b((b: 1))
    b ==>|2| a
    a ==>|1| c((c: 4))
    b -->|5| c
```

*Thick edges form the shortest path tree; vertex labels give distances from the source.*

**Problem-solving application.** Suppose these are network latencies, and the link $s \to a$ improves from $4$ to $2$. Must you change the routing?

1. **Test the changed edge:** $d(a)=3 > d(s)+2 = 2$. The condition fails, so the old tree is no longer optimal.
2. **Repair:** set $\pi(a)=s$ and $d(a)=2$.
3. **Propagate:** $a$'s subtree inherits the improvement, so $d(c)=3$.
4. **Verify:** edge $b \to a$ gives $2 \le 1+2$, and edge $b \to c$ gives $3 \le 1+5$. All other edges are tight ($d(v)=d(u)+w(u,v)$), so the new tree is optimal.

**Caution.** An SPT minimizes each source-to-vertex distance, *not* the total weight of the tree. That second goal defines a minimum spanning tree (or, in directed graphs, a minimum arborescence), which can produce different edges.
```
