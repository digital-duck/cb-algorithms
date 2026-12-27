# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2093 in / 1156 out
- **Latency:** 29589ms
- **Timestamp:** 2026-12-26 21:08:42

## Output

```output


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

## Edge Contraction

**Definition.** Let $G=(V,E)$ be a connected, undirected graph with edge weights $w$. **Contracting** an edge $e=uv$ produces a graph $G/e$ as follows:

1. Merge $u$ and $v$ into one supernode $x$.
2. Redirect every edge that touched $u$ or $v$ to $x$.
3. Delete self-loops.
4. Among parallel edges, keep only the lightest, remembering which original edge it came from.

Each contraction removes exactly one vertex.

**Why it works.** An edge is **light** if it is a minimum-weight edge crossing some cut $(S, V\setminus S)$.

**Theorem.** If $e$ is light, then
$$w(\text{MST}(G)) = w(e) + w(\text{MST}(G/e)).$$

*Proof.* ($\le$) Take an MST of $G/e$, restore its original edges, and add $e$. The result is a spanning tree of $G$. ($\ge$) By the cut property, some MST $T$ of $G$ contains $e$. Contracting $e$ in $T$ gives a spanning tree of $G/e$. Replacing any edge by its lightest parallel copy cannot increase the weight, so $w(\text{MST}(G/e)) \le w(T)-w(e)$. $\qquad\blacksquare$

Thus one safe choice reduces the problem to a smaller MST problem.

**Worked example.** Let the edges be $AB{=}1$, $AC{=}4$, $BC{=}2$, $BD{=}6$, $CD{=}3$.

| Step | Contract | Remaining edges |
|---|---|---|
| 1 | $AB$ (weight 1) | $[AB]C{=}2$, $[AB]D{=}6$, $CD{=}3$ |
| 2 | $BC$ (weight 2) | $[ABC]D{=}3$ |
| 3 | $CD$ (weight 3) | none |

In step 1, $AC{=}4$ and $BC{=}2$ become parallel, so only $BC$ survives. The MST is $\{AB, BC, CD\}$, with weight $6$.

**Problem-solving application.** The three classical algorithms differ mainly in *which* light edges they contract:

- **Prim:** repeatedly contract the lightest edge at one growing supernode.
- **Kruskal:** repeatedly contract the globally lightest remaining edge.
- **Borůvka:** every supernode selects its lightest incident edge, and all selected edges are contracted together (break ties consistently).

**Try this:** how many Borůvka rounds can a connected graph with $n$ vertices require? In each round, every supernode merges with at least one other, so the vertex count at least halves:
$$n_{k+1} \le \lfloor n_k/2 \rfloor.$$
Hence there are at most $\lfloor \log_2 n \rfloor$ rounds. With $O(E)$ work per round, the total time is $O(E\log V)$.

In code, you rarely rebuild the graph. A **union-find** structure records which vertices share a supernode: `union(u, v)` performs the contraction, and `find(u) == find(v)` identifies an edge that has become a self-loop.
```
