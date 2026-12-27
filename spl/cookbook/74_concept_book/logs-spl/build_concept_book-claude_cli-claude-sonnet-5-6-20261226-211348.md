# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1052 in / 611 out
- **Latency:** 23222ms
- **Timestamp:** 2026-12-26 21:13:48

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

## Priority Queue

### Definition

A **priority queue** is an abstract data type that stores a collection of comparable values and supports two operations:

- $\text{add}(x)$: insert the value $x$ into the collection.
- $\text{remove}()$: delete and return the **smallest** value currently stored.

Unlike an ordinary queue (first in, first out), the removal order depends on the values, not on arrival time. Duplicates are allowed. If the queue is empty, $\text{remove}()$ is undefined (an implementation typically raises an error). The definition says nothing about how values are stored, and that choice determines the cost of each operation.

### Worked Example

Start with an empty priority queue and apply these operations:

| Operation | Returned | Contents afterward |
|---|---|---|
| add(7) | – | {7} |
| add(3) | – | {3, 7} |
| add(9) | – | {3, 7, 9} |
| remove() | 3 | {7, 9} |
| add(1) | – | {1, 7, 9} |
| remove() | 1 | {7, 9} |
| remove() | 7 | {9} |

The values 7, 3, 9 were added in that order, but 3 came out first. The value 1 was added *after* the others and still came out next, because it was the smallest.

### Implementation Costs

Let $n$ be the number of stored values. Two simple array implementations show the trade-off:

- **Unsorted array:** $\text{add}$ appends in $O(1)$. $\text{remove}$ must scan for the minimum, which takes $\Theta(n)$.
- **Array sorted in descending order:** $\text{remove}$ takes the last element in $O(1)$. $\text{add}$ must find the position and shift elements, which takes $\Theta(n)$.

Either way, one operation is cheap and the other costs $\Theta(n)$. Library implementations do better, and we will assume that both operations cost $O(\log n)$.

### Problem-Solving Application

**Problem.** Given a stream of $N$ numbers, find the $k$ largest using as little memory as possible.

**Solution.** Keep a priority queue that never holds more than $k$ values. Because $\text{remove}()$ returns the smallest value, it always discards the *weakest* of the current candidates.

For each incoming value $x$:
1. $\text{add}(x)$.
2. If the size exceeds $k$, call $\text{remove}()$. The value removed is the smallest, so it cannot be among the $k$ largest.

Trace for $k = 2$ on the stream $5, 1, 8, 3, 9$:

- add 5, add 1 → {1, 5}
- add 8 → {1, 5, 8}, remove 1 → {5, 8}
- add 3 → {3, 5, 8}, remove 3 → {5, 8}
- add 9 → {5, 8, 9}, remove 5 → {8, 9}

The result is {8, 9}, the two largest values.

**Cost.** Each of the $N$ items triggers one $\text{add}$ and at most one $\text{remove}$ on a queue of size at most $k+1$. Each costs $O(\log k)$, so the total time is $O(N \log k)$ using $O(k)$ memory. Sorting the whole stream would cost $O(N \log N)$ time and $O(N)$ memory. When $k \ll N$, the priority queue is much better.

**Key idea:** use a priority queue when you repeatedly need the current minimum while new values keep arriving, as in task scheduling or merging sorted lists.

---

## Dijkstras Algorithm

**Definition.** Dijkstra's algorithm finds shortest paths from a source $s$ in a weighted graph $G=(V,E)$ with all weights $w(u,v)\ge 0$. It instantiates Ford's method of repeatedly *relaxing* edges:

$$\text{if } d[u]+w(u,v)<d[v], \text{ then } d[v]\leftarrow d[u]+w(u,v).$$

Initially $d[s]=0$ and every other $d[v]=\infty$. A priority queue keyed by tentative distance $d$ repeatedly extracts the closest unfinalized vertex $u$, finalizes it, and relaxes its outgoing edges. With a binary heap the running time is $O((V+E)\log V)$.

**Theorem.** When $u$ is extracted, $d[u]=\delta(s,u)$, the true shortest distance.

*Proof.* Assume all earlier extractions were correct. Take any path from $s$ to $u$, and let $(x,y)$ be its first edge leaving the finalized set. Relaxing from $x$ ensures $d[y]$ is at most the length of the path up to $y$. Since $u$ was chosen, $d[u]\le d[y]$. The remaining edges are nonnegative, so the whole path has length at least $d[u]$. $\blacksquare$

**Worked example.** Find distances from $A$.

```mermaid
graph LR
  A((A)) -->|4| B((B))
  A -->|1| C((C))
  C -->|2| B
  B -->|1| D((D))
  C -->|5| D
```
*A directed graph with nonnegative weights; the shortest route to D is A, C, B, D.*

| Extract | $d[B]$ | $d[C]$ | $d[D]$ |
|---|---|---|---|
| $A$ (0) | 4 | 1 | $\infty$ |
| $C$ (1) | 3 | 1 | 6 |
| $B$ (3) | 3 | 1 | 4 |
| $D$ (4) | 3 | 1 | 4 |

Recording each vertex's predecessor when its distance improves recovers the path $A\to C\to B\to D$, of length 4.

**Problem-solving application.** A delivery robot must travel from a depot to a customer, and some corridors are slow. Model intersections as vertices and travel times as weights, then run:

```python
import heapq

def dijkstra(graph, s):
    dist = {s: 0}
    pq = [(0, s)]
    while pq:
        d, u = heapq.heappop(pq)
        if d > dist[u]:
            continue          # stale queue entry
        for v, w in graph[u]:
            if d + w < dist.get(v, float('inf')):
                dist[v] = d + w
                heapq.heappush(pq, (d + w, v))
    return dist
```

Negative weights break the proof. With edges $s\to a$ (2), $s\to b$ (3), and $b\to a$ (−2), vertex $a$ is finalized at distance 2, although the route through $b$ costs 1. For such graphs, use the Bellman–Ford algorithm.

**Try it:** in the worked example, change $w(C,B)$ to 4. Which path to $D$ is now shortest? (Answer: $A\to B\to D$, length 5.)
```
