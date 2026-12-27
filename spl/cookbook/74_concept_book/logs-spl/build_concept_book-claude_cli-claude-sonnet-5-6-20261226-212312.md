# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 5181 in / 2975 out
- **Latency:** 85831ms
- **Timestamp:** 2026-12-26 21:23:12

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

## Residual Capacity

**Definition.** Let $G=(V,E)$ be a flow network with source $s$, sink $t$, capacities $c(u,v)\ge 0$, and a feasible flow $f$. Assume no pair of edges points in opposite directions. The **residual capacity** of an ordered vertex pair $(u,v)$ is

$$c_f(u,v)=\begin{cases} c(u,v)-f(u,v) & \text{if } (u,v)\in E \quad\text{(room to push more)}\\ f(v,u) & \text{if } (v,u)\in E \quad\text{(flow that can be canceled)}\\ 0 & \text{otherwise.}\end{cases}$$

The pairs with $c_f>0$ form the **residual graph** $G_f$. An $s$–$t$ path in $G_f$ is an **augmenting path**. Its **bottleneck** $\Delta$ is the smallest residual capacity along it.

**Why augmentation is legal.** Since $\Delta \le c_f(u,v)$ on every step, a forward step raises $f(u,v)$ to at most $c(u,v)$, and a backward step lowers $f(v,u)$ to at least $0$. Each intermediate vertex keeps inflow equal to outflow, so the new flow is feasible and its value grows by $\Delta$.

**Worked example.** Each edge below is labeled flow/capacity:

| Edge | $s\to a$ | $s\to b$ | $a\to b$ | $a\to t$ | $b\to t$ |
|---|---|---|---|---|---|
| $f/c$ | 3/4 | 0/3 | 3/3 | 0/2 | 3/4 |

The flow value is $3$. For edge $a\to b$, the forward residual is $c_f(a,b)=3-3=0$ and the backward residual is $c_f(b,a)=3$.

**Problem-solving application.** Is this flow maximum? Search $G_f$ for an augmenting path.

1. The path $s\to b\to a\to t$ has residual capacities $3, 3, 2$, so $\Delta=2$.
2. The step $b\to a$ is backward: it *reduces* $f(a,b)$ from $3$ to $1$. This reroutes $2$ units from $a$ directly to $t$, while flow from $s\to b$ replaces them at $b$. The value is now $5$.
3. Next, $s\to b\to t$ has residual capacities $1, 1$, so augment by $1$. The value is now $6$.

Now only $a$ and $b$ are reachable from $s$ in $G_f$. No augmenting path remains, so by the max-flow min-cut theorem the flow is maximum. As a check, the cut $(\{s,a,b\},\{t\})$ has capacity $2+4=6$.

**Takeaway.** Backward residual capacity lets an algorithm undo earlier routing choices. Without it, a greedy search would have stopped at value $4$, using only forward edges. Ford–Fulkerson repeats this search and augment step. Choosing shortest augmenting paths with BFS (Edmonds–Karp) guarantees $O(VE^2)$ running time.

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

## Residual Graph

**Definition.** Let $G=(V,E)$ be a flow network with capacities $c$, source $s$, sink $t$, and current flow $f$. Assume no pair of edges points in opposite directions. The **residual capacity** of an ordered pair $(u,v)$ is

$$
c_f(u,v)=\begin{cases}
c(u,v)-f(u,v) & \text{if } (u,v)\in E \quad \text{(room to add flow)}\\
f(v,u) & \text{if } (v,u)\in E \quad \text{(flow that can be undone)}\\
0 & \text{otherwise}
\end{cases}
$$

The **residual graph** $G_f=(V,E_f)$ contains exactly the edges with positive residual capacity: $E_f=\{(u,v): c_f(u,v)>0\}$. It describes every legal way to change the current flow.

**Worked example.** Take edges $s\to a$, $s\to b$, $a\to b$, $a\to t$, and $b\to t$, each with capacity 5. Suppose we first send 4 units along $s\to a\to b\to t$. Then $G_f$ is:

| Original edge | Flow | Forward residual | Backward residual |
|---|---|---|---|
| $s\to a$ | 4 | 1 | $a\to s$: 4 |
| $a\to b$ | 4 | 1 | $b\to a$: 4 |
| $b\to t$ | 4 | 1 | $t\to b$: 4 |
| $s\to b$ | 0 | 5 | none |
| $a\to t$ | 0 | 5 | none |

**Problem-solving application.** An **augmenting path** is a path from $s$ to $t$ in $G_f$. We can push flow along it equal to its **bottleneck**, the smallest residual capacity on the path.

The path $s\to b\to a\to t$ has bottleneck $\min(5,4,5)=4$. Its middle step, $b\to a$, is a backward edge. Using it *cancels* 4 units on $a\to b$, redirecting them to $a\to t$. The flow value rises from 4 to 8.

Now rebuild $G_f$. The paths $s\to a\to t$ and $s\to b\to t$ each have bottleneck 1, giving value 10. Both edges leaving $s$ are now full, so no augmenting path remains.

**Theorem.** A flow $f$ is maximum if and only if $G_f$ has no path from $s$ to $t$.

*Proof.* If such a path exists, augmenting along it increases the flow, so $f$ is not maximum. Conversely, if none exists, let $S$ be the set of vertices reachable from $s$ in $G_f$. Every original edge leaving $S$ is saturated, and every edge entering $S$ carries zero flow. Therefore the value of $f$ equals the capacity of the cut $(S,V\setminus S)$. No flow can exceed a cut's capacity, so $f$ is maximum. $\blacksquare$

**Practice tip.** Update $G_f$ after every augmentation. Building it takes $O(V+E)$ time, and omitting backward edges can leave you stuck with a suboptimal flow.

---

## Augmenting Path

**Definition.** Let $f$ be a flow in a network with capacities $c$. The **residual graph** $G_f$ records how the flow can still change. Each edge $(u,v)$ contributes:

- a *forward* edge with residual capacity $c(u,v)-f(u,v)$, if this is positive;
- a *backward* edge $(v,u)$ with residual capacity $f(u,v)$, if this is positive.

An **augmenting path** is a simple directed path $P$ from $s$ to $t$ in $G_f$. Its **bottleneck** is $\Delta = \min_{e \in P} c_f(e)$. Pushing $\Delta$ units along $P$ (adding flow on forward edges and subtracting it on backward edges) gives a valid flow of value $|f|+\Delta$.

**Worked example.** Take five edges, each of capacity 1: $s\to a$, $s\to b$, $a\to b$, $a\to t$, $b\to t$.

1. Starting from zero flow, choose $s\to a\to b\to t$. Here $\Delta=1$, so $|f|=1$.
2. In the original graph, both remaining routes look blocked. In $G_f$, however, $s\to b\to a\to t$ exists, where $b\to a$ is a backward edge.
3. Push 1 unit along it. This cancels the flow on $a\to b$, so $|f|=2$.

The final flow uses $s\to a\to t$ and $s\to b\to t$. Backward edges let the algorithm undo an earlier poor choice.

**Theorem.** A flow $f$ is maximum if and only if $G_f$ has no augmenting path.

*Proof.* If a path exists, augmenting increases $|f|$, so $f$ was not maximum. Conversely, if no path exists, let $S$ be the set of vertices reachable from $s$ in $G_f$, so $t\notin S$. Every original edge leaving $S$ must be full, and every edge entering $S$ must carry zero flow. Hence $|f| = c(S, V\setminus S)$. No flow can exceed the capacity of any cut, so $f$ is maximum. $\blacksquare$

**Problem-solving application.** To solve a max-flow problem:

1. Build $G_f$.
2. Search for an $s$–$t$ path.
3. Augment by $\Delta$ and repeat.
4. When the search fails, the reachable set $S$ gives a **minimum cut**, which certifies your answer.

In the example, $S=\{s\}$ at termination, with cut capacity $1+1=2=|f|$.

The choice of path affects running time. With integer capacities, arbitrary choices (Ford–Fulkerson) take $O(E\,|f^*|)$ time, where $|f^*|$ is the maximum flow value. Using breadth-first search to find a shortest path (Edmonds–Karp) guarantees $O(VE^2)$, independent of the capacity values.

**Try it:** in a scheduling problem modeled as bipartite matching, each augmenting path increases the number of matched worker–job pairs by exactly one, possibly by reassigning earlier matches.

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

## Ford Fulkerson Algorithm

**Definition.** Given a directed network with capacities $c(u,v) \ge 0$, a source $s$, and a sink $t$, the **Ford–Fulkerson algorithm** finds a maximum flow. Start with $f = 0$. While the residual graph $G_f$ contains an $s$–$t$ path $P$, push $\delta = \min_{(u,v)\in P} c_f(u,v)$ units along $P$.

The residual capacity is $c_f(u,v) = c(u,v) - f(u,v)$ on forward edges, and $c_f(v,u) = f(u,v)$ on backward edges. Backward edges let the algorithm undo earlier routing decisions.

**Worked example.** Take capacities $s\to a: 3$, $s\to b: 2$, $a\to b: 2$, $a\to t: 2$, $b\to t: 3$.

| Step | Augmenting path | $\delta$ | Flow value |
|---|---|---|---|
| 1 | $s \to a \to b \to t$ | 2 | 2 |
| 2 | $s \to b \to t$ | 1 | 3 |
| 3 | $s \to b \to a \to t$ | 1 | 4 |
| 4 | $s \to a \to t$ | 1 | 5 |

Step 3 uses the backward edge $b \to a$. It cancels one unit on $a \to b$ and redirects that unit to $t$. Afterward, both edges leaving $s$ are saturated, so no augmenting path remains.

**Why stopping means optimal.** *Max-flow min-cut theorem:* $f$ is maximum if and only if $G_f$ has no $s$–$t$ path.

*Proof sketch.* If a path exists, we can increase $f$. If none exists, let $S$ be the set of vertices reachable from $s$ in $G_f$. Every edge leaving $S$ is saturated, and every edge entering $S$ carries zero flow. Hence $|f| = c(S, V\setminus S)$. No flow can exceed any cut's capacity, so $f$ is maximum. $\blacksquare$

**Running time.** With integer capacities, each augmentation adds at least 1 unit. Using depth-first search, the total time is $O(E\,|f^*|)$, where $|f^*|$ is the maximum flow value. This bound can be slow when capacities are large, and with irrational capacities the algorithm may never terminate. Choosing shortest paths by breadth-first search (**Edmonds–Karp**) guarantees $O(VE^2)$.

**Problem-solving application.** Three students $\{x,y,z\}$ apply for projects $\{1,2,3\}$: $x$ likes 1 and 2, while $y$ and $z$ each like only 1 and 3, respectively. Can everyone get a different preferred project?

Model it as a flow problem: connect $s$ to each student, each student to their preferred projects, and each project to $t$, all with capacity 1. Suppose the algorithm first assigns $x$ to 1. When processing $y$, it finds the path $s \to y \to 1 \to x \to 2 \to t$, which moves $x$ to project 2 and gives project 1 to $y$. Then $z$ takes project 3. The maximum flow is 3, so a complete matching exists.

---

## Integrality Theorem

**Theorem.** In a flow network where every capacity $c(e)$ is a nonnegative integer, there exists a maximum flow $f$ such that $f(e)$ is an integer on every edge $e$. Consequently, the maximum flow value $|f|$ is also an integer.

**Proof.** Run the Ford–Fulkerson method starting from $f = 0$, and use induction on the number of augmentations.

- **Invariant:** If the current flow is integral, every residual capacity, $c(e) - f(e)$ or $f(e)$, is an integer.
- **Step:** The bottleneck $\delta$ of an augmenting path is the minimum of positive integers, so $\delta \ge 1$ is an integer. Adding or subtracting $\delta$ keeps the flow integral.
- **Termination:** Each augmentation raises $|f|$ by at least 1, and $|f|$ cannot exceed the total capacity leaving the source.

When the method stops, no augmenting path remains, so by the max-flow min-cut theorem the integral flow is maximum. $\qquad\blacksquare$

The theorem says that *some* maximum flow is integral, not that *every* maximum flow is.

### Worked example

Worker $A$ can do job $X$ or $Y$; worker $B$ can do only $X$. Add edges $s \to A$, $s \to B$, $X \to t$, $Y \to t$, plus an edge for each allowed assignment, all with capacity 1.

1. Augment along $s \to A \to X \to t$, so $|f| = 1$.
2. Augment along $s \to B \to X \to A \to Y \to t$. The step $X \to A$ is a residual edge that *cancels* the earlier assignment, so $|f| = 2$.

Every edge carries 0 or 1. The edges carrying 1 give the assignments $A \to Y$ and $B \to X$. Integrality matters because it rules out needing to assign "half a worker" to a job.

### Problem-solving application

**Problem.** Students $P, Q, R$ will accept only project $X$, which has 2 seats. Student $S$ will accept $Y$ or $Z$, with 1 seat each. Can all four be placed?

**Model.** Use edges $s \to \text{student}$ (capacity 1), $\text{student} \to \text{acceptable project}$ (capacity 1), and $\text{project} \to t$ (capacity = seats). By integrality, the maximum flow value equals the maximum number of students who can be placed.

**Solve.** The flow $P \to X$, $Q \to X$, $S \to Y$ has value 3. The cut consisting of edges $X \to t$ and $s \to S$ has capacity $2 + 1 = 3$. Flow equals cut capacity, so 3 is optimal.

**Conclusion.** Not everyone can be placed, even though there are four seats for four students. The cut identifies the limits: $X$ has only 2 seats, and $S$ can occupy only one of the remaining seats.
```
