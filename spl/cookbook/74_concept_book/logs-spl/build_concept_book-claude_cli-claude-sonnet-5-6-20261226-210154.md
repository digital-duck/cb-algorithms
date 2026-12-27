# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3194 in / 1801 out
- **Latency:** 51368ms
- **Timestamp:** 2026-12-26 21:01:54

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

## Interval Scheduling

**Definition.** Given $n$ intervals $[s_i, f_i)$, each with start $s_i$ and finish $f_i > s_i$, the **interval scheduling problem** asks for a largest subset in which no two intervals overlap. Intervals $i$ and $j$ are *compatible* if $f_i \le s_j$ or $f_j \le s_i$.

The greedy algorithm is to sort by finish time, repeatedly select the earliest-finishing interval compatible with those already chosen, and discard the rest. Sorting costs $O(n \log n)$ and the scan costs $O(n)$.

**Theorem.** Some optimal solution contains an interval $g$ with the earliest finish time.

**Proof (exchange argument).** Let $O$ be an optimal solution and $o$ its first-finishing interval. Since $f_g \le f_o$, and every other member of $O$ starts at or after $f_o$, replacing $o$ with $g$ creates no overlap. The new set has size $|O|$, so it is also optimal. $\blacksquare$

After choosing $g$, what remains is the same problem on the intervals with $s_i \ge f_g$. Induction on $n$ therefore proves the algorithm optimal.

**Worked example.** These intervals are already sorted by finish time:

$$[1,4),\ [3,5),\ [0,6),\ [5,7),\ [3,9),\ [6,10),\ [8,11)$$

Select $[1,4)$. Reject $[3,5)$ and $[0,6)$, which start before $4$. Select $[5,7)$. Reject $[3,9)$ and $[6,10)$, which start before $7$. Select $[8,11)$. The maximum is **3**.

**Problem-solving application.** One lecture hall receives these requests:

| Talk | A | B | C | D | E |
|---|---|---|---|---|---|
| Time | 9:00–10:00 | 9:30–10:10 | 10:05–11:00 | 10:15–11:30 | 11:15–12:00 |

Each talk needs 15 minutes of cleanup afterward. How many can be hosted?

*Model:* replace each $f_i$ with $f_i + 15$ minutes. The effective finishes are 10:15, 10:25, 11:15, 11:45 and 12:15.

*Solve:* choose A, so the hall is free at 10:15. B and C start too early. Choose D, so the hall is free at 11:45. E starts too early. The answer is **2** talks, $\{A, D\}$. Without cleanup, the answer would be **3**, $\{A, C, E\}$.

**Check your assumptions.** Other natural greedy rules fail. Choosing the earliest start can pick one all-day interval that blocks many short ones. The finish-time rule also maximizes only the *number* of intervals. If each interval has a different value $w_i$, use dynamic programming instead. With $p(i)$ denoting the last interval compatible with $i$ in finish order:

$$\text{OPT}(i) = \max\{\text{OPT}(i-1),\ w_i + \text{OPT}(p(i))\}, \qquad \text{OPT}(0)=0$$

---

## Optimal Tape Storage

A tape is read sequentially: to reach a file, you must scan past everything stored before it. Suppose $n$ files have lengths $L_i>0$ and access frequencies $f_i>0$, and the head starts at the beginning for each request. If $\pi(k)$ is the file in position $k$, the **optimal tape storage problem** asks for the order $\pi$ that minimizes total access cost:

$$C(\pi)=\sum_{k=1}^{n} f_{\pi(k)}\sum_{j=1}^{k} L_{\pi(j)}$$

**Theorem.** $C(\pi)$ is minimized by storing files in nondecreasing order of $L_i/f_i$. When all frequencies are equal, this means shortest file first.

**Proof (exchange argument).** Let file $a$ sit immediately before file $b$, with total length $P$ ahead of them. Swapping them changes no other file's cost. The cost of the pair before the swap, minus its cost after, is

$$\big[f_a(P+L_a)+f_b(P+L_a+L_b)\big]-\big[f_b(P+L_b)+f_a(P+L_a+L_b)\big]=f_bL_a-f_aL_b$$

If $L_a/f_a > L_b/f_b$, this difference is positive, so swapping strictly lowers the cost. An optimal order therefore has no such adjacent pair. Files with equal ratios can be swapped at no cost, so every ratio-sorted order is optimal. $\qquad\blacksquare$

### Worked example

| File | $L_i$ | $f_i$ | $L_i/f_i$ |
|---|---|---|---|
| A | 5 | 10 | 0.50 |
| B | 3 | 2 | 1.50 |
| C | 10 | 30 | 0.33 |

The rule gives the order C, A, B. The files finish at positions $10, 15, 18$, so

$$C=30(10)+10(15)+2(18)=486$$

Shortest-first (B, A, C) costs $2(3)+10(8)+30(18)=626$. The longest file belongs first here because it is requested so often.

### Problem-solving application

A classmate proposes sorting by frequency alone. To test this, build a case where length and frequency pull in opposite directions: $X$ with $(L,f)=(10,3)$ and $Y$ with $(L,f)=(1,2)$.

- Frequency order $X,Y$: $3(10)+2(11)=52$
- Ratio order $Y,X$: $2(1)+3(11)=35$

One counterexample disproves the proposal.

The algorithm is just a sort, so it runs in $O(n\log n)$ time, compared with checking all $n!$ orders. To compare ratios without floating-point error, test $L_af_b \le L_bf_a$.

The same pattern solves single-machine job scheduling (**Smith's rule**): treat $L_i$ as processing time and $f_i$ as the job's priority weight. When you meet a new ordering problem, compare two adjacent items, cancel the shared terms, and read the sorting key from what remains.

---

## Greedy Exchange Proof Pattern

A **greedy algorithm** builds a solution one choice at a time and never reconsiders. An **exchange argument** proves this is safe by transforming any optimal solution into the greedy one without making it worse.

Let $G=(g_1,\dots,g_k)$ be the greedy solution and $O=(o_1,\dots,o_m)$ an optimal one.

1. **Compare:** find the first index $i$ where $g_i \neq o_i$.
2. **Exchange:** modify $O$ so that it uses $g_i$ there.
3. **Verify:** show the new solution is still feasible and no worse.
4. **Induct:** each exchange extends the agreement with $G$. Repeat, then show that $O$ cannot contain anything useful beyond $G$.

### Worked Example: Interval Scheduling

Select the most non-overlapping intervals from $[0,6), [1,4), [3,5), [5,7), [8,9)$. The greedy rule is to take the compatible interval that **finishes earliest**, giving $G=\{[1,4),[5,7),[8,9)\}$.

**Theorem.** Earliest-finish-first selects a maximum number of intervals.

**Proof.** Order $G$ and $O$ by finish time, and let $i$ be their first difference. Both $g_i$ and $o_i$ are compatible with the earlier shared choices, so the greedy rule gives $f(g_i)\le f(o_i)$, where $f$ denotes finish time. Replacing $o_i$ with $g_i$ therefore cannot collide with $o_{i+1}$, and $|O|$ is unchanged. By induction, some optimal solution begins with all of $G$. It can contain no additional interval, because greedy would have been able to select it. Hence $m=k$. $\blacksquare$

For instance, $O=\{[3,5),[5,7),[8,9)\}$ is also optimal. Swapping $[3,5)$ for $[1,4)$ yields $G$.

### Problem-Solving Application

**Problem.** Jobs have processing times $p_j$ and run one at a time. Which order minimizes the sum of completion times?

**Guess:** shortest job first. Suppose an optimal schedule has adjacent jobs $a,b$ with $p_a>p_b$, starting at time $t$. Swapping them leaves all other completion times unchanged. The pair's total changes from $2t+2p_a+p_b$ to $2t+2p_b+p_a$, a difference of $p_b-p_a<0$. This contradicts optimality, so every optimal schedule is sorted by processing time.

**Check your greedy rule first.** With coins $\{1,3,4\}$ and target $6$, taking the largest coin gives $4+1+1$ (three coins), but $3+3$ uses two. No exchange can turn $3+3$ into a solution containing $4$ without adding coins. A small counterexample like this shows that the rule is wrong, so try to find one before attempting a proof.
```
