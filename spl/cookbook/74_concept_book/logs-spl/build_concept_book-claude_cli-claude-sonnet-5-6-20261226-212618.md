# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3144 in / 1803 out
- **Latency:** 53666ms
- **Timestamp:** 2026-12-26 21:26:18

## Output

```output


---

## Matching

**Definition.** A **matching** in a graph $G=(V,E)$ is a set of edges $M \subseteq E$ in which no two edges share a vertex. A vertex touched by $M$ is **matched**; otherwise it is **free**.

- $M$ is **maximal** if no edge can be added to it.
- $M$ is **maximum** if no matching in $G$ has more edges.
- $M$ is **perfect** if every vertex is matched.

An **$M$-augmenting path** is a path that starts and ends at free vertices and alternates between edges outside $M$ and edges in $M$.

**Berge's Theorem.** A matching $M$ is maximum if and only if $G$ has no $M$-augmenting path.

*Proof.* If an augmenting path $P$ exists, take the symmetric difference $M \triangle P$, which swaps the matched and unmatched edges along $P$. The result is a matching with one more edge, so $M$ was not maximum.

Conversely, suppose a matching $M'$ is larger than $M$. In $M \triangle M'$, every vertex has degree at most 2, so each component is a path or cycle whose edges alternate between $M$ and $M'$. Cycles contain equally many of each. Therefore some path contains more $M'$ edges than $M$ edges, and that path is $M$-augmenting. $\blacksquare$

**Worked example.** Take the path $a - b - c - d$. The set $M=\{bc\}$ is maximal, since both other edges touch $b$ or $c$. It is not maximum: $a-b-c-d$ is augmenting. Swapping its edges gives $\{ab, cd\}$, which is perfect.

**Problem-solving application.** Three workers must each get a different task they are qualified for:

| Worker | Qualified tasks |
|---|---|
| $W_1$ | $T_1, T_2$ |
| $W_2$ | $T_1$ |
| $W_3$ | $T_2, T_3$ |

This is a matching problem in a **bipartite** graph (workers on one side, tasks on the other). A greedy approach assigns $W_1T_1$ and then $W_3T_2$, leaving $W_2$ stranded. Search from the free vertex $W_2$ for an augmenting path:

$$W_2 - T_1 = W_1 - T_2 = W_3 - T_3$$

Here "$=$" marks edges already in $M$. Flipping the path yields $\{W_2T_1,\; W_1T_2,\; W_3T_3\}$, so all three workers are assigned.

**General method.** Start with any matching, find an augmenting path, flip it, and repeat until none exists. In bipartite graphs, breadth-first or depth-first search finds each path in $O(|E|)$ time (ignoring isolated vertices). There are at most $|V|/2$ augmentations, for $O(|V|\,|E|)$ total. Non-bipartite graphs contain odd cycles that can mislead this simple search; **Edmonds' blossom algorithm** handles them.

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

## Bipartite Matching

**Definition.** A graph $G = (L \cup R, E)$ is *bipartite* if every edge joins a vertex in $L$ to a vertex in $R$. A *matching* $M \subseteq E$ is a set of edges that share no endpoints. The **maximum bipartite matching** problem asks for a matching of largest size.

**Reduction to maximum flow.** Add a source $s$ with an edge to every $u \in L$, and a sink $t$ with an edge from every $v \in R$. Direct the original edges from $L$ to $R$, and give every edge capacity $1$.

**Theorem.** The maximum matching size equals the maximum flow value.

*Proof.* A matching of size $k$ gives $k$ disjoint paths $s \to u \to v \to t$, hence a flow of value $k$. Conversely, the integrality theorem guarantees a maximum flow with every edge carrying $0$ or $1$. Each vertex in $L$ receives at most one unit and each vertex in $R$ sends at most one, so the saturated $L \to R$ edges form a matching whose size is the flow value. $\blacksquare$

Ford–Fulkerson needs at most $\min(|L|, |R|) \le V/2$ augmentations of $O(V+E)$ each, for $O(VE)$ total when there are no isolated vertices.

**Worked example.** Let $L=\{a,b,c\}$, $R=\{1,2,3\}$, with edges $a1, a2, b1, c2, c3$.

1. Augment along $s\to a\to 1\to t$.
2. Vertex $b$ only likes $1$, which is taken. The residual graph still has the path $s\to b\to 1\to a\to 2\to t$. Traversing $1 \to a$ *cancels* the match $a1$, giving $b1$ and $a2$.
3. Augment along $s\to c\to 3\to t$.

The result $\{b1, a2, c3\}$ has size $3$, which is optimal because $|L|=3$.

**Problem-solving application.** Place as many non-attacking rooks as possible on a $3\times 3$ board where the only open squares are $(1,1), (2,1), (3,1), (3,2), (3,3)$, written as (row, column).

*Model:* rows form $L$, columns form $R$, and each open square is an edge. "No two rooks share a row or column" is exactly the matching condition.

*Solve:* match $(1,1)$ and $(3,2)$. Row $2$ only reaches column $1$, whose partner, row $1$, has no alternative. No augmenting path exists, so the answer is $2$.

*Certify:* row $3$ and column $1$ together touch every open square. Each rook must use one of these two lines, so no placement can exceed $2$. This is an instance of **Kőnig's theorem**: in bipartite graphs, maximum matching size equals minimum vertex cover size.

---

## Alternating Path

Let $G=(L\cup R, E)$ be a bipartite graph and $M \subseteq E$ a **matching**, a set of edges that share no vertices. A vertex is *matched* if some edge of $M$ touches it and *unmatched* (free) otherwise. An **alternating path** is a path with no repeated vertices whose edges alternate between $E\setminus M$ and $M$.

An **augmenting path** is an alternating path whose two endpoints are both unmatched. In a bipartite graph, it runs from a free vertex in $L$ to a free vertex in $R$. It has one more edge outside $M$ than inside, so swapping the two kinds of edges enlarges the matching by one. The swap is the symmetric difference $M \oplus P$.

**Berge's Theorem.** A matching $M$ is maximum if and only if it has no augmenting path.

*Proof.* If an augmenting path $P$ exists, then $M\oplus P$ is a matching of size $|M|+1$, so $M$ is not maximum. Conversely, suppose a matching $M^*$ satisfies $|M^*|>|M|$. Every vertex in $M\oplus M^*$ has degree at most 2, so its components are paths and cycles that alternate between $M$ and $M^*$. Cycles contain equal numbers of each. Therefore some path contains more $M^*$ edges than $M$ edges, and it is an augmenting path for $M$. $\blacksquare$

### Worked Example

Workers $\{a,b,c\}$ can do tasks $\{1,2,3\}$ along edges $a1, b1, b2, c2, c3$. The current matching is $M=\{b1, c2\}$, so worker $a$ and task $3$ are free.

Starting at $a$:

$$a \;-\; 1 \;=\; b \;-\; 2 \;=\; c \;-\; 3$$

Here $-$ marks an unmatched edge and $=$ a matched edge. Flipping every edge gives $M'=\{a1, b2, c3\}$. All three workers now have tasks.

### Problem-Solving Application

To find a maximum matching, search for an augmenting path from each left vertex. Depth-first search does this:

```python
def augment(u, adj, match, seen):
    for v in adj[u]:
        if v not in seen:
            seen.add(v)
            # v is free, or its partner can move elsewhere
            if v not in match or augment(match[v], adj, match, seen):
                match[v] = u
                return True
    return False

adj = {'b': [1, 2], 'c': [2, 3], 'a': [1]}
match = {}
size = sum(augment(u, adj, match, set()) for u in adj)  # 3
```

Each search takes $O(E)$ time, so the whole algorithm (Kuhn's) runs in $O(|L|\cdot E)$. The `seen` set prevents revisiting a right vertex, which guarantees that each search terminates.

**Try it:** add a worker $d$ who can only do task $1$. Trace the search and explain why it fails. (Hint: there are four workers but only three tasks.)
```
