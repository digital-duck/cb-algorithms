# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 3759ms
- **Timestamp:** 2026-12-26 21:25:08

## Output

```output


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
```
