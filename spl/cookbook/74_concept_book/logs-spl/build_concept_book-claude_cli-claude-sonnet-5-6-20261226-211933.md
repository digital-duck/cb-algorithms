# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 10318 in / 5553 out
- **Latency:** 137614ms
- **Timestamp:** 2026-12-26 21:19:33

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

## Capacity Function

**Definition.** Consider a directed graph $G=(V,E)$ with a designated start vertex $s$ (the source) and end vertex $t$ (the sink). A **capacity function** $c: V\times V \to \mathbb{R}_{\ge 0}$ assigns each edge $(u,v)\in E$ a non-negative limit $c(u,v)$, with $c(u,v)=0$ when $(u,v)\notin E$.

Read $c(u,v)$ as the most that edge can carry from $u$ to $v$, such as litres per second through a pipe or gigabits per second over a link. Direction matters, so $c(u,v)$ and $c(v,u)$ may differ. Capacity is fixed input data describing the network, not something you choose.

```mermaid
flowchart LR
    s((s)) -->|10| a((a))
    s -->|5| b((b))
    a -->|4| b
    a -->|6| t((t))
    b -->|8| t
```
*A directed network with each edge labelled by its capacity.*

**Worked example.** In the network above, $c(s,a)=10$ and $c(a,b)=4$, while $c(b,a)=0$ because there is no edge from $b$ to $a$.

A route from $s$ to $t$ can carry no more than its smallest edge capacity, since every unit sent along it must pass through every edge. Therefore:

- $s\to a\to t$ is limited to $\min(10,6)=6$.
- $s\to b\to t$ is limited to $\min(5,8)=5$.
- $s\to a\to b\to t$ is limited to $\min(10,4,8)=4$.

These limits apply to each route on its own. Routes that share an edge also share its capacity, so you cannot simply add the three numbers. If 6 units use $s\to a\to t$, edge $(s,a)$ has $10-6=4$ units left for $s\to a\to b\to t$. After 5 units use $s\to b\to t$, edge $(b,t)$ has $8-5=3$ left, so the third route can now carry only $\min(4,4,3)=3$. Together the routes deliver $6+5+3=14$ units.

**Problem-solving application.** Can this network deliver 16 units from $s$ to $t$? You can answer without testing any routes. Everything leaving $s$ uses $(s,a)$ or $(s,b)$, so at most $10+5=15$ units can depart. Everything arriving at $t$ uses $(a,t)$ or $(b,t)$, so at most $6+8=14$ units can arrive. A target of 16 is impossible, and the 14 units found above are the best possible.

This also guides upgrades. Raising $c(s,a)$ does not increase delivery, because the edges into $t$ still total 14. Raising $c(a,t)$ from 6 to 7 allows 15 units: 7 along $s\to a\to t$, 5 along $s\to b\to t$, and 3 along $s\to a\to b\to t$. Raising it further gains nothing, since only 15 units can leave $s$.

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

## Cut

**Definition.** In a flow network $G=(V,E)$ with source $s$, sink $t$, and capacities $c(u,v)\ge 0$, a **cut** $(S,T)$ is a partition of $V$ into disjoint sets $S$ and $T=V\setminus S$ with $s\in S$ and $t\in T$. Its **capacity** counts only edges directed from $S$ to $T$:

$$c(S,T)=\sum_{u\in S}\sum_{v\in T} c(u,v)$$

**Theorem (cut bound).** For any flow $f$ with value $|f|$ and any cut $(S,T)$, we have $|f|\le c(S,T)$.

*Proof.* Flow is conserved at every vertex except $s$ and $t$. Summing the net outflow over all vertices in $S$ therefore gives $|f|$. Edges with both ends in $S$ cancel, leaving

$$|f|=\sum_{u\in S,\,v\in T} f(u,v)\;-\sum_{u\in S,\,v\in T} f(v,u)$$

Since $0\le f\le c$, the first sum is at most $c(S,T)$ and the second is at least $0$. $\qquad\blacksquare$

**Worked example.** Take edges with capacities $s\to a:10$, $s\to b:5$, $a\to b:4$, $a\to t:6$, and $b\to t:8$. There are $2^2=4$ cuts, since $a$ and $b$ can each go on either side.

| $S$ | Edges from $S$ to $T$ | Capacity |
|---|---|---|
| $\{s\}$ | $sa, sb$ | $15$ |
| $\{s,a\}$ | $sb, ab, at$ | $15$ |
| $\{s,b\}$ | $sa, bt$ | $18$ |
| $\{s,a,b\}$ | $at, bt$ | $14$ |

For $S=\{s,b\}$, edge $a\to b$ is **not** counted because it points from $T$ back into $S$.

The **minimum cut** has capacity $14$, so no flow can exceed $14$.

**Problem-solving application.** Cuts let you *prove* that a flow is optimal. Suppose you have found this flow:

$$f_{sa}=10,\ f_{sb}=4,\ f_{ab}=4,\ f_{at}=6,\ f_{bt}=8$$

Its value is $14$. To certify it, build the set $S$ of vertices reachable from $s$ in the **residual graph**:

1. $s\to b$ has $5-4=1$ unit spare, so add $b$.
2. $b\to a$ can cancel up to $4$ units of flow on $a\to b$, so add $a$.
3. $a\to t$ and $b\to t$ are full, so $t$ is unreachable.

This gives $S=\{s,a,b\}$ with capacity $14=|f|$. The flow is therefore maximum and the cut is minimum. This equality is the core of the **max-flow min-cut theorem**.

In practice, the minimum cut identifies the bottleneck. Here, increasing the capacity of $s\to a$ would not help. Only raising the capacity of $a\to t$ or $b\to t$ can improve throughput.

---

## Cut Capacity

**Definition.** Let $G=(V,E)$ be a flow network with source $s$, sink $t$, and edge capacities $c(u,v)\ge 0$. An **$(s,t)$-cut** $(S,T)$ splits $V$ into two disjoint sets with $s\in S$, $t\in T$, and $T = V\setminus S$. Its **capacity** is

$$c(S,T)=\sum_{(u,v)\in E,\;u\in S,\;v\in T} c(u,v).$$

Only edges pointing *from* $S$ *to* $T$ count. Edges pointing from $T$ back to $S$ contribute nothing.

**Worked example.** A network has these directed edges and capacities: $s\to a$ (10), $s\to b$ (5), $a\to b$ (4), $a\to t$ (7), $b\to t$ (8). With two intermediate vertices, there are $2^2=4$ cuts:

| $S$ | Edges from $S$ to $T$ | $c(S,T)$ |
|---|---|---|
| $\{s\}$ | $sa, sb$ | $10+5=15$ |
| $\{s,a\}$ | $sb, ab, at$ | $5+4+7=16$ |
| $\{s,b\}$ | $sa, bt$ | $10+8=18$ |
| $\{s,a,b\}$ | $at, bt$ | $7+8=15$ |

For $S=\{s,b\}$, the edge $a\to b$ runs from $T$ into $S$, so it is excluded.

**Why it matters: an upper bound on flow.** For any feasible flow $f$ and any $(s,t)$-cut, the flow value satisfies $|f|\le c(S,T)$.

*Proof.* By flow conservation, $|f|$ equals the net flow across the cut:

$$|f|=\sum_{u\in S,\,v\in T} f(u,v)\;-\sum_{v\in T,\,u\in S} f(v,u).$$

Since $0\le f(u,v)\le c(u,v)$, the first sum is at most $c(S,T)$ and the subtracted sum is nonnegative. Hence $|f|\le c(S,T)$. $\blacksquare$

**Problem-solving application.** Suppose the network models water pipes, and you must find the maximum delivery rate from $s$ to $t$.

1. **Bound it.** The smallest cut above has capacity 15, so no routing can exceed 15.
2. **Achieve it.** Send 7 units along $s\to a\to t$, 3 along $s\to a\to b\to t$, and 5 along $s\to b\to t$. The total is 15.
3. **Conclude.** A flow that equals a cut's capacity proves both are optimal: the flow is maximum and the cut is minimum.

The **max-flow min-cut theorem** guarantees that such a matching pair always exists in a finite network.

To find bottlenecks, inspect a minimum cut. For $S=\{s\}$, the saturated pipes leaving the source limit throughput. However, $\{s,a,b\}$ is also a minimum cut, so the pipes into $t$ are an equally tight bottleneck. Upgrading only one of these groups will not increase the maximum flow; you must enlarge both.

---

## Feasible Flow

**Definition.** Let $G=(V,E)$ be a directed graph with source $s$, sink $t$, and capacity $c(e) \ge 0$ on each edge. A flow $f$ is **feasible** with respect to $c$ if

$$0 \le f(e) \le c(e) \quad \text{for every edge } e \in E.$$

An $(s,t)$-flow must also satisfy **conservation** at every vertex $v \ne s,t$:

$$\sum_{u} f(u \to v) = \sum_{w} f(v \to w).$$

The **value** $|f|$ is the net flow leaving $s$. Think of pipes: no pipe carries a negative amount or exceeds its rating, and junctions neither create nor store water.

**Worked example.** In the network below, each label reads *flow / capacity*.

```mermaid
graph LR
    s((s)) -->|"9 / 10"| a((a))
    s -->|"4 / 5"| b((b))
    a -->|"3 / 4"| b
    a -->|"6 / 7"| t((t))
    b -->|"7 / 8"| t
```
*A feasible $(s,t)$-flow of value 13.*

Every label satisfies $0 \le f(e) \le c(e)$. At $a$, inflow is $9$ and outflow is $3+6=9$. At $b$, inflow is $4+3=7$ and outflow is $7$. Therefore $f$ is a feasible flow with $|f| = 9+4 = 13$.

**Problem-solving application.** Can we send more? Take a path $P$ from $s$ to $t$ whose edges all have spare capacity, and compute its **bottleneck**:

$$\delta = \min_{e \in P}\,\big(c(e)-f(e)\big).$$

Adding $\delta$ to every edge of $P$ preserves feasibility: no edge exceeds capacity because $\delta \le c(e)-f(e)$, and each interior vertex gains $\delta$ of both inflow and outflow.

1. On $s \to a \to t$, $\delta = \min(1,1) = 1$, giving $|f|=14$.
2. On $s \to b \to t$, $\delta = \min(1,1) = 1$, giving $|f|=15$.

Is $15$ optimal? The edges leaving $s$ have total capacity $10+5=15$, and no feasible flow can push more than that out of the source. So this flow is **maximum**.

**Watch out.** Running out of forward paths with spare capacity does *not* by itself prove optimality. You may need to reduce flow on some edge and reroute it. The **residual graph** records these backward moves, and it is the basis of the Ford–Fulkerson method.

**Checklist for any proposed flow:** check the bounds on every edge, then conservation at every interior vertex, and only then compute its value.

---

## Flow Value

**Definition.** Let $G=(V,E)$ be a flow network with source $s$, sink $t$, and a flow $f$ that satisfies capacity limits $0 \le f(u,v) \le c(u,v)$ and conservation at every vertex other than $s$ and $t$. Define the net flow out of a vertex $u$ as

$$\text{net}(u)=\sum_{v} f(u,v)-\sum_{v} f(v,u).$$

The **value** of the flow is $|f| = \text{net}(s)$. The bars do not mean absolute value or a sum over all edges. $|f|$ measures how much material actually travels from $s$ to $t$.

**Theorem.** $|f|$ equals the net flow into $t$, that is, $|f| = -\text{net}(t)$.

**Proof.** In $\sum_{u\in V}\text{net}(u)$, each edge's flow appears once with a plus sign (at its tail) and once with a minus sign (at its head), so the sum is $0$. Conservation gives $\text{net}(u)=0$ for every $u \ne s,t$. Therefore $\text{net}(s)+\text{net}(t)=0$. $\blacksquare$

**Worked example.** Each edge below is labeled flow/capacity:

| Edge | $s\to a$ | $s\to b$ | $a\to s$ | $a\to b$ | $a\to t$ | $b\to t$ |
|---|---|---|---|---|---|---|
| $f/c$ | $7/8$ | $5/9$ | $2/2$ | $1/3$ | $4/4$ | $6/10$ |

At the source, $|f| = (7+5) - 2 = 10$. The $2$ units returning to $s$ must be subtracted. At the sink, $4+6=10$, as the theorem promises.

Conservation also holds: $a$ receives $7$ and sends $2+1+4=7$, while $b$ receives $5+1=6$ and sends $6$.

**Problem-solving application.** *Can this flow's value be increased, and what is the maximum?*

1. **Find spare capacity.** On the path $s\to b\to t$, the unused capacities are $9-5=4$ and $10-6=4$.
2. **Augment.** Push $\min(4,4)=4$ more units along the path. Vertex $b$ stays balanced, and the value becomes $|f| = 10+4 = 14$.
3. **Certify optimality.** Every unit reaching $t$ must use $a\to t$ or $b\to t$. Their total capacity is $4+10=14$, so no flow can exceed $14$.

The new flow is therefore a **maximum flow**. Step 3 illustrates a general principle: the capacity of any cut separating $s$ from $t$ is an upper bound on $|f|$. The max-flow min-cut theorem states that the smallest such bound is always attained.

**Practice check.** For the original flow, take $S=\{s,a\}$. Flow leaving $S$ is $5+1+4=10$, and flow entering $S$ is $0$. The net flow across this cut is again $|f|=10$.

---

## Maximum Flow Problem

**Definition.** A *flow network* is a directed graph $G=(V,E)$ with a capacity $c(u,v)\ge 0$ on each edge, a source $s$ and a sink $t$. A *feasible $(s,t)$-flow* $f$ satisfies:

- **Capacity:** $0 \le f(u,v) \le c(u,v)$ for every edge.
- **Conservation:** for every $v \ne s,t$, $\sum_u f(u,v) = \sum_w f(v,w)$.

Its *value* is the net flow leaving the source, $|f| = \sum_w f(s,w) - \sum_u f(u,s)$. The **maximum flow problem** asks for a feasible flow of largest value.

**Key theorem (max-flow min-cut).** An *$(s,t)$-cut* $(S,T)$ splits $V$ with $s\in S$ and $t\in T$. Its capacity $c(S,T)$ sums the capacities of edges from $S$ to $T$. Then $\max |f| = \min c(S,T)$.

The inequality $|f|\le c(S,T)$ holds because all flow must cross the cut. Equality comes from the **residual graph**, which records unused capacity $c-f$ on forward edges and cancelable flow $f$ on reverse edges. If no $s \to t$ path remains there, let $S$ be the vertices reachable from $s$. Every edge leaving $S$ is full and every edge entering $S$ is empty, so $|f| = c(S,T)$.

**Worked example.** Take capacities $s\to a: 10$, $s\to b: 5$, $a\to b: 15$, $a\to t: 5$, $b\to t: 10$.

The *Ford–Fulkerson method* repeatedly pushes the bottleneck amount along a residual path:

1. $s\to a\to t$: push $5$.
2. $s\to b\to t$: push $5$.
3. $s\to a\to b\to t$: push $5$.

The value is $15$. The cut $S=\{s\}$ has capacity $10+5=15$, which proves this flow is optimal.

```mermaid
flowchart LR
    s((s)) -->|10/10| a((a))
    s -->|5/5| b((b))
    a -->|5/15| b
    a -->|5/5| t((t))
    b -->|10/10| t
```
*Maximum flow in the example network; each label is flow/capacity.*

**Problem-solving application.** Three students can each take one of certain projects, and each project accepts one student. To maximize assignments, connect $s$ to each student, each student to their acceptable projects, and each project to $t$, all with capacity $1$. An integer maximum flow exists when capacities are integers, so the edges carrying flow form a maximum matching.

**Efficiency.** With integer capacities, Ford–Fulkerson runs in $O(|E|\,|f^*|)$, where $f^*$ is a maximum flow. Choosing shortest augmenting paths by breadth-first search (*Edmonds–Karp*) gives $O(|V||E|^2)$, independent of capacity size.

---

## Minimum Cut Problem

**Definition.** Let $G=(V,E)$ be a directed graph with a source $s$, a sink $t$, and a capacity $c(u,v)\ge 0$ on each edge. An **$(s,t)$-cut** is a partition of $V$ into sets $S$ and $T=V\setminus S$ with $s\in S$ and $t\in T$. Its **capacity** counts only the edges leading from $S$ to $T$:

$$c(S,T)=\sum_{u\in S,\;v\in T,\;(u,v)\in E} c(u,v)$$

The **minimum cut problem** asks for a cut of smallest capacity. It identifies the cheapest set of edges whose removal destroys every path from $s$ to $t$.

**Max-flow min-cut theorem.** The maximum value of an $s$–$t$ flow equals the minimum capacity of an $(s,t)$-cut.

*Why it holds:* All flow from $s$ to $t$ must cross every cut, so $|f|\le c(S,T)$. When $f$ is maximum, the residual graph has no path from $s$ to $t$. Let $S$ be the vertices still reachable from $s$. Every edge leaving $S$ is then full and every edge entering $S$ is empty, so $|f|=c(S,T)$.

**Worked example.** Take edges $s\to a$ (10), $s\to b$ (5), $a\to b$ (15), $a\to t$ (4), and $b\to t$ (10).

| $S$ | Edges crossing to $T$ | Capacity |
|---|---|---|
| $\{s\}$ | $sa, sb$ | 15 |
| $\{s,a\}$ | $sb, ab, at$ | 24 |
| $\{s,b\}$ | $sa, bt$ | 20 |
| $\{s,a,b\}$ | $at, bt$ | **14** |

The minimum cut is $S=\{s,a,b\}$. Note that $a\to b$ has the largest capacity but does not cross this cut.

**Problem-solving application.** Checking all cuts takes exponential time, since there are $2^{|V|-2}$ of them. Instead, compute a maximum flow and then search the residual graph. The Edmonds–Karp algorithm does this in $O(|V|\,|E|^2)$ time.

Here, send 4 units along $s\to a\to t$, 6 along $s\to a\to b\to t$, and 4 along $s\to b\to t$, for a total of 14. In the residual graph, $s$ reaches $b$ through the 1 unused unit on $s\to b$. It then reaches $a$ by undoing flow on $a\to b$. It cannot reach $t$, so $S=\{s,a,b\}$, which matches the table.

**Now use it to make a decision.** Suppose these are data links and you can add 3 units of capacity to $a\to t$. Does throughput rise by 3? The cut $\{s,a,b\}$ grows to 17, but the cut $\{s\}$ remains 15. The new maximum flow is therefore 15, a gain of only 1. Upgrading a bottleneck can expose another one, so always recompute the minimum cut.

---

## Weak Duality Flows Cuts

**Definition.** Take a network with capacities $c(u,v)\ge 0$, source $s$ and sink $t$. A **flow** $f$ satisfies $0\le f(u,v)\le c(u,v)$ on every edge, with inflow equal to outflow at every vertex except $s$ and $t$. Its **value** $|f|$ is the net flow out of $s$. An **$s$–$t$ cut** $(S,T)$ splits the vertices so that $s\in S$ and $t\in T$. Its **capacity** $c(S,T)$ is the total capacity of edges going from $S$ to $T$.

**Theorem (weak duality).** For every feasible flow $f$ and every cut $(S,T)$, $|f|\le c(S,T)$.

**Proof.** Conservation gives zero net outflow at every vertex of $S$ except $s$. Summing over $S$, edges internal to $S$ cancel, leaving

$$|f|=\sum_{u\in S,\,v\in T} f(u,v)-\sum_{v\in T,\,u\in S} f(v,u)\le \sum_{u\in S,\,v\in T} c(u,v)=c(S,T).$$

The inequality uses $f(u,v)\le c(u,v)$ on forward edges and $f(v,u)\ge 0$ on backward edges. $\qquad\blacksquare$

Equality holds exactly when every forward edge is **saturated** ($f=c$) and every backward edge is empty ($f=0$).

**Worked example.** Edge labels below show flow/capacity.

```mermaid
flowchart LR
    s -->|"3/3"| a
    s -->|"2/4"| b
    a -->|"1/1"| b
    a -->|"2/2"| t
    b -->|"3/3"| t
```
*A flow of value 5 in a four-vertex network.*

Here $|f|=3+2=5$. For $S=\{s\}$, $c(S,T)=3+4=7$. For $S=\{s,a\}$, the forward edges are $s\to b$, $a\to b$ and $a\to t$, so $c=4+1+2=7$. For $S=\{s,a,b\}$, $c=2+3=5$.

The last cut matches the flow value. Its forward edges are saturated and it has no backward edges.

**Problem-solving application.** Weak duality gives you a **certificate of optimality**. Since no flow can exceed 5 (the capacity of $\{s,a,b\}$), and you have a flow of value 5, the flow is maximum *and* the cut is minimum. You do not need to check any other flows or cuts.

To find such a cut, build the **residual graph**, which records where flow can still be increased or undone. Let $S$ be the vertices reachable from $s$. Here $s\to b$ has 2 spare units, and $b\to a$ can undo 1 unit on $a\to b$. So $S=\{s,a,b\}$, while $t$ is unreachable.

**Try it.** A colleague claims a flow of value 9 in a network that has a cut of capacity 8. By weak duality this is impossible, so either a capacity constraint or conservation is violated somewhere.

---

## Maxflow Mincut Theorem

**Definitions.** A *flow network* is a directed graph with source $s$, sink $t$, and edge capacities $c(u,v)\ge 0$. A *flow* $f$ satisfies $0\le f(u,v)\le c(u,v)$ and conserves flow at every vertex except $s$ and $t$. Its value $|f|$ is the net flow leaving $s$. An *$s$–$t$ cut* $(S,T)$ splits the vertices so that $s\in S$ and $t\in T$. Its capacity $c(S,T)$ is the total capacity of edges going from $S$ to $T$.

**Theorem.** $\displaystyle\max_f |f| = \min_{(S,T)} c(S,T)$.

**Proof.** By conservation, the value of any flow equals its net flow across any cut:

$$|f| = f_{\text{out}}(S) - f_{\text{in}}(S) \le c(S,T).$$

So no flow can exceed any cut. Now let $f$ be a maximum flow and build its *residual graph*, which has forward edges with unused capacity and backward edges where flow can be undone. There is no $s$–$t$ path in this graph, since such a path would let us increase $f$. Let $S$ be the set of vertices reachable from $s$. Every edge leaving $S$ is then saturated, and every edge entering $S$ carries zero flow. Hence $|f|=c(S,T)$. $\blacksquare$

**Worked example.** Take the edges $s\to a$ (10), $s\to b$ (8), $a\to b$ (5), $a\to t$ (4), and $b\to t$ (9).

Send 4 units along $s\to a\to t$, 5 along $s\to a\to b\to t$, and 4 along $s\to b\to t$. The total is 13.

| $S$ | Cut capacity |
|---|---|
| $\{s\}$ | $10+8=18$ |
| $\{s,a\}$ | $8+5+4=17$ |
| $\{s,b\}$ | $10+9=19$ |
| $\{s,a,b\}$ | $4+9=13$ |

The flow of 13 matches a cut of capacity 13, so both are optimal. This match is a *certificate*: you can verify optimality without rerunning any algorithm.

**Problem-solving application.** Suppose these edges are data links and you can upgrade $a\to t$ from 4 to 20. How much throughput do you gain?

The edge lies in the minimum cut, but the gain is not automatically 16. Recompute the cuts containing it: $\{s,a\}$ becomes 33 and $\{s,a,b\}$ becomes 29. The minimum is now $\{s\}$, with capacity 18. Throughput therefore rises by only 5, because the bottleneck moves to the source's outgoing links.

The strategy for bottleneck problems is:

1. Compute a maximum flow, for example with Ford–Fulkerson.
2. Find the vertices reachable from $s$ in the residual graph to identify a minimum cut.
3. After changing any capacity, check which cut is now smallest.

**Try it:** In the original network, would raising $s\to a$ to 15 help? (No. It does not cross the minimum cut $\{s,a,b\}$, so the maximum stays 13.)
```
