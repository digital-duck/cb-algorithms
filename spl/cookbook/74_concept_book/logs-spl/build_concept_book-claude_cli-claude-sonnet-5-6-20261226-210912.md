# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3130 in / 1688 out
- **Latency:** 44405ms
- **Timestamp:** 2026-12-26 21:09:12

## Output

```output


---

## Spanning Tree

**Definition.** Let $G=(V,E)$ be a connected undirected graph. A **spanning tree** of $G$ is a subgraph $T=(V,E_T)$, with $E_T\subseteq E$, that is a tree (connected and acyclic). "Spanning" means that $T$ contains every vertex of $G$. If $G$ is disconnected, choosing one spanning tree in each component gives a **spanning forest**.

**Theorem.** Every finite connected graph has a spanning tree, and that tree has exactly $|V|-1$ edges.

*Proof.* If $G$ contains a cycle, delete one edge of that cycle. The graph stays connected, because any path that used the deleted edge can detour around the rest of the cycle. Repeat until no cycles remain. The process ends because $E$ is finite, leaving a spanning tree. A tree on $n$ vertices has $n-1$ edges: by induction, removing a leaf and its edge leaves a tree on $n-1$ vertices. $\blacksquare$

It follows that a spanning forest of a graph with $c$ components has $|V|-c$ edges.

**Worked example.** Let $G$ have vertices $A,B,C,D$ and edges $AB, AC, BC, BD, CD$. How many spanning trees does it have?

Each spanning tree uses $4-1=3$ of the 5 edges, giving $\binom{5}{3}=10$ candidates. Two candidates are triangles, $\{AB,AC,BC\}$ and $\{BC,BD,CD\}$, each of which contains a cycle and misses a vertex. So there are $10-2=8$ spanning trees.

One of them, $\{AB,AC,BD\}$, can be found by **breadth-first search** from $A$: keep each edge that first discovers a new vertex. This takes $O(|V|+|E|)$ time.

```mermaid
graph LR
    A === B
    A === C
    B === D
    B -.- C
    C -.- D
```
*Thick edges form a spanning tree; dotted edges are left out, since adding either one creates a cycle.*

**Problem-solving application.**

*Problem 1.* A connected network has 12 switches and 19 links. To prevent broadcast loops while keeping all switches reachable, how many links must be disabled?

The active links must form a spanning tree with $12-1=11$ edges, so disable $19-11=8$ links. The Spanning Tree Protocol in Ethernet networks solves this task automatically.

*Problem 2.* An acyclic graph has 20 vertices and 15 edges. How many components does it have?

The graph is its own spanning forest, so $15=20-c$, giving $c=5$.

**Strategy.** When a problem asks for the fewest edges that keep everything connected, think "spanning tree." If edges have costs and you want the cheapest such tree, you need a **minimum spanning tree**, found by Kruskal's or Prim's algorithm.

---

## Weighted Graph

**Definition.** A **weighted graph** is a connected, undirected graph $G = (V, E)$ together with a weight function $w : E \to \mathbb{R}$. Each edge $e = \{u,v\}$ carries a number $w(u,v) = w(v,u)$, which may represent distance, cost, time or capacity. Weights may be negative. The **weight of a subgraph** $H$ is

$$w(H) = \sum_{e \in E(H)} w(e).$$

A **spanning tree** is a subgraph that connects all of $V$ without cycles, so it has exactly $|V| - 1$ edges. A **minimum spanning tree (MST)** is a spanning tree of smallest total weight.

**Worked example.** Let $V = \{A, B, C, D\}$ with the weights shown below.

```mermaid
graph LR
    A ---|4| B
    A ---|1| C
    C ---|2| B
    B ---|5| D
    C ---|8| D
```
*A connected weighted graph on four vertices.*

The path $A \to B$ uses one edge but has weight $4$. The path $A \to C \to B$ uses two edges and has weight $1 + 2 = 3$. **Fewest edges does not imply least weight.**

**Key theorem (cut property).** Split $V$ into two nonempty sets $S$ and $V \setminus S$. If edge $e$ is the unique lightest edge crossing this cut, then every MST contains $e$.

*Proof.* Suppose an MST $T$ omits $e$. Adding $e$ to $T$ creates a cycle. That cycle crosses the cut through $e$, so it must cross back through another edge $f$. By assumption, $w(e) < w(f)$. Then $T' = T - f + e$ is a spanning tree with $w(T') < w(T)$, a contradiction. $\blacksquare$

**Problem-solving application.** *Connect sites $A$–$D$ with cable as cheaply as possible.*

**Kruskal's algorithm** sorts the edges by weight and accepts each one unless it forms a cycle:

| Edge | Weight | Decision |
|---|---|---|
| $AC$ | 1 | accept |
| $CB$ | 2 | accept |
| $AB$ | 4 | reject (cycle $A$–$C$–$B$) |
| $BD$ | 5 | accept |

We now have $|V| - 1 = 3$ edges, so we stop. The minimum cost is $1 + 2 + 5 = 8$.

Each accepted edge is a lightest edge leaving one of the components it joins, which is why the cut property justifies this greedy choice. Sorting dominates the running time, giving $O(|E| \log |E|)$ with a union-find structure to detect cycles.

**Check yourself:** if the weight of $CD$ dropped from $8$ to $3$, which edge would leave the MST?

---

## Minimum Spanning Tree

Let $G=(V,E)$ be a connected, undirected graph with edge weights $w(e)$. A **spanning tree** $T$ connects all vertices without cycles, so it has exactly $|V|-1$ edges. A **minimum spanning tree (MST)** is a spanning tree that minimizes

$$w(T)=\sum_{e\in T} w(e).$$

An MST need not be unique, but it is unique if all edge weights are distinct.

**Theorem (cut property).** Split $V$ into two nonempty sets. If $e$ is a lightest edge crossing this cut, then some MST contains $e$.

**Proof.** Take an MST $T$ with $e\notin T$. Adding $e$ to $T$ creates a cycle, which must cross the cut again through another edge $f$. Since $w(e)\le w(f)$, the tree $T' = T - f + e$ satisfies $w(T')\le w(T)$. So $T'$ is an MST containing $e$. $\blacksquare$

This justifies greedy algorithms. **Kruskal's algorithm** scans edges from lightest to heaviest and keeps each one that creates no cycle. It runs in $O(|E|\log|E|)$ time using a union-find structure. **Prim's algorithm** instead grows one tree by repeatedly adding the lightest edge leaving it.

### Worked example

Four buildings need to be networked. Cable costs are $AC=1$, $BC=2$, $AB=4$, $BD=5$, $CD=8$.

| Edge | Weight | Decision |
|---|---|---|
| $AC$ | 1 | keep |
| $BC$ | 2 | keep |
| $AB$ | 4 | reject (cycle $A\!-\!C\!-\!B$) |
| $BD$ | 5 | keep |

Three edges connect four vertices, so we stop. The MST is $\{AC, BC, BD\}$ with $w(T)=8$.

### Problem-solving application

**Question:** How cheap must cable $CD$ become before it belongs in the MST?

Adding $CD$ to the tree creates the cycle $C\!-\!B\!-\!D\!-\!C$. The heaviest tree edge on the path from $C$ to $D$ is $BD=5$. Therefore:

- If $w(CD)>5$, the current MST remains optimal.
- If $w(CD)=5$, two MSTs tie.
- If $w(CD)<5$, replace $BD$ with $CD$.

This **cycle test** lets you update a network without recomputing it from scratch: compare the new edge with the heaviest edge on the tree path between its endpoints.

**Try it:** Delete the heaviest MST edge, $BD$. The vertices separate into $\{A,B,C\}$ and $\{D\}$. Explain why this is the two-group split with the largest possible minimum distance between groups, treating weights as distances. This idea underlies *single-linkage clustering*.

---

## Mst Uniqueness

**Definition.** A *minimum spanning tree* (MST) of a connected, weighted, undirected graph $G=(V,E)$ is a spanning tree $T$ that minimizes $w(T)=\sum_{e\in T}w(e)$.

**Theorem.** If all edge weights of a connected graph are distinct, then $G$ has exactly one MST.

**Proof (exchange argument).** Suppose $T_1\neq T_2$ are both MSTs. Let $e$ be the lightest edge belonging to exactly one of them, say $e\in T_1$. Adding $e$ to $T_2$ creates a cycle $C$. Since $T_1$ contains no cycle, some edge $f\in C$ is not in $T_1$. Thus $f$ also belongs to exactly one tree, and by the choice of $e$ and distinctness, $w(e)<w(f)$. Now $T' = T_2 + e - f$ is a spanning tree with

$$w(T') = w(T_2) + w(e) - w(f) < w(T_2),$$

contradicting the minimality of $T_2$. $\blacksquare$

**Worked example.** Take vertices $A,B,C,D$ with weights $AB=1$, $BC=2$, $AC=3$, $CD=4$, $BD=5$.

Kruskal's algorithm scans edges from lightest to heaviest:

1. Accept $AB$.
2. Accept $BC$.
3. Reject $AC$ (cycle $A$-$B$-$C$).
4. Accept $CD$. All four vertices are now connected.

The MST is $\{AB, BC, CD\}$, with weight $7$. Because the weights are distinct, Prim's algorithm from any starting vertex must return these same edges.

**Problem-solving application.** The converse is false: repeated weights do **not** guarantee multiple MSTs. A triangle with weights $1,1,2$ has a unique MST, while weights $1,2,2$ give two.

To decide uniqueness when ties exist:

1. Build any MST $T$.
2. For each edge $uv\notin T$, find the maximum weight $M$ on the path from $u$ to $v$ in $T$.
3. If every such edge satisfies $w(uv)>M$, then $T$ is unique. If some edge has $w(uv)=M$, swapping it for a path edge of weight $M$ yields another MST.

In the example, $AC$ has $3>\max(1,2)$ and $BD$ has $5>\max(2,4)$, confirming uniqueness.

**Try it.** Change $AC$ to weight $2$. The path $A$-$B$-$C$ has maximum $M=2$, so $AC$ can replace $BC$. The graph now has two MSTs, $\{AB,BC,CD\}$ and $\{AB,AC,CD\}$, each of weight $7$.

A direct implementation of this test walks one tree path per non-tree edge, taking $O(VE)$ time after the MST is built.

---

## Tie Breaking Rule

**Definition.** A *tie-breaking rule* is a fixed, consistent way to order edges of equal weight. It lets algorithms such as Kruskal's, Prim's, or Borůvka's assume that all weights are distinct without loss of generality. Give the vertices distinct labels $1, \dots, n$. The procedure **ShorterEdge** compares edges by the key

$$\kappa(\{u,v\}) = \big(w(u,v),\ \min(u,v),\ \max(u,v)\big),$$

ordered lexicographically: compare weights first, then the smaller endpoint, then the larger endpoint.

**Why it is valid.** Different edges of a simple graph have different endpoint pairs, so $\kappa$ is a strict total order. Now imagine perturbing each weight to $w'(e) = w(e) + \varepsilon \cdot r(e)$, where $r(e) \in \{1,\dots,m\}$ is the rank of $e$'s endpoint pair. If $\varepsilon \cdot m$ is smaller than the smallest nonzero difference between the total weights of two spanning trees, the perturbation never reverses a strict comparison. Therefore the unique minimum spanning tree (MST) under $w'$ is also an MST under $w$. We never compute $\varepsilon$; comparing keys has the same effect in $O(1)$ time.

**Worked example.** Take a triangle on vertices $1,2,3$ with every weight equal to $5$. The keys are

$$(5,1,2) < (5,1,3) < (5,2,3).$$

Kruskal's algorithm adds $\{1,2\}$, then $\{1,3\}$, and rejects $\{2,3\}$ because it closes a cycle. The total weight is $10$.

**Problem-solving application.** In Borůvka's algorithm, every component simultaneously picks its cheapest outgoing edge. In the triangle, suppose ties are broken arbitrarily: vertex 1 picks $\{1,2\}$, vertex 2 picks $\{2,3\}$, and vertex 3 picks $\{3,1\}$. All three edges are added, creating a **cycle**.

With ShorterEdge, vertex 1 picks $\{1,2\}$, vertex 2 picks $\{1,2\}$, and vertex 3 picks $\{1,3\}$. The result is a valid tree.

```python
def shorter_edge(a, b):          # each edge is (weight, u, v)
    key = lambda e: (e[0], min(e[1:]), max(e[1:]))
    return a if key(a) <= key(b) else b
```

The general argument: if the chosen edges contained a cycle, take its largest edge $e$ under $\kappa$. The component that chose $e$ also touches another cycle edge, which is smaller and also outgoing. That contradicts the choice of $e$.

**Try it.** A 4-cycle $1\text{–}2\text{–}3\text{–}4\text{–}1$ has all weights equal. Which edge is excluded from the MST? (The largest key belongs to $\{3,4\}$.)
```
