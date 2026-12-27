# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2108 in / 1187 out
- **Latency:** 34162ms
- **Timestamp:** 2026-12-26 21:25:43

## Output

```output


---

## Maximum Flow

**Definition.** A *flow network* is a directed graph $G=(V,E)$ with capacities $c(u,v)\ge 0$, a source $s$, and a sink $t$. A **flow** $f$ assigns a value to each edge such that:

- **Capacity:** $0 \le f(u,v) \le c(u,v)$.
- **Conservation:** at every vertex other than $s$ and $t$, flow in equals flow out.

The **value** $|f|$ is the net flow leaving $s$. A **maximum flow** is a flow of largest possible value.

**Method (Ford–Fulkerson).** Build the *residual graph*: each edge offers forward capacity $c-f$ and backward capacity $f$, which lets you undo earlier choices. While there is an $s\to t$ path with positive residual capacity, push the path's smallest residual capacity along it.

**Worked example.** Capacities are $s\to a$: 10, $s\to b$: 5, $a\to b$: 15, $a\to t$: 5, $b\to t$: 10.

| Augmenting path | Amount | Total |
|---|---|---|
| $s\to a\to b\to t$ | 10 | 10 |
| $s\to b\to a\to t$ | 5 | 15 |

The second path uses $b\to a$, a *backward* residual edge. It cancels 5 units on $a\to b$ and redirects them to $t$.

**Proving optimality.** An *$s$-$t$ cut* $(S,T)$ splits the vertices so that $s\in S$ and $t\in T$. Its capacity $c(S,T)$ is the total capacity of edges from $S$ to $T$.

**Max-Flow Min-Cut Theorem.**
$$\max_f |f| = \min_{(S,T)} c(S,T)$$

*Proof sketch.* All flow must cross every cut, so $|f|\le c(S,T)$. When no augmenting path remains, let $S$ be the vertices reachable from $s$ in the residual graph. Edges leaving $S$ are full and edges entering $S$ are empty, so $|f|=c(S,T)$. $\blacksquare$

Here, the cut $S=\{s\}$ has capacity $10+5=15$, so our flow is optimal.

**Complexity.** With integer capacities, Ford–Fulkerson runs in $O(E\,|f^*|)$, where $f^*$ is a maximum flow. Choosing shortest augmenting paths (Edmonds–Karp) gives $O(VE^2)$. Orlin's algorithm, combined with that of King, Rao, and Tarjan, achieves $O(VE)$.

**Problem-solving application.** Workers $A, B, C$ need jobs $1, 2, 3$. $A$ can do jobs 1 or 2, $B$ only job 1, and $C$ jobs 2 or 3. How many jobs can be filled?

1. Connect $s$ to each worker.
2. Connect each worker to their eligible jobs.
3. Connect each job to $t$.
4. Give every edge capacity 1.

Because capacities are integers, some maximum flow is integral, so each unit of flow is one assignment. The maximum is 3: $A\to 2$, $B\to 1$, $C\to 3$.

The modeling lesson: express limits as capacities, then let the minimum cut identify the bottleneck.

---

## Vertex Capacities

**Definition.** In a flow network $G=(V,E)$, a *vertex capacity* $c(v)\ge 0$ limits the total flow passing through $v$. In addition to the usual edge constraints and flow conservation, a feasible flow must satisfy

$$\sum_{u:(u,v)\in E} f(u,v)\;\le\; c(v)\qquad\text{for each } v\ne s,t.$$

Standard max-flow algorithms handle only edge capacities, so we transform the network. Replace each capacitated vertex $v$ with two vertices, $v_{\text{in}}$ and $v_{\text{out}}$, joined by an edge of capacity $c(v)$. Each original edge $(u,v)$ becomes $(u_{\text{out}}, v_{\text{in}})$ and keeps its capacity. (An unsplit source or sink serves as both its own "in" and "out" copy.)

**Why it works.** All flow entering $v_{\text{in}}$ can leave only through $(v_{\text{in}}, v_{\text{out}})$. A feasible flow in the original network therefore corresponds to a feasible flow of the same value in the new one, and vice versa. Hence the two maximum flow values are equal.

**Worked example.** Edge capacities are $s\to a:10$, $s\to b:5$, $a\to b:4$, $a\to t:7$, and $b\to t:10$. Without vertex limits, the maximum flow is 15. Now impose $c(a)=8$ and $c(b)=6$.

After splitting, send:

- 7 units along $s\to a_{\text{in}}\to a_{\text{out}}\to t$
- 5 units along $s\to b_{\text{in}}\to b_{\text{out}}\to t$
- 1 unit along $s\to a_{\text{in}}\to a_{\text{out}}\to b_{\text{in}}\to b_{\text{out}}\to t$

The total is 13. To prove this is optimal, cut the edges $(a_{\text{in}},a_{\text{out}})$ and $(s,b_{\text{in}})$. This separates $s$ from $t$ with capacity $8+5=13$. By the max-flow min-cut theorem, no larger flow exists.

**Problem-solving application: disjoint routes.** A network operator wants the maximum number of routes from $s$ to $t$ that share no intermediate router, so that one router failure breaks at most one route.

1. Give every vertex other than $s$ and $t$ capacity 1.
2. Give every edge capacity 1.
3. Split the vertices and compute an integer maximum flow.
4. Trace the saturated paths from $s$ to $t$, then merge each $v_{\text{in}}, v_{\text{out}}$ pair back into $v$.

The flow value equals the maximum number of internally vertex-disjoint paths.

**Cost.** The transformed graph has at most $2|V|$ vertices and $|E|+|V|$ edges, so the reduction takes linear time and only modestly enlarges the problem. For the unit-capacity routing problem, Ford–Fulkerson needs at most $|V|$ augmentations (assuming no duplicate edges), giving $O\big(|V|(|V|+|E|)\big)$ time.

---

## Vertex Disjoint Paths

**Definition.** Given a directed graph $G=(V,E)$ with a source $s$ and sink $t$, a set of $s$–$t$ paths is **internally vertex-disjoint** if no two paths share any vertex other than $s$ and $t$. We want the largest such set.

Maximum flow limits *edges*, not vertices, so we use **vertex splitting**:

1. Replace each $v \neq s,t$ with two vertices, $v_{\text{in}}$ and $v_{\text{out}}$, joined by an edge of capacity $1$.
2. Turn each original edge $(u,v)$ into $(u_{\text{out}}, v_{\text{in}})$ with capacity $1$, where $s_{\text{out}}=s$ and $t_{\text{in}}=t$.

The maximum flow in the new graph equals the maximum number of disjoint paths. Each path carries one unit of flow. Conversely, an integral flow decomposes into unit paths, and the internal edge $v_{\text{in}} \to v_{\text{out}}$ lets only one of them use $v$.

**Menger's Theorem.** If there is no edge $(s,t)$, the maximum number of internally vertex-disjoint $s$–$t$ paths equals the minimum number of other vertices whose removal destroys every $s$–$t$ path. This follows from the max-flow min-cut theorem: any cut edge $(u_{\text{out}}, v_{\text{in}})$ can be replaced by the internal edge of $u$ or $v$ without increasing the cut's capacity.

**Worked example.** Take the edges

$$s\to a,\; s\to b,\; a\to c,\; b\to c,\; c\to d,\; c\to e,\; d\to t,\; e\to t.$$

There are two *edge*-disjoint paths, $s,a,c,d,t$ and $s,b,c,e,t$, but both use $c$. After splitting, $c_{\text{in}}\to c_{\text{out}}$ has capacity $1$, so the maximum flow is $1$. The minimum vertex cut is $\{c\}$.

**Problem-solving application.** A network engineer needs traffic from $s$ to $t$ to survive the failure of any one intermediate router. By Menger's theorem, this requires at least $2$ vertex-disjoint paths. The network above fails the test because router $c$ is a single point of failure.

Suppose we add the link $b\to e$. The paths $s,a,c,d,t$ and $s,b,e,t$ are now disjoint. The flow cannot exceed $2$ because $s$ has only two outgoing edges, so the maximum is exactly $2$.

**Cost.** The split graph has fewer than $2|V|$ vertices and $|E|+|V|$ edges. Ford–Fulkerson needs one $O(|V|+|E|)$ search per unit of flow. With $k$ disjoint paths, the total time is $O(k(|V|+|E|))$.
```
