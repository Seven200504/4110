# 第 7 章：Binomial Models（二叉树期权定价模型）

**课程**：FIN4110: Options and Futures, CUHK(SZ)  
**授课**：Amy Li, 2025-2026  

---

## 一、单期二叉树模型（One-Period Binomial Model）

### 1.1 基本假设

每期股价仅两种变化：$S \to uS$（上涨）或 $S \to dS$（下跌）。

```
股价树：

        uS
      ╱
    S
      ╲
        dS
```

- 每期长度为 $h$
- 无风险总收益率：$R = e^{rh}$
- 无套利条件：**$u > R > d$**（必须成立！）

### 1.2 复制策略（Replicating Strategy）—— 核心方法

构造复制组合：Long Δ 股股票 + B 美元债券

到期匹配：
- 上涨状态：$\Delta \cdot uS + R \cdot B = C_u$
- 下跌状态：$\Delta \cdot dS + R \cdot B = C_d$

**求解 Δ 和 B**：

$\Delta = \frac{C_u - C_d}{S(u - d)}$

$B = \frac{uC_d - dC_u}{R(u - d)}$

期权价格 = 复制成本：$C = \Delta S + B$

### 1.3 Δ 的含义

- Δ = 期权价格对股价变化的**敏感度**
- 对冲 1 份 Call 多头 = **做空 Δ 股**股票
- $\Delta = \frac{C_u - C_d}{S(u-d)} = \frac{\text{期权 payoff 差}}{\text{股价差}}$

### 1.4 风险中性定价公式

**风险中性概率**（Risk-Neutral Probability）：

$p = \frac{R - d}{u - d}$

$1 - p = \frac{u - R}{u - d}$

期权价格 = **期望 payoff 以无风险利率折现**：

$C = \frac{1}{R} \left[ p \cdot C_u + (1-p) \cdot C_d \right]$

**关键洞察**：$p$ = 在"人人风险中性"的虚拟世界中，股价上涨的概率。—— 用于定价，非真实概率！

### 1.5 数值示例

已知：$S = 50$, $u = 2$, $d = 0.5$, $R = 1.25$, $K = 50$

```
股价树：              期权 Payoff：
    100 (uS)              Cu = max[0, 100-50] = 50
   ╱
50                       C = ?
   ╲
    25 (dS)               Cd = max[0, 25-50] = 0
```

**步骤 1**：$p = \frac{1.25 - 0.5}{2 - 0.5} = \frac{0.75}{1.5} = 0.5$

**步骤 2**：$C = \frac{1}{1.25}[0.5 \times 50 + 0.5 \times 0] = \frac{25}{1.25} = 20$

**验证 Δ**：$\Delta = \frac{50 - 0}{50(2 - 0.5)} = \frac{50}{75} = 2/3$

$B = \frac{2 \times 0 - 0.5 \times 50}{1.25(2 - 0.5)} = \frac{-25}{1.875} = -13.33$

$C = 2/3 \times 50 + (-13.33) = 33.33 - 13.33 = 20$ ✓

---

## 二、两期二叉树模型（Two-Period Binomial）

### 2.1 向后归纳法（Backward Induction）

```
两期树：

          u²S
        ╱
    uS
   ╱   ╲
S        udS
   ╲   ╱
    dS
       ╲
          d²S
```

**定价三步走**：

**第 2 期 → 第 1 期**（计算 $C_u$ 和 $C_d$）：

$C_u = \frac{1}{R}[p \cdot C_{uu} + (1-p) \cdot C_{ud}]$

$C_d = \frac{1}{R}[p \cdot C_{ud} + (1-p) \cdot C_{dd}]$

**第 1 期 → 第 0 期**（计算 $C$）：

$C = \frac{1}{R}[p \cdot C_u + (1-p) \cdot C_d]$

### 2.2 Δ 在不同节点

- t=0：$\Delta = \frac{C_u - C_d}{uS - dS}$
- t=1（股价=$uS$）：$\Delta_u = \frac{C_{uu} - C_{ud}}{u^2S - udS}$
- t=1（股价=$dS$）：$\Delta_d = \frac{C_{ud} - C_{dd}}{udS - d^2S}$

**动态对冲**：Δ 随股价和剩余时间变化，需要持续调仓。

### 2.3 两期示例（续）

$S=50$, $u=2$, $d=0.5$, $R=1.25$, $K=50$, $p=0.5$

到期 Payoff：
- $C_{uu} = \max[0, 200-50] = 150$
- $C_{ud} = \max[0, 50-50] = 0$
- $C_{dd} = \max[0, 12.5-50] = 0$

$C_u = \frac{0.5 \times 150 + 0.5 \times 0}{1.25} = 60$

$C_d = \frac{0.5 \times 0 + 0.5 \times 0}{1.25} = 0$

$C = \frac{0.5 \times 60 + 0.5 \times 0}{1.25} = 24$

**Δ 验证**：$\Delta = \frac{60 - 0}{100 - 25} = 0.8$, $B = \frac{2 \times 0 - 0.5 \times 60}{1.25(2 - 0.5)} = -16$

$C = 0.8 \times 50 - 16 = 24$ ✓

### 2.4 两期通式

$C = \frac{p^2 C_{uu} + 2p(1-p)C_{ud} + (1-p)^2 C_{dd}}{R^2}$

分子的系数 = 二项式系数（路径数）。

---

## 三、套利定价错误的期权

**情景**：三期树，$S=80$, $K=80$, $u=1.5$, $d=0.5$, $R=1.1$, $p=0.6$

理论期权价 = $34.08，市场价 = $36

**套利**：
1. **卖出真实 Call**（收入 $36）
2. **买入合成 Call**（成本 $34.08 = $\Delta S + B$）
3. 立即利润 = $36 − 34.08 = **$1.92**

**持仓管理**：每期按新的 Δ 调仓。若中间平仓：
- 市场价 = 理论价 → 利润锁定 $1.92 的 PV
- 市场价 < 理论价 → 可便宜回购 Call → 利润更大
- 市场价 > 理论价 → 回购贵 → 继续持有对冲 → 到期仍赚 $1.92

---

## 四、含股息股票的期权定价

### 4.1 连续股息率 δ

持有 1 股，一期后变为 $\theta = e^{\delta h}$ 股（红利再投资）。

**调整后的 Δ 和 p**：

$\Delta = \frac{C_u - C_d}{\theta \cdot S(u - d)}$

$p_{div} = \frac{R/\theta - d}{u - d}$

期权价：$C = \frac{1}{R}[p_{div} \cdot C_u + (1-p_{div}) \cdot C_d]$

> 注：$p_{div}$ 公式中的 $R/\theta$ = $e^{rh} / e^{\delta h} = e^{(r-\delta)h}$ = 扣除股息率的净无风险收益。

---

## 五、美式期权与提前行权

### 5.1 判断规则

在每个节点比较：
- **继续持有价值**（Continuation Value）：$C_{cont} = \frac{1}{R}[p \cdot C_u + (1-p) \cdot C_d]$
- **立即行权价值**（Immediate Exercise）：$S - K$（Call）或 $K - S$（Put）

若 立即行权 > 继续持有 → **提前行权**

$C_{Amer} = \max[Immediate\ Exercise,\ Continuation\ Value]$

### 5.2 示例

$S=45$, $u=1.2$, $d=1/1.2$, $\theta=1.03$, $R=1.025$, $K=40$（美式 Call）

```
树结构（须逐节点比较）：

  某个节点：
  股价=54, 继续持有=12.84 < 立即行权=54-40=14
  → 提前行权！(C = 14)
```

---

## 六、外汇期权（二叉树）

外国货币可赚取 $r_f$ 利率 → **作用等同于股息率**。

持有 Δ 单位外币 → 一期后变为 Δ$R_f$ 单位（$R_f = e^{r_f h}$）。

$\Delta = \frac{C_u - C_d}{R_f \cdot S(u - d)}$（分母多 $R_f$）

$p_{curr} = \frac{R_d/R_f - d}{u - d}$

$C = \frac{1}{R_d}[p_{curr} \cdot C_u + (1-p_{curr}) \cdot C_d]$

> $R_d/R_f = e^{r_d h} / e^{r_f h} = e^{(r_d - r_f)h}$

---

## 七、期货期权（二叉树）

期货期权的关键区别：期货 payoff = $uF - F$（不是 $uS$）。

```
复制组合不同：
- 股票期权：Δ 股 + B 债券 → 到期 Δ×uS + RB
- 期货期权：Δ 份期货 + B 债券 → 到期 Δ(uF-F) + RB（期货初始成本为 0）
```

$\Delta = \frac{C_u - C_d}{F(u - d)}$

$p_{future} = \frac{1 - d}{u - d}$（$R$ 不出现！）

$C = \frac{1}{R}[p_{future} \cdot C_u + (1-p_{future}) \cdot C_d]$

> $p_{future}$ 不含 $R$：因为期货本身零成本进入，不涉及资金的机会成本。

---

## 核心公式对照表

| 类型 | Δ | p | C |
|---|---|---|---|
| **无股息股票** | $\frac{C_u-C_d}{S(u-d)}$ | $\frac{R-d}{u-d}$ | $\frac{1}{R}[pC_u + (1-p)C_d]$ |
| **含股息率 δ** | $\frac{C_u-C_d}{\theta S(u-d)}$ | $\frac{R/\theta - d}{u-d}$ | 同上，用 $p_{div}$ |
| **外汇** | $\frac{C_u-C_d}{R_f S(u-d)}$ | $\frac{R_d/R_f - d}{u-d}$ | 同上，用 $p_{curr}$，折现用 $R_d$ |
| **期货** | $\frac{C_u-C_d}{F(u-d)}$ | $\frac{1-d}{u-d}$ | 同上，用 $p_{future}$ |

其中 $\theta = e^{\delta h}$, $R_f = e^{r_f h}$, $R_d = e^{r_d h}$, $R = e^{rh}$。

---

## 核心概念辨析

| 概念 | 辨析要点 |
|---|---|
| **p vs. 真实概率** | $p$ 是风险中性概率（人造），仅用于定价，与真实 world 无关 |
| **Δ vs. B** | Δ 对冲股价风险；B 调节无风险收益 |
| **Backward Induction** | 从终节点向前逐期折现，类似动态规划 |
| **European vs. American** | European 直接折现；American 每节点取 max(行权, 继续) |
| **股息/外汇/期货的共性** | 全部可归结为调整"净持有成本"（$R$ 替换为 $R/\theta$, $R_d/R_f$, 或 $1$） |

---

## 【模拟考题】

### 一、概念判断题（True/False）

**Q1.1** 二叉树模型中的风险中性概率 p 等于真实世界中股价上涨的概率。

<details>
<summary>答案与解析</summary>

**False**。$p$ 是假设人人风险中性时，使股票期望收益 = 无风险利率的虚构概率。它只用于定价，与真实概率无关。

</details>

**Q1.2** 在风险中性定价框架下，期权价格 = 期望 payoff 以无风险利率折现。

<details>
<summary>答案与解析</summary>

**True**。这正是风险中性定价的核心：$C = \frac{1}{R}E^Q[Payoff]$，其中 $E^Q$ 表示在风险中性测度下取期望。

</details>

**Q1.3** 期货期权的风险中性概率 $p_{future} = \frac{1-d}{u-d}$ 中不含无风险利率 R。

<details>
<summary>答案与解析</summary>

**True**。因为期货进入成本为 0（不涉及融资），其定价与利率无关（仅影响折现）。

</details>

**Q1.4** 含股息率 δ 的二叉树中，风险中性概率为 $p_{div} = \frac{e^{rh} - d}{u - d}$。

<details>
<summary>答案与解析</summary>

**False**。$p_{div} = \frac{R/\theta - d}{u - d} = \frac{e^{(r-\delta)h} - d}{u - d}$。因为持有股票可获股息，净成本降低。

</details>

**Q1.5** 两期二叉树中美式期权的价格总是大于或等于对应的欧式期权。

<details>
<summary>答案与解析</summary>

**True**。美式期权有额外的提前行权权利 → $C_{Amer} \geq C_{Eur}$，$P_{Amer} \geq P_{Eur}$。

</details>

---

### 二、单选题（Multiple Choice）

**Q2.1** $S=100$, $u=1.3$, $d=0.8$, $R=1.04$（$h=0.5$, $r=8\%$）。风险中性概率 p = ?

A. 0.48  
B. 0.52  
C. 0.60  
D. 0.65

<details>
<summary>答案与解析</summary>

**A**。$p = \frac{1.04 - 0.8}{1.3 - 0.8} = \frac{0.24}{0.5} = 0.48$

</details>

**Q2.2** 某期权 Δ = 0.6。要对冲 100 份 Call 多头，需要做空多少股股票？

A. 100 股  
B. 60 股  
C. 40 股  
D. 无法确定

<details>
<summary>答案与解析</summary>

**B**。Δ = 0.6 表示每份 Call 需做空 0.6 股 → 100 份 = 60 股。

</details>

**Q2.3** 美式看跌期权（无股息）可能提前行权，因为：

A. 可获得股息  
B. 提前收到 K 可赚取利息  
C. 避免时间价值衰减  
D. 降低杠杆

<details>
<summary>答案与解析</summary>

**B**。提前行权 → 立刻收到 K → 赚取 $r$。代价：丧失下跌保护价值。深度 ITM 时利息收益 > 保护价值 → 提前行权最优。

</details>

**Q2.4** 三期二叉树中，Call 到期 payoff 为 $C_{uuu} = 120$, $C_{uud} = 40$, $C_{udd} = 0$, $C_{ddd} = 0$。风险中性定价公式中 $C_{uud}$ 的系数是：

A. $p^3$  
B. $3p^2(1-p)$  
C. $3p(1-p)^2$  
D. $(1-p)^3$

<details>
<summary>答案与解析</summary>

**B**。$C_{uud}$ = 两次上、一次下。路径数 = $\binom{3}{2} = 3$，每条路径概率 = $p^2(1-p)$。系数 = $3p^2(1-p)$。

</details>

**Q2.5** 外汇期权的二叉树定价中，外国利率 $r_f$ 的作用等价于：

A. 提高 u  
B. 降低 u  
C. 股息率 δ  
D. 行权价 K

<details>
<summary>答案与解析</summary>

**C**。$p_{curr} = \frac{R_d/R_f - d}{u - d} = \frac{e^{(r_d - r_f)h} - d}{u - d}$，与 $p_{div} = \frac{e^{(r-\delta)h} - d}{u - d}$ 完全类似，$r_f \leftrightarrow \delta$。

</details>

---

### 三、计算题

**Q3.1（单期二叉树）** $S=100$, $K=95$, $r=8\%$, $h=0.5$, $u=1.3$, $d=0.8$。

(a) 计算风险中性概率 p  
(b) 计算欧式 Put 的价格  
(c) 若市场 Put 价格 = $8，描述套利策略

<details>
<summary>答案与解析</summary>

**(a)** $R = e^{0.08 \times 0.5} = e^{0.04} = 1.0408$

$p = \frac{1.0408 - 0.8}{1.3 - 0.8} = \frac{0.2408}{0.5} = 0.4816$

**(b)** Payoff：
- $P_u = \max[0, 95 - 130] = 0$
- $P_d = \max[0, 95 - 80] = 15$

$P = \frac{1}{1.0408}[0.4816 \times 0 + 0.5184 \times 15] = \frac{7.776}{1.0408} = \$7.47$

**(c)** 市场价 $8 > 7.47$（Put 被高估）→ 卖出真实 Put、买入合成 Put：

Long Δ 股 + Lend B（合成 Put 多头），Short 真实 Put。

$\Delta = \frac{0 - 15}{100(1.3-0.8)} = -0.3$, $B = \frac{1.3 \times 15 - 0.8 \times 0}{1.0408(1.3-0.8)} = \frac{19.5}{0.5204} = 37.47$

合成 Put = ΔS + B = −30 + 37.47 = 7.47。

套利：Sell Put (+$8) + Buy 合成 (−$7.47) → 立刻赚 **$0.53**。

</details>

**Q3.2（两期二叉树 + 美式）** $S=100$, $K=75$, $R=1.20$, $u=1.5$, $d=0.5$（两期）。

(a) 求欧式 Call 价格  
(b) 美式 Call 是否应提前行权？  
(c) 验证欧式 Put 价格 = 3.125，美式 Put = 6.25

<details>
<summary>答案与解析</summary>

**(a)** $p = \frac{1.20 - 0.5}{1.5 - 0.5} = 0.7$

到期 Call payoff：
- $C_{uu} = \max[0, 225 - 75] = 150$
- $C_{ud} = \max[0, 75 - 75] = 0$
- $C_{dd} = \max[0, 25 - 75] = 0$

$C_u = \frac{0.7 \times 150 + 0.3 \times 0}{1.2} = 87.5$

$C_d = \frac{0.7 \times 0 + 0.3 \times 0}{1.2} = 0$

$C = \frac{0.7 \times 87.5 + 0.3 \times 0}{1.2} = 51.04$

**(b)** 检查各节点行权价值：
- t=0：$S-K = 100-75 = 25 < 51.04$ → 不提前
- t=1 上涨后：$S-K = 150-75 = 75 < 87.5$ → 不提前
- **结论：Call 绝不提前行权（无股息）**

**(c)** 欧式 Put（backward induction）：
- $P_{uu}=0$, $P_{ud}=0$, $P_{dd}=50$
- $P_u = \frac{0.7 \times 0 + 0.3 \times 0}{1.2} = 0$
- $P_d = \frac{0.7 \times 0 + 0.3 \times 50}{1.2} = 12.5$
- $P = \frac{0.7 \times 0 + 0.3 \times 12.5}{1.2} = 3.125$ ✓

美式 Put（每节点 check）：
- t=1 下跌后：$K-dS=75-50=25 > P_d=12.5$ → **提前行权** → $P_d^{Amer}=25$
- $P^{Amer} = \frac{0.7 \times 0 + 0.3 \times 25}{1.2} = 6.25$ ✓

</details>

**Q3.3（波动率敏感性分析）** $S=100$, $K=50$, $R=1.08$。

(a) u=1.2, d=0.95 → 求 Call 价格  
(b) u=1.4, d=0.6 → 求 Call 价格  
(c) u=1.4, d=0.4 → 求 Call 价格  
解释变化原因。

<details>
<summary>答案与解析</summary>

**(a)** $u=1.2, d=0.95$
- $C_u = \max[0, 120-50] = 70$, $C_d = \max[0, 95-50] = 45$
- $p = \frac{1.08 - 0.95}{1.2 - 0.95} = 0.52$
- $C = \frac{0.52 \times 70 + 0.48 \times 45}{1.08} = 53.70$

**(b)** $u=1.4, d=0.6$
- $C_u = 90$, $C_d = 10$
- $p = \frac{1.08 - 0.6}{1.4 - 0.6} = 0.60$
- $C = \frac{0.60 \times 90 + 0.40 \times 10}{1.08} = 53.70$

**(c)** $u=1.4, d=0.4$
- $C_u = 90$, $C_d = 0$
- $p = \frac{1.08 - 0.4}{1.4 - 0.4} = 0.68$
- $C = \frac{0.68 \times 90 + 0.32 \times 0}{1.08} = 56.67$

**解释**：波动率 ↑ → 期权价 ↑（Call 的凸性特征）。(a)→(b) 虽然 u,d 都变极端，但 p 调整使价格不变（巧合）；(b)→(c) d 继续降低使期权更值钱。

</details>

---

### 四、简答题

**Q4.1** 解释为什么风险中性概率 p 可用于定价期权，即使真实世界不是风险中性的。

<details>
<summary>答案与解析</summary>

关键逻辑：
1. **复制策略**证明：期权可用股票 + 债券完美复制 → payoff 确定
2. 无套利 → 复制组合成本 = 期权价格
3. 复制组合定价等价的数学形式：$C = \frac{1}{R}[pC_u + (1-p)C_d]$
4. 这里 $p$ 恰好等于所有投资者风险中性时股价上涨的概率
5. 但**计算本身不需要真实概率** → $p$ 仅是无套利定价的数学工具

本质：期权定价不依赖真实世界概率，因为风险已被对冲掉（通过 Δ）。

</details>

<details>
<summary>答案与解析</summary>

关键逻辑：
1. **复制策略**证明：期权可用股票 + 债券完美复制 → payoff 确定
2. 无套利 → 复制组合成本 = 期权价格
3. 复制组合定价等价的数学形式：$C = \frac{1}{R}[pC_u + (1-p)C_d]$
4. 这里 $p$ 恰好等于所有投资者风险中性时股价上涨的概率
5. 但**计算本身不需要真实概率** → $p$ 仅是无套利定价的数学工具

本质：期权定价不依赖真实世界概率，因为风险已被对冲掉（通过 Δ）。

</details>

---

## 本章公式速查

| 公式 | 含义 |
|---|---|
| $p = \frac{R-d}{u-d}$ | 风险中性概率（无股息） |
| $\Delta = \frac{C_u - C_d}{S(u-d)}$ | 对冲比率（无股息） |
| $C = \frac{1}{R}[pC_u + (1-p)C_d]$ | 单期期权定价 |
| $C = \frac{p^2C_{uu} + 2p(1-p)C_{ud} + (1-p)^2C_{dd}}{R^2}$ | 两期定价通式 |
| $p_{div} = \frac{R/\theta - d}{u-d}$ | 含股息率 δ，θ = $e^{\delta h}$ |
| $p_{curr} = \frac{R_d/R_f - d}{u-d}$ | 外汇期权 |
| $p_{future} = \frac{1-d}{u-d}$ | 期货期权 |
| $C_{Amer} = \max[Immediate\ Ex,\ Continuation]$ | 美式期权定价规则 |
| $u > R > d$ | 无套利必要条件 |
