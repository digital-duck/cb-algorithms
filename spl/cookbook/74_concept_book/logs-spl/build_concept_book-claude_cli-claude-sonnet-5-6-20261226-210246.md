# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 6468 in / 3437 out
- **Latency:** 82742ms
- **Timestamp:** 2026-12-26 21:02:46

## Output

```output


---

## Directed Edge

**Definition.** A **directed edge** is an ordered pair $e = (u, v)$ of vertices. The first vertex $u$ is the **tail**, and the second vertex $v$ is the **head**. The edge points from tail to head, written $u \to v$.

Order matters: $(u, v) \neq (v, u)$ whenever $u \neq v$. This differs from an undirected edge $\{u, v\}$, which is an unordered set. So $u \to v$ lets you travel from $u$ to $v$, but it says nothing about travelling from $v$ to $u$. A two-way connection needs both $(u, v)$ and $(v, u)$.

**Worked example.** Let $V = \{A, B, C, D\}$ and $E = \{(A,B), (A,C), (B,C), (C,A), (D,C)\}$. For each vertex, list where its edges lead and where its incoming edges start.

| Vertex | Points to (vertex is the tail) | Pointed to by (vertex is the head) |
|---|---|---|
| $A$ | $B, C$ | $C$ |
| $B$ | $C$ | $A$ |
| $C$ | $A$ | $A, B, D$ |
| $D$ | $C$ | none |

Each of the five edges appears once in the middle column and once in the right column, because it has exactly one tail and exactly one head. No edge has $D$ as its head, so no other vertex can reach $D$. However, $D$ can reach $C$, and from there $A$ and $B$.

**Problem-solving application.** A course catalog records "take $X$ before $Y$" as the directed edge $(X, Y)$. Given

$$(\text{Algebra}, \text{Precalc}),\ (\text{Precalc}, \text{Calc}),\ (\text{Algebra}, \text{Stats}),$$

which course can you take first, and in what order can you take all four?

1. You can take a course once no remaining edge has it as the head. At the start, only Algebra qualifies.
2. Take Algebra and delete the edges where it is the tail. Precalc and Stats are now available.
3. Take Precalc and delete its edge to Calc. Calc is now available.

One valid order is Algebra, Precalc, Stats, Calc.

Direction determines the answer. If you added $(\text{Calc}, \text{Algebra})$, then Algebra would require Calc, Calc would require Precalc, and Precalc would require Algebra. None of these three courses could ever be taken first.

**Check yourself.** A route map contains the edges $(P, Q)$, $(R, Q)$, and $(R, P)$. Can you travel from $P$ to $R$? No. The only edge with $R$ in it that touches $P$ is $(R, P)$, which points the wrong way, and the only edge leaving $P$ leads to $Q$, where no edge begins.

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

## Undirected Edge

**Definition.** Let $V$ be a set of vertices. An **undirected edge** is a set $e = \{u, v\}$ with $u, v \in V$ and $u \neq v$. The vertices $u$ and $v$ are called its **endpoints**.

Because sets are unordered, $\{u,v\} = \{v,u\}$. The edge links $u$ and $v$ with no direction: neither endpoint is the start or the finish. The condition $u \neq v$ means an edge cannot link a vertex to itself. Likewise, if $E$ is a set of edges, the same pair cannot appear in it twice.

**Worked example.** Let $V=\{A,B,C,D\}$ and $E=\{\{A,B\},\{A,C\},\{B,C\},\{C,D\}\}$.

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- C
    C --- D((D))
```
*Four vertices and four undirected edges; the lines have no arrowheads.*

The pair $\{D,C\}$ belongs to $E$ because it is the same set as $\{C,D\}$. The pair $\{A,D\}$ does not belong to $E$, even though you can travel from $A$ to $D$ by following several edges. An edge is only a direct link.

**Problem-solving application.**

*Problem 1.* A network log lists the cables `A–B`, `B–A`, `B–C`, and `C–B`. Each pair of computers has at most one cable. How many cables are there?

Model each cable as an undirected edge. Since $\{A,B\}=\{B,A\}$ and $\{B,C\}=\{C,B\}$, the four entries describe only **two** cables.

*Problem 2.* What is the maximum number of undirected edges on $n$ vertices?

Each edge is a choice of 2 distinct vertices where order does not matter, so

$$|E| \le \binom{n}{2} = \frac{n(n-1)}{2}.$$

The bound is reached when every pair is linked. For example, if 10 people each shake hands once with everyone else, there are $\binom{10}{2} = 45$ handshakes. In the worked example, at most $\binom{4}{2}=6$ edges are possible, so two pairs are unlinked: $\{A,D\}$ and $\{B,D\}$.

**Implementation note.** In Python, a `frozenset` preserves the unordered nature of an edge:

```python
edges = set()
edges.add(frozenset({"A", "B"}))
edges.add(frozenset({"B", "A"}))  # same edge, not added again

print(len(edges))                     # 1
print(frozenset({"B", "A"}) in edges)  # True
```

A tuple would be the wrong choice here: `("A", "B")` and `("B", "A")` are different values, so one cable could be counted twice.

---

## Degree

**Definition.** In an undirected graph $G=(V,E)$, the **degree** of a vertex $v$, written $\deg(v)$, is the number of edges incident to it. In a *simple* graph (no self-loops or repeated edges), this equals the number of neighbors of $v$. By convention, a self-loop adds 2 to the degree.

**Theorem (Handshake Lemma).** For any finite undirected graph,
$$\sum_{v\in V}\deg(v)=2|E|.$$

*Proof.* Count the pairs consisting of an edge and one of its endpoint slots. Grouping these pairs by vertex gives $\sum_v \deg(v)$. Grouping them by edge gives $2|E|$, since each edge has two endpoint slots. Both methods count the same pairs, so the totals are equal. $\qquad\blacksquare$

**Corollary.** The number of odd-degree vertices is even. The total degree sum is even, and the even degrees contribute an even amount, so the odd degrees must also add to an even number. This requires an even number of them.

**Worked example.** Take vertices $\{A,B,C,D\}$ with edges $AB, AC, BC, CD$.

| Vertex | $A$ | $B$ | $C$ | $D$ |
|---|---|---|---|---|
| Degree | 2 | 2 | 3 | 1 |

The degree sum is $8 = 2\cdot 4$, matching the lemma. Exactly two vertices ($C$ and $D$) have odd degree, matching the corollary.

**Problem-solving applications.**

*1. Ruling out impossible networks.* Can 9 computers each be cabled directly to exactly 3 others? The degree sum would be $9\cdot 3=27$, which is odd. No such network exists, and no search is needed.

*2. Counting cables.* Suppose instead there are 10 computers, each cabled to exactly 3 others. The degree sum is $30$, so any such network uses $30/2=15$ cables.

*3. Finding unknowns.* A graph has 10 edges. Two vertices have degree 4, and all others have degree 3. How many vertices are there? If there are $n$ vertices, then $2(4)+3(n-2)=20$, which gives $n=6$.

*4. Computing degrees efficiently.* Given a list of vertices and a list of edges, one pass over the edges finds every degree:

```python
def degrees(vertices, edges):
    deg = {v: 0 for v in vertices}
    for u, v in edges:
        deg[u] += 1
        deg[v] += 1   # a self-loop (u == v) adds 2
    return deg
```

This takes $O(|V|+|E|)$ expected time. As a check on the output, the values must add to exactly twice the number of edges.
```
