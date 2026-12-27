# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1044 in / 609 out
- **Latency:** 16499ms
- **Timestamp:** 2026-12-26 21:00:55

## Output

```output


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
```
