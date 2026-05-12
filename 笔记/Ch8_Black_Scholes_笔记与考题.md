# 第 8 章：Black-Scholes Model（布莱克-斯科尔斯模型）

**课程**：FIN4110: Options and Futures, CUHK(SZ)  
**授课**：Amy Li, 2025-2026  

---

## 一、从二叉树到 Black-Scholes

### 1.1 B-S 模型是二叉树的极限情况

- 当 $n \to \infty$（步数无限）→ 连续复利收益率 $\ln(S_T/S)$ → **正态分布**
- 到期股价 $S_T$ → **对数正态分布**（$S_T \geq 0$，无上限）

### 1.2 二叉树的一致性条件

为确保 n 步树匹配连续时间的均值和方差：

$\ln u = \frac{T}{n}\mu + \sqrt{\frac{T}{n}} \cdot \sqrt{\frac{1-q}{q}} \cdot \sigma$

$\ln d = \frac{T}{n}\mu - \sqrt{\frac{T}{n}} \cdot \sqrt{\frac{q}{1-q}} \cdot \sigma$

单期无风险收益率：$R = e^{rT/n}$

---

## 二、Black-Scholes 定价公式

### 2.1 5 个输入参数

| 参数 | 含义 | 常见获取方式 |
|---|---|---|
| **S** | 标的资产现价 | 市场报价 |
| **K** | 行权价 | 合约规定 |
| **T** | 到期时间（年） | 合约规定 |
| **r** | 连续复利无风险利率 | T-Bill 利率 |
| **σ** | 连续复利收益率年化标准差 | 历史数据估算/隐含 |

### 2.2 欧式看涨期权（European Call）

$C = S \cdot N(d_1) - K e^{-rT} \cdot N(d_2)$

$d_1 = \frac{\ln(S/K) + (r + \sigma^2/2)T}{\sigma\sqrt{T}}$

$d_2 = d_1 - \sigma\sqrt{T}$

**BS 公式 = 二叉树复制形式的延续**：

$C = \underbrace{N(d_1)}_{\Delta_{call}} \cdot S + \underbrace{(-K e^{-rT} N(d_2))}_{B_{call}}$

> **$N(x)$** = 标准正态累积分布函数（Excel: `NORM.S.DIST(x, TRUE)`）
> 
> $N(0) = 0.5$, $N(-\infty) = 0$, $N(+\infty) = 1$, 如 $N(0.3) = 0.6179$

```
N(x) 示意：

     N(x)
  1.0 ┤              ┌──────
      |           ╱╱
  0.5 ┤        ╱╱
      |     ╱╱  面积 = N(x) = P(Z ≤ x)
    0 ┤═══╱══════════════→ x
          0
```

### 2.3 欧式看跌期权（European Put）

由 Put-Call Parity 导出：

$P = C - S + K e^{-rT} = K e^{-rT} \cdot N(-d_2) - S \cdot N(-d_1)$

复制形式：$\Delta_{put} = N(d_1) - 1 = -N(-d_1)$, $\quad B_{put} = K e^{-rT} N(-d_2)$

---

## 三、BS 公式的扩展

### 3.1 含连续股息率 δ

$C = S e^{-\delta T} N(d_1) - K e^{-rT} N(d_2)$

$P = K e^{-rT} N(-d_2) - S e^{-\delta T} N(-d_1)$

$d_1 = \frac{\ln(S e^{-\delta T}/K) + (r + \sigma^2/2)T}{\sigma\sqrt{T}} = \frac{\ln(S/K) + (r - \delta + \sigma^2/2)T}{\sigma\sqrt{T}}$

### 3.2 外汇期权

$r_f$ = 外国利率，$r_d$ = 本国利率（$r_f$ 替代 δ，$r_d$ 替代 r）：

$C = S e^{-r_f T} N(d_1) - K e^{-r_d T} N(d_2)$

$d_1 = \frac{\ln(S/K) + (r_d - r_f + \sigma^2/2)T}{\sigma\sqrt{T}}$

### 3.3 期货期权

S = 期货价格 F（$S e^{-rT}$ 项 → 反映期货零成本进入）：

$C = F e^{-rT} N(d_1) - K e^{-rT} N(d_2)$

$d_1 = \frac{\ln(F/K) + (\sigma^2/2)T}{\sigma\sqrt{T}}$

**四种 BS 公式对照**：

| 类型 | $d_1$ 的分子中 drift 项 | 折现因子 |
|---|---|---|
| 无股息 | $r + \sigma^2/2$ | $S$, $K e^{-rT}$ |
| 股息率 δ | $r - \delta + \sigma^2/2$ | $S e^{-\delta T}$, $K e^{-rT}$ |
| 外汇 | $r_d - r_f + \sigma^2/2$ | $S e^{-r_f T}$, $K e^{-r_d T}$ |
| 期货 | $\sigma^2/2$（无 r！） | $F e^{-rT}$, $K e^{-rT}$ |

---

## 四、希腊字母（Greeks）— 风险管理核心

### 4.1 Delta（Δ）— 一阶敏感度

$\Delta = \frac{\partial C}{\partial S}$

| 头寸 | Delta 公式 | 范围 |
|---|---|---|
| **Call Δ** | $\Delta_{call} = N(d_1)$ | (0, 1) |
| **Put Δ** | $\Delta_{put} = N(d_1) - 1$ | (−1, 0) |
| **Stock** | 1 | — |
| **Bond** | 0 | — |

**组合 Delta**：$\Delta_{portfolio} = \sum N_i \cdot \Delta_i$

**Delta 中性**：$\sum N_i \Delta_i = 0$（股价小幅变动 → 组合价值不变）

### 4.2 Delta 对冲示例（重点计算）

卖出 1 份 Call：$S=40$, $K=40$, $T=0.5$, $r=7\%$, $\sigma=30\%$

BS 价 = $4.05$，$\Delta_{call} = 0.61$

**做 Delta 中性**：$n_c \cdot \Delta_{call} + n_s \cdot \Delta_S = -1 \times 0.61 + n_s \times 1 = 0 \Rightarrow n_s = 0.61$

→ 做空 1 份 Call + 做多 0.61 股

初始投入：$1 \times 4.05 - 0.61 \times 40 = -\$20.35$（支付）

**对冲效果**：

| 股价变化 | 到期组合值 | 净损益 | 不对冲损益 |
|---|---|---|---|
| +$1 (→$41) | $−4.68 + 0.61 \times 41 = \$20.33$ | **−$0.02** | −$3.54 (87%) |
| −$1 (→$39) | $−3.47 + 0.61 \times 39 = \$20.34$ | **−$0.01** | +$2.42 (60%) |
| +$5 (→$45) | $−7.59 + 0.61 \times 45 = \$19.86$ | **−$0.49** | −$3.54 |
| −$5 (→$35) | $−1.63 + 0.61 \times 35 = \$19.74$ | **−$0.61** | +$2.42 |

> Delta 对冲大幅降低风险：±$5 变动 → 对冲后仅 2.5%−3% 损益 vs. 不对冲 60%−87%

### 4.3 动态 Delta 对冲

Δ 随 S 和剩余时间变化 → 需要持续调仓（rebalancing）。

每个调仓周期：期权端盈亏 + 股票端盈亏 − 利息费用 = 净利润

### 4.4 Gamma（Γ）— 二阶敏感度

$\Gamma = \frac{\partial \Delta}{\partial S} = \frac{\partial^2 C}{\partial S^2}$

- 股价变动 $1 → Δ 变动 Γ
- **Long Call/Put → Γ > 0**（切线在曲线下方——有利）
- **Short Call/Put → Γ < 0**（切线在曲线上方——不利）
- 股票 Γ = 0；债券 Γ = 0
- 相同参数的 Call 和 Put **Gamma 相同**

```
Gamma 的正负：

  C ↑                  C ↑
  |    ╱─ (切线)        |  ╱
  |  ╱  曲线在切线       |╱── (切线)
  |╱   下方              |  曲线在切线上方
  +──────→ S           +──────→ S
  Long: Γ > 0           Short: Γ < 0
```

### 4.5 Delta-Gamma 对冲

需要**两项工具**：引入另一期权使 Γ = 0，再用股票使 Δ = 0。

**示例**：卖出 1 份 K=40 Call，买入 $1.2408$ 份 K=45 Call + 买入 $0.1749$ 股股票 → Δ = Γ = 0。

| | K=40 Call | K=45 Call | 组合（卖 40C + 买 1.2408×45C） |
|---|---|---|---|
| Δ | 0.5825 | 0.3285 | −0.5825 + 1.2408×0.3285 = **−0.1749** |
| Γ | 0.0651 | 0.0524 | −0.0651 + 1.2408×0.0524 = **0** |

再买 0.1749 股 → Δ 对冲至 0。

### 4.6 Theta（Θ）— 时间衰减

$\Theta = \frac{\partial C}{\partial t}$（通常以每天衰减量表示）

- **Call Θ 始终为负**：时间流逝 → 时间价值 ↓ + 保护价值 ↓
- **Put Θ 可正可负**：深度 ITM 时可能为正
- ATM 期权 Theta 绝对值最大（时间价值最高处）

### 4.7 Vega（ν）— 波动率敏感度

$\nu = \frac{\partial C}{\partial \sigma}$

- 波动率 ↑ → 期权价 ↑（Call 和 Put 都受益）
- **ATM 期权 Vega 最大**（对 σ 最敏感）
- 相同参数 Call 和 Put 的 Vega 相同

### 4.8 Rho（ρ）— 利率敏感度

$\rho = \frac{\partial C}{\partial r}$

- Call: ρ > 0（利率 ↑ → PV(K) ↓ → 借钱买股成本 ↑ → Call ↑）
- Put: ρ < 0
- 期权价格对利率**不太敏感**

---

## 五、隐含波动率与波动率微笑

### 5.1 隐含波动率（Implied Volatility）

已知市场价 $C_{market}$ + S, K, T, r → 反解出 σ → **IV**

- **ATM 期权的 IV 最可靠**（Vega 最大 → 价格对 σ 最敏感）
- 同标的不同 K 的期权 IV 不同（违反 BS 假设）

### 5.2 波动率假笑/偏斜（Volatility Smirk）

在 S&P 500 期权中：
- BS **低估** OTM Put（→ IV 偏高）
- BS **高估** OTM Call（→ IV 偏低）
- 呈现**偏斜**（smirk，非对称微笑）

```
BS 隐含波动率偏斜：

  IV ↑
    | ╲
    |   ╲＿＿＿
    |         ╲
    +────────────→ K
   OTM Put   ATM   OTM Call
  
  (BS 假设平坦的 IV，但现实是向右下倾斜)
```

> **原因**：市场对暴跌风险定价更高（crashophobia） → OTM Put 更贵 → 隐含波动率更高

---

## 六、BS 模型局限性

| 局限 | 影响 | 应对 |
|---|---|---|
| **交易成本**（无法连续交易） | 完美复制不可行 | 用 Greeks 管理风险 |
| **随机利率** | 影响小（期权对 r 不敏感） | 使用合约期内平均利率 |
| **股价跳跃**（新闻、危机） | 肥尾 → BS 低估极端事件 | Jump-diffusion 模型 |
| **随机波动率** | BS 假设 σ 恒定 | Stochastic vol 模型（如 Heston） |

> 当前研究前沿：开发结构性模型来解释和预测 smirk 形态 → Wall Street 用于波动率套利。

---

## 核心概念辨析

| 概念 | 辨析要点 |
|---|---|
| **$d_1$ vs. $d_2$** | $d_1$ 含 $\sigma^2/2$（漂移 + 波动）；$d_2 = d_1 - \sigma\sqrt{T}$（漂移） |
| **$N(d_1)$ vs. $N(d_2)$** | $N(d_1)$ = Δ_call；$N(d_2)$ = 风险中性下行权概率 |
| **Delta 对冲 vs. Delta-Gamma 对冲** | Δ 对冲仅一阶保护；Δ-Γ 对冲二阶也保护（需两工具） |
| **Vega 最大处** | ATM（平价期权对波动率最敏感） |
| **隐含波动率 vs. 历史波动率** | IV 是市场对未来 σ 的预期（前瞻）；历史是过去数据 |
| **波动率 Smile vs. Smirk** | Smile 对称（外汇市场）；Smirk 偏斜（股票指数市场） |

---

## 【模拟考题】

### 一、概念判断题（True/False）

**Q1.1** BS 模型中，$N(d_2)$ 表示风险中性测度下期权被行权的概率。

<details>
<summary>答案与解析</summary>

**True**。$N(d_2) = P^Q(S_T > K)$ = 风险中性下行权概率。而 $N(d_1)$ 包含 $\sigma^2/2$ 调整，不等同于行权概率。

</details>

**Q1.2** Call 的 Delta 始终在 0 到 1 之间。

<details>
<summary>答案与解析</summary>

**True**。$\Delta_{call} = N(d_1) \in (0, 1)$。极端情况：深度 ITM → Δ → 1；深度 OTM → Δ → 0。

</details>

**Q1.3** 相同参数的欧式 Call 和 Put 的 Gamma 相等。

<details>
<summary>答案与解析</summary>

**True**。由 P-C Parity: $C - P = S - Ke^{-rT}$，对 S 求二阶导 → $\Gamma_C = \Gamma_P$。

</details>

**Q1.4** BS 模型假设下，同一标的同一到期日的所有期权应具有相同的隐含波动率。

<details>
<summary>答案与解析</summary>

**True**（在 BS 假设下）。BS 假设 σ 恒定 → 所有 K 的 IV 应相同。但**现实中**存在波动率微笑/偏斜 → σ 随 K 变化 → BS 假设被违反。

</details>

**Q1.5** Theta 对于 Call 和 Put 始终为负。

<details>
<summary>答案与解析</summary>

**False**。Call Θ 始终为负，但**深度 ITM 的 Put Θ 可能为正**（时间流逝 → 越接近到期 → 提前行权的机会成本降低 → Put 价值相对上升）。

</details>

---

### 二、单选题（Multiple Choice）

**Q2.1** BS 公式中，$d_1$ 的表达式是：

A. $\frac{\ln(S/K) + (r - \sigma^2/2)T}{\sigma\sqrt{T}}$  
B. $\frac{\ln(S/K) + (r + \sigma^2/2)T}{\sigma\sqrt{T}}$  
C. $\frac{\ln(S/K) + rT}{\sigma\sqrt{T}}$  
D. $\frac{\ln(S/K) + \sigma^2 T/2}{\sigma\sqrt{T}}$

<details>
<summary>答案与解析</summary>

**B**。$d_1 = \frac{\ln(S/K) + (r + \sigma^2/2)T}{\sigma\sqrt{T}}$。注意是 **+** $\sigma^2/2$（不是减）。

</details>

**Q2.2** 某 Call 的 Delta = 0.5825, Gamma = 0.0651。股价突然上涨 $2，新的 Delta 约为：

A. 0.5825  
B. 0.6476  
C. 0.7127  
D. 0.5174

<details>
<summary>答案与解析</summary>

**C**。$\Delta_{new} \approx \Delta_{old} + \Gamma \times \Delta S = 0.5825 + 0.0651 \times 2 = 0.5825 + 0.1302 = 0.7127$

</details>

**Q2.3** 在 S&P 500 期权市场中，波动率偏斜（smirk）体现为：

A. OTM Call 的 IV 高于 ATM  
B. OTM Put 的 IV 高于 ATM  
C. 所有期权的 IV 都相等  
D. ITM Call 的 IV 最低

<details>
<summary>答案与解析</summary>

**B**。S&P 500 smirk = OTM Put 的 IV 最高（市场对暴跌的恐惧定价更高）。BS 低估 OTM Put。

</details>

**Q2.4** Vega 在哪个区域最大？

A. 深度 ITM  
B. ATM  
C. 深度 OTM  
D. 所有区域相同

<details>
<summary>答案与解析</summary>

**B**。ATM 期权的时间价值最大 → 波动率变动对期权价影响最大 → Vega 最大。

</details>

**Q2.5** 对于含连续股息率 δ 的 BS 公式，$d_1$ 分子中的 drift 项为：

A. $r + \sigma^2/2$  
B. $r - \delta$  
C. $r - \delta + \sigma^2/2$  
D. $\delta - r + \sigma^2/2$

<details>
<summary>答案与解析</summary>

**C**。含股息时 $d_1 = \frac{\ln(S/K) + (r - \delta + \sigma^2/2)T}{\sigma\sqrt{T}}$，股息降低有效增长率。

</details>

---

### 三、计算题

**Q3.1（BS 公式计算）** $S=40$, $K=50$, $T=0.5$, $r=10\%$, $\sigma=30\%$。

(a) 计算 $d_1$ 和 $d_2$  
(b) 使用 $N(d_1) \approx 0.3557$, $N(d_2) \approx 0.2643$，计算 Call 价格  
(c) 计算 Put 价格

<details>
<summary>答案与解析</summary>

**(a)**
$d_1 = \frac{\ln(40/50) + (0.10 + 0.09/2) \times 0.5}{0.30 \times \sqrt{0.5}}$

$= \frac{-0.2231 + 0.0725}{0.2121} = \frac{-0.1506}{0.2121} = -0.71$

$d_2 = -0.71 - 0.2121 = -0.922$

**(b)**
$C = 40 \times 0.3557 - 50 \times e^{-0.05} \times 0.2643$

$= 14.228 - 50 \times 0.9512 \times 0.2643 = 14.228 - 12.570 = \$1.658$

**(c)** 用 P-C Parity:
$P = C - S + Ke^{-rT} = 1.658 - 40 + 47.56 = \$9.218$

</details>

**Q3.2（Delta 对冲）** 你卖出 100 份 Call（每份对应 100 股），参数同 Q3.1。每个 Call 的 Δ = 0.3557。

(a) 要做 Delta 中性，需要持有多少股股票？  
(b) 初始投资是多少？  
(c) 如果股价第二天涨到 $41（Δ 变为 0.40），需要如何调仓？

<details>
<summary>答案与解析</summary>

**(a)**
$n_c \cdot \Delta_c + n_s \cdot 1 = 0$

$-100 \times 0.3557 + n_s = 0 \Rightarrow n_s = 35.57$ 股（每份期权对应 100 股）

总股数 = $35.57 \times 100 = 3{,}557$ 股

**(b)** 初始现金流 = 卖 Call 收入 − 买股成本

$= 100 \times 100 \times 1.658 - 3{,}557 \times 40 = 16{,}580 - 142{,}280 = -\$125{,}700$（净支出）

**(c)** 新 Δ = 0.40 → 需持有 $100 \times 0.40 = 40$ 股/份 → 共 4000 股

需**增持** $4000 - 3557 = 443$ 股

</details>

**Q3.3（Greeks 符号分析）** S=50, K=50, T=1 的欧式 Call 和 Put。判断各 Greeks 的正负，并分析如果股价下跌 30%（→ S=35），各 Greeks 如何变化。

<details>
<summary>答案与解析</summary>

| Greek | Call 符号 | Put 符号 | S↓30% 后 Call 变化 | S↓30% 后 Put 变化 |
|---|---|---|---|---|
| **Δ** | +（0~1） | −（−1~0） | ↓（从 ~0.5 降至 ~0.1） | ↓（从 −0.5 降至 −0.9，更负） |
| **Γ** | + | + | ↓（远离 ATM → Γ 减小） | ↓（远离 ATM → Γ 减小，Call=Put） |
| **Θ** | − | 可正可负 | 绝对值↓（远离 ATM → Θ 绝对值↓） | 从负→可能正（深度 ITM） |
| **ν** | + | + | ↓（远离 ATM → Vega 减小） | ↓（远离 ATM → Vega 减小） |

**解释**：

- Δ_call：S↓ → 更 OTM → Δ → 0
- Δ_put：S↓ → 更 ITM → Δ → −1
- Γ：S = K 时最大 → 移离 ATM → Γ 下降
- Θ_call：始终为负，|Θ| ATM 最大 → 远离 → |Θ| 减小
- Θ_put：深度 ITM 可能变正（利息收益 > 时间衰减）
- ν：ATM 最大 → 远离 → 减小

</details>

---

### 四、简答题

**Q4.1** 用 BS 公式推导证明 Put-Call Parity 成立。

<details>
<summary>答案与解析</summary>

$C - P = [S N(d_1) - K e^{-rT} N(d_2)] - [K e^{-rT} N(-d_2) - S N(-d_1)]$

$= S[N(d_1) + N(-d_1)] - K e^{-rT}[N(d_2) + N(-d_2)]$

由于标准正态分布的对称性：$N(x) + N(-x) = 1$

$C - P = S \times 1 - K e^{-rT} \times 1 = S - K e^{-rT}$

因此：$C + K e^{-rT} = P + S$ ✓

</details>

**Q4.2** 解释为什么在负利率环境下，"持有美式看跌期权至到期"不一定是最优策略。

<details>
<summary>答案与解析</summary>

正常（正利率）环境：提前行权 Put → 收到 K → 赚取利息 → 可能是最优的。

**负利率**环境（r < 0）：
- 提前行权 → 收到 K → 但存银行要**付利息**（负利率）→ 不如以后收 K
- 持有现金本身有存储成本
- → 延迟行权更优 → 持有至到期

因此原说法："负利率时持有至到期总是占优" → **True**（因为提前行权的利息动机消失甚至反转）。

</details>

**Q4.3** 解释波动率微笑/偏斜的形成原因，以及为什么这在 BS 框架下是"异常"的。

<details>
<summary>答案与解析</summary>

**为什么是"异常"**：BS 假设 σ 为**常数** → 所有 K 的 IV 应相同（等于 σ）→ 但现实不是。

**形成原因**：
1. **暴跌恐惧**（Crashophobia）：1987 年崩盘后，投资者对暴跌定价更高 → OTM Put 更贵 → IV 更高
2. **杠杆效应**：股价跌 → 杠杆率 ↑ → 波动率 ↑ → OTM Put 的 IV 应更高
3. **跳跃风险**：BS 的对数正态假设低估了极端负收益的概率（肥尾）→ OTM Put 被低估 → 市场定价更高

**Wall Street 应用**：通过 smirk 模式开发结构性模型 → 识别定价错误 → 波动率套利。

</details>

---

## 本章公式速查

| 公式 | 含义 |
|---|---|
| $C = S N(d_1) - K e^{-rT} N(d_2)$ | BS Call（无股息） |
| $P = K e^{-rT} N(-d_2) - S N(-d_1)$ | BS Put（无股息） |
| $d_1 = \frac{\ln(S/K) + (r + \sigma^2/2)T}{\sigma\sqrt{T}}$ | d₁ 定义 |
| $d_2 = d_1 - \sigma\sqrt{T}$ | d₂ 定义 |
| $\Delta_{call} = N(d_1)$ | Call Delta |
| $\Delta_{put} = N(d_1) - 1$ | Put Delta |
| $\Delta_{portfolio} = \sum N_i \Delta_i$ | 组合 Delta |
| $\Gamma = \frac{\partial \Delta}{\partial S}$ | Gamma |
| $\Theta = \frac{\partial C}{\partial t}$ | Theta（通常 < 0） |
| $\nu = \frac{\partial C}{\partial \sigma}$ | Vega（ATM 最大） |
| $\rho = \frac{\partial C}{\partial r}$ | Rho（影响较小） |
