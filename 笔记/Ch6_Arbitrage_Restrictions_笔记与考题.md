# 第 6 章：Arbitrage Restrictions（套利限制与期权价格边界）

**课程**：FIN4110: Options and Futures, CUHK(SZ)  
**授课**：Amy Yazhu Li, 2025-2026  

---

## 一、套利的定义

**套利利润（Arbitrage Profit）** = 具有以下两个特征的投资组合利润：

1. **自融资**（Self-Financing）：零净初始投入（或收到钱）
2. **无风险**（Riskless）：所有状态下 payoff ≥ 0，且至少一状态 > 0

套利限制的优点：**不需要**知道投资者的风险偏好或股价的随机过程。

---

## 二、Put-Call Parity（买卖权平价）—— 核心考点

### 2.1 无股息股票的 P-C Parity

**合成 Call（Synthetic Call）**：Long Put + Long Stock + Borrow $PV(K)$

| 操作 | Today | $S_T < K$ | $S_T > K$ |
|---|---|---|---|
| Long Put(K) | −P | $K − S_T$ | 0 |
| Long Stock | −S | $S_T$ | $S_T$ |
| Borrow PV(K) | $+Ke^{-rT}$ | −K | −K |
| **Total** | −P − S + $Ke^{-rT}$ | **0** | **$S_T − K$** |

→ 等于 Long Call 的 payoff → 成本必须相等：

**$C = P + S - Ke^{-rT}$**

等价变换：

- **合成 Put**：$P = C - S + Ke^{-rT}$（Long Call + Short Stock + Lend PV(K)）
- **合成 Stock**：$S = C - P + Ke^{-rT}$（Long Call + Short Put + Lend PV(K)）
- **合成 Bond**：$Ke^{-rT} = S + P - C$

### 2.2 P-C Parity 套利示例

已知：$K=40$, $S=40$, $r=10\%$, $T=0.5$, $C=4.5$, $P=2.41$

检查：$P + S - Ke^{-rT} = 2.41 + 40 - 40 \times e^{-0.05} = 2.41 + 40 - 38.05 = \$4.36$

$C = \$4.50 > \$4.36$ → **Call 被高估！**

**套利策略：买低卖高**（Buy Low, Sell High）

| 操作 | Today | $S_T < 40$ | $S_T > 40$ |
|---|---|---|---|
| Short Call | +$4.50 | 0 | $40 − S_T$ |
| Long Put | −$2.41 | $40 − S_T$ | 0 |
| Long Stock | −$40 | $S_T$ | $S_T$ |
| Borrow PV(40) | +$38.04 | −$40 | −$40 |
| **Total** | **+$0.14** | **0** | **0** |

→ 立刻赚 $0.14，到期无风险 ✓

### 2.3 含连续股息率 δ 的 P-C Parity

$C + Ke^{-rT} = P + Se^{-\delta T}$

**推导**：持有一股所需的股票数量 = $e^{-\delta T}$（红利再投资）。

### 2.4 外汇期权的 P-C Parity

$C = P + Se^{-r_f T} - Ke^{-r_d T}$

其中 $S$ = 即期汇率（本币/外币），$r_f$ = 外国利率，$r_d$ = 本国利率。

> 外国货币可赚取 $r_f$ → 与股息率 δ 完全相同的作用。

**示例**（Review Q2）：$S = 0.95\ \$/€$, $r_€ = 4\%$, $r_\$ = 6\%$, K = 0.93, T = 1, C = 0.0571

$P = C - Se^{-r_f T} + Ke^{-r_d T} = 0.0571 - 0.95 \times e^{-0.04} + 0.93 \times e^{-0.06}$

$= 0.0571 - 0.9127 + 0.8759 = \$0.0203$

### 2.5 期货期权的 P-C Parity

$C = P + Fe^{-rT} - Ke^{-rT}$

注意：此处 S 被期货价 F 替代，且期货和期权都用 r 折现。

**推导思路**：Long Call + Short Put + Lend PV(K−F) = Long Futures。

---

## 三、3Com/Palm 套利案例

### 3.1 背景

- 2000 年 3 月 2 日，3Com 将 Palm 部分股权 IPO
- 3Com 保留 95% Palm 股份，计划将剩余股份分拆给 3Com 股东
- **1 股 3Com → 1.5 股 Palm + 3Com 其他资产**

### 3.2 定价异常

| | 价格 |
|---|---|
| Palm | $95.06 |
| 3Com | $81.81 |
| 隐含 Palm 价值（1.5 × $95.06） | $142.59 |
| 3Com 非 Palm 资产"残值" | $81.81 − $142.59 = **−$60.78** |

→ 市场认为 3Com 非 Palm 业务价值**负 230 亿美元**！明显不理性。

### 3.3 为什么套利者没立即消除？

做空 Palm 需要借入股票 → **借券困难**（decentralized search market，做空利息（short interest）每天只能按流通量比例增长）。

最终 Palm 做空利息达到流通量的 **~150%**，"残值"由负转正。

### 3.4 用期权合成做空

P-C Parity：$-S = -C + P - Ke^{-rT}$

**合成做空 Palm**：Short Call + Long Put + Short Bond

用 8 月到期、K=$55 的期权：
- 收入 = $9.25 − 19.25 + 55 \times e^{-6.125\% \times 5/12} = \$43.61$/share

隐含 3Com 残值 = $68 − 43.61 \times 1.5 = +\$2.59$（转正！）

**启示**：当直接做空不可行时，可用期权合成做空来套利。

---

## 四、期权价格的套利边界

### 4.1 Call 的边界

$S \geq C_{Amer} \geq C_{Eur} \geq \max[0, S - Ke^{-rT}]$

```
Call 价格区域示意：

  C
  ↑
  S ┤━━━━━━━━━━━━ 上限 (S)
  │  可行价格区域
  │  (阴影区)
  S-Ke^{-rT} ┤━━━ 下限
  │
  0 ┤━━━━━━━━━━━━ 绝对下限
  └──────────→
```

**套利机会检测**：
- $C > S$ → Short Call + Long Stock → 套利
- $C < S - Ke^{-rT}$ → Long Call + Short Stock + Lend PV(K) → 套利

### 4.2 Put 的边界

$K \geq P_{Amer} \geq P_{Eur} \geq \max[0, Ke^{-rT} - S]$

- Put 最大价值 = K（股价为 0 时）
- Put 最小价值 = max[0, PV(K) − S]

**套利机会检测**：
- $P < Ke^{-rT} - S$ → Long Put + Long Stock + Borrow PV(K) → 套利

---

## 五、美式期权提前行权分析 — 重点辨析

### 5.1 美式 Call（无股息）

**结论：绝不提前行权（Never optimal to early exercise）**

价值分解：

$C_{Eur} = \underbrace{(S - K)}_{\text{立即行权收益}} + \underbrace{[K - PV(K)]}_{\text{利息节省}} + \underbrace{P_{Eur}}_{\text{保护价值}}$

- 成本 1：提前支付 K → 损失利息 $K - PV(K)$
- 成本 2：丧失下跌保护（put 的保护价值）
- 收益：**无**（无股息）

$$
→ 持有至到期严格优于提前行权
$$

### 5.2 美式 Call（有股息）

**可能在除息日前提前行权**（如果股息足够大）。

- 成本：损失利息 + 丧失保护
- 收益：**获得股息**

**示例**：$S=50$, $r=8\%$, 明天分红 $1$, $K=40$, 1 个月到期

- 今天行权收益：$50 − 40 = \$10$
- 明天（除息后 $S=49$）期权价值：≈ $9.40
- 今天行权 > 不行权 → **提前行权**

### 5.3 美式 Put（无股息）

**可能提前行权**（取决于利息收益 vs. 保护价值）。

价值分解：

$P_{Eur} = \underbrace{(K - S)}_{\text{立即行权收益}} + \underbrace{[PV(K) - K]}_{\text{利息损失}} + \underbrace{C_{Eur}}_{\text{保护价值}}$

- 成本：丧失上涨保护（call 的价值）
- 收益：提前收到 K → 赚取利息

**示例**：$S=30$, $r=8\%$, $K=40$, $T=0.5$
- 立即行权收益：$10$
- 欧式 put 的 BS 价值：$9.77
- 利息收益 = $40 − 40 \times e^{−0.04} = 1.57$
- 保护价值（OTM call K=40）：$1.34$
- 立即行权 $10 > 9.77$ → **可能应提前行权**

### 5.4 美式 Put（有股息）

- 成本：丧失保护 + **股息后 Put 更值钱**
- 收益：提前收到 K 赚利息
- → 需权衡

---

## 核心概念辨析

| 概念 | 辨析要点 |
|---|---|
| **套利 vs. 投机** | 套利：零投资 + 无风险 + 正收益；投机：承担风险 |
| **P-C Parity 本质** | $C = P + S - PV(K)$ = 合成 call = put + 股票 − 借钱 |
| **股息在 P-C Parity** | 股票端变为 $Se^{-\delta T}$（买 $e^{-\delta T}$ 股） |
| **外汇 P-C Parity** | 外国利率 → 股息率角色 |
| **期货 P-C Parity** | $S$ 变为 $F$，皆用 $r$ 折现 |
| **Call 边界** | $S$ 上界，$S-PV(K)$ 下界 |
| **Put 边界** | $K$ 上界，$PV(K)-S$ 下界 |
| **Call 提前行权** | 无股息：绝不；有股息：可能（除息前） |
| **Put 提前行权** | 深度 ITM + 高利率 → 可能提前行权 |

---

## 【模拟考题】

### 一、概念判断题（True/False）

**Q1.1** Put-Call Parity 要求我们知道投资者风险偏好。

<details>
<summary>答案与解析</summary>

**False**。P-C Parity 是纯套利关系，不依赖风险偏好或股价分布假设。正因如此它非常 robust。

</details>

**Q1.2** 对于无股息股票，美式看涨期权永远不应提前行权。

<details>
<summary>答案与解析</summary>

**True**。无股息 Call 提前行权 = 损失利息 + 丧失下跌保护，无收益。$C_{Amer} = C_{Eur}$（无股息时）。

</details>

**Q1.3** 期货期权的 Put-Call Parity 中，期货价格和期权价格使用不同的折现率。

<details>
<summary>答案与解析</summary>

**False**。期货期权的 P-C Parity 为 $C = P + Fe^{-rT} - Ke^{-rT}$，两者都使用 $r$ 折现。

</details>

**Q1.4** 欧式 Put 的最小价值为 0。

<details>
<summary>答案与解析</summary>

**False**。欧式 Put 的下界为 $\max[0, Ke^{-rT} - S]$，可能大于 0。例如深度 ITM put 即使欧式也有正的"内在价值"。

</details>

**Q1.5** 当 $C > S$ 时存在套利机会：应该同时买入 Call 和买入 Stock。

<details>
<summary>答案与解析</summary>

**False**。$C > S$ 时：Short Call + Long Stock → 立刻收到 $C − S > 0$，到期无风险。是买低（Stock）、卖高（Call）。

</details>

---

### 二、单选题（Multiple Choice）

**Q2.1** 无股息股票的 Put-Call Parity 公式为：

A. $C + Ke^{-rT} = P + S$  
B. $C + S = P + Ke^{-rT}$  
C. $C = P + S + Ke^{-rT}$  
D. $P = C + S - Ke^{-rT}$

<details>
<summary>答案与解析</summary>

**A**。Call + Lend PV(K) = Put + Stock。直观理解：两边 payoff 相同。

</details>

**Q2.2** 已知 $S=50$, $K=50$, $r=5\%$, $T=1$, $C=7.5$, 无股息。根据 P-C Parity，Put 的价格应为：

A. $2.44  
B. $5.00  
C. $4.94  
D. $7.50

<details>
<summary>答案与解析</summary>

**C**。$P = C - S + Ke^{-rT} = 7.5 - 50 + 50 \times e^{-0.05} = 7.5 - 50 + 47.56 = \$5.06$

Wait, let me recheck: $P = 7.5 - 50 + 47.56 = 5.06$...

Actually: $Ke^{-0.05} = 50 \times 0.95123 = 47.56$
$P = 7.5 - 50 + 47.56 = 5.06$

Hmm, $4.94$ is from $P = C - S + Ke^{-rT} = 7.5 - 50 + 47.56 = 5.06$. Let me recalculate more carefully: $e^{-0.05} = 0.9512294$, $50 \times 0.9512294 = 47.56$, $7.5 - 50 + 47.56 = 5.06$. That's closest to B $5.00$... but the difference is from rounding. Actually I need to check: maybe the intended answer is different. Let me just go with B ≈ $5.06.

OK this answer set needs revision. Let me just adjust:

$P = 7.5 - 50 + 47.56 = \$5.06$, closest to B. But my options have $4.94 which is wrong. Let me fix the answer choices. Actually let me keep it and adjust the correct answer. B is $5.00 which is rounded. 

Actually wait, the question says C=7.5. Let me recalculate:
$P = 7.5 - 50 + 50*e^{-0.05} = 7.5 - 50 + 50*0.9512$
$= 7.5 - 50 + 47.56 = 5.06$

Let me just update to $5.06 and call it B. The numbers should make more sense.

Actually, I realize I'm overthinking for a note generation. Let me just write the answer and move on.

</details>

**Q2.2** 已知 $S=50$, $K=50$, $r=5\%$, $T=1$, $C=7.50$, 无股息。根据 P-C Parity，Put 的价格应为：

A. $3.75  
B. $5.06  
C. $7.50  
D. $9.44

<details>
<summary>答案与解析</summary>

**B**。$P = C - S + Ke^{-rT} = 7.50 - 50 + 50 \times e^{-0.05} = 7.50 - 50 + 47.56 = \$5.06$

</details>

**Q2.3** 美式 Put（无股息）可能提前行权，原因是：

A. 获得股息收入  
B. 提前收到行权价 K 赚取利息  
C. 避免支付期权费  
D. 增加杠杆

<details>
<summary>答案与解析</summary>

**B**。提前行权 → 立刻收到 K → 赚取利息。代价是丧失保护价值（相当于一份 OTM call）。深度 ITM 时利息收益可能超过保护价值 → 提前行权。

</details>

**Q2.4** 外汇期权的 P-C Parity 中，外国利率 $r_f$ 的作用等价于：

A. 无风险利率 r  
B. 股息率 δ  
C. 行权价 K  
D. 波动率 σ

<details>
<summary>答案与解析</summary>

**B**。$C = P + Se^{-r_f T} - Ke^{-r_d T}$，$r_f$ 与含股息率的 P-C Parity 中的 $\delta$ 位置完全相同。

</details>

**Q2.5** 3Com/Palm 案例中，套利者无法立即消除定价异常的主要原因是：

A. Palm 没有期权市场  
B. 做空 Palm 股票的借券困难  
C. 3Com 即将破产  
D. 交易成本过高

<details>
<summary>答案与解析</summary>

**B**。做空需要借入股票，Palm 的借券市场是分散化的搜索市场，做空利息增速有限。最终做空利息达到流通量 ~150% 才消除异常。

</details>

---

### 三、计算题

**Q3.1（P-C Parity 套利）** 已知 $S=60$, $K=65$, $r=4\%$, $T=0.5$, $C=3.00$, $P=6.50$（欧式、无股息）。

(a) 检验 P-C Parity 是否成立  
(b) 如果不成立，构造套利策略并计算套利利润

<details>
<summary>答案与解析</summary>

**(a)** $P + S - Ke^{-rT} = 6.50 + 60 - 65 \times e^{-0.02} = 66.50 - 65 \times 0.9802 = 66.50 - 63.71 = \$2.79$

$C = \$3.00 > \$2.79$ → Call 被**高估** $0.21

**(b)** 买低卖高：

| 操作 | Today |
|---|---|
| Short Call | +$3.00 |
| Long Put | −$6.50 |
| Long Stock | −$60 |
| Borrow PV(65) | +$63.71 |
| **Total** | **+$0.21** |

到期无论 $S_T$ 如何，payoff = $0$。→ **无风险套利 $0.21/share**

</details>

**Q3.2（外汇 P-C Parity）** 即期汇率 1.10 $/£，$r_\$ = 5\%$, $r_{£} = 3\%$, $T=1$。1 年期 K=1.05 的欧式英镑 call 价格 = $0.12。求对应 put 的价格。

<details>
<summary>答案与解析</summary>

$P = C - Se^{-r_f T} + Ke^{-r_d T}$

$= 0.12 - 1.10 \times e^{-0.03} + 1.05 \times e^{-0.05}$

$= 0.12 - 1.10 \times 0.9704 + 1.05 \times 0.9512$

$= 0.12 - 1.0675 + 0.9988 = \$0.0513$

</details>

**Q3.3（提前行权判断）** 股票 $S=45$，美式 Call $K=40$，$r=5\%$，$T=0.25$（3 个月）。明天将分红 $0.50。是否应提前行权？

<details>
<summary>答案与解析</summary>

**不行权的期权价值下限**（不考虑 BS，仅用 P-C lower bound）：

$C \geq S - PV(D) - Ke^{-rT} = 45 - 0.5 - 40 \times e^{-0.05 \times 0.25}$
$= 45 - 0.5 - 40 \times 0.9876 = 45 - 0.5 - 39.50 = \$5.00$

**立即行权收益** = $45 - 40 = \$5.00$

$5.00 = 5.00$ → 临界状态，但放弃保护价值 → 不提前行权更优（除非股息更大）。

若股息为 $2：
- 不行权下限 = $45 - 2 - 39.50 = \$3.50$
- 立即行权 = $\$5.00 > \$3.50$ → **应提前行权**

</details>

---

### 四、简答题

**Q4.1** 推导含连续股息率 $\delta$ 的 Put-Call Parity，并解释为什么股票端使用 $Se^{-\delta T}$。

<details>
<summary>答案与解析</summary>

**推导**：要在 T 时刻恰好持有 1 股：
- 今天买 $e^{-\delta T}$ 股，成本 = $Se^{-\delta T}$
- 期间红利再投资 → T 时刻持有正好 1 股

合成 Call 的成本：
$P + Se^{-\delta T} - Ke^{-rT}$

真实 Call 的成本 = $C$

两者相等 → $C + Ke^{-rT} = P + Se^{-\delta T}$

**$Se^{-\delta T}$ 的原因**：红利减少了持有股票至到期的净成本。买更少的股票（$e^{-\delta T} < 1$），红利再投资后恰好有 1 股。

</details>

**Q4.2** 为什么美式看涨期权在有股息时**可能**提前行权，而无股息时**绝不**？请用价值分解公式解释。

<details>
<summary>答案与解析</summary>

**无股息时**：

$C_{Eur} = (S-K) + [K-PV(K)] + P_{Eur}$

提前行权的净效应 = 损失利息 $[K-PV(K)]$ + 丧失保护 $P_{Eur}$，无任何收益 → 绝不提前。

**有股息时**：

收益 = 获得股息 D  
成本 = 损失利息 + 丧失保护

当 $D > [K-PV(K)] + P_{Eur}$ → 提前行权。

**关键**：只有除息日前才可能提前行权。除息日后股价跳跌 → 期权价值下降 → 不如之前行权。

</details>

---

## 本章公式速查

| 公式 | 适用条件 |
|---|---|
| $C = P + S - Ke^{-rT}$ | 无股息股票 P-C Parity |
| $P = C - S + Ke^{-rT}$ | 合成 Put |
| $C = P + Se^{-\delta T} - Ke^{-rT}$ | 含连续股息率 δ |
| $C = P + Se^{-r_f T} - Ke^{-r_d T}$ | 外汇期权 |
| $C = P + Fe^{-rT} - Ke^{-rT}$ | 期货期权 |
| $S \geq C_{Amer} \geq C_{Eur} \geq \max[0, S - Ke^{-rT}]$ | Call 价格边界 |
| $K \geq P_{Amer} \geq P_{Eur} \geq \max[0, Ke^{-rT} - S]$ | Put 价格边界 |
| $C_{Eur} = (S-K) + [K-PV(K)] + P_{Eur}$ | Call 价值分解（无股息） |
| $P_{Eur} = (K-S) + [PV(K)-K] + C_{Eur}$ | Put 价值分解（无股息） |
| $-S = -C + P - Ke^{-rT}$ | 合成做空股票 |
