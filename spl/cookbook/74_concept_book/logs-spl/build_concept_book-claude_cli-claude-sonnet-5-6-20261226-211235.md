# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 5381 in / 2896 out
- **Latency:** 72490ms
- **Timestamp:** 2026-12-26 21:12:35

## Output

```output


---

## Dist Pred Labels

**Definition.** In single-source shortest-path algorithms, each vertex $v$ carries two variables relative to a source $s$:

- $\text{dist}[v]$: the length of the shortest $s \to v$ path found **so far**.
- $\text{pred}[v]$: the vertex immediately before $v$ on that path.

Initially, $\text{dist}[s]=0$, $\text{dist}[v]=\infty$ for $v \neq s$, and every $\text{pred}[v]=\text{NIL}$. Labels change only through **relaxation** of an edge $(u,v)$ with weight $w(u,v)$:

$$\text{if } \text{dist}[u]+w(u,v)<\text{dist}[v]:\quad \text{dist}[v]\leftarrow \text{dist}[u]+w(u,v),\;\; \text{pred}[v]\leftarrow u$$

**Upper-bound property.** Let $\delta(s,v)$ be the true shortest distance. Then $\text{dist}[v]\ge\delta(s,v)$ always holds.

*Proof (induction on relaxations).* It holds at initialization, assuming no negative cycle is reachable from $s$. If relaxing $(u,v)$ changes $\text{dist}[v]$, the new value is $\text{dist}[u]+w(u,v) \ge \delta(s,u)+w(u,v) \ge \delta(s,v)$, by induction and the triangle inequality. $\blacksquare$

**Worked example.** Take edges $s\to a\,(4)$, $s\to b\,(1)$, $b\to a\,(2)$, $a\to t\,(5)$. Relax them in this order:

| Relax | $\text{dist}[a]$, pred | $\text{dist}[b]$, pred | $\text{dist}[t]$, pred |
|---|---|---|---|
| start | $\infty$, NIL | $\infty$, NIL | $\infty$, NIL |
| $s\to a$ | $4$, $s$ | $\infty$, NIL | $\infty$, NIL |
| $s\to b$ | $4$, $s$ | $1$, $s$ | $\infty$, NIL |
| $b\to a$ | $3$, $b$ | $1$, $s$ | $\infty$, NIL |
| $a\to t$ | $3$, $b$ | $1$, $s$ | $8$, $a$ |

The label of $a$ improved from $4$ to $3$ when a two-edge route beat the direct edge.

**Problem-solving application.** To recover the actual route to $t$, follow predecessors backward, then reverse:

```python
def path(pred, s, t):
    route = [t]
    while route[-1] != s:
        p = pred.get(route[-1])
        if p is None:
            return None          # t is unreachable
        route.append(p)
    return route[::-1]

path({'a': 'b', 'b': 's', 't': 'a'}, 's', 't')  # ['s','b','a','t']
```

Reconstruction takes $O(V)$ time. Storing one predecessor per vertex uses only $O(V)$ space, yet encodes a whole **shortest-path tree**.

**Watch for this:** order matters. Had $a\to t$ been relaxed before $b\to a$, $\text{dist}[t]$ would be $9$ and stale until that edge was relaxed again. Dijkstra's and Bellman–Ford differ mainly in *which edges they relax, and when*.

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

## Tense Edge

**Definition.** Let $G=(V,E)$ be a directed graph with weight function $w$, and let $s$ be a source vertex. A shortest-path algorithm keeps a tentative distance $\text{dist}(v)$ for each vertex. This value is either $\infty$ or the length of some actual path from $s$ to $v$. An edge $u \to v$ is **tense** if

$$\text{dist}(u) + w(u \to v) < \text{dist}(v).$$

A tense edge is proof that $\text{dist}(v)$ is too large: going to $u$ and then crossing the edge is shorter. **Relaxing** the edge repairs this by setting $\text{dist}(v) \leftarrow \text{dist}(u) + w(u \to v)$ and $\text{pred}(v) \leftarrow u$.

**Theorem.** Suppose every vertex is reachable from $s$ and there are no negative cycles. Then $\text{dist}(v)$ equals the true distance $\delta(v)$ for all $v$ if and only if $\text{dist}(s)=0$ and no edge is tense.

*Proof.* If the distances are correct, a tense edge would give a path shorter than the shortest one, which is impossible. Conversely, take a shortest path $s=v_0, v_1, \dots, v_k=v$. No edge is tense, so $\text{dist}(v_i) \le \text{dist}(v_{i-1}) + w(v_{i-1} \to v_i)$. Summing these inequalities gives $\text{dist}(v) \le \delta(v)$. Since $\text{dist}(v)$ is the length of a real path, $\text{dist}(v) \ge \delta(v)$. $\blacksquare$

**Worked example.** Take edges $s\to a$ (4), $s\to b$ (1), $b\to a$ (2), and $a\to c$ (5). Start with $\text{dist}(s)=0$ and all other distances $\infty$.

| Relax | Tension test | Update |
|---|---|---|
| $s\to a$ | $0+4<\infty$ | $\text{dist}(a)=4$ |
| $s\to b$ | $0+1<\infty$ | $\text{dist}(b)=1$ |
| $a\to c$ | $4+5<\infty$ | $\text{dist}(c)=9$ |
| $b\to a$ | $1+2<4$ | $\text{dist}(a)=3$ |

Now $a\to c$ is tense **again**, since $3+5<9$. Relaxing it gives $\text{dist}(c)=8$. No tense edges remain, so all distances are optimal.

```mermaid
graph LR
    s((s: 0)) -->|4| a((a: 3))
    s -->|1| b((b: 1))
    b -->|2| a
    a -->|5| c((c: 8))
```
*Final distances: the shortest path to c is s → b → a → c.*

**Problem-solving application.** Tension gives you a certificate checker. To verify claimed distances, test every edge once, in $O(E)$ time, instead of recomputing shortest paths. You must also confirm $\text{dist}(s)=0$ and that each finite value is achieved by a real path, for example through the $\text{pred}$ pointers.

It also unifies algorithms, which differ mainly in the order they relax edges:

- **Dijkstra** processes the closest unfinished vertex first (nonnegative weights).
- **Bellman–Ford** sweeps all edges $V-1$ times. If an edge is still tense afterward, a negative cycle is reachable from $s$.
- **DAG shortest paths** follow topological order, relaxing each edge once.

**Try it:** Someone claims $\text{dist}(s,a,b,c)=(0,3,1,9)$ for the graph above. Which edge exposes the error? (Check $a\to c$: $3+5<9$.)

---

## Directed Acyclic Graph

A **directed acyclic graph** (DAG) is a set of vertices joined by one-way edges, with no directed cycle: following the arrows from any vertex never brings you back to it.

This property lets you list the vertices so that every edge points from an earlier vertex to a later one. Such a list exists for every finite DAG. Some vertex must have no incoming edges, because otherwise you could follow arrows backward until a vertex repeated, revealing a cycle. List that vertex, delete it, and repeat. Conversely, if such a list exists, every step along an edge moves forward, so no path can return to its start.

This matters because you can compute a value at each vertex from the values at its predecessors. Processing vertices in list order guarantees that each input is ready when you need it, and no value depends on itself.

### Worked example

Take these edges, labeled with travel costs: $s\to a\,(2)$, $s\to b\,(6)$, $a\to b\,(3)$, $a\to t\,(7)$, and $b\to t\,(1)$. What is the cheapest route from $s$ to $t$?

A valid order is $s,a,b,t$. Let $d(v)$ be the cheapest cost from $s$ to $v$. For each vertex, try every incoming edge and keep the smallest total:

- $d(s)=0$
- $d(a)=0+2=2$
- $d(b)=\min(0+6,\ 2+3)=5$
- $d(t)=\min(2+7,\ 5+1)=6$

Tracing back the winning choices gives the route $s\to a\to b\to t$.

Each vertex is processed once and each edge examined a constant number of times, so the total time is $\Theta(|V|+|E|)$, where $|V|$ and $|E|$ count vertices and edges. Negative costs are also allowed, since no cycle exists to traverse repeatedly.

### Problem-solving application: scheduling

A project has tasks $A, B, C, D$ lasting $3, 2, 4, 1$ days. Task $C$ requires $A$, while $D$ requires both $B$ and $C$. Unlimited workers are available. How soon can the project finish?

Draw edges $A\to C$, $B\to D$, and $C\to D$. A task cannot start until its *slowest* prerequisite finishes, so take a maximum (or $0$ if there are none) and add the task's duration:

- $A$ finishes on day $0+3=3$
- $B$ finishes on day $0+2=2$
- $C$ finishes on day $3+4=7$
- $D$ finishes on day $\max(2,7)+1=8$

The project takes **8 days**. Delaying any task in the chain $A\to C\to D$ delays the whole project. By contrast, $B$ can slip up to 5 days without affecting completion.

---

## Edge Relaxation

**Definition.** Shortest-path algorithms keep, for each vertex $v$, a tentative distance $\mathrm{dist}(v)$ (the length of the best path from the source $s$ found so far) and a predecessor $\mathrm{pred}(v)$ (the vertex before $v$ on that path). Initially $\mathrm{dist}(s)=0$, every other $\mathrm{dist}(v)=\infty$, and every $\mathrm{pred}(v)$ is null.

A directed edge $u\to v$ with weight $w(u\to v)$ is **tense** if

$$\mathrm{dist}(u) + w(u\to v) < \mathrm{dist}(v).$$

**Relaxing** a tense edge means setting $\mathrm{dist}(v) \leftarrow \mathrm{dist}(u)+w(u\to v)$ and $\mathrm{pred}(v)\leftarrow u$.

**Why it is safe.** *Claim:* every finite $\mathrm{dist}(v)$ is the length of some walk from $s$ to $v$. *Proof* by induction on the number of relaxations: it holds initially for $s$. A relaxation extends a walk of length $\mathrm{dist}(u)$ by the edge $u\to v$, giving a walk to $v$ of the new length. $\blacksquare$

So with no negative cycles, $\mathrm{dist}(v)$ never drops below the true shortest distance. When no edge is tense, every $\mathrm{dist}(v)$ is exactly shortest.

**Worked example.** Take edges $s\to a$ (4), $s\to b$ (1), $b\to a$ (2), and $a\to t$ (5).

| Relax | $\mathrm{dist}(a)$ | $\mathrm{dist}(b)$ | $\mathrm{dist}(t)$ |
|---|---|---|---|
| start | $\infty$ | $\infty$ | $\infty$ |
| $s\to a$ | 4 | $\infty$ | $\infty$ |
| $s\to b$ | 4 | 1 | $\infty$ |
| $b\to a$ | 3 | 1 | $\infty$ |
| $a\to t$ | 3 | 1 | 8 |

Following predecessors back from $t$ gives the path $s\to b\to a\to t$, of length 8.

**Problem-solving application.** Order matters for efficiency. Had we relaxed $a\to t$ *before* $b\to a$, we would have set $\mathrm{dist}(t)=9$. Improving $\mathrm{dist}(a)$ would then make $a\to t$ tense again, forcing a second relaxation.

Major algorithms differ mainly in the order they choose:

- **Topological order (DAGs):** each edge is relaxed once, in $O(V+E)$ time.
- **Dijkstra (nonnegative weights):** process the closest unfinished vertex next, in $O(E\log V)$ time with a binary heap.
- **Bellman–Ford:** relax all edges $V-1$ times, in $O(VE)$ time. A tense edge remaining afterward reveals a reachable negative cycle.

**Try it:** add edge $t\to b$ with weight $-9$. Which edge becomes tense, and what happens if you keep relaxing? (Check the total weight of the cycle $b\to a\to t\to b$.)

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

## Topological Order

**Definition.** Let $G=(V,E)$ be a directed graph with $n$ vertices. A **topological order** is a listing $v_1, v_2, \dots, v_n$ of all its vertices such that every edge $(v_i, v_j) \in E$ has $i<j$. If edges mean "must happen before," a topological order is a valid schedule.

**Theorem.** A finite directed graph has a topological order if and only if it is a DAG (directed acyclic graph).

*Proof.* If an order exists, positions strictly increase along every edge, so no path can return to its start. Conversely, every nonempty DAG has a vertex with in-degree $0$: otherwise we could follow edges backward forever, and finiteness would force a repeated vertex, giving a cycle. Place such a vertex first, delete it, and repeat on the remaining graph, which is still a DAG. $\blacksquare$

**Worked example.** The proof is also a method, called **Kahn's algorithm**. Take edges

$$A\to C,\; B\to C,\; B\to E,\; C\to D,\; E\to D.$$

The initial in-degrees are $A{:}0,\ B{:}0,\ C{:}2,\ D{:}2,\ E{:}1$. Repeatedly output a vertex of in-degree $0$ and decrease the in-degrees of its successors.

| Remove | Updated in-degrees | Ready next |
|---|---|---|
| $A$ | $C{:}1$ | $B$ |
| $B$ | $C{:}0,\ E{:}0$ | $C, E$ |
| $C$ | $D{:}1$ | $E$ |
| $E$ | $D{:}0$ | $D$ |
| $D$ | none | none |

The result is $A,B,C,E,D$. It is not unique: $B,A,E,C,D$ also works. With a queue of ready vertices, the running time is $O(|V|+|E|)$. If the queue empties before all vertices are output, the graph contains a cycle.

**Problem-solving application.** Suppose tasks $A$ through $E$ take $3, 2, 4, 6, 1$ days respectively in the order $A,B,C,D,E$ of their labels, so $D$ takes $6$ days and $E$ takes $1$. Unlimited workers are available. What is the shortest completion time?

Let $d(v)$ be a task's duration and $F(v)$ its earliest finish time:

$$F(v) = d(v) + \max_{(u,v)\in E} F(u),$$

where the maximum is $0$ if $v$ has no predecessors. Processing in topological order guarantees every $F(u)$ is known when needed:

- $F(A)=3$ and $F(B)=2$
- $F(C)=4+\max(3,2)=7$
- $F(E)=1+2=3$
- $F(D)=6+\max(7,3)=13$

The project needs $13$ days. Tracing which predecessor supplied each maximum gives the **critical path** $A\to C\to D$. Delaying any task on it delays the whole project.

---

## Dag Shortest Paths

**Definition.** Given a weighted directed acyclic graph (DAG) $G=(V,E)$ and a source $s$, *DAG shortest paths* computes the minimum path weight $\delta(s,v)$ to every vertex. Start with $d[s]=0$ and all other values $\infty$. Then visit the vertices in topological order (every edge points from an earlier vertex to a later one). At each vertex $u$, apply this update to every outgoing edge $(u,v)$ of weight $w(u,v)$:

$$d[v] \leftarrow \min\big(d[v],\; d[u] + w(u,v)\big)$$

**Theorem.** When vertex $u$ is visited, $d[u]=\delta(s,u)$.

*Proof.* Use induction on topological position. Vertices before $s$ are unreachable, so $\infty$ is correct, and $d[s]=0$. For any later $u$, all its predecessors come earlier, so by hypothesis their values were correct when their edges into $u$ were processed. Thus $d[u]$ has taken the minimum over every possible final edge. $\blacksquare$

Topological sorting costs $O(V+E)$, and each edge is processed once, so the total is $O(V+E)$. Negative weights are allowed, since a DAG has no cycles.

```mermaid
graph LR
    s -->|2| a
    s -->|6| b
    a -->|3| b
    a -->|8| c
    b -->|-2| c
    b -->|4| t
    c -->|1| t
```
*A weighted DAG with topological order s, a, b, c, t.*

**Worked example.**

| Visit | $d[s]$ | $d[a]$ | $d[b]$ | $d[c]$ | $d[t]$ |
|---|---|---|---|---|---|
| start | 0 | ∞ | ∞ | ∞ | ∞ |
| $s$ | 0 | 2 | 6 | ∞ | ∞ |
| $a$ | 0 | 2 | 5 | 10 | ∞ |
| $b$ | 0 | 2 | 5 | 3 | 9 |
| $c$ | 0 | 2 | 5 | 3 | 4 |

The shortest path to $t$ has weight 4. Tracing back the edge that last improved each value gives $s\to a\to b\to c\to t$.

**Problem-solving application: project scheduling.** Tasks take time, and some must finish before others start. The minimum completion time is set by the *longest* chain of dependent tasks. Model each task duration as an edge weight and run the same algorithm, replacing $\min$ with $\max$ and $\infty$ with $-\infty$.

For example, let $d[\text{start}]=0$, with edges start→A (3), start→B (5), A→end (6), and B→end (2). Then $d[\text{end}]=\max(3+6,\;5+2)=9$. The longest chain is start→A→end, so delaying any task on it delays the whole project.

**Practice.** In the worked graph, change $w(b,c)$ to $5$. Recompute the table. You should find $d[t]=9$, reached directly from $b$.
```
