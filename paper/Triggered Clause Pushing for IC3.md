# Triggered Clause Pushing for IC3

## 论文信息
- 发表会议/期刊：arXiv
- 标题: *Triggered Clause Pushing for IC3*
- 作者: Martin Suda
- 时间: 2013

## 一句话总结

这篇论文给 IC3 的 clause propagation / clause pushing 阶段加入了一个“按需触发”的机制：当某个子句之前推不动时，不再简单丢弃 SAT 求解器返回的模型，而是把它保存成一个 witness；以后只有当新学到的子句把这个 witness 排除掉时，才重新尝试 pushing。这样可以减少大量无意义的 SAT 调用，并让子句始终尽可能被推到更深的 frame。

## 为什么要做

IC3 在证明安全性质时，会维护一串 layers / frames:

- $L_0 = I$
- $L_1, L_2, ...$ 是对可达状态的逐层过近似

IC3 的一个关键步骤是 **clause propagation**，也就是检查某个子句 `c` 是否可以从 $L_i$ 推到 $L_{i+1}$。如果能推，说明这个子句在更深一层依然成立，这有几个直接好处：

- layers 会更强，后续阻塞状态时上下文更有力
- 更容易更早收敛到归纳不变式
- 更快发现相邻两层相等，即 $L_i = L_{i+1}$

问题在于，标准 IC3 中 propagation 通常是“成批做”的。对于一个推不动的子句，求解器会返回 SAT 和一个模型，但这个模型一般被直接丢掉。这样会导致两个低效点：

- 不知道什么时候值得重新尝试这个子句
- 如果频繁重试，每次都要重新做一次 SAT 调用，代价高

论文的出发点就是：**失败的 pushing 其实已经告诉了我们“为什么推不动”，这个信息应该被保留下来。**

## 标准 IC3 中 pushing 的含义

对于子句 $c ∈ L_i \setminus L_{i+1}$，IC3会检查$L_i ∧ T ∧ ¬c'$

- 如果 UNSAT，说明 `c` 可以被 push 到 $L_{i+1}$
- 如果 SAT，说明存在一个状态，它满足 $L_i$，并且可以一步转移到一个违反 `c` 的后继状态，因此 `c` 当前不能被 push。

## 论文的核心观察

论文把 pushing 失败时得到的状态保留下来，记作子句 `c` 的 **witness** $w_c$，该状态满足$L_i$，并且存在后继状态违反 `c`，这解释了为什么 `c` 目前不能从 $L_i$ 推到 $L_{i+1}$。

假设后来在 $L_i$ 中新增了 clause `d`

如果
$$w_c \models d$$
那么 witness 仍然存在于新的 $L_i$ 中，因此原来的反例依然有效，push 失败的原因仍未消除。

如果
$$w_c \not  \models d$$
那么 `d` 收缩了状态空间，witness不再满足 $L_i$，导致 witness 失效了，

论文的关键技巧是把这个判断转成一个便宜的 **subsumption** 检查：
- $d \subseteq ¬w_c$ 则 $w_c \models \neg d$，`d` 强于 $\neg w_c$，因此必然排除 witness。
- 当 witness 被排除时，原先导致 push 失败的反例已不再成立，因此需要重新对 `c` 发起 pushing 检查。

### 举个例子：

#### 推送失败与记录 Witness：

假设在第 $i$ 层（$L_i$）中有一个子句 $c = x_1 \lor x_2$。我们想把它 push 到 $L_{i+1}$。但在检查时，求解器发现 $L_i$ 中存在一个合法的状态 $w_c$，从这个状态出发走一步，会到达一个违反 $c$ 的状态。假设这个具体的反例状态（witness）是：$x_1=0, x_2=0, x_3=1, x_4=1$。

那么 $w_c$ 可以表示为：$$w_c = \neg x_1 \land \neg x_2 \land x_3 \land x_4$$此时推送失败。我们将 $w_c$ 与 $c$ 绑定，暂时搁置 $c$。

#### 新知识的加入：

随着 IC3 继续运行，算法在处理其他 obligation 时，学到了一个新的子句 $d$，并将其加入到了 $L_i$ 中。假设新学到的子句是：$d = x_1 \lor \neg x_3$。

#### Subsumption 检查（见证者是否被杀掉？）：
我们将 $w_c$ 取反：$$\neg w_c = x_1 \lor x_2 \lor \neg x_3 \lor \neg x_4$$

把子句看作字面量的集合：
- d 的集合： $\{x_1, \neg x_3\}$
- $\neg w_c$ 的集合：$\{x_1, x_2, \neg x_3, \neg x_4\}$

我们可以明显看到：$$d \subseteq \neg w_c$$

这在逻辑上等价于 $d \implies \neg w_c$（即 $d$ 强于 $\neg w_c$）。因为 $d$ 已经被加入了 $L_i$，所以现在的 $L_i$ 必然蕴含 $\neg w_c$。换句话说，$w_c$ 这个状态在新的 $L_i$ 中已经不再合法了。
## 论文还提出了一个附加启发式

在 IC3 中，一个 obligation 被成功阻塞后，通常会从 UNSAT core 或 assumptions 中抽出一个 clause，并继续做 clause minimization，尽量删掉不必要的字面量。论文提出了一个新的 minimization 顺序，叫做 **Witness Directed Minimization (WDM)**。

它的目标是：

- 优先删掉那些会妨碍当前 learned clause subsume 更多 witnesses 的字面量

直觉上，如果新学到的 clause 能 subsume 更多 witness，就能触发更多 pushing，于是更快强化 layers。

因此 WDM 是对 Triggered Pushing 的补充：它不只是“等 witness 被杀掉”，还主动让新 clause 更可能去“杀 witness”。

### 举个例子：
假设系统之前发生过两次 failed push，我们保存了两个 witness：
- 阻碍子句 $c_1$ 的 $w_1$：$x_1=1, x_2=0, x_3=0 \implies \neg w_1 = \{\neg x_1, x_2, x_3\}$
- 阻碍子句 $c_2$ 的 $w_2$：$x_1=1, x_2=1, x_3=0 \implies \neg w_2 = \{\neg x_1, \neg x_2, x_3\}$

现在，我们为了阻挡某个坏状态，通过分析 UNSAT core 得到了一个未经彻底化简的长子句：$$d_{raw} = \{\neg x_1, x_2, x_3, x_4\}$$

注意：为了让一个子句 $d$ 能 subsume $\neg w$（即 $d \subseteq \neg w$），$d$ 中的所有字面量都必须出现在 $\neg w$ 中。如果 $d$ 里包含了一个 $\neg w$ 没有的字面量，那么 $d$ 就无法排除该 witness。

#### WDM 的决策过程：
现在我们有两个可以尝试丢弃的候选字面量：$x_2$ 和 $x_4$。（假设丢弃它们中的任何一个，子句依然是合法的归纳不变量）。
- 如果不使用 WDM（盲目化简）：
假设我们随意选择了先丢弃 $x_2$。剩下的子句是 $d_A = \{\neg x_1, x_3, x_4\}$。
看看它能杀掉谁？
$d_A \subseteq \neg w_1$ 吗？ 错！因为 $x_4$ 不在 $\neg w_1$ 里。
$d_A \subseteq \neg w_2$ 吗？ 错！因为 $x_4$ 也不在 $\neg w_2$ 里。
结果：一个 witness 都没触发。

- 如果使用 WDM（目标导向）：WDM 会观察到：字面量 $x_4$ 既不在 $\neg w_1$ 里，也不在 $\neg w_2$ 里。只要 $x_4$ 还在子句中，这个子句就绝对不可能成为 $\neg w_1$ 或 $\neg w_2$ 的子集。相反，$x_2$ 在 $\neg w_1$ 中，保留它并不妨碍杀掉 $w_1$。因此，WDM 会优先选择丢弃 $x_4$！丢弃 $x_4$ 后，子句变成 $d_B = \{\neg x_1, x_2, x_3\}$。看看结果：$d_B \subseteq \neg w_1$ 吗？ $\{\neg x_1, x_2, x_3\} \subseteq \{\neg x_1, x_2, x_3\}$。对！成功杀掉 $w_1$！同时，子句 $c_1$ 的推送检查会被立即触发。

## 具体怎么做

### 1. pushing 失败时保存 witness

对每个未能 push 的子句，保存一个 witness，而不是把 SAT 模型丢掉。

### 2. 新子句加入时做 subsumption

每当 IC3 学到一个新子句并加入某层时，除了做普通的 clause subsumption，还额外检查：

- 它是否 subsume 掉某些 witness

如果是，就说明这些 witness 失效了，于是把对应子句加入待 push 集合。

### 3. 把 propagation 融进主循环

标准 IC3 里 propagation 常常在每轮结束时统一执行一次。论文改成：

- 维护待处理的 push requests
- 一旦 witness 失效，就把对应 clause 标记为应当重试 pushing

这样 clause propagation 不再是偶尔集中做一次，而是随着搜索过程持续发生。结果是：

- 子句总是尽量被推到当前能到的最远层
- layers 始终更强
- 更早检测到收敛

## 数据结构组织（这也是我们现在的IC3算法的数据结构）

论文为了把这件事高效实现，重新组织了 IC3 的几个集合。

### Delta layers

它采用 delta 编码：

- $\Delta_i = L_i \setminus L_{i+1}$

这样只在某一层“首次出现”的子句存一次，避免重复存储。

并且有：

- $L_i = ⋃_{j ≥ i} \Delta_j$

### 三类对象

每个层级 `i` 维护：

- $O_i$: proof obligations
- $R_i$: push requests
- $W_i$: witnesses

此外，每个 clause 要么：

- 关联一个 witness，表示“现在还推不动”
- 要么关联一个 push request，表示“现在该尝试 push”

### 新子句加入时的联动处理

当一个新 clause `c` 被加入 $\Delta_i$ 时，系统会做几件事：

1. 把 `c` 对应的 pushing 请求加入 $R_i$
2. 删除 $\Delta_i$ 中被 `c` subsume 的旧 clauses
3. 删除 $W_i$ 中被 `c` subsume 的 witnesses，并把对应 clauses 加入 $R_i$
4. 将被 `c` subsume 的 obligations 从 $O_i$ 重新调度到 $O_{i+1}$

如果这个 clause 是在 blocking 期间学到的，它实际上会加强 $L_0 ... L_i$，因此 subsumption 还会继续向更低层传播，直到遇到一个已经 subsume 它的更强 clause 为止。

这部分说明论文不只是加了一个小优化，而是把：

- layer subsumption
- obligation pruning
- triggered pushing

统一进了一个更紧凑的数据结构设计里。

## 效果如何

论文在 HWMCC 2012 benchmark 上做了实验，结果如下：

- 原始 IC3: 45 个问题
- IC3 + Triggered Pushing: 54 个问题
- IC3 + Triggered Pushing + WDM: 56 个问题

提升主要体现在 UNSAT，也就是“证明安全”的问题上。这和方法本身的目标一致，因为 pushing 的主要价值就是帮助更快形成归纳不变式。

论文还做了一个对照实验：如果几乎去掉 clause propagation，性能会显著下降。这说明 propagation 并不是一个可有可无的后处理步骤，而是 IC3 成功的重要原因之一。

## 这篇论文真正贡献了什么

从算法思想上看，这篇论文的贡献可以概括成三点：

1. 给“失败的 clause pushing”赋予了可复用的信息价值  
   失败时的 SAT 模型不再被丢弃，而是保存成 witness。

2. 给“何时重试 pushing”提供了一个精确触发条件  
   只有当新 clause subsume witness 时，才重新做 SAT 查询。

3. 让 clause propagation 从“批处理阶段”变成“持续在线过程”  
   子句始终尽可能往前推，layer 更强，收敛检测更早。

## 从实现角度可以怎样理解

如果要把这篇论文映射到实际 IC3 代码里，可以抓住下面三个实现点：

- 对每个 pushing 失败的 clause，保存 witness
- 每次新 clause 加入 frame 时，做 clause / witness 的 subsumption 检查
- witness 一旦失效，就把对应 clause 放入待 push 队列

也就是说，它本质上是在原本的 IC3 框架上增加了一层“事件驱动的 pushing 调度”。

## 总结

这篇论文不是在重写 IC3，而是在优化 IC3 中一个非常关键但容易被低估的环节：clause propagation。

它的核心思想非常朴素：

- 既然 SAT 已经告诉了你“为什么某个 clause 推不过去”
- 那就把这个原因保存下来
- 在这个原因没有消失之前，不要浪费时间重试
- 一旦原因消失，立刻重新推动

因此，Triggered Clause Pushing 的本质是：**把 clause pushing 从周期性尝试，改成由 witness 失效事件触发的按需尝试。**
