# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1030 in / 558 out
- **Latency:** 19242ms
- **Timestamp:** 2026-12-26 21:04:52

## Output

```output


---

## Graph

A **directed graph** is a pair $G = (V, E)$, where $V$ is a finite set of **vertices** (nodes) and $E \subseteq V \times V$ is a set of **directed edges**. An edge $(u, v) \in E$ points from $u$ to $v$. We say $v$ is an *out-neighbor* of $u$ and $u$ is an *in-neighbor* of $v$. The **out-degree** $\deg^+(v)$ counts edges leaving $v$, and the **in-degree** $\deg^-(v)$ counts edges entering it.

Two facts are used constantly:

$$\sum_{v \in V} \deg^+(v) = \sum_{v \in V} \deg^-(v) = |E|, \qquad |E| \le |V|^2.$$

The first holds because every edge has exactly one tail and one head. The second holds because $E$ is a subset of $V \times V$.

A **path** is a sequence of vertices $v_0, v_1, \dots, v_k$ with $(v_{i-1}, v_i) \in E$ for each $i$. A **cycle** is a path of length $k \ge 1$ with $v_0 = v_k$. A graph with no cycles is a **directed acyclic graph** (DAG).

### Worked example

Let $V = \{A, B, C, D\}$ and $E = \{(A,B), (A,C), (B,D), (C,D)\}$.

- $\deg^+(A) = 2$, $\deg^-(A) = 0$.
- $\deg^+(D) = 0$, $\deg^-(D) = 2$.
- Both degree sums equal $4 = |E|$.
- $A, B, D$ is a path of length 2.
- No path returns to its starting vertex, so $G$ is a DAG.

```mermaid
graph TD
    A --> B
    A --> C
    B --> D
    C --> D
```
*A four-vertex DAG. Every edge points downward, so no cycle can form.*

### Problem-solving application

**Problem.** Course prerequisites form a graph: an edge $(u, v)$ means "take $u$ before $v$." Can a student finish all courses, and in what order?

**Method.** A valid ordering exists exactly when the graph is a DAG. The ordering is a **topological sort**. Repeat these steps:

1. Pick a vertex with in-degree $0$. Such a vertex has no unmet prerequisites.
2. Output it and delete it with its outgoing edges.
3. If no vertex has in-degree $0$ while vertices remain, every remaining vertex has an in-neighbor. Following in-neighbors backward must eventually repeat a vertex, which gives a cycle. The prerequisites are then impossible to satisfy.

**Apply to the example.**

- $A$ is the only vertex with in-degree $0$. Output $A$ and remove it.
- $B$ and $C$ now have in-degree $0$. Output $B$ and remove it.
- $C$ still has in-degree $0$. Output $C$ and remove it.
- $D$ now has in-degree $0$. Output $D$.

The result is $A, B, C, D$. The order $A, C, B, D$ also works, so valid orderings need not be unique.

**Cost.** If you store each vertex's out-neighbors in an adjacency list and keep in-degree counts, each edge is removed once and each vertex is output once. The running time is $O(|V| + |E|)$.

**Test your understanding.** Add the edge $(D, A)$ to $E$. Is there now a valid ordering? No. $A \to B \to D \to A$ is a cycle, and every vertex then has in-degree at least $1$, so step 3 applies immediately.

---

## Adjacency Matrix

**Definition.** For a graph $G=(V,E)$ with vertices numbered $1,\dots,n$, the **adjacency matrix** is the $n \times n$ matrix $A$ where

$$A_{ij}=\begin{cases}1 & \text{if there is an edge from } i \text{ to } j,\\ 0 & \text{otherwise.}\end{cases}$$

For an undirected graph, $A$ is symmetric $(A=A^{T})$. A simple graph has no self-loops, so its diagonal is all zeros.

**Worked example.** Take vertices $\{1,2,3,4\}$ and edges $\{12, 13, 23, 34\}$:

$$A=\begin{pmatrix}0&1&1&0\\1&0&1&0\\1&1&0&1\\0&0&1&0\end{pmatrix}$$

Each row sum is that vertex's **degree**: $2, 2, 3, 1$. Their total, $8$, is twice the number of edges.

**Theorem (walk counting).** $(A^k)_{ij}$ equals the number of walks of length $k$ from $i$ to $j$.

*Proof.* Use induction on $k$. The case $k=1$ is the definition of $A$. For the inductive step,

$$(A^{k+1})_{ij}=\sum_{m=1}^{n}(A^k)_{im}A_{mj}.$$

Every walk of length $k+1$ from $i$ to $j$ is a walk of length $k$ from $i$ to some vertex $m$, followed by the edge $mj$. The sum counts each such walk exactly once. $\blacksquare$

**Problem-solving application: counting triangles.** *How many triangles does the graph above contain?*

A closed walk of length 3 must traverse a triangle. Each triangle is counted 6 times (3 starting vertices × 2 directions), so

$$\#\text{triangles}=\frac{\operatorname{tr}(A^3)}{6}.$$

First compute

$$A^2=\begin{pmatrix}2&1&1&1\\1&2&1&1\\1&1&3&0\\1&1&0&1\end{pmatrix}.$$

We need only the diagonal of $A^3$: multiply each row of $A^2$ by the matching column of $A$. This gives $2, 2, 2, 0$. The trace is $6$, so there is exactly **one** triangle $(1,2,3)$.

**Choosing this representation.** Efficiency depends on the operations your algorithm performs most.

| Operation | Cost |
|---|---|
| Storage | $\Theta(n^2)$ |
| Test whether edge $ij$ exists | $\Theta(1)$ |
| List the neighbors of a vertex | $\Theta(n)$ |
| Visit all edges | $\Theta(n^2)$ |

An adjacency matrix suits **dense** graphs, where $|E|$ is close to $n^2$, and problems needing frequent edge tests. For **sparse** graphs, such as a road network where each intersection meets only a few roads, an adjacency list uses just $\Theta(n+|E|)$ space and is usually the better choice.
```
