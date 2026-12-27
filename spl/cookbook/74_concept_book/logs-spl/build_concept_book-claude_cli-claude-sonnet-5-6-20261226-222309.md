# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3132 in / 1160 out
- **Latency:** 59984ms
- **Timestamp:** 2026-12-26 22:23:09

## Output

```output


---

## 判定问题

**定义。** 判定问题(decision problem)是输出只有一个布尔值("是"或"否")的计算问题。形式上,设 $\Sigma$ 为有限字母表,判定问题等价于一个**语言** $L \subseteq \Sigma^*$,其任务是:给定输入串 $x$,判断是否有 $x \in L$。算法 $A$ **判定** $L$,当且仅当对每个输入 $x$,$A$ 都会停机,并且

$$A(x)=\begin{cases}\text{是}, & x\in L\\ \text{否}, & x\notin L\end{cases}$$

判定问题之所以重要,是因为许多优化或搜索问题都可以改写成它的形式,复杂性理论(P、NP 等类)也正是以它为基础建立的。

**例题。** 考虑问题 PRIME:输入正整数 $n\ge 2$,问 $n$ 是否为素数?

- 输入 $n=91$。试除 $d=2,3,5$ 均不能整除;$d=7$ 时 $91=7\times 13$,故输出"否"。
- 输入 $n=97$。只需试除 $d\le\lfloor\sqrt{97}\rfloor=9$,即 $2,3,5,7$,均不整除,故输出"是"。

试除法只需检查到 $\sqrt n$,所以它做了 $O(\sqrt n)$ 次除法。注意,输入长度是 $\log_2 n$ 位,因此以输入长度衡量,这是**指数**时间。2002 年的 AKS 算法才证明了 PRIME $\in \mathrm{P}$。

**问题求解应用:把优化问题化为判定问题。** 最短路问题是"求 $s$ 到 $t$ 的最短路径长度",这是一个函数问题。把它改写为判定形式:

> 给定图 $G$、顶点 $s,t$ 和整数 $k$,是否存在长度 $\le k$ 的 $s$–$t$ 路径?

假设有一个判定该问题的算法。由于最短路长度是介于 $0$ 与 $W$(各边权之和)之间的整数,我们可以对 $k$ 做二分查找,仅调用该算法 $O(\log W)$ 次,就能求出最短路长度。因此,优化版本的难度至多比判定版本多一个多项式因子。这正是复杂性理论只研究判定问题却不损失一般性的原因。

**判定的三种结果。** 
1. **可判定且高效**:如 PRIME、图的连通性,属于 P。
2. **可验证但未知是否高效**:如子集和问题,给定"证书"(一个子集)可在多项式时间内验证,属于 NP。
3. **不可判定**:如停机问题,不存在对所有输入都能停机并给出正确答案的算法。

```mermaid
flowchart LR
    A["优化问题: 求最短路长度"] --> B["转化为判定问题: 是否存在长度≤k的路径?"]
    B --> C["对k二分查找"]
    C --> D["O(log W)次调用"]
    D --> E["得到最优值"]
```
*图:利用判定问题的二分查找求解优化问题。*

**小结。** 判定问题把计算抽象为"是/否"的语言成员判断。它既是复杂性分类的基本单位,也是通过二分等手段求解更一般问题的构件。

---

## 多项式时间

**定义。** 设算法在输入规模为 $n$ 时的最坏情况运行时间为 $T(n)$。若存在常数 $c>0$ 与 $n_0$、$k$,使得对所有 $n\ge n_0$ 有
$$T(n)\le k\,n^{c},$$
即 $T(n)=O(n^c)$,则称该算法是**多项式时间**算法。所有可在多项式时间内求解的判定问题构成复杂度类 $\mathrm{P}$。在理论计算机科学中,多项式时间被视为"高效"的最低要求。

这一约定的合理性来自两点:第一,多项式对加法、乘法和复合封闭。若一个 $O(n^2)$ 的子程序被调用 $O(n^3)$ 次,总时间仍是多项式 $O(n^5)$,因此高效算法可以模块化组合。第二,它与具体计算模型基本无关,在图灵机、RAM 模型之间切换,只会改变指数 $c$,不会改变"是否多项式"这一性质。

**与指数时间的对比。** 设 $T_1(n)=n^3$,$T_2(n)=2^n$。若每秒执行 $10^9$ 步:

| $n$ | $n^3$ 所需时间 | $2^n$ 所需时间 |
|---|---|---|
| 20 | $8\times10^{-6}$ 秒 | 约 $10^{-3}$ 秒 |
| 60 | $2.2\times10^{-4}$ 秒 | 约 36 年 |
| 100 | $10^{-3}$ 秒 | 约 $4\times10^{13}$ 年 |

当 $n$ 增大时,指数算法很快变得不可行,而多项式算法依然可用。

**例题 1:判断时间复杂度。** 下列代码的运行时间是多项式的吗?

```python
def count_pairs(a):
    n, c = len(a), 0
    for i in range(n):
        for j in range(i + 1, n):
            if a[i] + a[j] == 0:
                c += 1
    return c
```

内层循环总次数为 $\sum_{i=0}^{n-1}(n-1-i)=\dfrac{n(n-1)}{2}$,所以 $T(n)=O(n^2)$,是多项式时间。

**例题 2:易错点——输入规模。** 判断整数 $N$ 是否为素数的试除法需要约 $\sqrt N$ 次除法。这是否是多项式时间?关键在于输入规模是**位数** $n=\lceil\log_2 N\rceil$,而不是 $N$ 本身。于是
$$\sqrt N = 2^{n/2},$$
这是关于输入规模的**指数**时间,不是多项式时间。(AKS 算法才给出了真正的多项式时间素性判定。)

**问题求解应用。** 面对一个新问题时,可以这样判断:

1. 明确输入规模 $n$(位数、顶点数、元素个数)。
2. 数出循环嵌套的层数或递归的总调用次数,写出 $T(n)$。
3. 若 $T(n)=O(n^c)$,$c$ 为常数,则为多项式;若含 $2^n$、$n!$ 等项,则不是。

例如,最短路径(Dijkstra,$O(n^2)$)属于多项式时间;而旅行商问题的暴力枚举需检查 $(n-1)!$ 条路线,远超任何多项式。

**注意。** 多项式时间只是理论上的"高效"。$O(n^{100})$ 在实践中同样不可用,而某些指数算法(如单纯形法)在实际中表现良好。但在大多数自然问题中,一旦找到多项式算法,其指数 $c$ 通常很小,因此这一标准仍然极为有用。

---

## Exp Class

**定义。** $\mathrm{EXP}$（也记作 $\mathrm{EXPTIME}$）是确定性图灵机能在指数时间内解决的全部判定问题：

$$\mathrm{EXP}=\bigcup_{c\ge 1}\mathrm{DTIME}\!\left(2^{n^c}\right)$$

其中 $n$ 是**输入的编码长度**，$c$ 是与输入无关的常数。指数上允许任意多项式，因此 $2^{n}$、$2^{n^3}$、$n!$ 都在此范围内，而 $2^{2^n}$ 不在。

它与其他复杂度类的关系是

$$\mathrm{P}\subseteq\mathrm{NP}\subseteq\mathrm{PSPACE}\subseteq\mathrm{EXP}$$

**例题：证明 $\mathrm{SAT}\in\mathrm{EXP}$。** 设公式长度为 $n$，含 $k\le n$ 个变量。

1. 枚举全部 $2^k$ 种真值赋值。
2. 每种赋值用多项式时间 $O(n^d)$ 求值。
3. 任一赋值使公式为真就接受，否则拒绝。

总时间为 $O(2^n\cdot n^d)=O(2^{n^2})$，故 $\mathrm{SAT}\in\mathrm{EXP}$。同样的“穷举加验证”方法可以证明 $\mathrm{NP}\subseteq\mathrm{EXP}$。注意，这只给出上界，并不说明 SAT 一定需要指数时间。

**定理：$\mathrm{P}\ne\mathrm{EXP}$。**

*证明：* 时间层次定理指出，对时间可构造函数 $f,g$，若 $f(n)\log f(n)=o(g(n))$，则 $\mathrm{DTIME}(f)\subsetneq\mathrm{DTIME}(g)$。取 $f=2^n$、$g=2^{2n}$，得

$$\mathrm{P}\subseteq\mathrm{DTIME}(2^n)\subsetneq\mathrm{DTIME}(2^{2n})\subseteq\mathrm{EXP}\qquad\blacksquare$$

因此上面的包含链中至少有一个是真包含，但目前还不知道是哪一个。

**解题应用：注意数字的编码长度。** 问题：给定图灵机 $M$、输入 $x$ 和二进制整数 $t$，$M$ 能否在 $t$ 步内停机？

- **输入长度：** $n\approx|M|+|x|+\log_2 t$。
- **算法：** 直接模拟至多 $t$ 步。
- **分析：** $t$ 最大可达约 $2^n$，每步模拟的开销至多为 $2^{O(n)}$ 量级，总时间仍为 $2^{O(n)}$，所以该问题属于 $\mathrm{EXP}$。

“模拟 $t$ 步”看似是线性算法，但相对于输入长度却是指数级的。事实上，该问题是 $\mathrm{EXP}$ **完全**的：它属于 $\mathrm{EXP}$，且 $\mathrm{EXP}$ 中每个问题都能在多项式时间内归约到它。由 $\mathrm{P}\ne\mathrm{EXP}$ 可知，它**不存在**多项式时间算法。

**解题要诀：** 先确定输入长度 $n$，再把运行时间写成 $n$ 的函数；若能以 $2^{n^c}$ 为上界，该问题就在 $\mathrm{EXP}$ 中。

---

## NP 类

**定义。** 类 $\mathbf{NP}$ 是这样一类判定问题:若某个实例的答案为"是",则存在一个简短的**证书**(certificate,即"证明"),可以在多项式时间内被验证。形式上,语言 $L \in \mathbf{NP}$ 当且仅当存在多项式时间的验证算法 $V$ 和多项式 $p$,使得

$$x \in L \iff \exists\, w,\ |w| \le p(|x|),\ V(x, w) = 1,$$

且 $V$ 的运行时间为 $|x|$ 的多项式。注意:$\mathbf{NP}$ 的含义是"非确定性多项式时间"(Nondeterministic Polynomial time),**不是**"非多项式"。

关键区别在于:**验证**一个答案,与**找到**一个答案,难度可能相差很大。

**例题:子集和问题。** 给定整数集合 $S = \{3, 34, 4, 12, 5, 2\}$ 和目标值 $t = 9$,问是否存在子集,其元素之和恰为 $t$?

- 证书:子集 $\{4, 5\}$。
- 验证:检查 $4, 5 \in S$,且 $4 + 5 = 9$。这只需 $O(n)$ 步。

若要*找到*这个子集,朴素方法需检查 $2^n$ 个子集,时间为指数级。但只要有人给出证书,验证就是快速的。因此子集和问题属于 $\mathbf{NP}$。

**问题求解应用:判断一个问题是否属于 NP。** 按以下步骤操作:

1. 确定"是"实例的证书是什么(如一个子集、一条路径、一组赋值)。
2. 证明证书长度为输入规模的多项式。
3. 给出多项式时间的验证算法。

*练习:证明哈密顿回路问题属于 $\mathbf{NP}$。*
证书是顶点的一个排列 $v_1, \dots, v_n$。验证:(a) 每个顶点恰好出现一次,用时 $O(n)$ 或 $O(n^2)$;(b) 每对相邻顶点 $v_i, v_{i+1}$ 以及 $v_n, v_1$ 之间都有边,用时 $O(n)$ 次邻接查询。总时间为多项式,故属于 $\mathbf{NP}$。

**与其他类的关系。** 任何 $\mathbf{P}$ 中的问题都属于 $\mathbf{NP}$:验证者可以忽略证书,直接自己求解。所以

$$\mathbf{P} \subseteq \mathbf{NP}.$$

$\mathbf{P} = \mathbf{NP}$ 是否成立,是计算机科学中最著名的未解问题之一(克莱数学研究所千禧年大奖难题)。多数研究者相信 $\mathbf{P} \ne \mathbf{NP}$,但至今无人能够证明。

```mermaid
graph TD
    A[所有判定问题] --> B[NP:是实例有多项式时间可验证的证书]
    B --> C[P:多项式时间可求解]
    B --> D[NP 完全:NP 中最难的问题]
    D --> E[子集和]
    D --> F[布尔可满足性 SAT]
    C --> G[排序、最短路径]
```
*图:P、NP 与 NP 完全问题的包含关系示意。P 是 NP 的子集,NP 完全问题是 NP 中最难的一批问题。*

**小结。** $\mathbf{NP}$ 刻画的是"答案易于检验"的问题。判断某问题是否属于 $\mathbf{NP}$,核心就是设计证书与多项式时间验证器。

---

## Pspace

**定义。** $\mathrm{PSPACE}$ 是确定性图灵机使用多项式空间即可判定的全部判定问题的集合：

$$\mathrm{PSPACE}=\bigcup_{k\ge 1}\mathrm{DSPACE}(n^k)$$

其中 $n$ 为输入长度。它只限制内存，不限制时间。关键在于**空间可以重复使用，时间不能**。已知包含关系为

$$\mathrm{P}\subseteq\mathrm{NP}\subseteq\mathrm{PSPACE}\subseteq\mathrm{EXPTIME}$$

且 $\mathrm{P}\neq\mathrm{EXPTIME}$，所以这三个包含中至少有一个是严格的，但目前不知道是哪一个。

**萨维奇定理（Savitch）。** $\mathrm{PSPACE}=\mathrm{NPSPACE}$。
*证明思路：* 设非确定性机器使用 $s(n)\ge\log n$ 空间，则其格局至多有 $2^{O(s(n))}$ 个。要判断格局 $a$ 能否在 $t$ 步内到达 $b$，可枚举中点 $m$，递归检查 $a\to m$ 和 $m\to b$（各 $\lceil t/2\rceil$ 步），且两次检查共用同一块内存。递归深度为 $O(s(n))$，每层存储 $O(s(n))$，总空间为 $O(s(n)^2)$。多项式的平方仍是多项式。$\qquad\blacksquare$

**例题。** 判断量化布尔公式的真假：

$$\forall x\,\exists y\;\big[(x\lor y)\land(\lnot x\lor\lnot y)\big]$$

递归地尝试每个变量的取值：

- $x=0$：取 $y=1$，公式为真。
- $x=1$：取 $y=0$，公式为真。

两个分支都成功，故原式为**真**。

一般地，设有 $n$ 个变量，公式长度为 $L$。算法需尝试多达 $2^n$ 组赋值，但任一时刻只保存当前这一条递归路径，空间仅为 $O(n+L)$。该问题称为 TQBF，它是 $\mathrm{PSPACE}$ **完全**的：它属于 $\mathrm{PSPACE}$，且 $\mathrm{PSPACE}$ 中每个问题都可在多项式时间内归约到它。

**解题应用。** 问题：在 $n\times n$ 棋盘上，双方轮流落子且棋子不移除，先连成 $k$ 子者胜。证明“先手是否有必胜策略”属于 $\mathrm{PSPACE}$。

1. **建立递归**：当前玩家能获胜，当且仅当**存在**某一步，使得对手**无法**获胜。已分出胜负或棋盘下满时直接判定。
2. **估计深度**：每步占一格，深度至多 $n^2$。
3. **估计每层内存**：只需记录当前尝试的落子位置，需 $O(\log n)$ 位；返回时撤销该步即可。
4. **合计**：棋盘占 $O(n^2)$，递归栈占 $O(n^2\log n)$，均为多项式。故该问题属于 $\mathrm{PSPACE}$。$\qquad\blacksquare$

**常用技巧：** 深度为多项式的博弈树，用深度优先搜索即可在多项式空间内求解。若棋子可以移动、对局可能长达指数步，这一论证便不再适用。

---

## Complexity Class Hierarchy

**定义** 记指数塔 $\exp_0(m)=m$，$\exp_{k}(m)=2^{\exp_{k-1}(m)}$。对 $k\ge 1$，定义

$$k\text{-EXP}=\bigcup_{c}\mathrm{DTIME}\big(\exp_k(n^c)\big),\qquad \mathrm{ELEMENTARY}=\bigcup_{k}k\text{-EXP}$$

$k\text{-NEXP}$ 与 $k\text{-EXPSPACE}$ 分别用非确定性时间和确定性空间类似定义。这些类构成包含链：

$$\mathrm{P}\subseteq\mathrm{NP}\subseteq\mathrm{PSPACE}\subseteq\mathrm{EXP}\subseteq\mathrm{NEXP}\subseteq\mathrm{EXPSPACE}\subseteq 2\text{-EXP}\subseteq\cdots\subseteq\mathrm{ELEMENTARY}$$

链中的包含主要来自两个事实（$t(n)\ge n$ 且可构造）：

$$\mathrm{NTIME}(t)\subseteq\mathrm{DSPACE}(t)\subseteq\mathrm{DTIME}\big(2^{O(t)}\big)$$

**层级定理** 若 $f,g$ 时间可构造，且 $f(n)\log f(n)=o(g(n))$，则 $\mathrm{DTIME}(f)\subsetneq\mathrm{DTIME}(g)$。空间与非确定性时间也有类似定理。由此可知 $\mathrm{P}\subsetneq\mathrm{EXP}\subsetneq 2\text{-EXP}$，$\mathrm{NP}\subsetneq\mathrm{NEXP}$，$\mathrm{PSPACE}\subsetneq\mathrm{EXPSPACE}$。但许多相邻的包含是否严格，至今未知。

**例题** 证明 $\mathrm{EXP}\subsetneq 2\text{-EXP}$。

对任意常数 $c$，当 $n$ 充分大时 $n^c\le 2^{n/2}$，故 $\mathrm{EXP}\subseteq\mathrm{DTIME}(2^{2^{n/2}})$。令 $f=2^{2^{n/2}}$，$g=2^{2^{n}}$，则 $f\log f=2^{2^{n/2}}\cdot 2^{n/2}=o(g)$。由层级定理：

$$\mathrm{EXP}\subseteq\mathrm{DTIME}(f)\subsetneq\mathrm{DTIME}(g)\subseteq 2\text{-EXP}\qquad\blacksquare$$

注意：仅仅对每个 $c$ 分别证明严格包含是不够的，必须找到一个能同时容纳整个 $\mathrm{EXP}$ 的中间界。

**解题应用** 某验证算法是非确定性的，使用 $O(2^n)$ 空间。它最紧可归入哪个类？确定性时间上界是什么？

1. 由 Savitch 定理，$\mathrm{NSPACE}(s)\subseteq\mathrm{DSPACE}(s^2)$。
2. $(2^n)^2=2^{2n}$ 仍是单指数，所以该问题属于 $\mathrm{EXPSPACE}$。
3. 再用“空间换时间”的上界，时间为 $2^{O(4^n)}$，所以它属于 $2\text{-EXP}$。

**常见陷阱** $\mathrm{ELEMENTARY}$ 要求指数塔的高度 $k$ 是**固定常数**。若算法需要 $\exp_n(1)$ 步（塔高随输入长度增长），这个运行时间就超出了任何初等界。不过，判断*问题*不属于 $\mathrm{ELEMENTARY}$ 需要下界证明，不能只凭某个算法很慢就下结论。

**练习** 已知 $\mathrm{P}\subsetneq\mathrm{EXP}$，说明 $\mathrm{P}\subseteq\mathrm{NP}\subseteq\mathrm{PSPACE}\subseteq\mathrm{EXP}$ 中至少有一个包含是严格的。我们能确定是哪一个吗？
```
