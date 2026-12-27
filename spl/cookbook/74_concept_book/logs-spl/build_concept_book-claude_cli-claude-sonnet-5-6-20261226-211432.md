# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 4170 in / 2462 out
- **Latency:** 60522ms
- **Timestamp:** 2026-12-26 21:14:32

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

## Obvious Apsp

**Definition.** The *all-pairs shortest paths* (APSP) problem asks for the distance $\delta(u,v)$ between every ordered pair of vertices in a weighted directed graph $G=(V,E)$. The *obvious* solution runs a single-source shortest-path (SSSP) algorithm once from each of the $|V|$ vertices. The run from source $s$ fills row $s$ of a $|V|\times|V|$ distance matrix.

Correctness follows directly: if SSSP correctly computes $\delta(s,v)$ for all $v$, then repeating it for every $s$ covers all pairs. The total cost is $|V|\cdot T_{\text{SSSP}}$, so the choice of SSSP algorithm matters:

| Graph type | SSSP algorithm | APSP time |
|---|---|---|
| Unweighted | BFS | $O(V(V+E))$ |
| DAG | Topological-order relaxation | $O(V(V+E))$ |
| Nonnegative weights | Dijkstra (binary heap) | $O(V(V+E)\log V)$ |
| General weights | Bellman–Ford | $O(V^2E)$ |

Since the output has $V^2$ entries, no APSP algorithm that writes out the full matrix can run faster than $\Omega(V^2)$.

**Worked example.** Take edges $A\to B$ (4), $A\to C$ (1), $C\to B$ (2), and $B\to A$ (3). All weights are nonnegative, so run Dijkstra three times.

- From $A$: settle $A(0)$, then $C(1)$, which improves $B$ from 4 to $1+2=3$.
- From $B$: settle $B(0)$, then $A(3)$, which gives $C = 3+1 = 4$.
- From $C$: settle $C(0)$, then $B(2)$, which gives $A = 2+3 = 5$.

$$
D=\begin{array}{c|ccc} & A&B&C\\ \hline A&0&3&1\\ B&3&0&4\\ C&5&2&0\end{array}
$$

```mermaid
graph LR
    A((A)) -->|4| B((B))
    A -->|1| C((C))
    C -->|2| B
    B -->|3| A
```
*The example graph: the path A→C→B (cost 3) beats the direct edge A→B (cost 4).*

**Problem-solving application.** A road network has $V=10{,}000$ intersections, $E=30{,}000$ one-way segments, and nonnegative travel times. Which SSSP routine should you repeat?

Repeated Dijkstra costs about $V(V+E)\log_2 V \approx 10^4 \cdot 4\times10^4 \cdot 13 \approx 5\times10^9$ basic operations. Repeated Bellman–Ford costs up to $V^2E = 3\times10^{12}$, roughly 600 times more. Choose Dijkstra. The runs are also independent, so they can execute in parallel.

Now suppose some weights are negative, with no negative cycles. Dijkstra is no longer guaranteed to be correct, and on dense graphs ($E=\Theta(V^2)$) repeated Bellman–Ford costs $O(V^4)$. This bottleneck motivates better methods: Floyd–Warshall achieves $O(V^3)$, and Johnson's algorithm reweights the edges once so that Dijkstra can be used from every source.
```
