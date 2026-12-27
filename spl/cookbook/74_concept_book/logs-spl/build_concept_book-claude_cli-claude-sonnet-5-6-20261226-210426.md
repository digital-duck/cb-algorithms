# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1024 in / 615 out
- **Latency:** 18359ms
- **Timestamp:** 2026-12-26 21:04:26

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

## Planarity

**Definition.** A graph is **planar** if it can be drawn in the plane so that edges meet only at shared endpoints. Such a drawing is a **planar embedding**. Planarity belongs to the graph, not to a particular picture: one crossing drawing proves nothing, because another drawing may avoid the crossing.

An embedding divides the plane into regions called **faces**, including the unbounded outer face.

**Euler's formula.** For every embedding of a connected planar graph with $v$ vertices, $e$ edges, and $f$ faces,
$$v - e + f = 2.$$

*Proof.* A tree has $e = v-1$ and $f = 1$, so the formula holds. Any other connected graph has a cycle. Deleting one edge of that cycle keeps the graph connected and merges two faces, so $v - e + f$ is unchanged. Repeat until a tree remains. $\qquad\blacksquare$

**Edge bound.** If a simple planar graph has $v \ge 3$, then $e \le 3v - 6$.

*Proof.* First assume the graph is connected. Each face boundary has length at least 3, and each edge contributes exactly 2 to the total boundary length. Hence $3f \le 2e$. Substituting $f = 2 - v + e$ gives $e \le 3v-6$. A disconnected graph can be made connected by adding edges without losing planarity, so the bound still holds. $\qquad\blacksquare$

**Worked example.** Is the complete graph $K_4$ planar? Yes: draw a triangle, place the fourth vertex inside, and join it to all three corners. Then $v=4$, $e=6$, $f=4$, and $4-6+4=2$.

What about $K_5$? It has $v=5$ and $e=10$, but $3(5)-6 = 9 < 10$. Therefore $K_5$ is **not** planar.

**Problem-solving application.** Three houses must each connect to three utilities without crossing lines. This graph is $K_{3,3}$, with $v=6$ and $e=9$. The general bound allows up to 12 edges, so it is inconclusive: satisfying $e \le 3v-6$ does *not* prove planarity.

Use more structure. $K_{3,3}$ is bipartite, so it has no odd cycles, and every face boundary has length at least 4. Thus $4f \le 2e$. If it were planar, Euler's formula would give $f = 2-6+9 = 5$, requiring $20 \le 18$. This is impossible, so the utility puzzle has no solution in the plane.

**The complete test.** **Kuratowski's theorem** states that a finite graph is planar if and only if it contains no subdivision of $K_5$ or $K_{3,3}$. (A *subdivision* replaces edges with paths through new vertices.)

**Strategy:** to prove planarity, exhibit a crossing-free drawing. To disprove it, try an edge bound first, then look for a Kuratowski subgraph.
```
