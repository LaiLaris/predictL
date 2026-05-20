# Predicting Lemmas in Generalization of IC3

论文原文：`Predicting Lemmas in Generalization of IC3`

## 这篇论文为什么做

这篇论文要解决的问题是：**IC3/PDR 在 generalization 阶段通常很耗时**。

在 IC3 里，当一个坏状态 `b` 被 block 之后，算法会做 inductive generalization。常见做法是把 `b` 这个 cube 里的 literal 一个一个尝试删除，只要删除后对应的 clause 仍然 relative inductive，就保留这个更小的结果。这样最后能得到较强的 lemma，但问题是：

- 每次尝试删除 literal，往往都要调用一次 SAT。
- generalization 是 IC3 中最耗时的步骤之一。
- 很多时候，之前生成过的 lemma 在向更高 frame push 时会失败，之后 IC3 又会重新遇到相近的坏状态，再重复一轮 blocking 和 generalization。

论文的核心动机是：

- 如果能在真正开始“逐字面删除”之前，先**预测**一个很可能有效的新 lemma，
- 并且这个 lemma 足够接近 minimal lemma，
- 那就可以直接跳过很多 expensive 的 variable dropping。

换句话说，这篇论文是在优化 IC3 里最贵的一段流程，目标是减少 SAT 查询次数并提升整体性能。

## 这篇论文怎么做

## 1. 利用 push 失败留下的信息

论文的观察点是：当一个 lemma 从 `F_{i-1}` 往 `F_i` push 失败时，SAT solver 会给出一个 **counterexample to propagation (CTP)**。

这个 CTP 可以理解为一对状态 `(s, t)`：

- `s |= F_{i-1}`
- `t` 是 `s` 的后继
- `t` 落在当前 lemma 所禁止的 cube 里面

这说明什么？

- 原来的 lemma 在 `F_{i-1}` 还成立，
- 但到了更高一层 `F_i` 就不够精确了，
- 因为至少有一个状态 `t` 会让它 push 失败。

论文认为，这个 `t` 不是无用信息，反而能告诉我们：

- 旧 lemma 为什么“太泛”了；
- 如果把 `t` 排除掉，也许就能得到一个新的、更适合 `F_i` 的 lemma。

## 2. 从父 lemma 出发预测新 lemma

设当前需要阻塞的坏状态为 `b`，其对应的阻塞子句为 `c`（即 $b \models \neg c$）。算法首先为当前子句 $c$ 查找其 *parent lemmas*。

这里的 *parent lemma* 指满足以下条件的子句 $p$：

- `p ∈ F_i`
- `p ∉ F_{i+1}`（即 `p ∈ F_i \ F_{i+1}`）
- `p ⊆ c`（即 $p$ 的 literal 集合是 $c$ 的子集）

这些条件可以理解为：

- `p` 在当前层成立，但无法被推进到更高一层；
- `p` 在语义上强于 `c`（即 `p ⇒ c`）；
- `p` 是构造 `c` 时的一个“更泛的候选来源”。

算法通过遍历 `F_i \ F_{i+1}` 中的所有子句，并筛选满足 `p ⊆ c` 的子句，来构造 `c` 的 parent lemma 集合。

### 算法中怎么用的：
#### 获取父引理：

```text
parents := parent_lemmas(¬b, i-1)
```
- 输入是 ¬b（b 的否定，因为我们要构造的是一个排除 b 的子句）和层级 i-1  
- 输出当前层的候选“父引理”, 它们在 $F_{i-1}$ 中成立，但尚未被成功推进到 $F_i$。同时，它们在结构上是 $\neg b$ 的子集，因此在语义上强于当前目标子句，可以作为泛化的起点。

假如现在第 3 层（level = 3）处理坏状态 b，我需要找所有在 $F_{2}$  中成立，但尚未被成功推进到 $F_3$ 的子句，也就是在${F_2 \setminus F_3}$这个集合里找父lemma。

#### 遍历父引理并筛选：

```text
for each p ∈ parents do
    if ¬failure_push.has(p, i-1) then
        continue
    t := failure_push[(p, i-1)]
```
- 这一步的逻辑：
1. 遍历每个父引理 p
2. 如果 failure_push 里没有 (p, i-1) 的记录，就跳过（说明没有可用的失败模型）
3. 否则取出这个失败模型 t（即 p 在 i-1 层的反例状态）


## 3. 用 `b` 和 `t` 的差异构造候选 lemma

论文定义了一个 diff set：

`diff(a, b) = { l | l ∈ a 且 ¬l ∈ b }`

它表示：

- `a` 里有哪些 literal，
- 在 `b` 中正好取了相反值。

在这里，最关键的是 `diff(b, t)`，也就是：

- 当前坏状态 `b` 需要满足哪些 literal，
- 而失败状态 `t` 在这些 literal 上取了相反值。

这些 literal 非常有用，因为只要把其中某个 literal 加回去，就有机会做到两件事：

- 仍然覆盖当前坏状态 `b`
- 同时把导致 push 失败的 `t` 排除掉

论文设旧 lemma 对应 cube 为 `c2`，然后从 `diff(b, t)` 中选一个 literal `l`，构造：

`c3 = c2 ∪ {l}`

对应的新 clause 就是 `¬c3`。

这个构造的直觉是：

- 保留旧 lemma 的主体；
- 再补一个能区分 `b` 和 `t` 的限制；
- 让新 lemma 继续挡住 `b`，但不再被 `t` 破坏。

### 算法中怎么用的：
```text
ds := diff(b, t)
```
#### 差异集为空的情况：
```text
if ds = ∅ then
    if inductive_relative(p, i-1) then
        return ¬p
    else
        failure_push[(p, i-1)] := get_model(i-1)
```

当`ds = ∅`时，说明对坏状态 b 中所有 literal 都有 t ⊨ b（例如 b = {a, b}，t = {a, b, c, ¬d, ...}，t = b 是一种特殊情况），因此反例 t 实际上是 b 的一个具体实例，落在当前正在处理的坏状态区域内。

该 t 是 p 在第 i-1 层 push 失败的见证。但由于当前 IC3/CAR 正在对 b 进行阻塞，会对 F_{i-1} 进行强化，因此原先导致 p 失败的约束环境可能已经改变，旧的反例 t 可能不再成立。

- 基于这一观察，之前导致 p push 失败的关键反例可能在当前步骤中被解决，从而使得 p 在增强后的 F_{i-1} 上变得相对归纳，因此重新检查（`inductive_relative(p, i-1)`）。

  - 如果成立：直接返回 p 作为泛化结果，因为 p 已经能够排除当前坏状态 b，且满足归纳条件；
  - 如果不成立：更新 `failure_push[p] := get_model(i-1)`，记录新的失败模型，用于后续指导泛化过程。

#### 差异集非空的情况：
```text
else
    for each d ∈ ds do
        cand := p ∪ {¬d}
        if inductive_relative(cand, i-1) then
            return ¬cand
        else
            ds := ds ∩ diff(b, get_model(i-1))
```
应该是直接return cand，原伪代码中应该是写错了。

1. 构造候选引理：
```text
cand := p ∪ {¬d}
```
对差异集中的每个变量 d，把 ¬d 加入父引理 p，得到一个新的clause。由于 d 属于差异集，说明在当前反例 t 中该变量取值与目标坏状态或约束结构不一致，因此通过引入 ¬d，可以逐步排除导致 t 成立的状态空间部分。

2. 检查候选的归纳性：
```text
if inductive_relative(cand, i-1) then
    return ¬cand
```
inductive_relative(cand, i-1)：检查 cand 在层级 i-1 上是否是相对归纳的
如果满足：返回 ¬cand，这就是我们泛化后的引理。

tips：block 里 mic := ¬generalize(c, i)，而后续要做 inductive_relative(mic, i) 和 F_j ∪ {mic}——这俩都要求 mic 是 clause。所以 generalize 必须返回 cube。

3. 不满足时的差异集更新：
```text
else
    ds := ds ∩ diff(b, get_model(i-1))
```
如果 cand 不满足归纳性，说明当前的差异集还不够精确，需要缩小范围。
重新获取当前层级的模型 get_model(i-1)，计算它和 b 的差异集，和原来的 ds 取交集，得到更精确的差异集。
这样可以过滤掉无关的变量，只保留真正和归纳性失败相关的变量。

## 4. 验证预测是否成立

候选 clause 构造出来之后，不是直接接受，而是做一次标准的 relative inductiveness 检查：

- 如果 `¬c3` 对 `F_{i-1}` 是 relative inductive，
  - 就认为 prediction 成功；
  - 直接把它作为 generalization 的结果；
  - 不再继续做传统的逐 literal 删除。
- 如果失败，
  - 就尝试别的候选；
  - 或者更新 diff set；
  - 最后实在不行再回退到原始 generalization 流程。

所以，这个方法不是替代 IC3，而是在 generalization 前面加了一个**预测快速路径**。

## 5.算法整体可以概括成这样

传统 IC3 generalization：

1. 从坏状态 `b` 出发；
2. 一个个删 literal；
3. 每次都检查是否 still inductive；
4. 得到一个较小 lemma。

这篇论文的方法：

1. 先看相关 parent lemma 以前 push 到更高 frame 时有没有失败；
2. 如果失败过，取出当时的 CTP 状态 `t`；
3. 比较当前坏状态 `b` 和 `t` 的差异；
4. 给旧 lemma 补一个能排除 `t` 的 literal；
5. 直接验证这个新 lemma 是否 inductive；
6. 如果成功，就跳过大量 drop-variable 操作。

一句话说，这篇论文做的是：

**不是慢慢删 literal 去找好 lemma，而是利用 push failure 的反例信息，先猜一个高质量 lemma，再验证它。**

## 6.论文的实验结论

论文在 HWMCC'15 和 HWMCC'17 的 730 个 benchmark 上做了实验。结论是：

- 加入 lemma prediction 后，原有 IC3 实现通常能解出更多样例；
- 也有更多样例在更短时间内解出；
- 说明这种 prediction 机制带来的额外开销是值得的。

论文给出的平均成功率大致是：

- RIC3-pl 的 lemma prediction success rate：`38.61%`
- IC3ref-pl 的 lemma prediction success rate：`31.5%`

避免传统 dropping 的比例大致是：

- RIC3-pl：`24.03%`
- IC3ref-pl：`19.46%`

所以它不是每次都能预测成功，但只要成功率达到一定水平，就能明显改善整体性能。

## 7. 理解

这篇论文最有价值的地方，不是重新设计了 IC3，而是抓住了一个很实际的问题：

- IC3 中最贵的步骤之一是 generalization；
- 而 push 失败本身已经暴露了“为什么旧 lemma 不够好”的信息；
- 那么就应该把这些信息重新利用起来，而不是白白丢掉。

从工程视角看，这属于一种很典型也很有效的优化思路：

- 先利用历史失败信息做 guided prediction；
- 预测成功时走 fast path；
- 预测失败时再回退到完整但昂贵的原始流程。

这类方法特别适合 IC3，因为 IC3 本身就是一个高度依赖 SAT 查询质量和数量的算法，少掉一部分 generalization SAT 调用，性能就可能明显改善。


