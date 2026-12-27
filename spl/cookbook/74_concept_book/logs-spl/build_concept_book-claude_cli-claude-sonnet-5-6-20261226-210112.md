# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3155 in / 1819 out
- **Latency:** 41684ms
- **Timestamp:** 2026-12-26 21:01:12

## Output

```output


---

## Exchange Argument

**Definition.** An **exchange argument** proves that a greedy algorithm is optimal. Take any optimal solution $O$ and compare it with the greedy solution $G$. If they differ, swap part of $O$ for part of $G$ so that the result (1) is still feasible, (2) is no worse than $O$, and (3) agrees with $G$ in more places. Since only finitely many disagreements exist, repeating the swap turns $O$ into $G$ without loss of quality, so $G$ is optimal.

**Worked example: minimizing lateness.** Jobs run one at a time on a single machine starting at time $0$. Job $i$ takes $t_i$ time and has deadline $d_i$. If it finishes at $f_i$, its lateness is $\ell_i = \max(0, f_i - d_i)$. We want to minimize $L = \max_i \ell_i$. The greedy rule is **Earliest Deadline First** (EDF): schedule jobs in increasing order of $d_i$.

**Theorem.** EDF minimizes $L$.

**Proof.** Some optimal schedule $O$ has no idle time, because removing gaps never increases lateness. An *inversion* is a pair where job $i$ runs before job $j$ although $d_i > d_j$. If $O$ has any inversion, it has an *adjacent* one.

Swap that adjacent pair. Other jobs keep their finish times. Job $j$ now finishes earlier, so its lateness cannot increase. Job $i$ now finishes at $f_j$, the old finish time of $j$. Its new lateness is

$$\max(0, f_j - d_i) \le \max(0, f_j - d_j) = \ell_j,$$

since $d_i > d_j$. So $L$ does not increase, and the swap removes exactly one inversion. At most $\binom{n}{2}$ swaps give an optimal schedule with no inversions. Such schedules differ from EDF only in the order of equal-deadline jobs, which does not change $L$. $\blacksquare$

```mermaid
flowchart LR
    A["Optimal schedule O"] --> B{"Adjacent inversion?"}
    B -- Yes --> C["Swap the pair: L does not increase"]
    C --> D["One fewer inversion"]
    D --> E{"Any inversions left?"}
    E -- Yes --> C
    E -- No --> F["Matches greedy: greedy is optimal"]
    B -- No --> F
```
*The exchange process repeatedly removes inversions until the optimal schedule matches the greedy one.*

**Problem-solving application.** Now minimize the *sum* of completion times $\sum_i f_i$. Guess the greedy rule: shortest job first. To test it, suppose adjacent jobs $a, b$ run in that order with $t_a > t_b$, starting at time $s$. Only their two completion times can change:

- Before: $(s + t_a) + (s + t_a + t_b)$
- After: $(s + t_b) + (s + t_b + t_a)$

The difference, before minus after, is $t_a - t_b > 0$. Every such swap strictly improves the schedule, so an optimal schedule must be sorted by $t_i$.

**Strategy.** Define the greedy order, pick an adjacent violation, and compute only what the swap changes. If you find a swap that makes things worse, you may have found a counterexample to the greedy rule.

---

## Greedy Algorithm

**Definition.** A *greedy algorithm* builds a solution one choice at a time. At each step it takes the option that looks best now, according to a fixed rule, and never reverses it. It does not first solve subproblems to compare the consequences. This makes greedy methods fast, but a locally best choice need not lead to a globally best solution, so each rule requires proof.

**Worked example: activity selection.** One room is available. Each activity occupies an interval $[s_i, f_i)$, and we want the largest set of non-overlapping activities:

$$[1,4),\ [3,5),\ [0,6),\ [5,7),\ [3,9),\ [8,11)$$

**Rule:** sort by finish time, then accept each activity whose start is at least the finish of the last one accepted.

| Activity | Last finish | Decision |
|---|---|---|
| $[1,4)$ | none | accept |
| $[3,5)$ | 4 | reject |
| $[0,6)$ | 4 | reject |
| $[5,7)$ | 4 | accept |
| $[3,9)$ | 7 | reject |
| $[8,11)$ | 7 | accept |

The result has 3 activities. Sorting costs $O(n \log n)$ and the scan costs $O(n)$, for $O(n \log n)$ total.

**Theorem.** The earliest-finish rule yields a maximum-size set.

**Proof (exchange argument).** Let the greedy choices be $g_1, \dots, g_k$ and an optimal schedule be $o_1, \dots, o_m$, both ordered by finish time. We claim $f(g_i) \le f(o_i)$ for all $i \le k$. It holds for $i=1$, since $g_1$ finishes earliest. If it holds for $i-1$, then $o_i$ starts after $g_{i-1}$ finishes, so $o_i$ was available to greedy, which therefore chose something finishing no later. If $m > k$, then $o_{k+1}$ would still be available after $g_k$, contradicting the fact that greedy stopped. Hence $k = m$. $\blacksquare$

**Problem-solving application.** Make 6 cents using coins $\{1, 3, 4\}$ with as few coins as possible. The rule "take the largest coin that fits" gives $4+1+1$ (3 coins), but $3+3$ uses only 2. The rule fails for this coin system.

When you meet a new optimization problem:

1. **Propose** a selection rule.
2. **Attack** it with small counterexamples. For activity selection, "shortest first" fails on $[0,5), [4,7), [6,11)$: it picks only the middle activity instead of the other two.
3. **Prove** a surviving rule, typically by showing that greedy "stays ahead" (as above) or that an optimal solution can be exchanged into the greedy one without getting worse.

If no rule survives, consider dynamic programming, which compares subproblem solutions before committing.

---

## Prefix Free Code

**Definition.** A **prefix-free code** assigns a binary string (*codeword*) to each character so that no codeword is a prefix of another. In a binary tree, read a left edge as $0$ and a right edge as $1$. Each codeword is then a root-to-node path, and the prefix-free condition says that characters sit only at **leaves**. This guarantees that any encoded message can be decoded in only one way, from left to right, with no separators.

**Worked example.** Take the code $A=0$, $B=10$, $C=110$, $D=111$ and decode $0101100111$. Start at the root, follow one edge per bit, output a character on reaching a leaf, and return to the root:

$$0\,|\,10\,|\,110\,|\,0\,|\,111 \;\rightarrow\; ABCAD$$

By contrast, the code $A=0$, $B=01$, $C=1$ is not prefix-free: the string $01$ could mean $B$ or $AC$.

**Theorem (Kraft inequality).** A binary prefix-free code with codeword lengths $\ell_1,\dots,\ell_n$ exists if and only if

$$\sum_{i=1}^{n} 2^{-\ell_i} \le 1.$$

*Proof of necessity.* Let $L=\max_i \ell_i$ and extend the tree to depth $L$. A codeword of length $\ell_i$ has $2^{L-\ell_i}$ descendants at that depth. Prefix-freeness makes these sets disjoint, so $\sum_i 2^{L-\ell_i}\le 2^L$. Divide by $2^L$. (For sufficiency, assign codewords in order of increasing length, each time taking the leftmost unblocked node.) $\square$

**Problem-solving application.**

*Problem 1: Can four characters have codeword lengths $1,2,2,3$?*
The Kraft sum is $\tfrac12+\tfrac14+\tfrac14+\tfrac18=\tfrac98>1$, so no such code exists.

*Problem 2: A file uses $A,B,C,D$ with frequencies $0.5, 0.25, 0.125, 0.125$. How much does the code from the worked example save?*
Its expected length is

$$\sum_i p_i\ell_i = 0.5(1)+0.25(2)+0.125(3)+0.125(3)=1.75 \text{ bits per character.}$$

A fixed-length code needs $2$ bits per character, so the saving is $12.5\%$.

The strategy is to give frequent characters short codewords and rare characters long ones. **Huffman's algorithm** does this optimally by repeatedly merging the two least frequent nodes into a subtree. Here it merges $C$ with $D$, then that subtree with $B$, then the result with $A$, producing exactly the lengths $1,2,3,3$.

---

## Huffman Coding

**Definition.** Given symbols with frequencies $f_i$, **Huffman coding** builds a binary prefix-free code (no codeword is a prefix of another) that minimizes the total encoded length

$$B = \sum_i f_i \, d_i,$$

where $d_i$ is the codeword length of symbol $i$, equal to its depth in a binary tree. The greedy rule is to remove the two lowest-frequency nodes, merge them into a parent whose frequency is their sum, and repeat until one tree remains. With a min-heap, $n$ symbols take $O(n \log n)$ time.

**Worked example.** A 100-character message has frequencies A:45, B:13, C:12, D:16, E:9, F:5.

| Step | Merge | New frequency |
|---|---|---|
| 1 | F (5) + E (9) | 14 |
| 2 | C (12) + B (13) | 25 |
| 3 | {FE} (14) + D (16) | 30 |
| 4 | {CB} (25) + {FED} (30) | 55 |
| 5 | A (45) + {CBFED} (55) | 100 |

Label each left branch 0 and each right branch 1, placing the first-listed node on the left:

A = `0`, C = `100`, B = `101`, F = `1100`, E = `1101`, D = `111`

The total is $B = 224$ bits. As a check, the merged frequencies sum to the same value: $14+25+30+55+100 = 224$.

**Why greedy works.**

*Theorem:* Huffman's algorithm produces an optimal prefix-free code.

*Proof sketch:* Let $x, y$ be the two rarest symbols. In an optimal tree, exchange them with two sibling leaves at maximum depth. Moving rarer symbols deeper cannot increase $B$, so some optimal tree has $x, y$ as siblings. Replacing them with one symbol $z$, where $f_z = f_x + f_y$, gives

$$B(T) = B(T') + f_x + f_y.$$

The added term is fixed, so an optimal $T'$ yields an optimal $T$. Induction on $n$ completes the proof. $\blacksquare$

**Problem-solving application.**

*Problem:* How much space does this code save over a fixed-length code, and what does `11000101` decode to?

*Compression:* Six symbols require $\lceil \log_2 6 \rceil = 3$ bits each, or 300 bits in total. Huffman coding saves $76/300 \approx 25.3\%$, excluding the cost of storing the code table.

*Decoding:* Read bits from the root until reaching a leaf, then restart. The string splits as `1100 | 0 | 101`, giving **FAB**. The prefix-free property makes this split unambiguous without separators.

**Try it:** If all six frequencies were equal, would every codeword have length 3? Run the merges to see why two symbols can receive 2-bit codes.
```
