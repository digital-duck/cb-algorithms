# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 5716ms
- **Timestamp:** 2026-12-26 21:04:45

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

## Adjacency List

An **adjacency list** represents a graph with $n$ vertices and $m$ edges as an array `adj` of $n$ lists. The list `adj[i]` holds every vertex $j$ for which $(i,j)$ is an edge. The representation is vertex-centric, because each vertex stores its own neighbors. For an undirected graph, each edge $\{i,j\}$ appears twice, once in `adj[i]` and once in `adj[j]`. For a directed graph, it appears once, in the list of its tail.

**Costs.** Let $\deg(i)$ be the length of `adj[i]`.

| Operation | Cost |
|---|---|
| `add_edge(i, j)` | $O(1)$ (append to `adj[i]`) |
| `has_edge(i, j)` | $O(\deg(i))$ (scan `adj[i]`) |
| `remove_edge(i, j)` | $O(\deg(i))$ (find, then delete) |
| Space | $O(n+m)$ |

The space bound holds because there are $n$ list headers and the lists hold $\sum_i \deg(i)$ entries in total. That sum is $m$ for a directed graph and $2m$ for an undirected one. An adjacency matrix needs $\Theta(n^2)$ space, so the list wins on sparse graphs, where $m \ll n^2$.

**Worked example.** Take the undirected graph on vertices $0,\dots,3$ with edges $\{0,1\},\{0,2\},\{1,2\},\{2,3\}$.

```python
n = 4
adj = [[] for _ in range(n)]

def add_edge(i, j):          # undirected
    adj[i].append(j)
    adj[j].append(i)

for u, v in [(0,1), (0,2), (1,2), (2,3)]:
    add_edge(u, v)

# adj == [[1, 2], [0, 2], [0, 1, 3], [2]]
```

The list lengths are $2, 2, 3, 1$, and they sum to $8 = 2m$. Checking `has_edge(2, 3)` scans `adj[2]`, which takes at most 3 comparisons.

**Problem-solving application.** Suppose you must compute the degree of every vertex, or visit every neighbor of every vertex, as breadth-first search does. Loop over each list:

```python
for i in range(n):
    for j in adj[i]:
        visit(i, j)
```

The outer loop runs $n$ times. The inner loops run $\sum_i \deg(i) = 2m$ times in total. The cost is therefore $O(n+m)$. An adjacency matrix would need $\Theta(n^2)$ for the same traversal, because it must examine every cell, including the empty ones.

Now consider a graph with $n = 10^5$ vertices and $m = 3\times10^5$ edges, such as a road network.

- **Matrix:** it needs $10^{10}$ cells, which is impractical.
- **List:** it stores about $6\times10^5$ entries, which is trivial.

**Trade-off.** Edge lookup is the weak point. In a star graph, the center has $\deg = n-1$, so `has_edge(center, x)` costs $\Theta(n)$. If your algorithm performs many membership queries on dense graphs, there are two fixes. You can store each `adj[i]` as a hash set, which gives expected $O(1)$ lookup. Or you can use a matrix.

**Check your understanding.** For a directed graph with $n=5$ and $m=7$, how many list entries are stored in total? The answer is $7$, one entry per directed edge. For the undirected version, it is $14$.
```
