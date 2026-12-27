# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3122 in / 1768 out
- **Latency:** 45944ms
- **Timestamp:** 2026-12-26 21:16:28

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

## Negative Cycle

**Definition.** In a weighted directed graph with weight function $w$, a **negative cycle** is a cycle $C = (v_0, v_1, \dots, v_k = v_0)$ whose total weight is negative:

$$w(C) = \sum_{i=1}^{k} w(v_{i-1}, v_i) < 0$$

Individual negative edges are not the problem; only the cycle's sum matters.

**Why shortest paths break.** Suppose a walk from $s$ to $t$ can visit a vertex on $C$, and let $P$ be its weight. Going around the cycle $n$ extra times gives weight $P + n\cdot w(C)$, which tends to $-\infty$ as $n \to \infty$. No minimum exists, so we write $\delta(s,t) = -\infty$.

**Detection theorem (Bellman–Ford).** Initialize $d[s]=0$ and all other $d[v]=\infty$. Relax every edge $|V|-1$ times using $d[v] \leftarrow \min(d[v],\, d[u]+w(u,v))$. A negative cycle is reachable from $s$ if and only if some edge can still be relaxed.

*Proof.* If no such cycle is reachable, every shortest path is simple, with at most $|V|-1$ edges, so all distances have converged. Conversely, suppose a reachable cycle admits no further relaxation. Then $d[v_i] \le d[v_{i-1}] + w(v_{i-1},v_i)$ for every edge on it. Summing around the cycle cancels the $d$ terms, leaving $0 \le w(C)$. So a negative cycle must always have a relaxable edge. $\blacksquare$

**Worked example.** Take edges $s\to a$ (4), $a\to b$ (2), $b\to c$ (−5), $c\to a$ (1).

```mermaid
graph LR
    s((s)) -->|4| a((a))
    a -->|2| b((b))
    b -->|-5| c((c))
    c -->|1| a
```
*The cycle a → b → c → a has total weight −2.*

With $|V|=4$, run three passes in the listed edge order. The value of $d[a]$ after each pass is $2, 0, -2$. A fourth check finds that $a \to b$ still relaxes, since $d[a]+2 = 0 < d[b] = 2$. This confirms a negative cycle.

**Problem-solving application: currency arbitrage.** Let $r_{uv}$ be the exchange rate from currency $u$ to $v$. A trading loop profits when $\prod r_{uv} > 1$. Set $w(u,v) = -\ln r_{uv}$. Then

$$\prod r_{uv} > 1 \iff \sum -\ln r_{uv} < 0,$$

so arbitrage is exactly a negative cycle. For rates USD→EUR 0.9, EUR→GBP 0.9, GBP→USD 1.25, the product is $1.0125$, a 1.25% gain per loop before fees.

Bellman–Ford finds such loops in $O(VE)$ time. To recover the cycle itself, store predecessors, start at the vertex updated by the extra relaxation, follow predecessors $|V|$ times to land inside the cycle, then trace until a vertex repeats.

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

## Bounded Edge Dp Recurrence

**Definition.** Let $G=(V,E)$ be a directed graph with edge weights $w(x,v)$. Define $\text{dist}(u,v,\ell)$ as the minimum weight of a walk from $u$ to $v$ using **at most** $\ell$ edges, or $\infty$ if none exists. The base case is

$$\text{dist}(u,v,0)=\begin{cases}0 & u=v\\ \infty & u\ne v\end{cases}$$

and for $\ell\ge 1$,

$$\text{dist}(u,v,\ell)=\min\Big\{\text{dist}(u,v,\ell-1),\ \min_{(x,v)\in E}\big[\text{dist}(u,x,\ell-1)+w(x,v)\big]\Big\}.$$

**Why it is correct.** An optimal walk with at most $\ell$ edges either uses at most $\ell-1$ edges (first term), or uses exactly $\ell$ edges and ends with some edge $(x,v)$. In the second case, its first $\ell-1$ edges must be an optimal bounded walk to $x$; otherwise we could swap in a cheaper one. Induction on $\ell$ completes the proof.

**Why cycles cause no infinite loop.** A naive recursion $d(v)=\min_x[d(x)+w(x,v)]$ can require $d(v)$ to compute itself. Here every recursive call lowers $\ell$, so the subproblem dependencies form a DAG. If there are no negative cycles, some shortest path is simple, so $\ell=|V|-1$ suffices.

```mermaid
flowchart LR
    s0["s, l=0: 0"] -->|4| a1["a, l=1: 4"]
    s0 -->|1| b1["b, l=1: 1"]
    b1 -->|2| a2["a, l=2: 3"]
    a1 -->|1| t2["t, l=2: 5"]
    a2 -->|1| t3["t, l=3: 4"]
```
*Each edge of the graph moves to a higher layer $\ell$, so a cycle can never close.*

**Worked example.** Take edges $s\to a\,(4)$, $s\to b\,(1)$, $b\to a\,(2)$, $a\to t\,(1)$, $a\to b\,(1)$. Note the cycle $a\leftrightarrow b$.

| $\ell$ | $s$ | $a$ | $b$ | $t$ |
|---|---|---|---|---|
| 0 | 0 | ∞ | ∞ | ∞ |
| 1 | 0 | 4 | 1 | ∞ |
| 2 | 0 | 3 | 1 | 5 |
| 3 | 0 | 3 | 1 | 4 |

For instance, $\text{dist}(s,a,2)=\min\{4,\ 1+2\}=3$.

**Problem-solving application.** *Find the cheapest route from $s$ to $t$ with at most 2 flights.* Read row $\ell=2$: the cost is $5$ $(s\to a\to t)$, although a 3-flight route costs $4$. Ordinary Dijkstra does not track this limit.

```python
def bounded(n, edges, s, L):
    d = [float('inf')] * n
    d[s] = 0
    for _ in range(L):
        new = d[:]                    # keep layers separate
        for x, v, w in edges:
            new[v] = min(new[v], d[x] + w)
        d = new
    return d
```

The running time is $O(L\,|E| + L\,|V|)$ with $O(|V|)$ space. Updating `d` in place would let one round chain several edges and break the bound.

---

## Shimbel Apsp

**Definition.** Shimbel's algorithm (1955) solves the all-pairs shortest paths (APSP) problem by dynamic programming on the number of edges in a path. For a directed graph $G=(V,E)$ with edge weights $w$, let $\text{dist}(u,v,\ell)$ be the weight of the shortest walk from $u$ to $v$ using at most $\ell$ edges. Then $\text{dist}(u,u,0)=0$, $\text{dist}(u,v,0)=\infty$ for $u\neq v$, and

$$\text{dist}(u,v,\ell)=\min\Big\{\text{dist}(u,v,\ell-1),\ \min_{(x\to v)\in E}\big[\text{dist}(u,x,\ell-1)+w(x\to v)\big]\Big\}.$$

**Theorem.** If $G$ has no negative cycle, $\text{dist}(u,v,V-1)$ is the true shortest-path distance.

*Proof.* By induction on $\ell$, the recurrence gives the best walk with at most $\ell$ edges, since such a walk either has at most $\ell-1$ edges or ends with some edge $x\to v$. Without negative cycles, some shortest walk repeats no vertex, so it has at most $V-1$ edges. $\qquad\blacksquare$

Each of the $V-1$ rounds examines all $E$ edges for each of $V$ sources, giving $O(V^2E)$ time. This is exactly $V$ runs of Bellman-Ford, interleaved round by round. Keeping only the previous and current tables uses $O(V^2)$ space.

**Worked example.** Take edges $A\to B\,(4)$, $A\to C\,(2)$, $C\to B\,(-1)$, $B\to D\,(3)$, and $C\to D\,(5)$. The row for source $A$ evolves as follows:

| $\ell$ | $A$ | $B$ | $C$ | $D$ |
|---|---|---|---|---|
| 0 | 0 | ∞ | ∞ | ∞ |
| 1 | 0 | 4 | 2 | ∞ |
| 2 | 0 | 1 | 2 | 7 |
| 3 | 0 | 1 | 2 | 4 |

The final path to $D$ is $A\to C\to B\to D$, with weight $2-1+3=4$. The other rows are filled the same way during the same rounds.

**Problem-solving application: detecting arbitrage.** Let currencies be vertices, and give an exchange with rate $r$ the weight $-\log r$. A sequence of trades multiplies rates, so it adds weights. A profitable loop has $\prod r_i>1$, which means $\sum(-\log r_i)<0$: a negative cycle.

To find one, run one extra round, $\ell=V$. If any entry decreases, a negative cycle exists. Conversely, every negative cycle causes some entry $\text{dist}(u,v,\ell)$ to keep decreasing in round $V$ when $u$ can reach that cycle.

**Try it.** Add the edge $D\to C\,(-5)$ to the example. The cycle $C\to B\to D\to C$ has weight $-1+3-5=-3$. Compute row $A$ for $\ell=4$ and identify which entry exposes the cycle.
```
