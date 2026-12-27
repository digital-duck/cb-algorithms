# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1038 in / 646 out
- **Latency:** 21285ms
- **Timestamp:** 2026-12-26 21:08:20

## Output

```output


---

## Depth First Search

Depth-first search (DFS) is a graph traversal algorithm that explores as deeply as possible along one branch before backtracking to try another. Starting from a source vertex $v$, DFS visits an unvisited neighbor, marks it, and recursively repeats the process from that neighbor. When a vertex has no unvisited neighbors left, the algorithm backtracks to the most recent vertex with unexplored options — a pattern naturally implemented with a stack (explicit or via recursion's call stack).

Formally, for a graph $G = (V, E)$, DFS maintains a set $\text{visited} \subseteq V$ and a recursive procedure:

$$
\text{DFS}(v):\quad \text{visited} \leftarrow \text{visited} \cup \{v\}; \quad \text{for each } u \in \text{adj}(v): \text{ if } u \notin \text{visited}, \text{ call DFS}(u)
$$

Each vertex is visited exactly once and each edge examined at most twice (once from each endpoint in an undirected graph), giving a time complexity of $O(|V| + |E|)$ — linear in the size of the graph. This efficiency, combined with the order in which vertices are discovered and finished, makes DFS a building block for many other algorithms: detecting cycles, finding connected components, computing topological orderings of directed acyclic graphs, and identifying strongly connected components (Tarjan's and Kosaraju's algorithms).

**Worked example.** Consider a graph with edges $A\!-\!B$, $A\!-\!C$, $B\!-\!D$, $C\!-\!D$. Starting DFS at $A$: visit $A$, mark it, move to neighbor $B$; visit $B$, mark it, move to neighbor $D$; visit $D$, mark it, move to neighbor $C$; visit $C$, mark it — no unvisited neighbors remain, so backtrack all the way to $A$, which also has no unvisited neighbors left. The visitation order is $A, B, D, C$, and the recursive call stack at the deepest point holds $A \to B \to D \to C$, four nested frames.

**Problem-solving application.** DFS answers reachability and structural questions efficiently: "Is there a path from $A$ to $C$?" reduces to checking whether $C$ becomes marked. To detect a cycle in an undirected graph, track each vertex's parent in the recursion; if DFS reaches an already-visited vertex that is not the current parent, a cycle exists. For maze-solving or puzzle search spaces, DFS is preferred over breadth-first search when memory is constrained, since it only needs to store the current path, not every frontier vertex.

```mermaid
flowchart TD
    A[Visit node] --> B[Mark visited]
    B --> C[Push unvisited neighbors]
    C --> D{Unvisited neighbor exists?}
    D -->|Yes| E[Recurse into neighbor]
    E --> A
    D -->|No| F[Backtrack to caller]
```
*The DFS control flow: each recursive call corresponds to a nested frame on the call stack, unwound only once a vertex's neighbors are exhausted.*

---

## Preorder Postorder

When depth-first search (DFS) explores a graph, it does more than mark vertices as visited — it can also record *when* each vertex enters and leaves the recursion. Imagine a clock that ticks once every time DFS pushes a vertex onto the call stack and once every time it pops a vertex off. The tick recorded on the push is the vertex's **preorder number** (also called discovery time), and the tick recorded on the pop is its **postorder number** (finish time). Every vertex $v$ therefore gets an interval $[\text{pre}(v), \text{post}(v)]$ describing exactly when it was "open" during the search.

These numbers are not arbitrary bookkeeping — they encode the entire nesting structure of the recursion. If $u$ is an ancestor of $v$ in the DFS tree, then $u$'s interval strictly contains $v$'s: $\text{pre}(u) < \text{pre}(v) < \text{post}(v) < \text{post}(u)$. If neither vertex is an ancestor of the other, their intervals are disjoint. This is the **parenthesis theorem**: DFS intervals behave exactly like a well-formed sequence of matched parentheses, where "(" is a preorder tick and ")" is a postorder tick.

**Worked example.** Run DFS from vertex $A$ on a graph with edges $A\!\to\!B$, $A\!\to\!C$, $B\!\to\!D$. Starting the clock at 1: push $A$ (pre=1), push $B$ (pre=2), push $D$ (pre=3), $D$ has no unvisited neighbors so pop $D$ (post=4), pop $B$ (post=5), push $C$ (pre=6), pop $C$ (post=7), pop $A$ (post=8). Notice $A=[1,8]$ contains $B=[2,5]$, which contains $D=[3,4]$, while $C=[6,7]$ sits entirely after $B$'s interval closes — consistent with $C$ not being a descendant of $B$.

**Problem-solving application.** Pre/post numbers let you answer ancestor queries in $O(1)$ time without walking the tree: $u$ is an ancestor of $v$ if and only if $\text{pre}(u) \le \text{pre}(v)$ and $\text{post}(v) \le \text{post}(u)$. They also classify every edge in one pass: a *back edge* (the signature of a cycle in a directed graph) is exactly an edge $(u,v)$ where $v$ is still open (pre started, post not yet reached) when $u$ examines it. This is precisely how cycle detection and topological-sort validity checks are implemented in $O(V+E)$ time.

```mermaid
graph TD
    A["A: pre=1"] --> B["B: pre=2"]
    A --> C["C: pre=6, post=7"]
    B --> D["D: pre=3, post=4"]
    B2["B: post=5"]
    A2["A: post=8"]
```

*DFS tree annotated with preorder (push) and postorder (pop) clock values; nested intervals reveal the ancestor-descendant structure.*

---

## Vertex States

**Definition.** $\text{DFSAll}$ runs depth-first search until every vertex has been visited. It keeps a counter, $\text{clock}$, starting at $0$. The clock advances by one and stamps $v.\text{pre}$ when $\text{DFS}(v)$ begins, then advances again and stamps $v.\text{post}$ when that call ends. Comparing the current clock with these times gives each vertex exactly one of three states:

| State | Condition | Meaning |
|---|---|---|
| **New** | $\text{clock} < v.\text{pre}$ | $\text{DFS}(v)$ has not started |
| **Active** | $v.\text{pre} \le \text{clock} < v.\text{post}$ | $\text{DFS}(v)$ is on the recursion stack |
| **Finished** | $v.\text{post} \le \text{clock}$ | $\text{DFS}(v)$ has returned |

A vertex can only move from new to active to finished. The active vertices always form a directed path in $G$, matching the recursion stack.

**Worked example.** Take edges $A\to B$, $B\to C$, $C\to A$, $A\to D$, $D\to C$. Start at $A$ and explore neighbors alphabetically.

| Vertex | $A$ | $B$ | $C$ | $D$ |
|---|---|---|---|---|
| $[\text{pre}, \text{post}]$ | $[1,8]$ | $[2,5]$ | $[3,4]$ | $[6,7]$ |

At $\text{clock}=4$, $C$ is finished, $A$ and $B$ are active, and $D$ is new.

**Key result (cycle test).** A directed graph has a cycle if and only if some edge $u\to v$ satisfies $u.\text{post} < v.\text{post}$.

*Proof.* Suppose such an edge exists, and consider the moment $\text{DFS}(u)$ begins.

- If $v$ were new, $v$ would be visited before $\text{DFS}(u)$ returned, giving $v.\text{post} < u.\text{post}$.
- If $v$ were finished, then $v.\text{post} < u.\text{pre} < u.\text{post}$.

Both contradict our assumption, so $v$ is active. Therefore a path runs from $v$ to $u$, and the edge $u\to v$ closes a cycle.

Conversely, if every edge had $u.\text{post} > v.\text{post}$, post times would strictly decrease around any cycle, which is impossible. $\qquad\blacksquare$

**Problem-solving application.** *Does the example graph contain a cycle? Which edge reveals it?*

Check $u.\text{post} < v.\text{post}$ for each edge:

- $A\to B$: $8<5$, no.
- $B\to C$: $5<4$, no.
- $C\to A$: $4<8$, **yes**.
- $A\to D$: $8<7$, no.
- $D\to C$: $7<4$, no.

Edge $C\to A$ points to a vertex that was active when $C$ was explored, so it is a **back edge**. The stack then held $A, B, C$, giving the cycle $A\to B\to C\to A$.

Notice that $D\to C$ also reaches an already visited vertex, but $C$ was finished, so this edge signals no cycle. A simple "visited" flag cannot make this distinction. The test takes $O(V+E)$ time: one DFSAll plus one pass over the edges.
```
