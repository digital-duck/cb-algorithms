# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1036 in / 611 out
- **Latency:** 16949ms
- **Timestamp:** 2026-12-26 21:18:09

## Output

```output


---

## Directed Graph

A **directed graph** (or *digraph*) is a pair $G = (V, E)$, where $V$ is a set of **vertices** and $E \subseteq V \times V$ is a set of **directed edges**. The edge $(u,v)$ points from $u$ to $v$ and does not imply that $(v,u)$ exists. This one-way property models pipes with valves, one-way streets, task dependencies, and flow networks.

The **out-degree** $\deg^+(v)$ counts edges leaving $v$, and the **in-degree** $\deg^-(v)$ counts edges entering it. A **directed path** follows edges in their indicated directions. A path of at least one edge that returns to its start is a **cycle**, and a digraph with no cycles is a **directed acyclic graph (DAG)**.

**Theorem (degree sum).** $\displaystyle\sum_{v\in V}\deg^+(v) = \sum_{v\in V}\deg^-(v) = |E|.$

*Proof.* Each edge $(u,v)$ contributes exactly 1 to the out-degree of $u$ and exactly 1 to the in-degree of $v$. Summing either quantity over all vertices therefore counts every edge once. $\qquad\blacksquare$

### Worked Example

Let $V=\{s,a,b,t\}$ and $E=\{(s,a),(s,b),(a,b),(a,t),(b,t)\}$.

| Vertex | $s$ | $a$ | $b$ | $t$ |
|---|---|---|---|---|
| $\deg^+$ | 2 | 2 | 1 | 0 |
| $\deg^-$ | 0 | 1 | 2 | 2 |

Both rows sum to $5=|E|$. Since $s$ has no incoming edges, it is a **source**. Since $t$ has no outgoing edges, it is a **sink**. In a flow network, material travels from source to sink, and each edge is also assigned a capacity.

### Problem-Solving Application

**Problem.** How many distinct routes lead from $s$ to $t$?

**Strategy.** Let $N(v)$ be the number of directed paths from $v$ to $t$. Every such path from $v \neq t$ begins with one outgoing edge, so

$$N(t)=1,\qquad N(v)=\sum_{(v,w)\in E} N(w).$$

An empty sum equals 0, which handles dead ends. The graph is a DAG, so the recurrence never loops back on itself. Work backward from the sink:

- $N(b)=N(t)=1$
- $N(a)=N(b)+N(t)=2$
- $N(s)=N(a)+N(b)=3$

The three routes are $s\to a\to t$, $s\to b\to t$, and $s\to a\to b\to t$.

**Efficiency.** If each computed $N(v)$ is stored and reused, every vertex and edge is processed once, giving $O(|V|+|E|)$ time with an adjacency-list representation.

**Check your understanding.** Add the edge $(b,a)$. It creates the cycle $a\to b\to a$, so the recurrence becomes circular: $N(a)$ needs $N(b)$, which needs $N(a)$. Routes may now repeat vertices indefinitely, so you must specify that you are counting only *simple* paths (no repeated vertices).
```
