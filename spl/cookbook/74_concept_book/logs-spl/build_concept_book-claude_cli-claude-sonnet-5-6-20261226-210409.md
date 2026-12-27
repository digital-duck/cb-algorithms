# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1026 in / 550 out
- **Latency:** 16313ms
- **Timestamp:** 2026-12-26 21:04:09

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

## Subgraph

**Definition.** Let $G = (V, E)$ be a graph. A graph $G' = (V', E')$ is a **subgraph** of $G$, written $G' \subseteq G$, if $V' \subseteq V$ and $E' \subseteq E$. Because $G'$ must itself be a graph, every edge in $E'$ must have both endpoints in $V'$. You may delete edges freely, but deleting a vertex forces you to delete every edge touching it.

Two special types matter in practice:

- A **spanning subgraph** keeps all vertices ($V' = V$) and any choice of edges.
- An **induced subgraph** $G[V']$ keeps a chosen vertex set and *all* edges of $G$ between those vertices: $E' = \{\{u,v\} \in E : u, v \in V'\}$.

**Worked example.** Let $V = \{a,b,c,d\}$ and $E = \{ab, bc, cd, da, ac\}$.

- $V' = \{a,b,c\}$, $E' = \{ab, bc\}$ is a subgraph. It is not induced, because $ac$ is missing.
- $G[\{a,b,c\}]$ has edges $\{ab, bc, ac\}$, a triangle.
- $V' = \{a,b\}$, $E' = \{ab, bc\}$ is **not** a graph at all, since $c \notin V'$.

```mermaid
graph LR
    a((a)) === b((b))
    b === c((c))
    a === c
    c -.- d((d))
    d -.- a
```

*Thick edges form the induced subgraph on {a, b, c}; dotted edges are excluded.*

**Problem-solving application: counting subgraphs.** How many spanning subgraphs does a graph with $m$ edges have?

Each edge is independently kept or deleted, so the count is $2^m$. For our example, $m = 5$ gives $2^5 = 32$.

To count *all* subgraphs with a nonempty vertex set, first choose $V'$, then choose any subset of the edges it induces:

$$N(G) = \sum_{\emptyset \neq V' \subseteq V} 2^{\,|E(G[V'])|}$$

For a triangle $K_3$: three single vertices give $3 \cdot 2^0 = 3$; three vertex pairs give $3 \cdot 2^1 = 6$; the full vertex set gives $2^3 = 8$. The total is $N(K_3) = 17$.

**Strategy.** Many graph problems ask whether a particular subgraph exists. A *clique* is a complete subgraph, a *cycle* in $G$ is a subgraph, and a *spanning tree* is a connected, acyclic spanning subgraph. To construct a spanning tree of a connected graph, repeatedly delete an edge that lies on a cycle; this never disconnects the graph. Stop when no cycles remain, leaving exactly $|V| - 1$ edges. In the example, delete $ac$ and then $da$, leaving the path $ab, bc, cd$.
```
