# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 7277 in / 4362 out
- **Latency:** 98260ms
- **Timestamp:** 2026-12-26 21:10:56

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

## Fifo Queue

**Definition.** A **first-in-first-out (FIFO) queue** is a sequence that supports two main operations:

- $\text{enqueue}(Q, x)$: add $x$ at the **back**.
- $\text{dequeue}(Q)$: remove and return the element at the **front**.

Elements leave in exactly the order they arrived. If $Q = \langle q_1, \dots, q_n \rangle$, then enqueue gives $\langle q_1, \dots, q_n, x \rangle$, and dequeue returns $q_1$, leaving $\langle q_2, \dots, q_n \rangle$. With a linked list or circular array, each operation takes $O(1)$ time (amortized, if the array must resize).

**Worked example.** Starting with an empty queue:

| Operation | Queue (front → back) | Returned |
|---|---|---|
| enqueue A | A | |
| enqueue B | A, B | |
| dequeue | B | A |
| enqueue C | B, C | |
| dequeue | C | B |

**Problem-solving application: breadth-first search (BFS).** To find the fewest edges from a source $s$ to every vertex, mark $s$ with $d(s)=0$ and enqueue it. Then repeatedly dequeue a vertex $u$. For each undiscovered neighbor $v$, set $d(v) = d(u)+1$ and enqueue $v$.

```python
from collections import deque

def bfs(graph, s):
    dist = {s: 0}
    Q = deque([s])
    while Q:
        u = Q.popleft()          # O(1); list.pop(0) is O(n)
        for v in graph[u]:
            if v not in dist:    # mark when enqueued
                dist[v] = dist[u] + 1
                Q.append(v)
    return dist
```

**Why FIFO gives shortest paths.** The invariant is that the queue's distances are nondecreasing from front to back and differ by at most 1. It holds initially. Removing the front preserves it, and each appended vertex has distance $d(u)+1$, which is no smaller than any distance already queued and at most 1 more than the new front. So all vertices at distance $k$ are processed before any at distance $k+1$, and the first discovery of a vertex is along a shortest path.

Each vertex is enqueued at most once and each adjacency list is scanned once, so BFS runs in $O(V+E)$ time.

```mermaid
graph LR
    E["enqueue (back)"] --> C["C: d=2"]
    C --> B["B: d=1"]
    B --> A["A: d=1 (front)"]
    A --> D["dequeue"]
```

*Vertices enter at the back and leave from the front, so nearer vertices are processed first.*

**Try it.** For edges $s\!-\!a$, $s\!-\!b$, $a\!-\!c$, $b\!-\!c$, $c\!-\!t$, trace the queue. You should get dequeue order $s, a, b, c, t$ and $d(t)=3$. If you replace the FIFO queue with a last-in-first-out stack, the traversal becomes depth-first in character and loses the shortest-path guarantee.

---

## Fords Generic Algorithm

**Definition.** Given a directed graph with edge weights $w$ and a source $s$, set $\text{dist}(s)=0$ and $\text{dist}(v)=\infty$ for all other $v$. An edge $u\to v$ is **tense** if

$$\text{dist}(u)+w(u\to v)<\text{dist}(v).$$

To **relax** it, set $\text{dist}(v)\leftarrow\text{dist}(u)+w(u\to v)$ and $\text{pred}(v)\leftarrow u$. Ford's algorithm is simply: *while any edge is tense, relax one.* It does not specify which.

**Theorem.** If no negative cycle is reachable from $s$, the algorithm terminates with correct shortest-path distances, whatever order it uses.

**Proof.** Every finite $\text{dist}(v)$ is the length of some walk from $s$ to $v$. Such a walk never contains a cycle, because returning to a vertex with a strictly smaller label would require a negative cycle. There are finitely many simple paths and each relaxation strictly lowers a label, so the process terminates. At that point, $\text{dist}(v)\le\text{dist}(u)+w(u\to v)$ for every edge. Summing these inequalities along any path $s\to v$ shows that $\text{dist}(v)$ is at most that path's length. $\blacksquare$

**Worked example.** Take edges $s\to a\,(4)$, $s\to b\,(1)$, $b\to a\,(2)$, $a\to t\,(1)$, $b\to t\,(5)$.

| Relax | $a$ | $b$ | $t$ |
|---|---|---|---|
| start | $\infty$ | $\infty$ | $\infty$ |
| $s\to a$ | 4 | $\infty$ | $\infty$ |
| $a\to t$ | 4 | $\infty$ | 5 |
| $s\to b$ | 4 | 1 | 5 |
| $b\to a$ | 3 | 1 | 5 |
| $a\to t$ | 3 | 1 | 4 |

No edge is now tense. Notice that $a\to t$ was relaxed twice because it was first used before $\text{dist}(a)$ was final.

**Problem-solving application.** Efficiency depends entirely on the order of relaxations; a poor order can take exponentially many. Choose the order from the graph's structure:

| Graph property | Strategy | Time |
|---|---|---|
| Unweighted | Breadth-first search | $O(V+E)$ |
| Acyclic | Topological order | $O(V+E)$ |
| Nonnegative weights | Dijkstra (binary heap, all vertices reachable) | $O(E\log V)$ |
| Arbitrary weights | Bellman–Ford | $O(VE)$ |

The tense-edge test also checks someone else's answer. Suppose a program reports $(s,a,b,t)=(0,3,1,5)$. Scanning the edges reveals $3+1<5$, so $a\to t$ is tense and the output is wrong. Having no tense edges is not sufficient on its own: also confirm that $\text{dist}(s)=0$ and that each other finite label is achieved through its predecessor chain back to $s$. This verifies a solution in $O(V+E)$ time without recomputing it.

---

## Breadth First Search

**Definition.** Breadth-first search (BFS) is a graph traversal that starts at a vertex $s$ and visits vertices in order of increasing distance (number of edges) from $s$: first $s$, then its neighbours, then their unvisited neighbours, and so on. It uses a **queue** (first in, first out) to hold vertices that have been discovered but not yet processed, and a **seen** array to ensure no vertex is enqueued twice.

For a graph with $n$ vertices and $m$ edges stored as adjacency lists:

```python
from collections import deque

def bfs(adj, s):
    n = len(adj)
    seen = [False] * n
    order = []
    seen[s] = True
    q = deque([s])
    while q:
        u = q.popleft()
        order.append(u)
        for v in adj[u]:
            if not seen[v]:
                seen[v] = True   # mark when enqueued, not when dequeued
                q.append(v)
    return order
```

Marking a vertex when it is *enqueued* is essential: it guarantees each vertex enters the queue at most once.

**Worked example.** Let $n=6$ with adjacency lists
$0:[1,2]$, $1:[0,3]$, $2:[0,3,4]$, $3:[1,2,5]$, $4:[2]$, $5:[3]$. Run BFS from $s=0$.

| Step | Dequeue | Newly enqueued | Queue after |
|---|---|---|---|
| 1 | 0 | 1, 2 | [1, 2] |
| 2 | 1 | 3 | [2, 3] |
| 3 | 2 | 4 | [3, 4] |
| 4 | 3 | 5 | [4, 5] |
| 5 | 4 | none | [5] |
| 6 | 5 | none | [] |

Visit order: $0,1,2,3,4,5$. Vertices 1 and 2 are at distance 1, vertices 3 and 4 at distance 2, and vertex 5 at distance 3.

**Running time.** Each vertex is enqueued and dequeued at most once, costing $O(n)$ in total. Each vertex's adjacency list is scanned exactly once, when it is dequeued. The list lengths sum to $2m$ for an undirected graph (or $m$ for a directed one). The total work is therefore
$$O(n) + O\!\left(\sum_{u} \deg(u)\right) = O(n+m).$$
An adjacency matrix would instead force $\Theta(n)$ work per vertex, giving $\Theta(n^2)$. This is why adjacency lists are the natural representation for BFS.

**Problem-solving application: shortest paths.** Because the queue is FIFO, vertices are dequeued in nondecreasing order of distance from $s$. This makes BFS correct for shortest paths in *unweighted* graphs. To exploit this, record a distance and a parent for each vertex:

```python
def bfs_dist(adj, s):
    dist = [-1] * len(adj)
    parent = [None] * len(adj)
    dist[s] = 0
    q = deque([s])
    while q:
        u = q.popleft()
        for v in adj[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1
                parent[v] = u
                q.append(v)
    return dist, parent
```

Here `dist[v] == -1` plays the role of the seen array. In the example, `dist[5] = 3`. Following parents from 5 gives $5 \to 3 \to 1 \to 0$, a shortest path of length 3. (Vertex 3 was first discovered from 1, so that is its parent.)

Other standard uses follow from the same idea:

- **Connectivity:** any vertex with `dist == -1` after the search is unreachable from $s$. Repeating BFS from each unseen vertex counts connected components in $O(n+m)$ total.
- **Bipartite testing:** colour vertices by the parity of `dist`. The graph is bipartite exactly when no edge joins two vertices of the same parity.
- **Grid mazes:** treat each open cell as a vertex and each adjacent open cell as a neighbour. BFS gives the fewest-move route.

**Caution:** with weighted edges, BFS no longer yields shortest paths, because fewer edges does not mean smaller total weight. Use Dijkstra's algorithm in that case.

---

## Bfs Phase Analysis

**Definition.** *BFS phase analysis* is a proof technique that splits a breadth-first search into rounds. Imagine a token $\star$ placed in the queue behind the source $s$, so that initially $Q=[s,\star]$ and $d[s]=0$. BFS runs as usual, assigning $d[v]=d[u]+1$ when it first discovers $v$ from $u$. Whenever $\star$ reaches the front, the current phase ends. We remove the token and, if $Q$ is nonempty, append it to the back.

Let $\delta(s,v)$ be the length of a shortest path from $s$ to $v$, and let $L_i=\{v:\delta(s,v)=i\}$.

**Theorem.** At the start of phase $i$, $Q$ consists of exactly the vertices of $L_i$ followed by $\star$. The labeled vertices are exactly those in $L_0\cup\dots\cup L_i$, each with $d[v]=\delta(s,v)$.

**Proof** (induction on $i$). The case $i=0$ holds because $Q=[s,\star]$. Assume the claim for $i$. During phase $i$, BFS dequeues every $u\in L_i$ and labels each still-unlabeled neighbor $v$ with $i+1$. Such a $v$ is not in $L_0,\dots,L_i$, so $\delta(s,v)\ge i+1$. The edge $(u,v)$ gives $\delta(s,v)\le i+1$. Conversely, every $v\in L_{i+1}$ has a neighbor in $L_i$, so it gets discovered. Thus exactly $L_{i+1}$ is enqueued behind $\star$. $\qquad\blacksquare$

**Corollary.** Labels are assigned in non-decreasing order.

**Worked example.** Take undirected edges $sa, sb, ac, bc, bd, ce, de$.

| Phase | Queue at start | Newly labeled |
|---|---|---|
| 0 | $[s,\star]$ | $a,b \to 1$ |
| 1 | $[a,b,\star]$ | $c,d \to 2$ |
| 2 | $[c,d,\star]$ | $e \to 3$ |
| 3 | $[e,\star]$ | none |

**Problem-solving application.** *Find all users exactly $k$ friendships away from $s$.* By the theorem, the queue at the start of phase $k$ is the answer, so we can stop there.

```python
from collections import deque

def at_distance(G, s, k):
    Q, seen, phase = deque([s, None]), {s}, 0   # None is the token
    while phase < k and len(Q) > 1:
        u = Q.popleft()
        if u is None:
            phase += 1
            Q.append(None)
        else:
            for v in G[u]:
                if v not in seen:
                    seen.add(v)
                    Q.append(v)
    return [v for v in Q if v is not None] if phase == k else []
```

The running time is $O(V+E)$ in the worst case: each vertex is enqueued at most once, each adjacency list is scanned at most once, and the token moves at most $V$ times.

**Try it:** Where does the proof fail if edges have different positive weights? A path with more edges can then be shorter, so discovery in phase $i+1$ no longer guarantees a shortest distance. This motivates Dijkstra's algorithm.
```
