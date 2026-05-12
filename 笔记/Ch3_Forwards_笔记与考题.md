# 第 3 章：Forward Pricing（远期合约定价）

**课程**：FIN4110: Options and Futures, CUHK(SZ)  
**授课**：Amy Yazhu Li, 2025-2026  

---

## 一、无套利远期定价——无分红情形

### 1.1 基本问题

要在时刻 T 拥有 1 股 IBM 股票，有两种方式：

| 方式 | t 时刻支付 | T 时刻收到 |
|---|---|---|
| **直接买入**（Outright Purchase） | $S_t$ | 1 股 |
| **远期多头**（Long Forward） | $0$ | 支付 $F_{t,T}$ 获得 1 股 |

**公平远期价格**（Fair Forward Price）：使两种方式无差异的价格。

### 1.2 无套利定价公式

$F_{t,T} = S_t \cdot e^{r(T-t)}$

远期价格 = 现货价格的终值（Future Value of Spot Price）。

**示例**：$S_t = \$50$, $r = 5\%$, $T − t = 1$ 年

$F = 50 \times e^{0.05} = \$52.56$

### 1.3 Cash-and-Carry 套利（F 偏高时）

当 $F_{t,T} > S_t \cdot e^{r(T-t)}$ 时：

| 操作 | t 时刻现金流 | T 时刻现金流 |
|---|---|---|
| **卖空远期**（Short Forward） | $0$ | $+F_{t,T}$ |
| **买入现货**（Buy Spot） | $−S_t$ | — |
| **借款**（Borrow at r） | $+S_t$ | $−S_t \cdot e^{r(T-t)}$ |
| **合计** | **$0$** | $F_{t,T} − S_t \cdot e^{r(T-t)} > 0$ |

```
Cash-and-Carry 流程图：

  t 时刻:                           T 时刻:
  借入 $S_t ──→ 买入现货           交割远期 ←── 收到 $F
                    │                 ↑
                    └──持有─────────→┘
  净现金流 = $0                     净现金流 = F - S·e^{rT} > 0 ✓ 套利
```

### 1.4 Reverse Cash-and-Carry 套利（F 偏低时）

当 $F_{t,T} < S_t \cdot e^{r(T-t)}$ 时：

| 操作 | t 时刻现金流 | T 时刻现金流 |
|---|---|---|
| **买入远期**（Long Forward） | $0$ | $−F_{t,T}$ |
| **卖空现货**（Short Spot） | $+S_t$ | — |
| **贷出**（Lend at r） | $−S_t$ | $+S_t \cdot e^{r(T-t)}$ |
| **合计** | **$0$** | $S_t \cdot e^{r(T-t)} − F_{t,T} > 0$ |

---

## 二、日历价差（Calendar Spreads）

同一资产、不同到期日 $T_1 < T_2$ 的远期价格关系：

$F_{t,T_2} = e^{r(T_2 - T_1)} \cdot F_{t,T_1}$

```
操作：买入 T₁ 远期 + 卖出 T₂ 远期

  t ──────── T₁ ──────── T₂
  支出现金 F(T₁)    收到 F(T₂)
              ├── 相当于 T-bill ──┤
              F(T₂) = F(T₁) × e^{r(T₂−T₁)}
```

---

## 三、远期价格是否为未来现货价的无偏估计？

**答案：不是**（Forward price is a biased predictor）。

$E_0[Profit_{long}] = E_0[S_1] - F_{0,1} = (1+\alpha)S_0 - (1+R)S_0 = (\alpha - R)S_0$

其中 $\alpha$ = 股票期望收益率，$R$ = 无风险利率。

$\alpha = \underbrace{R}_{\text{时间补偿}} + \underbrace{(\alpha - R)}_{\text{风险补偿 (risk premium)}}$

- 远期合约零初始投资 → 只能赚取标的资产的**风险溢价**（risk premium）
- 如果 $\alpha > R$（通常如此），远期价格**低估**了未来现货价

---

## 四、交易成本与无套利区域

现实中有：
- Bid-Ask 价差：$S_b < S_a$, $F_b < F_a$
- 借贷利差：$r_b > r_l$（借入利率 > 贷出利率）
- 每笔交易成本：$k$（远期和现货各收一次）

**无套利区域**（No-Arbitrage Region）：

$(S_0^b - 2k) \cdot e^{r_l T} < F_{0,T} < (S_0^a + 2k) \cdot e^{r_b T}$

```
无套利区域示意：

  低边界 ←────── 无套利区域 ──────→ 高边界
  (S_b-2k)e^{r_lT}              (S_a+2k)e^{r_bT}
  
  交易成本越大 → 区域越宽 → 套利越困难
```

---

## 五、有分红时的远期定价

### 5.1 离散分红（Discrete Dividends）

已知在时刻 $t'$（到期前）将支付红利 $D$：

$F_{t,T} = e^{r(T-t)}S_t - D \cdot e^{r(T-t')}$

**逻辑**：买入现货的资金成本 = $S_t \cdot e^{r(T-t)}$，但期间收到红利 D 可再投资至 T 时刻价值 $D \cdot e^{r(T-t')}$。

### 5.2 连续分红（Continuous Dividend Yield） — 重点

设 $\delta$ 为**连续复利股息率**（continuously compounded dividend yield）。

**关键推导**：
- 今天买 $e^{-\delta(T-t)}$ 股 → 红利再投资 → T 时刻恰好有 1 股
- 成本 = $S_t \cdot e^{-\delta(T-t)}$

**远期定价公式**：

$F_{t,T} = S_t \cdot e^{(r-\delta)(T-t)}$

**计算 $\delta$ 的方法**：
1. 年股息率 $d = D_{annual} / S$
2. $\delta = \ln(1 + d)$

**示例**：MSFT 股价 $25.84，年股息 $0.36 → $d = 0.36/25.84 = 1.40\%$ → $\delta = \ln(1.014) = 1.39\%$

**红利再投资效应**：
- 持有 $T-t$ 年：1 股 → $e^{\delta(T-t)}$ 股
- 要恰好得 1 股：买 $e^{-\delta(T-t)}$ 股

---

## 六、股指期货（Stock Index Futures）

### 6.1 S&P 500 指数

$I_t = \frac{\sum_{i=1}^{500} n_i P_i}{constant}$

- 指数**不计股息**（dividend-exclusive）
- 合约乘数：**$250 × 指数点位**

### 6.2 股指期货盈亏

$Profit_{buyer} = 250 \times (I_T - F_{t,T})$

$Profit_{seller} = 250 \times (F_{t,T} - I_T)$

**示例**：$F_{t,T} = 1260$, $I_T = 1250$
- 买方亏损：$250 \times (1250 - 1260) = -\$2{,}500$
- 卖方盈利：$+\$2{,}500$

### 6.3 定价公式

忽略盯市差异，假设指数支付**连续股息率** $\delta$：

$F_{t,T} = I_t \cdot e^{(r-\delta)(T-t)}$

日历价差：$F_{t,T_2} = F_{t,T_1} \cdot e^{(r-\delta)(T_2 - T_1)}$

### 6.4 指数套利（Index Arbitrage）

**示例**：$I_t = 1400$, $r = 6\%$, $\delta = 2\%$, $T=1$

公平价格：$F = 1400 \cdot e^{(0.06-0.02)\times 1} = 1457.13$

若市场期货价跌至 **1420**（被低估）→ 做 **Reverse Cash-and-Carry**：

| 操作 | t 时刻 | T 时刻 |
|---|---|---|
| 卖空指数（买入 $250 \times I \times e^{-\delta T}$） | $+250 \times 1400 \times e^{-0.02}$ | $−250 \times I_T$ |
| 买入期货 | 0 | $250 \times (I_T - 1420)$ |
| 贷出资金 | $−250 \times 1400 \times e^{-0.02}$ | $+364{,}283.8$ |
| **合计** | **0** | $364{,}283.8 - 250 \times 1420 = \$9{,}283.77$ |

---

## 七、用股指期货对冲

### 7.1 完美对冲（Perfect Hedge）

持有指数组合 + 担心下跌 → **Short Index Futures**

| | S₁ = 1300 | S₁ = 1500 |
|---|---|---|
| 持有组合 @1400 | $1300 | $1500 |
| Short Futures @1450 | $1450 − 1300 = +150 | $1450 − 1500 = −50 |
| **Total** | **$1450** | **$1450** |

→ 组合价值锁定为 $1450！

### 7.2 不完美对冲（Imperfect Hedge）— 重点计算

当组合与指数**不完全相关**时：

**最优对冲比率**（最小方差）：

$H^* = -\frac{I_p}{N} \cdot \frac{Cov(r_p, r_{S\&P})}{\sigma_{S\&P}^2} = -\frac{I_p}{N} \cdot \beta_p$

其中：
- $I_p$ = 组合市值
- $N$ = 一份期货合约的名义价值 = 指数点位 × $250
- $\beta_p$ = 组合相对于 S&P 500 的 Beta

**对冲后方差**：

$\sigma_{hedged}^2 = \sigma_p^2 \cdot I_p^2 \cdot (1 - \rho^2)$

其中 $\rho$ 为组合与指数的相关系数。

**示例**：Microsoft 组合 $1 亿，$\beta = 1.3$，S&P 500 指数 = 1100

$H^* = -\frac{100{,}000{,}000}{1100 \times 250} \times 1.3 = -472.73 \approx -473$ 份合约（做空）

---

## 八、外汇期货（Currency Futures）

### 8.1 基本思路

外币 = 支付"外国利率"股息的资产

$F_{t,T} = P_t \cdot e^{(r_d - r_f)(T-t)}$

其中：
- $P_t$ = 即期汇率（单位外币的本币价格，如 $1.20/€）
- $r_d$ = 本国无风险利率（domestic rate）
- $r_f$ = 外国无风险利率（foreign rate，类比股息率）

### 8.2 定价逻辑

- 若 $r_d > r_f$：本币利率更高 → 远期汇率**高于**即期汇率（远期溢价）
- 若 $r_d < r_f$：外币利率更高 → 远期汇率**低于**即期汇率（远期贴水）

**示例**：$P_t = 0.9$, $r_d = 5\%$, $r_f = 3\%$, $T = 2$

$F_{0,2} = 0.9 \times e^{(0.05-0.03)\times 2} = 0.93673$

---

## 核心概念辨析

| 概念 | 辨析要点 |
|---|---|
| **Cash-and-Carry vs. Reverse C&C** | F 偏高 → Short F + Buy S + Borrow；F 偏低 → Long F + Short S + Lend |
| **离散分红 vs. 连续分红** | 离散：$F = S \cdot e^{rT} - D \cdot e^{r(T-t')}$；连续：$F = S \cdot e^{(r-\delta)T}$ |
| **$r - \delta$ vs. $r_d - r_f$** | 股票：扣除股息率；外汇：扣除外国利率 |
| **完美对冲 vs. beta 对冲** | $\rho = 1$ 时用 1:1；$\rho \neq 1$ 时用 $H^* = -\frac{I_p}{N} \cdot \beta$ |
| **远期价格 vs. 预期未来现货价** | 远期不是无偏预测，差额 = 风险溢价 $\alpha - R$ |

---

## 【模拟考题】

### 一、概念判断题（True/False）

**Q1.1** 远期价格等于未来现货价格的期望值。

<details>
<summary>答案与解析</summary>

**False**。远期价格是未来现货价的**有偏预测**（biased predictor）。偏误大小为风险溢价 $\alpha - R$，因为远期零投资只能获得风险溢价。

</details>

**Q1.2** 当股息率 $\delta$ 增加时，远期价格上升。

<details>
<summary>答案与解析</summary>

**False**。$F = S \cdot e^{(r-\delta)T}$，$\delta \uparrow$ → $r - \delta \downarrow$ → $F \downarrow$。股息越高，持有现货的收益越大，远期价越低。

</details>

**Q1.3** 交易成本的存在使无套利区域变窄。

<details>
<summary>答案与解析</summary>

**False**。交易成本使套利更难执行 → 无套利区域**变宽**，而非变窄。

</details>

**Q1.4** 对冲后方差 $\sigma_{hedged}^2 = \sigma_p^2 \cdot I_p^2 \cdot (1-\rho^2)$，因此 $\rho = 1$ 时对冲效果最好（方差 = 0）。

<details>
<summary>答案与解析</summary>

**True**。$\rho = 1$ 时 $1-\rho^2 = 0$，对冲后完全消除风险。$\rho = 0$ 时对冲效果最差。

</details>

**Q1.5** 外汇期货定价中，外国无风险利率的角色类似股票远期定价中的股息率。

<details>
<summary>答案与解析</summary>

**True**。公式 $F = P \cdot e^{(r_d - r_f)T}$ 与 $F = S \cdot e^{(r-\delta)T}$ 形式完全一致，$r_f$ 对应 $\delta$。因为持有外币可赚取 $r_f$ 利息，类似股票分红。

</details>

---

### 二、单选题（Multiple Choice）

**Q2.1** 当前股价 $50，无风险利率 5%（连续复利），6 个月远期价格应为：

A. $50.00  
B. $51.27  
C. $52.56  
D. $51.25

<details>
<summary>答案与解析</summary>

**B**。$F = 50 \times e^{0.05 \times 0.5} = 50 \times e^{0.025} = 50 \times 1.0253 = \$51.27$

注意：C（$52.56）是 1 年期的价格。

</details>

**Q2.2** 一年期远期价格 $F = 1457$，实际市场交易价格为 1420。套利者应该：

A. 买入远期 + 卖空现货 + 贷出资金  
B. 卖出远期 + 买入现货 + 借入资金  
C. 买入远期 + 买入现货 + 借入资金  
D. 卖出远期 + 卖空现货 + 贷出资金

<details>
<summary>答案与解析</summary>

**A**。$F_{market} < F_{fair}$ → 远期被低估 → 做 Reverse C&C：买入便宜远期、卖空现货、贷出资金。

</details>

**Q2.3** S&P 500 指数 = 1200，初始保证金 10%。买入 4 份期货合约需要的保证金是多少？

A. $120,000  
B. $150,000  
C. $250,000  
D. $300,000

<details>
<summary>答案与解析</summary>

**A**。名义价值 = $1200 × \$250 × 4 = \$1{,}200{,}000$。保证金 = $10\% × 1{,}200{,}000 = \$120{,}000$。

</details>

**Q2.4** 组合市值 $500 万，$\beta = 0.8$，S&P 500 = 1000。用 S&P 500 期货对冲需要多少份合约？

A. −20  
B. −16  
C. −40  
D. −8

<details>
<summary>答案与解析</summary>

**B**。$H^* = -\frac{5{,}000{,}000}{1000 \times 250} \times 0.8 = -\frac{5{,}000{,}000}{250{,}000} \times 0.8 = -20 \times 0.8 = -16$

</details>

**Q2.5** 即期汇率 $1.10/€，$r_d = 4\%$, $r_f = 2\%$，一年期远期汇率应为：

A. $1.1000  
B. $1.1222  
C. $1.0784  
D. $1.0779

<details>
<summary>答案与解析</summary>

**B**。$F = 1.10 \times e^{(0.04-0.02)\times 1} = 1.10 \times e^{0.02} = 1.10 \times 1.0202 = 1.1222$

$r_d > r_f$ → 远期溢价（forward premium）。

</details>

---

### 三、计算题

**Q3.1（无套利定价）** 某股票现价 $80，不付股息，连续复利无风险利率 4%。

(a) 9 个月远期价格应为多少？  
(b) 若市场远期报价为 $85，描述套利策略及套利利润。  
(c) 若市场远期报价为 $81，描述套利策略及套利利润。

<details>
<summary>答案与解析</summary>

**(a)** $T = 9/12 = 0.75$

$F = 80 \times e^{0.04 \times 0.75} = 80 \times e^{0.03} = 80 \times 1.03045 = \$82.44$

**(b)** $85 > 82.44$（高估）→ **Cash-and-Carry**：
- Short Forward（锁定卖出价 $85）
- Buy Spot（−$80）
- Borrow $80（T 时刻还 $80 × e^{0.03} = $82.44）

套利利润 = $85 − 82.44 = **$2.56/share**

**(c)** $81 < 82.44$（低估）→ **Reverse Cash-and-Carry**：
- Long Forward（锁定买入价 $81）
- Short Spot（+$80）
- Lend $80（T 时刻收回 $82.44）

套利利润 = $82.44 − 81 = **$1.44/share**

</details>

**Q3.2（连续股息远期定价）** Microsoft 股价 $25.84，每季分红 $0.09，年连续复利无风险利率 4%。

(a) 计算年股息率 d 和连续复利股息率 $\delta$。  
(b) 求 6 个月远期价格。  
(c) 若你想在 6 个月后恰好持有 1 股，今天应买多少股？

<details>
<summary>答案与解析</summary>

**(a)**
- 年股息 = $0.09 × 4 = $0.36
- $d = 0.36/25.84 = 1.393\%$
- $\delta = \ln(1 + 0.01393) = \ln(1.01393) = 1.384\%$

**(b)**
$F = 25.84 \times e^{(0.04 - 0.01384) \times 0.5} = 25.84 \times e^{0.01308} = 25.84 \times 1.01316 = \$26.18$

**(c)** 买 $e^{-\delta T} = e^{-0.01384 \times 0.5} = e^{-0.00692} \approx 0.9931$ 股

</details>

**Q3.3（Beta 对冲）** 某基金经理持有 $2000 万的科技股组合，$\beta = 1.5$，S&P 500 = 4000。他担心未来 3 个月市场下跌。

(a) 他需要多少份 E-Mini S&P 500 期货（乘数 $50 × 指数）来对冲？  
(b) 如果组合与 S&P 500 的相关系数 $\rho = 0.9$，对冲后组合方差降低多少百分比？

<details>
<summary>答案与解析</summary>

**(a)** 
- E-Mini 名义价值 = $4000 × 50 = \$200{,}000$
- $H^* = -\frac{20{,}000{,}000}{200{,}000} \times 1.5 = -100 \times 1.5 = -150$ 份（做空）

**(b)**
$\sigma_{hedged}^2 = \sigma_p^2 \cdot I_p^2 \cdot (1 - 0.9^2) = \sigma_p^2 \cdot I_p^2 \cdot (1 - 0.81) = \sigma_p^2 \cdot I_p^2 \cdot 0.19$

对冲消除 **81%** 的方差（$1 - 0.19 = 0.81$），即降低 **81%**。

</details>

---

### 四、简答题

**Q4.1** 解释为什么远期价格不是未来现货价格的无偏预测，并说明理论预测偏差的方向。

<details>
<summary>答案与解析</summary>

远期多头零初始投资，因此只能赚取标的资产的风险溢价（而非全部期望收益）。

$E[Profit] = E[S_1] - F = (\alpha - R)S_0$

- 若 $\alpha > R$（股票通常如此）：$E[S_1] > F$，远期价格**低估**未来现货价
- 偏差 = 风险溢价，而非无效市场的证据
- 远期价格 = $S_0 \cdot e^{rT}$（仅反映时间价值），不含风险补偿

</details>

**Q4.2** 说明期货相对于远期的优势有哪些。

<details>
<summary>答案与解析</summary>

1. **流动性更高**：标准化合约在交易所交易，买卖更容易
2. **信用风险低**：清算所作为中央对手方 + 保证金制度 → 几乎无违约风险
3. **价格透明度**：公开报价，便于价格发现
4. **交易成本低**：尤其对股指期货（比买卖 500 只股票便宜得多）
5. **便于对冲调整**：可快速做多/做空实现资产配置调整

</details>

---

## 本章公式速查

| 公式 | 含义 | 条件 |
|---|---|---|
| $F_{t,T} = S_t \cdot e^{r(T-t)}$ | 无分红远期定价 | 无股息 |
| $F_{t,T} = S_t \cdot e^{(r-\delta)(T-t)}$ | 连续股息远期定价 | 连续股息率 $\delta$ |
| $F_{t,T} = S_t \cdot e^{r(T-t)} - D \cdot e^{r(T-t')}$ | 离散股息远期定价 | 已知红利 D |
| $F_{t,T_2} = F_{t,T_1} \cdot e^{r(T_2-T_1)}$ | 日历价差 | 无股息 |
| $F_{t,T} = I_t \cdot e^{(r-\delta)(T-t)}$ | 股指期货定价 | 连续股息率 $\delta$ |
| $F_{t,T} = P_t \cdot e^{(r_d - r_f)(T-t)}$ | 外汇期货定价 | $r_d$ 本国，$r_f$ 外国 |
| $H^* = -\frac{I_p}{N} \cdot \beta_p$ | 最优对冲比率 | $\beta_p = Cov(r_p, r_m)/\sigma_m^2$ |
| $\sigma_{hedged}^2 = \sigma_p^2 \cdot I_p^2 \cdot (1-\rho^2)$ | 对冲后方差 | $\rho$ = 相关系数 |
| $Profit_{buyer} = Multiplier \times (I_T - F)$ | 指数期货盈亏 | S&P 乘数 = $250 |
