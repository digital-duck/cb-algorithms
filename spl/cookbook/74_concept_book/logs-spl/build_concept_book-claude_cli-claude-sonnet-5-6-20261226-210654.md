# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 13407ms
- **Timestamp:** 2026-12-26 21:06:54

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

## Walk Path

### Definition

Let $G=(V,E)$ be a graph. A **walk** is a sequence of vertices $v_0, v_1, \dots, v_k$ in which each consecutive pair is adjacent: $v_{i-1}v_i \in E$ for $i = 1,\dots,k$. Its **length** is $k$, the number of edge steps, not the number of vertices. A walk may reuse both vertices and edges.

A **path** is a walk whose vertices are all distinct: $v_i \neq v_j$ whenever $i \neq j$. Because no vertex repeats, no edge can repeat either. A walk from $u$ to $v$ is called a $u$–$v$ walk.

### Worked Example

Take the graph with vertices $A, B, C, D, E$ and edges $AB, BC, CD, BD, CE$.

The sequence $A, B, C, D, B, C, E$ is a walk of length $6$, since every consecutive pair is an edge. It is not a path, because $B$ and $C$ each appear twice.

To extract a path, find a repeated vertex and delete the detour between its two appearances. Here, cutting from the first $B$ to the second removes $C, D, B$ and leaves $A, B, C, E$, a path of length $3$.

### A Key Theorem

**Theorem.** If $G$ contains a $u$–$v$ walk, then it contains a $u$–$v$ path.

**Proof.** Among all $u$–$v$ walks, choose one, $W = v_0, \dots, v_k$, of minimum length. Suppose $v_i = v_j$ for some $i<j$. Then $v_0, \dots, v_i, v_{j+1}, \dots, v_k$ is still a $u$–$v$ walk, and it is shorter by $j-i$ steps. This contradicts the choice of $W$. Hence $W$ repeats no vertex, so it is a path. $\blacksquare$

### Problem-Solving Application

**Problem.** In the graph above, how many $A$–$E$ paths and how many $A$–$E$ walks are there?

**Solution.** Every route must begin $A \to B$ and end $C \to E$. A path can get from $B$ to $C$ in only two ways without repeating a vertex: directly, or through $D$. So there are exactly two paths:

$$A,B,C,E \quad (\text{length } 3), \qquad A,B,D,C,E \quad (\text{length } 4).$$

Walks are different. You can bounce $A, B, A, B, \dots$ as many times as you like before continuing to $E$, so there are **infinitely many** walks.

**Strategy.** To prove that two vertices are connected, building any walk is enough, since the theorem guarantees a path. This makes connectivity easy to chain: a $u$–$v$ path followed by a $v$–$w$ path may overlap, but the combination is still a $u$–$w$ walk, so a $u$–$w$ path exists. When you need a *shortest* route, you only have to search paths.

---

## Reachability

A vertex $v$ is **reachable** from vertex $u$ in a directed graph $G = (V, E)$ if there exists a directed path — a sequence of edges $u \to v_1 \to v_2 \to \cdots \to v$ — following edge directions consistently. The **reachability set** of $u$, written $\text{reach}(u)$, is the set of all vertices reachable from $u$, including $u$ itself by convention (via the empty path). Formally, $\text{reach}(u)$ is the closure of $\{u\}$ under the edge relation $E$.

Reachability is not symmetric: $v \in \text{reach}(u)$ does not imply $u \in \text{reach}(v)$, since edges have direction. This distinguishes directed reachability from connectivity in undirected graphs, where a single traversal determines mutual reachability for an entire component.

**Worked example.** Consider a graph with edges $A \to B$, $B \to C$, $A \to D$, $C \to D$. Starting from $A$: we can reach $B$ directly, then $C$ from $B$, then $D$ from $C$ or directly from $A$. So $\text{reach}(A) = \{A, B, C, D\}$. But $\text{reach}(D) = \{D\}$, since $D$ has no outgoing edges — nothing is reachable from $D$ except itself.

**Computing reachability.** $\text{reach}(u)$ is computed by graph traversal — breadth-first search (BFS) or depth-first search (DFS) starting at $u$ — marking each visited vertex. Both run in $O(V + E)$ time, since each vertex is visited once and each edge examined once. This is the key algorithmic fact: reachability from a single source is linear in graph size, not exponential, even though the *number* of possible paths can be exponential. The traversal never needs to enumerate paths — it only needs to track visited status.

For problem-solving, reachability underlies many practical questions: Can data flow from module $X$ to module $Y$ in a dependency graph? Is there a route from city $A$ to city $B$ in a one-way road network? Is a state reachable in a finite-state machine (relevant to verifying whether a bug state can ever occur)? Each reduces to a BFS/DFS from the source vertex, checking whether the target lies in the resulting reachability set.

```mermaid
graph TD
    A --> B
    B --> C
    A --> D
    C --> D
```

*Directed graph illustrating reach(A) = {A, B, C, D}, while reach(D) = {D} since D has no outgoing edges.*

When reachability must be queried repeatedly across many source-target pairs, precomputing the full **transitive closure** — a $|V| \times |V|$ matrix where entry $(i,j)$ is true if $j \in \text{reach}(i)$ — trades $O(V^3)$ preprocessing (via Floyd–Warshall) for $O(1)$ per query, a classic space-time tradeoff in algorithm design.

---

## Connectivity

**Definition.** An undirected graph $G=(V,E)$ is **connected** if for every pair $u,v \in V$ there is a path from $u$ to $v$. A **connected component** is a maximal connected subgraph: no further vertex can be added while keeping it connected. Reachability is reflexive, symmetric, and transitive, so it is an equivalence relation, and the components partition $V$.

**A useful theorem.** A connected graph on $n$ vertices has at least $n-1$ edges.

*Proof.* Start with $n$ vertices and no edges, giving $n$ components. Each added edge merges at most two components, reducing the count by at most 1. Reaching a single component therefore requires at least $n-1$ edges. $\blacksquare$

The same argument shows that a graph with $n$ vertices and $m$ edges has at least $n-m$ components.

**Finding components.** Run breadth-first search (BFS) or depth-first search (DFS) from any unvisited vertex. Everything it reaches forms one component. Repeat until all vertices are visited. With adjacency lists, this takes $O(|V|+|E|)$ time.

```mermaid
graph LR
    A((A)) --- B((B))
    B --- C((C))
    C --- A
    D((D)) --- E((E))
    F((F))
```
*A disconnected graph with three components: {A, B, C}, {D, E}, and the isolated vertex {F}.*

**Worked example.** Let $V=\{1,\dots,7\}$ and $E=\{12, 23, 45, 56, 64\}$.

1. Search from 1: reach $\{1,2,3\}$.
2. The next unvisited vertex is 4: reach $\{4,5,6\}$.
3. Vertex 7 has no edges: $\{7\}$.

There are 3 components, so $G$ is not connected.

**Problem-solving application.** *A company has 10 offices and 6 direct network links. What is the minimum number of new links needed so that every office can communicate with every other? What if one existing link is redundant?*

With $n=10$ and $m=6$, there are at least $10-6=4$ components. Joining $k$ components requires exactly $k-1$ new links: each link merges at most two, and linking them in a chain achieves this bound.

If no existing link lies on a cycle, then $k=4$, and **3** links suffice. If exactly one link is redundant (its removal leaves reachability unchanged), only 5 links perform merges. Then $k=10-5=5$, and **4** new links are needed.

**Strategy.** In connectivity problems, count components rather than edges alone. Many edges do not guarantee connectivity: a complete graph on 9 vertices plus one isolated vertex has 36 edges and is still disconnected.

---

## Cycle Acyclic

**Definition.** In a simple undirected graph, a **cycle** is a closed walk
$$v_0, v_1, \dots, v_{k-1}, v_0, \qquad k \ge 3,$$
whose vertices $v_0, \dots, v_{k-1}$ are all distinct and whose consecutive vertices are joined by edges. A graph containing no cycle is **acyclic**, also called a **forest**. A connected forest is a **tree**.

**Theorem.** A graph with $n$ vertices, $m$ edges, and $c$ connected components is acyclic if and only if $m = n - c$.

*Proof.* Start with $n$ isolated vertices and add the edges one at a time. Each edge either merges two components or joins two vertices already in the same component. In the second case, a path already connects its endpoints, so the new edge closes a cycle. Conversely, if the graph has a cycle, the last edge of that cycle to be added is of this second kind. Each merge lowers the component count by 1, so exactly $n - c$ edges are merges. The graph is acyclic precisely when every edge is a merge, that is, when $m = n - c$. $\blacksquare$

**Worked example.** Let the vertices be $A$ through $F$, with edges $AB, BC, CA, CD, DE$.

```mermaid
graph LR
    A((A)) --- B((B))
    B --- C((C))
    C --- A
    C --- D((D))
    D --- E((E))
    F((F))
```
*A graph with two components: triangle ABC makes it cyclic, while F is isolated.*

Here $n = 6$, $m = 5$, and $c = 2$. Since $n - c = 4 < 5$, the graph is not acyclic. There is one surplus edge, caused by the cycle $A, B, C, A$. Deleting any one edge of that triangle leaves a forest. Deleting $CD$ would not, because the triangle would remain.

**Problem-solving application.** A network has links added in the order $12, 34, 23, 14, 45$. Which link first creates a redundant loop?

Track the groups of connected vertices:

| Link | Endpoints already connected? | Groups afterward |
|---|---|---|
| $12$ | No | $\{1,2\}, \{3\}, \{4\}, \{5\}$ |
| $34$ | No | $\{1,2\}, \{3,4\}, \{5\}$ |
| $23$ | No | $\{1,2,3,4\}, \{5\}$ |
| $14$ | **Yes** | unchanged |

Link $14$ creates the cycle $1,2,3,4,1$. This method is **union-find** cycle detection. With path compression and union by rank, processing $m$ edges on $n$ vertices takes $O(n + m\,\alpha(n))$ time, where the inverse Ackermann function $\alpha(n)$ is at most 4 for any practical input. Kruskal's minimum spanning tree algorithm uses this test to reject edges that would form cycles.

---

## Tree

**Definition.** A **tree** is a connected, acyclic, undirected graph. "Connected" means a path joins every pair of vertices; "acyclic" means the graph contains no cycle. A graph with no cycles is a **forest**, so a tree is a forest with exactly one component. A **leaf** is a vertex of degree 1.

**Theorem.** A tree with $n \ge 1$ vertices has exactly $n-1$ edges.

**Proof** (induction on $n$). For $n=1$ there are $0$ edges. Let $n \ge 2$ and take a longest path in the tree. An endpoint $v$ of that path has no neighbor off the path (the path could be extended) and only one neighbor on it (otherwise there is a cycle). So $v$ is a leaf. Deleting $v$ and its edge leaves a tree on $n-1$ vertices, which by induction has $n-2$ edges. Restoring the edge gives $n-1$. $\blacksquare$

Equivalently, $G$ is a tree exactly when any two vertices are joined by a **unique** path. Also, any two of these properties imply the third: connected, acyclic, $n-1$ edges.

```mermaid
graph TD
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    B --- E((E))
    C --- F((F))
```

*A tree with 6 vertices and 5 edges; its leaves are D, E and F.*

**Worked example.** A tree has one vertex of degree 4, two of degree 3, and all others are leaves. How many leaves $L$ does it have?

1. Count vertices: $n = 1 + 2 + L = L+3$.
2. Count edges: $|E| = n-1 = L+2$.
3. Apply the handshake lemma, $\sum \deg(v) = 2|E|$:
$$4 + 2(3) + L = 2(L+2)$$
4. Solve: $10 + L = 2L + 4$, so $L = 6$.

**Problem-solving application.** A company must link 8 offices with cable so that every office can reach every other, using as few cables as possible.

*Reasoning:* The network must be connected. If it contained a cycle, one cable on that cycle could be removed without disconnecting anything. A minimal network is therefore a tree, requiring $8-1=7$ cables.

*Follow-up:* If only 5 cables are installed and no cycle is formed, the result is a forest. Each component with $n_i$ vertices has $n_i-1$ edges, so a forest with $c$ components has $n-c$ edges. Here $5 = 8-c$, giving $c=3$ disconnected groups. Two more cables, each joining different groups, complete a tree.

**Strategy.** When a problem mentions a tree, write down $|E|=n-1$ and the handshake lemma first. Together they often determine the unknown.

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

## Whatever First Search

**Definition.** *Whatever-first search* (WFS) explores a graph from a start vertex $s$ using a "bag", any container that supports inserting an item and removing *some* item. Each item is a pair (parent, vertex).

```
WFS(s):
    put (∅, s) into the bag
    while the bag is not empty:
        take (p, v) from the bag
        if v is unmarked:
            mark v;  parent(v) = p
            for each edge vw:
                put (v, w) into the bag
```

**Theorem.** WFS marks exactly the vertices reachable from $s$, and the edges $(\text{parent}(v), v)$ for $v \ne s$ form a spanning tree of that set.

**Proof.** Every vertex inserted after $s$ is a neighbor of a marked vertex, so only reachable vertices get marked. For the converse, induct on distance from $s$. Let $u$ precede $v$ on a shortest path. By induction, $u$ is marked, so $(u,v)$ enters the bag. Each vertex is processed only once, so insertions are finite and the bag eventually empties. Thus $(u,v)$ is removed, and $v$ is marked then if not earlier. Finally, each parent is marked before its child, so parent pointers cannot form a cycle and always lead back to $s$. $\qquad\blacksquare$

**Worked example.** Take undirected edges $sa, sb, ab, ac, bd$, listing neighbors alphabetically. The bag can be a queue (remove the oldest item) or a stack (remove the newest).

| Bag | Marking order | Tree edges |
|---|---|---|
| Queue | $s,a,b,c,d$ | $sa, sb, ac, bd$ |
| Stack | $s,b,d,a,c$ | $sb, bd, ba, ac$ |

Both runs reach the same vertices but build different trees. The theorem holds for either choice because the proof never depends on *which* item is removed.

**Running time.** In a graph with $V$ vertices and $E$ edges, at most $2E+1$ items enter the bag. If each bag operation costs $T$, the time on an adjacency list is $O(V + ET)$. Stacks and queues have $T=O(1)$, giving $O(V+E)$.

**Problem-solving application.** *A network has computers $1$–$7$ and cables $12, 23, 45, 67, 56$. How many extra cables are needed to connect everything?*

Loop over all vertices. Whenever one is unmarked, increment a counter and run WFS from it.

- Starting at $1$ marks $\{1,2,3\}$.
- Starting at $4$ marks $\{4,5,6,7\}$, since $4 \to 5 \to 6 \to 7$.

The searches find $k=2$ separate groups, so we need $k-1 = 1$ cable. The total time is still $O(V+E)$ with a stack or queue, because marks persist between searches.

**Your turn:** How would you detect a cycle in an undirected simple graph? *Hint:* if $k$ counts the separate groups, compare $E$ with $V-k$.

---

## Breadth First Search

**Definition.** Breadth-first search (BFS) is a graph traversal that starts at a vertex $s$ and visits vertices in order of increasing distance (number of edges) from $s$: first $s$, then its neighbours, then their unvisited neighbours, and so on. It uses a **queue** (first in, first out) to hold vertices that have been discovered but not yet processed, and a **seen** array to ensure no vertex is enqueued twice.

For a graph with $n$ vertices and $m$ edges stored as adjacency lists:

```python
from collections import deque

def bfs(adj, s):
    n = len(adj)
    seen = [False] * n
    order = []
    seen[s] = True
    q = deque([s])
    while q:
        u = q.popleft()
        order.append(u)
        for v in adj[u]:
            if not seen[v]:
                seen[v] = True   # mark when enqueued, not when dequeued
                q.append(v)
    return order
```

Marking a vertex when it is *enqueued* is essential: it guarantees each vertex enters the queue at most once.

**Worked example.** Let $n=6$ with adjacency lists
$0:[1,2]$, $1:[0,3]$, $2:[0,3,4]$, $3:[1,2,5]$, $4:[2]$, $5:[3]$. Run BFS from $s=0$.

| Step | Dequeue | Newly enqueued | Queue after |
|---|---|---|---|
| 1 | 0 | 1, 2 | [1, 2] |
| 2 | 1 | 3 | [2, 3] |
| 3 | 2 | 4 | [3, 4] |
| 4 | 3 | 5 | [4, 5] |
| 5 | 4 | none | [5] |
| 6 | 5 | none | [] |

Visit order: $0,1,2,3,4,5$. Vertices 1 and 2 are at distance 1, vertices 3 and 4 at distance 2, and vertex 5 at distance 3.

**Running time.** Each vertex is enqueued and dequeued at most once, costing $O(n)$ in total. Each vertex's adjacency list is scanned exactly once, when it is dequeued. The list lengths sum to $2m$ for an undirected graph (or $m$ for a directed one). The total work is therefore
$$O(n) + O\!\left(\sum_{u} \deg(u)\right) = O(n+m).$$
An adjacency matrix would instead force $\Theta(n)$ work per vertex, giving $\Theta(n^2)$. This is why adjacency lists are the natural representation for BFS.

**Problem-solving application: shortest paths.** Because the queue is FIFO, vertices are dequeued in nondecreasing order of distance from $s$. This makes BFS correct for shortest paths in *unweighted* graphs. To exploit this, record a distance and a parent for each vertex:

```python
def bfs_dist(adj, s):
    dist = [-1] * len(adj)
    parent = [None] * len(adj)
    dist[s] = 0
    q = deque([s])
    while q:
        u = q.popleft()
        for v in adj[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1
                parent[v] = u
                q.append(v)
    return dist, parent
```

Here `dist[v] == -1` plays the role of the seen array. In the example, `dist[5] = 3`. Following parents from 5 gives $5 \to 3 \to 1 \to 0$, a shortest path of length 3. (Vertex 3 was first discovered from 1, so that is its parent.)

Other standard uses follow from the same idea:

- **Connectivity:** any vertex with `dist == -1` after the search is unreachable from $s$. Repeating BFS from each unseen vertex counts connected components in $O(n+m)$ total.
- **Bipartite testing:** colour vertices by the parity of `dist`. The graph is bipartite exactly when no edge joins two vertices of the same parity.
- **Grid mazes:** treat each open cell as a vertex and each adjacent open cell as a neighbour. BFS gives the fewest-move route.

**Caution:** with weighted edges, BFS no longer yields shortest paths, because fewer edges does not mean smaller total weight. Use Dijkstra's algorithm in that case.
```
