# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1037 in / 627 out
- **Latency:** 20712ms
- **Timestamp:** 2026-12-26 21:22:51

## Output

```output


---

## Flow Network

A **flow network** is a directed graph $G=(V,E)$ with a **source** $s$, a **target** (or sink) $t \neq s$, and a **capacity function** $c: E \to \mathbb{R}_{\ge 0}$. Think of pipes carrying water from $s$ to $t$: $c(u,v)$ is the most that edge $(u,v)$ can carry, in the direction of the edge. At every vertex other than $s$ and $t$, nothing is created or stored, so whatever comes in must go out.

### Worked Example

Consider the network with $V=\{s,a,b,t\}$ and these edges:

| Edge | $s\to a$ | $s\to b$ | $a\to b$ | $a\to t$ | $b\to t$ |
|---|---|---|---|---|---|
| Capacity $c$ | 10 | 5 | 4 | 7 | 8 |

How much can travel from $s$ to $t$? The edges leaving $s$ have total capacity $10+5=15$, so no routing plan can deliver more than $15$.

To see whether $15$ is achievable, examine each path from $s$ to $t$. A path can carry no more than its smallest edge capacity:

1. Send $7$ units along $s\to a\to t$.
2. Send $5$ units along $s\to b\to t$.
3. Send $3$ units along $s\to a\to b\to t$.

Now check the shared edges. Edge $s\to a$ carries $7+3=10 \le 10$, and edge $b\to t$ carries $5+3=8 \le 8$. Every capacity is respected, and $15$ units arrive at $t$. The plan is therefore optimal.

### Problem-Solving Application

Many situations become flow networks once you decide what the vertices, edges, and capacities represent.

**Problem.** Two warehouses can ship at most $6$ and $9$ truckloads per day to a store. All shipments from the first warehouse pass through a depot that can handle only $4$. The second warehouse ships directly to the store, and the roads themselves impose no practical limit. How do you model this, and what is the most the store can receive?

**One source.** A flow network has a single source, but there are two warehouses. Add a vertex $s$ with edges to warehouses $w_1$ and $w_2$, with capacities $6$ and $9$.

**Depot limit.** Capacities belong to edges, not vertices. Represent the depot by two vertices, $d_{\text{in}}$ and $d_{\text{out}}$, joined by an edge of capacity $4$.

**Roads.** Add edges $w_1\to d_{\text{in}}$, $d_{\text{out}}\to t$, and $w_2\to t$, where $t$ is the store. Give each a large capacity, such as $100$, so it never restricts shipments.

**Solve.** The route through the depot can carry $\min(6,100,4,100)=4$, and the direct route can carry $\min(9,100)=9$. The routes share no edges, so the store can receive $4+9=13$ truckloads per day.

The depot, not the first warehouse's supply, is the limiting factor. Upgrading the depot by $2$ raises deliveries to $15$, while any further upgrade achieves nothing because the first warehouse can supply only $6$.

---

## Flow

**Definition.** Let $G=(V,E)$ be a directed graph with a source $s$, a sink $t$, and a capacity $c(e)\ge 0$ on each edge. A **flow** is a function $f: E \to \mathbb{R}_{\ge 0}$ satisfying **conservation** at every vertex $v \ne s,t$:

$$\sum_{e \text{ into } v} f(e) \;=\; \sum_{e \text{ out of } v} f(e).$$

A flow is **feasible** if it also obeys $0 \le f(e) \le c(e)$ on every edge. Its **value** is the net amount leaving the source:

$$|f| = \sum_{e \text{ out of } s} f(e) - \sum_{e \text{ into } s} f(e).$$

Think of water in pipes: junctions neither create nor store water.

**Worked example.** Each edge below is labeled flow/capacity.

| Edge | $s\to a$ | $s\to b$ | $a\to b$ | $a\to t$ | $b\to t$ |
|---|---|---|---|---|---|
| $f/c$ | 8/10 | 5/5 | 3/15 | 5/5 | 8/10 |

At $a$, inflow is $8$ and outflow is $3+5=8$. At $b$, inflow is $5+3=8$ and outflow is $8$. No edge exceeds its capacity, so $f$ is feasible, with $|f| = 8+5 = 13$.

**Key theorem.** Split $V$ into sets $S \ni s$ and $T \ni t$. This is an **$s$–$t$ cut**. Then $|f|$ equals the flow from $S$ to $T$ minus the flow from $T$ to $S$.

*Proof.* Add up (outflow − inflow) over all vertices in $S$. Conservation makes every term zero except the one for $s$, so the sum is $|f|$. In the same sum, an edge with both ends in $S$ is counted once positively and once negatively, so it cancels. Only edges crossing the cut remain. $\qquad\blacksquare$

It follows that $|f| \le c(S,T)$, the total capacity of edges from $S$ to $T$.

**Problem-solving application.** Is $13$ the maximum? First, look for a bound. The cut $S=\{s\}$ has capacity $10+5=15$, so no feasible flow can exceed $15$.

Next, look for a path with spare capacity. The path $s\to a\to b\to t$ has spare capacities $2$, $12$, and $2$. The smallest is $2$, so we push $2$ more units along the whole path:

$$f(s\to a)=10,\quad f(a\to b)=5,\quad f(b\to t)=10.$$

Conservation still holds, because each interior vertex gains $2$ in and $2$ out. Now $|f|=15$, which matches the cut bound, so the flow is **maximum**.

This gives a general strategy: increase the flow along paths, then certify optimality with a cut of equal capacity. The full Ford–Fulkerson method also allows a path to *cancel* flow on an edge by traversing it backward, which corrects earlier poor routing choices.

---

## Cycle Flow

**Definition.** Let $G=(V,E)$ be a directed graph with source $s$ and sink $t$, and let $C$ be a simple directed cycle in $G$. The **cycle flow** of $C$ is the function

$$
f_C(e)=\begin{cases}1 & \text{if } e\in C,\\ 0 & \text{otherwise.}\end{cases}
$$

More generally, $\gamma f_C$ sends $\gamma \ge 0$ units around $C$. It respects edge capacities $c(e)$ exactly when $\gamma \le \min_{e\in C} c(e)$.

The **value** of a flow $f$ is the net flow out of the source:

$$
|f| = \sum_{w:(s,w)\in E} f(s,w)\;-\sum_{u:(u,s)\in E} f(u,s).
$$

**Theorem.** $\gamma f_C$ is an $(s,t)$-flow of value $0$.

**Proof.** A vertex on $C$ has exactly one incoming and one outgoing cycle edge, each carrying $\gamma$. A vertex off $C$ has neither. So every vertex has net outflow $0$. This gives conservation at all vertices other than $s$ and $t$, and also shows $|\gamma f_C|=0$, even if $C$ passes through $s$. $\qquad\blacksquare$

Intuitively, a cycle flow only circulates material; it delivers nothing from $s$ to $t$.

**Worked example.** A flow $f$ has these edge values:

| Edge | $(s,a)$ | $(a,b)$ | $(b,t)$ | $(b,d)$ | $(d,a)$ |
|---|---|---|---|---|---|
| $f(e)$ | 3 | 5 | 3 | 2 | 2 |

Conservation holds: $a$ receives $3+2=5$ and sends $5$, $b$ receives $5$ and sends $3+2$, and $d$ receives and sends $2$. The value is $|f|=3$.

The edges $a\to b\to d\to a$ form a cycle $C$ carrying positive flow.

**Problem-solving application: cycle cancelling.** *Problem:* remove the wasted circulation from $f$ without changing its value.

1. Find the bottleneck: $\gamma=\min\{f(a,b),f(b,d),f(d,a)\}=\min\{5,2,2\}=2$.
2. Define $f' = f-\gamma f_C$.
3. The new values are $f'(a,b)=3$, $f'(b,d)=0$, and $f'(d,a)=0$. Other edges are unchanged.

Since flow conservation and value are linear,

$$
|f'| = |f| - \gamma\,|f_C| = 3-0 = 3.
$$

Choosing $\gamma$ as the minimum keeps every edge nonnegative and makes at least one edge of $C$ zero.

Repeating this step therefore terminates after at most $|E|$ cancellations, leaving an acyclic flow of the same value. This is a key step in **flow decomposition**, which writes any $(s,t)$-flow as a sum of at most $|E|$ path flows and cycle flows. It also shows that some maximum flow is always acyclic.

---

## Path Flow

**Definition.** Let $G=(V,E)$ be a directed graph with source $s$, sink $t \neq s$, and a simple directed path $P$ from $s$ to $t$. The **path flow** of $P$ is the function $f_P : E \to \{0,1\}$ given by

$$f_P(e) = \begin{cases} 1 & \text{if } e \in P,\\ 0 & \text{otherwise.}\end{cases}$$

**Claim.** $f_P$ is an $(s,t)$-flow of value 1.

**Proof.** Define the net outflow of a vertex $v$ as $\partial f(v) = \sum_{e \text{ out of } v} f(e) - \sum_{e \text{ into } v} f(e)$. An internal vertex of $P$ has one incoming and one outgoing path edge, so $\partial f_P(v) = 1-1 = 0$. A vertex off $P$ touches no path edges, so again $\partial f_P(v)=0$. Finally, $s$ has only an outgoing path edge and $t$ only an incoming one, giving $\partial f_P(s)=1$ and $\partial f_P(t)=-1$. $\qquad\blacksquare$

**Worked example.** Take edges $sa, sb, ab, at, bt$ and $P = s\to a\to b\to t$. Then $f_P$ equals 1 on $sa, ab, bt$ and 0 on $sb, at$. At vertex $a$, one unit enters and one unit leaves.

```mermaid
flowchart LR
    s((s)) ==>|1| a((a))
    s -->|0| b((b))
    a ==>|1| b
    a -->|0| t((t))
    b ==>|1| t
```
*The path flow of $s\to a\to b\to t$: thick edges carry one unit, all others carry zero.*

**Problem-solving application.** Path flows are building blocks: a nonnegative combination $f=\sum_i \lambda_i f_{P_i}$ is a flow of value $\sum_i \lambda_i$.

Suppose the capacities are $u_{sa}=4$, $u_{sb}=2$, $u_{ab}=3$, $u_{at}=2$, $u_{bt}=5$. Find a maximum flow.

1. Send 3 units along $s\to a\to b\to t$. The bottleneck is $ab$.
2. Send 2 units along $s\to b\to t$. This saturates $sb$ and $bt$.
3. Send 1 unit along $s\to a\to t$. This saturates $sa$.

The result is $f = 3f_{P_1} + 2f_{P_2} + f_{P_3}$, with value $6$. It is maximum because the edges leaving $s$ have total capacity $4+2=6$, which no flow can exceed.

**Try it.** If each edge $e$ has cost $c_e$, show that $\sum_{e} c_e f_P(e)$ equals the length of $P$. This identity lets you view a shortest-path problem as sending one unit of flow from $s$ to $t$ as cheaply as possible.

---

## Flow Decomposition Theorem

**Definition.** Let $G=(V,E)$ be a directed graph with source $s$ and sink $t$. An **$(s,t)$-flow** is a function $f:E\to\mathbb{R}_{\ge 0}$ satisfying conservation at every vertex $v\neq s,t$:
$$\sum_{(u,v)\in E} f(u,v)=\sum_{(v,w)\in E} f(v,w).$$
Its **value** $|f|$ is the net flow out of $s$; we assume $|f|\ge 0$.

**Theorem.** Every such flow can be written as $f=\sum_{i=1}^{k} w_i\,\mathbf{1}_{P_i}$, where each $w_i>0$, each $P_i$ is a simple directed $s\to t$ path or a directed cycle, and $k\le |E|$. The path weights sum to $|f|$.

**Proof.** Induct on the number of edges carrying positive flow. If there are none, we are done. If $|f|>0$, start at $s$; otherwise, start at the tail of any positive edge. Follow positive-flow edges forward. Conservation guarantees that we can leave every intermediate vertex we enter. So the walk either reaches $t$, giving a path, or repeats a vertex, giving a cycle. (If $|f|=0$, conservation also holds at $s$ and $t$, so a cycle must appear.) Subtract the **bottleneck** $w=\min_{e\in P} f(e)$ from every edge of $P$. The result is still a non-negative flow, and at least one more edge is now zero. Hence at most $|E|$ extractions occur. $\qquad\blacksquare$

**Worked example.** Consider this flow of value $5$:

```mermaid
flowchart LR
    s((s)) -->|3| a((a))
    s -->|2| b((b))
    a -->|4| t((t))
    b -->|2| c((c))
    c -->|2| t
    a -->|1| d((d))
    d -->|1| e((e))
    e -->|1| a
    t -.->|"value = 5"| out[ ]
```

*Edge labels show flow. Note that $a\to t$ carries 4 although only 3 units enter from $s$.*

Check vertex $a$: inflow is $3+1=4$, but outflow is $4+1=5$. This is **not** a flow, so decomposition cannot proceed. Always verify conservation first. Correcting $f(a,t)$ to $3$ gives inflow $4$ and outflow $4$. Now peel:

1. $s\to a\to t$, weight $3$
2. $s\to b\to c\to t$, weight $2$
3. Cycle $a\to d\to e\to a$, weight $1$

The path weights give $3+2=5=|f|$. The cycle contributes nothing to the value.

**Problem-solving application.** A network log reports link loads, and you must recover actual routes. Repeatedly run a depth-first walk along positive edges, subtract the bottleneck, and record the route. With a current-edge pointer at each vertex, exhausted edges are never rescanned. Each extraction then costs $O(|V|)$ beyond pointer advances, for $O(|V|\,|E|)$ total.

Two consequences are useful in proofs and algorithms:

- Deleting all cycles never changes $|f|$, so some maximum flow is **acyclic**.
- If all flow values are integers, every $w_i$ is an integer. In a unit-capacity network, a max flow of value $k$ therefore yields $k$ edge-disjoint $s$–$t$ paths.

Decompositions are generally **not unique**: different walk choices can produce different routes for the same flow.

---

## Flow Decomposition Lower Bound

**Definition.** A *flow decomposition* writes a flow $f$ as a sum of flows along $s$–$t$ paths and cycles, using at most $E$ of them. A path/cycle-based algorithm builds its flow by pushing flow along one entire path or cycle at a time, updating every edge on it.

**Theorem.** Any such maximum-flow algorithm takes $\Omega(VE)$ time in the worst case.

**Proof.** It suffices to exhibit a family of networks on which every decomposition of the maximum flow is large. Take a chain $s = u_0 \to u_1 \to \dots \to u_k$ whose edges have capacity $m$. From $u_k$, add $m$ parallel two-edge routes $u_k \to w_i \to t$, each of capacity $1$.

```mermaid
flowchart LR
    s((s)) -->|m| u1((u1))
    u1 -->|m| d((...))
    d -->|m| uk((uk))
    uk -->|1| w1((w1))
    uk -->|1| w2((w2))
    uk -->|1| wm((wm))
    w1 -->|1| t((t))
    w2 -->|1| t
    wm -->|1| t
```

*A long shared chain followed by many unit-capacity branches.*

The maximum flow is $m$. The graph is acyclic, and each $s$–$t$ path uses only one branch, carrying at most $1$ unit. So at least $m$ paths are needed, each of length $k+2$. The total number of edge updates is at least $m(k+2)$.

Here $V = k + m + 2$ and $E = k + 2m$. Choosing $k = m$ gives $V, E = \Theta(m)$ and total work $\Omega(m^2) = \Omega(VE)$. $\qquad\blacksquare$

Denser graphs, with $E$ up to $\Theta(V^2)$, also achieve this bound by replacing the branches with a complete bipartite section.

**Worked example.** Let $k = m = 1000$. The network has $V = 2002$ and $E = 3000$. Any path-based method performs at least $1000 \times 1002 = 1{,}002{,}000$ edge updates, although the input has only $3000$ edges. The chain alone is traversed $1000$ times.

**Problem-solving application.** How can you beat this bound on such a network? Stop handling one path at a time. A *preflow-push* method can send all $1000$ units across each chain edge in a single push, temporarily storing excess at vertices. The chain then costs $k$ pushes and the branches cost $2m$, for $O(k+m)$ pushes in this favorable run. Label maintenance and any returned excess add overhead in general.

The lesson is that the bound restricts a *method of computation*, not the maximum-flow problem itself. When analyzing an algorithm, ask whether it explicitly traces each augmenting path. If it does, $\Omega(VE)$ applies in the worst case. Aggregating flow (preflow-push) or representing paths implicitly with dynamic trees can avoid paying for every edge of every path.
```
