# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 4203 in / 2365 out
- **Latency:** 66180ms
- **Timestamp:** 2026-12-26 21:18:27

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

## Circulation

**Definition.** Let $G=(V,E)$ be a directed network with capacities $c(u,v)\ge 0$. A **circulation** is a function $f:E\to\mathbb{R}$ satisfying $0\le f(u,v)\le c(u,v)$ and conservation at *every* vertex $v$, including $s$ and $t$:

$$\sum_{u:(u,v)\in E} f(u,v)=\sum_{w:(v,w)\in E} f(v,w).$$

It is therefore a flow of value $0$: nothing is produced or consumed, so material can only go around in loops.

**Theorem (cycle decomposition).** Every circulation is a sum of at most $|E|$ flows, each carrying a positive amount around a directed cycle.

*Proof.* If $f\neq 0$, follow edges with positive flow. Conservation guarantees that every vertex you enter has a positive outgoing edge, so in a finite graph you eventually repeat a vertex, which closes a cycle $C$. Subtract $\delta=\min_{e\in C}f(e)$ from every edge of $C$. The result is still nonnegative and conserved, and at least one more edge now carries zero. Repeat until $f=0$. $\qquad\blacksquare$

**Worked example.** Let $f(s,a)=3$, $f(a,b)=5$, $f(b,s)=3$, $f(b,t)=2$, and $f(t,a)=2$, with sufficient capacities.

Check conservation (in = out): $s: 3=3$; $a: 3+2=5$; $b: 5=3+2$; $t: 2=2$.

Decompose it into:

- $3$ units around $s\to a\to b\to s$
- $2$ units around $a\to b\to t\to a$

Edge $(a,b)$ lies on both cycles and carries $3+2=5$.

**Problem-solving application: cheaper routing.** Adding a circulation to an $s$–$t$ flow preserves its value, so we can reduce cost without reducing delivery.

| Edge | Capacity | Cost per unit | Current flow |
|---|---|---|---|
| $(s,a)$ | 4 | 1 | 4 |
| $(a,t)$ | 4 | 5 | 4 |
| $(a,b)$ | 3 | 1 | 0 |
| $(b,t)$ | 3 | 1 | 0 |

The current cost is $4(1)+4(5)=24$.

In the **residual graph**, which records how much each edge's flow can be increased or decreased, consider the cycle $a\to b\to t\to a$. The step $t\to a$ means *removing* flow from $(a,t)$, so the cycle's unit cost is $1+1-5=-3$.

The largest amount we can push is $\min(3,3,4)=3$. The new flows on $(a,t)$, $(a,b)$, and $(b,t)$ are $1$, $3$, and $3$. The delivery is still $4$, and the cost is now $24-3(3)=15$.

This is the **cycle-canceling** method: a feasible flow has minimum cost exactly when its residual graph contains no negative-cost cycle.
```
