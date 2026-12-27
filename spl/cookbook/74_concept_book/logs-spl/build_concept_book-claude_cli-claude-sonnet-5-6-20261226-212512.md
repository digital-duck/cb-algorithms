# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2101 in / 1222 out
- **Latency:** 30496ms
- **Timestamp:** 2026-12-26 21:25:12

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

## Edge Disjoint Paths

**Definition.** Given a directed graph $G=(V,E)$ with source $s$ and sink $t$, a set of $s$–$t$ paths is **edge disjoint** if no edge appears in more than one path. Paths may share vertices. To find the largest such set, give every edge capacity $1$ and compute a maximum flow.

**Theorem.** The maximum number of edge-disjoint $s$–$t$ paths equals the maximum flow value $|f^*|$.

*Proof.* Given $k$ disjoint paths, send one unit along each. No edge is used twice, so this is a feasible flow of value $k$. Conversely, unit capacities guarantee an integral maximum flow with $f(e)\in\{0,1\}$. If its value is positive, follow flow-carrying edges from $s$. Conservation lets us continue until we reach $t$ (removing any cycles encountered). Delete that path's flow, which lowers the value by $1$, and repeat. This yields $|f^*|$ disjoint paths. $\qquad\blacksquare$

**Worked example.** Take edges $s\to a,\ s\to b,\ a\to b,\ a\to t,\ b\to t$.

1. Augment along $s\to a\to b\to t$, giving flow $1$.
2. The original edges now offer no other route to $t$. However, the residual graph contains the backward edge $b\to a$, so we augment along $s\to b\to a\to t$.
3. The flow on $a\to b$ cancels, giving flow $2$.

The resulting paths are $s\to a\to t$ and $s\to b\to t$. Since only two edges leave $s$, this is optimal. Notice that simply choosing paths greedily would have stopped at one.

**Problem-solving application.** A data network must keep server $s$ connected to server $t$ despite cable failures. How many failures can it survive?

By **Menger's theorem** (the max-flow min-cut theorem with unit capacities), the maximum number of edge-disjoint paths equals the minimum number of edges whose removal disconnects $t$ from $s$. If that number is $k$, the network survives any $k-1$ link failures.

To solve it:

1. Assign capacity $1$ to each link. For an undirected cable, add arcs in both directions and cancel any opposing flow.
2. Run Ford–Fulkerson. In a simple graph, $|f^*|\le |V|-1$ and each augmentation costs $O(E)$, so the total time is $O(VE)$.
3. Let $S$ be the vertices reachable from $s$ in the final residual graph. The edges leaving $S$ form a minimum cut: these are the network's bottleneck links.

In the example, $k=2$: any single failure is survivable, but losing both $s\to a$ and $s\to b$ disconnects the servers. To improve resilience, add capacity across **every** minimum cut, not just the one found.
```
