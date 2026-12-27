# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3132 in / 1773 out
- **Latency:** 53588ms
- **Timestamp:** 2026-12-26 21:15:34

## Output

```output


---

## Shortest Path Distance

**Definition.** Let $G=(V,E)$ be a directed graph with edge weights $w:E\to\mathbb{R}$. A *walk* is a sequence of consecutive edges, possibly repeating vertices, and its weight $w(P)$ is the sum of its edge weights. The **shortest path distance** is

$$\text{dist}(u,v)=\inf\{\,w(P) : P \text{ is a walk from } u \text{ to } v\,\}.$$

This gives three cases:

- $\text{dist}(u,v)=+\infty$ if $v$ is unreachable from $u$.
- $\text{dist}(u,v)=-\infty$ if some walk from $u$ to $v$ passes through a negative-weight cycle, since each extra lap lowers the total.
- Otherwise, it is the finite weight of a lightest path.

In particular, $\text{dist}(u,u)=0$ (the empty walk), unless $u$ lies on a negative cycle, in which case it is $-\infty$.

**Triangle inequality.** For every edge $(x,v)$,

$$\text{dist}(u,v)\le \text{dist}(u,x)+w(x,v).$$

*Proof:* Any walk to $x$, extended by edge $(x,v)$, is a walk to $v$. The minimum over all walks to $v$ can be no larger. $\square$

**Worked example.** Take edges $s\to a\,(4)$, $s\to b\,(1)$, $b\to a\,(2)$, $a\to c\,(1)$, $b\to c\,(5)$, and $d\to s\,(3)$.

- $\text{dist}(s,s)=0$ and $\text{dist}(s,b)=1$.
- $\text{dist}(s,a)=\min(4,\;1+2)=3$.
- $\text{dist}(s,c)=\min(3+1,\;1+5)=4$.
- $\text{dist}(s,d)=+\infty$, because no edge enters $d$.

Now add $c\to b\,(-4)$. The cycle $b\to a\to c\to b$ has weight $2+1-4=-1$. Therefore the distances from $s$ to $a$, $b$, and $c$ all become $-\infty$, while $\text{dist}(s,s)=0$ and $\text{dist}(s,d)=+\infty$.

**Problem-solving application: checking an answer.** A program claims that, in the original graph, $D(s,a,b,c,d)=(0,3,1,3,\infty)$. Can you refute it without listing every path?

Test $D(v)\le D(x)+w(x,v)$ on each edge. All edges pass, including $a\to c$, since $3\le 4$. Passing is therefore not enough: these inequalities only prevent values from being *too large* (given $D(s)=0$).

Each finite value must also be **achieved** by a real path. Trace predecessors along *tight* edges, where $D(v)=D(x)+w(x,v)$. Vertex $c$ has none: $3\ne 3+1$ and $3\ne 1+5$. So $D(c)=3$ is impossible.

With $D(c)=4$, the tight chain $s\to b\to a\to c$ certifies the value. This two-part test (no edge can improve a value, and every value is attained) is the basis for proving Dijkstra's and Bellman–Ford correct.

---

## Single Source Shortest Path

**Definition.** Given a directed graph $G=(V,E)$ with edge weights $w(u,v)$ and a source $s$, the *single source shortest path* (SSSP) problem asks for the distance $\delta(s,v)$, the minimum total weight of any path from $s$ to $v$, for every $v \in V$. Unreachable vertices have $\delta = \infty$. A negative-weight cycle reachable from $s$ leaves $\delta$ undefined (effectively $-\infty$) for every vertex it can reach.

Each algorithm keeps an estimate $d[v]$ and a predecessor $\pi[v]$. Initially $d[s]=0$ and all other estimates are $\infty$. The core operation is **relaxing** an edge:

$$\text{if } d[u]+w(u,v) < d[v]: \quad d[v] \leftarrow d[u]+w(u,v),\ \ \pi[v] \leftarrow u$$

**Path-relaxation property.** If $s=v_0,v_1,\dots,v_k$ is a shortest path and its edges are relaxed in that order (possibly interleaved with other relaxations), then $d[v_k]=\delta(s,v_k)$. This follows by induction on $k$. The algorithms differ in how they guarantee this order:

| Graph type | Algorithm | Time |
|---|---|---|
| Unweighted | BFS | $O(V+E)$ |
| DAG, any weights | Relax in topological order | $O(V+E)$ |
| Nonnegative weights | Dijkstra (binary heap) | $O((V+E)\log V)$ |
| General weights | Bellman-Ford | $O(VE)$ |

**Worked example.** Take edges $s\to a\,(4)$, $s\to b\,(1)$, $b\to a\,(2)$, $a\to c\,(1)$, $b\to c\,(5)$. The weights are nonnegative, so use Dijkstra, repeatedly finalizing the unfinished vertex with the smallest $d$.

| Finalized | $d[a]$ | $d[b]$ | $d[c]$ |
|---|---|---|---|
| $s$ | 4 | 1 | $\infty$ |
| $b$ | 3 | 1 | 6 |
| $a$ | 3 | 1 | 4 |

Following predecessors back from $c$ gives the path $s\to b\to a\to c$, of length 4.

**Problem-solving application.** Suppose a travel coupon makes **one** edge free. What is the cheapest trip from $s$ to $c$?

Rather than inventing a new algorithm, change the graph. Make two copies of each vertex, $(v,0)$ for "coupon unused" and $(v,1)$ for "coupon used." For every edge $u\to v$, add:

- $(u,0)\to(v,0)$ with weight $w$
- $(u,1)\to(v,1)$ with weight $w$
- $(u,0)\to(v,1)$ with weight $0$

Now run Dijkstra from $(s,0)$. The graph only doubles in vertices and triples in edges, so the asymptotic running time is unchanged. The answer is $d[(c,1)]=1$, achieved by taking $s\to a$ free and then paying 1 for $a\to c$. The original shortest path would cost $4-2=2$ with the coupon, so discounting that path afterward gives the wrong answer.

**Strategy.** Define vertices as *states*, define edges as *legal moves*, then choose the fastest algorithm whose assumptions the weights satisfy. If a coupon were instead a rebate creating negative edges, Dijkstra's guarantee would fail, and you would need Bellman-Ford (or DAG relaxation if the graph is acyclic).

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

## All Pairs Shortest Paths

**Definition.** Let $G=(V,E)$ be a directed graph with edge weights $w$ and no negative-weight cycles. The **all-pairs shortest paths (APSP)** problem asks for two $V\times V$ arrays: $dist[u][v]$, the minimum total weight of any path from $u$ to $v$ ($\infty$ if none exists), and $pred[u][v]$, the vertex just before $v$ on one such path.

The **Floyd–Warshall** algorithm solves it by dynamic programming. Number the vertices $1,\dots,V$ and let $d^{(k)}_{uv}$ be the shortest distance using only intermediate vertices from $\{1,\dots,k\}$. A shortest path either avoids $k$ or passes through it exactly once, so

$$d^{(k)}_{uv}=\min\left(d^{(k-1)}_{uv},\; d^{(k-1)}_{uk}+d^{(k-1)}_{kv}\right).$$

The base case $d^{(0)}_{uv}$ is $0$ if $u=v$, $w(u,v)$ if the edge exists, and $\infty$ otherwise. Three nested loops, with $k$ outermost, give $\Theta(V^3)$ time. Updating one array in place is safe, so space is $\Theta(V^2)$.

**Worked example.** Take edges $1\to2$ (4), $1\to3$ (11), $2\to3$ (2), and $3\to1$ (3).

$$D^{(0)}=\begin{pmatrix}0&4&11\\ \infty&0&2\\ 3&\infty&0\end{pmatrix},\qquad D^{(3)}=\begin{pmatrix}0&4&6\\5&0&2\\3&7&0\end{pmatrix}$$

- $k=1$: $d_{32}$ becomes $3+4=7$.
- $k=2$: $d_{13}$ improves from $11$ to $4+2=6$.
- $k=3$: $d_{21}$ becomes $2+3=5$.

Each time $d_{uv}$ improves through $k$, set $pred[u][v]=pred[k][v]$. So $pred[1][3]=2$ and $pred[1][2]=1$. Following predecessors backward from $3$ recovers the path $1\to2\to3$.

**Problem-solving application.** A delivery company wants to place one depot so that the worst-case round trip to any customer site is as short as possible. Compute APSP, then choose

$$c^*=\arg\min_{c}\max_{v}\left(dist[c][v]+dist[v][c]\right).$$

In the example, the round trips from vertex 1 are $4+5=9$ and $6+3=9$. From vertex 2 they are $9$ and $9$, and from vertex 3 they are $9$ and $9$. All three locations tie, as expected on a single cycle of total weight 9.

**Choosing an algorithm.** For sparse graphs with nonnegative weights, running Dijkstra from every vertex costs $O(VE\log V)$ with a binary heap, which beats $V^3$ when $E\ll V^2/\log V$. With negative edges, Johnson's algorithm first reweights them using Bellman–Ford. Floyd–Warshall also detects negative cycles: one exists exactly when some final $dist[v][v]<0$.

---

## Bellman Ford Algorithm

**Definition.** Given a directed graph $G=(V,E)$ with edge weights $w$ and a source $s$, the **Bellman–Ford algorithm** computes shortest-path distances from $s$, even when some weights are negative. Set $d[s]=0$ and all other $d[v]=\infty$. Then make $|V|-1$ passes, **relaxing** every edge $(u,v)$ in each pass:

$$d[v] \leftarrow \min\big(d[v],\; d[u]+w(u,v)\big)$$

One final pass checks for improvement. If any edge can still be relaxed, a negative cycle is reachable from $s$. The running time is $O(VE)$.

**Why it works.** *Claim:* after $k$ passes, $d[v]$ is at most the weight of the cheapest path from $s$ to $v$ using at most $k$ edges. *Proof by induction:* the case $k=0$ is immediate. For the step, take such a cheapest path ending in edge $(u,v)$. Its prefix uses at most $k-1$ edges, so $d[u]$ is already small enough, and relaxing $(u,v)$ in pass $k$ gives the bound. Without negative cycles, some shortest path repeats no vertex, so it has at most $|V|-1$ edges. $\blacksquare$

**Worked example.** Relax the edges in this order: $a\to c\,(2)$, $b\to a\,(-3)$, $s\to a\,(4)$, $s\to b\,(5)$.

| Pass | $d[s]$ | $d[a]$ | $d[b]$ | $d[c]$ |
|---|---|---|---|---|
| Start | 0 | ∞ | ∞ | ∞ |
| 1 | 0 | 4 | 5 | ∞ |
| 2 | 0 | 2 | 5 | 6 |
| 3 | 0 | 2 | 5 | 4 |

The path $s\to b\to a\to c$ costs $5-3+2=4$. A fourth pass changes nothing, so there is no reachable negative cycle. Dijkstra's algorithm, in its standard form, would finalize $a$ at distance 4 before discovering the cheaper route through $b$.

**Problem-solving application: currency arbitrage.** Suppose the exchange rates are USD→EUR $0.9$, EUR→GBP $0.9$, and GBP→USD $1.25$. You want a cycle whose rates multiply to more than 1. Assign each edge the weight $w=-\ln r$. Then

$$\prod r_i > 1 \iff \sum -\ln r_i < 0,$$

so profitable trading loops are exactly negative cycles. Here $0.9 \times 0.9 \times 1.25 = 1.0125$, a 1.25% gain per loop before fees. Bellman–Ford detects it when an edge still relaxes on pass $|V|$. Following predecessor pointers from that edge's endpoint recovers the loop.

**Practice tip.** If a full pass makes no updates, stop early. This keeps the $O(VE)$ worst case but often saves substantial work.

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

---

## Vertex Reweighting

**Definition.** Let $G=(V,E)$ be a directed graph with edge weights $w$. **Vertex reweighting** assigns a price (or *potential*) $h(v)$ to each vertex and replaces every weight with

$$w_h(u,v) = w(u,v) + h(u) - h(v).$$

**Theorem.** For any fixed pair $s,t$, a path from $s$ to $t$ is shortest under $w_h$ exactly when it is shortest under $w$.

**Proof.** For a path $p = (v_0=s, v_1, \dots, v_k=t)$, the intermediate prices telescope:

$$w_h(p)=\sum_{i=1}^{k}\big[w(v_{i-1},v_i)+h(v_{i-1})-h(v_i)\big] = w(p)+h(s)-h(t).$$

Every $s$-to-$t$ path shifts by the same constant, so their ranking is unchanged. $\blacksquare$

On a cycle, $s=t$, so its weight does not change at all. Reweighting therefore cannot remove a negative cycle.

**Choosing prices.** Dijkstra's algorithm requires nonnegative weights. Add a new source $q$ with a zero-weight edge to every vertex, and let $h(v)=\delta(q,v)$, the shortest-path distance from $q$. The triangle inequality $h(v)\le h(u)+w(u,v)$ then gives $w_h(u,v)\ge 0$.

**Worked example.** Take $w(a,b)=-2$, $w(b,c)=-1$, and $w(a,c)=2$.

1. Shortest distances from $q$ are $h(a)=0$, $h(b)=-2$, $h(c)=-3$.
2. The new weights are $w_h(a,b)=0$, $w_h(b,c)=0$, and $w_h(a,c)=5$.
3. The paths $a\to b\to c$ and $a\to c$ originally cost $-3$ and $2$. They now cost $0$ and $5$. Both rose by $h(a)-h(c)=3$.
4. To recover a true distance, undo the shift: $\delta(a,c)=0-h(a)+h(c)=-3$.

**Problem-solving application: all-pairs shortest paths.** You need distances between all pairs in a sparse road or cost network with some negative edges and no negative cycles. **Johnson's algorithm** works as follows:

1. Run Bellman–Ford once from $q$ to find $h$, in $O(VE)$ time. If it detects a negative cycle, stop.
2. Compute $w_h$ for every edge, in $O(E)$ time.
3. Run Dijkstra from each vertex using $w_h$.
4. Convert each result back: $\delta(u,v)=\delta_h(u,v)-h(u)+h(v)$.

With Fibonacci heaps, the total time is $O(V^2\log V+VE)$. For sparse graphs, this beats the $O(V^3)$ Floyd–Warshall algorithm asymptotically.

**Common pitfall.** Adding one constant to every edge does *not* work, because it penalizes paths with more edges. If $w(b,c)$ were $3$, the route through $b$ would cost $1$, beating the direct cost of $2$. Adding $2$ to every edge changes these costs to $5$ and $4$, reversing the answer. Vertex prices avoid this because intermediate terms cancel.

---

## Johnsons Algorithm

**Johnson's algorithm** solves the all-pairs shortest paths (APSP) problem on a weighted directed graph that may have negative edges but no negative cycles. Dijkstra's algorithm is fast but requires non-negative weights, so Johnson's algorithm first *reweights* the edges:

1. Add a new vertex $s$ with a $0$-weight edge to every vertex.
2. Run Bellman-Ford from $s$ to get a **price** $h(v) = \delta(s,v)$. If it detects a negative cycle, stop.
3. Set $w'(u,v) = w(u,v) + h(u) - h(v)$.
4. Run Dijkstra from every vertex using $w'$.
5. Recover true distances: $\delta(u,v) = \delta'(u,v) - h(u) + h(v)$.

**Theorem.** Reweighting preserves shortest paths and makes every edge non-negative.

**Proof.** For a path $p$ from $u$ to $v$, the intermediate prices telescope, so $w'(p) = w(p) + h(u) - h(v)$. Every $u \to v$ path shifts by the same amount, so the shortest one stays shortest. Also, shortest distances from $s$ satisfy the triangle inequality $h(v) \le h(u) + w(u,v)$, hence $w'(u,v) \ge 0$. $\blacksquare$

Adding one large constant to every edge would *not* work, because it penalizes paths with more edges.

### Worked example

Take edges $a\to b\,(-2)$, $b\to c\,(3)$, $a\to c\,(4)$, and $c\to a\,(1)$.

- **Prices:** Bellman-Ford gives $h(a)=0$, $h(b)=-2$, $h(c)=0$.
- **New weights:** in the same edge order, $w' = 0,\ 1,\ 4,\ 1$.
- **Dijkstra from $a$:** $\delta'(a,b)=0$ and $\delta'(a,c)=1$ (through $b$, beating the direct cost of $4$).
- **Recover:** $\delta(a,b) = 0 - 0 + (-2) = -2$ and $\delta(a,c) = 1 - 0 + 0 = 1$.

Repeating from $b$ and $c$ completes the distance table.

### Problem-solving application

With binary heaps, Bellman-Ford costs $O(VE)$ and the $V$ Dijkstra runs cost $O(V(V+E)\log V)$. This is $O(VE\log V)$ when $E \ge V$.

Suppose a delivery network has $V = 10^4$ locations and $E = 5\times10^4$ roads, some with negative net cost because of pickup revenue. Which APSP method should you use?

- **Floyd-Warshall:** $V^3 = 10^{12}$ operations.
- **Johnson:** $VE\log_2 V \approx 7\times10^9$ operations.

Johnson's algorithm is roughly $150$ times cheaper by this estimate. For a dense graph with $E=\Theta(V^2)$, its bound becomes $O(V^3\log V)$, so Floyd-Warshall's $\Theta(V^3)$ is better.

**Practice:** If one road cost changes, can you reuse the old prices? Yes, provided its new reweighted cost $w'$ remains non-negative. You must still recompute any affected distances.
```
