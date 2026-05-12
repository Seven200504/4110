# Chapter 5: Commodities (Part 1 & Part 2) -- FIN4110 Options and Futures

---

## Part 1: Commodity Basics, Forward Curves, and Theory of Storage

### Main Topics / Sections Covered

1. **Commodity Futures Overview**
   - Examples of futures prices for corn (CBOT), soybeans (CBOT), unleaded gasoline (NYMEX), crude oil (NYMEX), and gold (NYMEX).
   - Commodities can be fit into the standard pricing formula: `Ft,T = St * e^(r - delta)(T - t)`.

2. **Special Characteristics of Commodities**
   - **Carrying Costs (k)**: Costs of holding physical inventory (warehousing, spoilage, insurance). These vary with inventory levels.
   - **Cash-and-carry arbitrage**: Buy spot, sell futures.
   - No-arbitrage futures price with carrying costs: **`Ft,T = Pt * e^(r + k)(T - t)`**.

3. **Convenience Yield (delta)**
   - Benefit of holding physical commodity (avoid production shortages).
   - Treated like a continuous dividend yield.
   - Full no-arbitrage futures price: **`Ft,T = Pt * e^(r + k - delta)(T - t)`**.
   - **Calendar spread relationship**: `Ft,T2 = Ft,T1 * e^(r + k - delta)(T2 - T1)`.

4. **Contango and Backwardation**
   - **Contango**: Upward-sloping forward curve. Implies convenience yield < r + k.
   - **Backwardation**: Downward-sloping forward curve. Implies convenience yield > r + k.

5. **Major Commodity Markets**
   - **Crude Oil**: Largest commodity market (40% of GSCI). WTI (NYMEX, Cushing OK, light sweet: 38-40 API, 0.3% S) vs. Brent (38 API, 1.6% S). Separate refined product contracts.
   - **Natural Gas**: Difficult to transport, highly seasonal. NYMEX Henry Hub, Louisiana.
   - **Grain Markets**: Soybean complex (soybeans, oil, meal), wheat (Chicago/Kansas/Minneapolis), corn, rice, oats.
   - **Livestock**: Live cattle, feeder cattle, lean hogs, pork bellies.
   - **Soft Commodities**: Coffee, sugar, cotton, cocoa, timber, orange juice.
   - **Metals**: Precious (gold, silver, platinum, palladium) and industrial (copper, aluminum, lead, nickel, zinc, tin).

6. **Theory of Storage, Inventory, and Convenience Yield**
   - Key authors: Kaldor (1939), Working (1948), Brennan (1958), Telser (1958), Deaton and Laroque (1992).
   - Excess supply -> speculators stock up -> smooth prices.
   - Storage cost increases with inventory -> greater forward slope.
   - Supply shortage -> cannot short-sell physical -> spot price spikes.
   - Holding commodity = protection against shortage -> generates convenience yield.
   - Lower inventory -> higher shortage probability -> larger convenience yield.
   - Lower inventory -> greater price impact -> inventory inversely correlated with price volatility.
   - Inventory negatively related to price, so price positively correlated with volatility.

### Key Definitions and Formulas
| Concept | Formula / Definition |
|---------|---------------------|
| Futures price with carrying costs | `Ft,T = Pt * e^(r + k)(T - t)` |
| Futures price with carrying costs + convenience yield | `Ft,T = Pt * e^(r + k - delta)(T - t)` |
| Calendar spread | `Ft,T2 = Ft,T1 * e^(r + k - delta)(T2 - T1)` |
| Contango | Upward-sloping forward curve; delta < r + k |
| Backwardation | Downward-sloping forward curve; delta > r + k |

### Types of Calculations
- Computing no-arbitrage futures prices given spot price, interest rate, carrying cost, and convenience yield.
- Determining the implied convenience yield from observed forward curves.
- Calendar spread calculations.
- Interpreting forward curve slopes (contango vs. backwardation).

### Review Questions in Part 1
None at the end of Part 1.

---

## Part 2: Commodities as an Asset Class, Normal Backwardation, and Financialization

### Main Topics / Sections Covered

1. **Commodities as an Investment Class**
   - Discovered in early 2000s by institutional investors for portfolio diversification.
   - Gorton and Rouwenhorst (2006): return performance of commodities.
   - Erb and Harvey (2006): low return correlation across different commodity sectors.

2. **Theory of Normal Backwardation (Keynes, 1930)**
   - Spot price must exceed forward price by the amount producers sacrifice to hedge price risk.
   - Two key ingredients:
     (a) Producers want to **short** commodity forwards to hedge inherent price risk.
     (b) **Insufficient** long-side interest to absorb producers' hedging needs.
   - Backwardation is not abnormal but arises naturally ("normal backwardation").
   - Commodity markets are segmented; price risk is inefficiently shared.
   - Consistent with low comovements between commodities and between commodities and stocks/bonds.
   - Implies investment opportunities for financial investors.

3. **Mechanics of Investing in Commodities**
   - Physical holding is costly -> institutions roll over futures contracts.
   - Front-month contracts are most liquid -> indices built on rolling returns.
   - GSCI example: rolled from 5th to 9th business day, 20% per day, 5-day roll period.
   - Return has two components: **spot return** (from spot price fluctuations) and **roll return** (from forward curve shape).
   - Backwardation leads to positive roll return.

4. **Synchronized Booms and Busts (Financialization)**
   - Tang and Xiong (2012): Index Investment and Financialization of Commodities.
   - Since ~2004, commodities widely adopted as new asset class by financial institutions.
   - Three possible mechanisms for increased comovements:
     (a) World Financial Crisis
     (b) Rapid Growth of Emerging Economies
     (c) Institutional Investor Inflows into Commodity Futures Markets

5. **Commodity Open Interest and Risk Convection**
   - Cheng, Kirilenko, and Xiong (2012): "Convective Risk Flows in Commodity Futures Markets."
   - **Distressed financials hypothesis**: After financialization, financial institutions dominated long side (supplying liquidity to structurally net-short commercial hedgers). During the crisis, financial distress -> distressed selling -> prices drop -> commercial hedgers absorb by reducing short positions -> collapse in open interest. Risk shifts back to commercial hedgers = "risk convection."

### Key Definitions and Formulas
| Concept | Formula / Definition |
|---------|---------------------|
| Normal backwardation | Key: producers hedge (short forwards), insufficient long-side demand; spot > forward naturally |
| Commodity return decomposition | Total return = spot return + roll return |
| Roll return | Positive when market is in backwardation |
| Financialization | Institutional investors entering commodity futures, increasing correlations |

### Types of Calculations
- Interpreting forward curves and roll returns.
- Understanding the relationship between hedge pressure and forward curve shape.

### Review Questions (Part 2)

1. Q: Using the theory of storage, explain why high inventory levels typically generate contango in commodity markets.

2. Q: Spot heating oil = 82.20, Jan futures (3 months) = 82.30, Apr futures (6 months) = 82.25. Does the market expect prices to rise by winter and then fall in spring? If not, explain the forward price curve's implications.

3. Q: Explain Keynes' hedging pressure theory for commodity futures prices. How is this theory related to the financialization of commodity markets?

---

# Chapter 6: Arbitrage Restrictions -- FIN4110 Options and Futures

### Main Topics / Sections Covered

1. **Arbitrage Restrictions -- General Framework**
   - Restrictions on possible prices of puts and calls.
   - Arbitrage profit: earned on a portfolio that is **self-financing** AND **riskless**.
   - These restrictions are very general: no need to know risk preferences or stochastic stock price behavior.
   - Same logic that pinned down futures/forward prices can be applied to options.

2. **Put-Call Parity (European Options)**
   - Relationship between European puts and calls with same expiration, strike, and underlying.
   - **Synthetic Call**: `long put + long share + borrow PV(K)` = `C = P + S - Ke^(-rT)`.
   - **Synthetic Put**: Derived by rearranging the formula.
   - **Synthetic Share**: Derived by rearranging the formula.
   - Numerical example: K=40, S=40, r=10%, T=0.5, C=4.5, P=2.41 -> parity violated (C > P+S-Ke^(-rT) by $0.14). Arbitrage: short the overpriced call, long the synthetic call.

3. **Put-Call Parity for Currency Options**
   - Let S = price of foreign currency in dollars.
   - **`C = P + Se^(-rf*T) - Ke^(-rd*T)`**
   - Synthetic call: long put + long e^(-rf*T) foreign currency units + borrow K*e^(-rd*T).

4. **Put-Call Parity for Options on Futures**
   - Options expire at T, futures expire at T2 (>T).
   - **`C = P + Fe^(-rT) - Ke^(-rT)`**
   - Arbitrage portfolio: long call, short put, lend PV(K-F).

5. **3Com/Palm Case Study**
   - Equity carveout: 3Com sold fraction of Palm via IPO, retained 95%. Pending spin-off: 1.5 Palm shares per 3Com share.
   - 3Com pre-IPO: $104.13. Palm first-day close: $95.06. 3Com should have been >= $142.59 but closed at $81.81.
   - Stub value of non-Palm assets = -$60.78 per share (market implying negative ~$23 billion).
   - Arbitrage: buy 100 3Com, short 150 Palm. But shorting Palm was difficult -> short interest rose toward 150% of float.
   - **Synthetic short position via options**: `-S = -C + P - Ke^(-rT)`.
   - **Synthetic long position via options**: `S = C - P + Ke^(-rT)`.
   - Calculated synthetic short proceeds: $43.61/share. Implied stub = 68 - 43.61*1.5 = +$2.59.

6. **Arbitrage Restrictions for Call Options**
   - Basic limits: **`S >= CAmer >= CEur >= max[0, S - Ke^(-rT)]`**
   - Violations and arbitrage strategies:
     - If C > S: long stock, short call.
     - If C < 0: long call.
     - If C < S - Ke^(-rT): long call, short stock, long Ke^(-rT) in bonds.
   - Numerical example: K=40, S=50, r=8%, T=0.5, C=8. C < S - Ke^(-rT) -> arbitrage profit = $2.635.

7. **Exercising American Calls**
   - C > S - K implies it is NOT optimal to early exercise an American call (no dividends).
   - Early exercise cost: (1) pay strike early, lose interest; (2) forsake downside protection.
   - Call value decomposition (no dividends): `CEur = (S - K) + [K - PV(K)] + PEur` = payoff from immediate exercise + saved interest + protection value.
   - **With dividends**: May be optimal to exercise right before a dividend if the dividend is large enough (benefit = receive dividend; costs = pay strike early + lose protection).
   - Example: S=50, K=40, dividend=$1 tomorrow, r=8%. Payoff now=10, option value after dividend~9.40. So early exercise might be optimal.

8. **Arbitrage Restrictions for Put Options**
   - Basic limits: **`K >= PAmer >= PEur >= max[0, Ke^(-rT) - S]`**
   - Maximum possible put value is K; minimum is 0.
   - European put >= PV(K) - S.

9. **Exercising American Puts**
   - (No dividends) Cost: forsake downside protection. Benefit: receive strike early, earn interest.
   - Put value decomposition: `PEur = (K - S) + [PV(K) - K] + CEur` = payoff from immediate exercise + loss of interest + protection value.
   - May be optimal to exercise early depending on trade-off.
   - Example: S=30, K=40, r=8%, T=0.5. Immediate exercise = $10. European value (Black-Scholes) = $9.77. Loss of interest = 40 - 40*e^(-0.04) = 1.57. Protection value (OTM call, K=40) = 1.34. Exercising now could be optimal.
   - **With dividends**: Put becomes more valuable after dividend -> early exercise less attractive.

### Key Formulas (Summary Table)

| Concept | Formula |
|---------|---------|
| Put-Call Parity (stocks, no dividends) | `C = P + S - Ke^(-rT)` |
| Put-Call Parity (stocks, dividend yield delta) | `C = P + Se^(-delta*T) - Ke^(-rT)` |
| Put-Call Parity (currencies) | `C = P + Se^(-rf*T) - Ke^(-rd*T)` |
| Put-Call Parity (futures) | `C = P + Fe^(-rT) - Ke^(-rT)` |
| Synthetic call | long put + long underlying + borrow PV(K) |
| Synthetic put | long call + short underlying + lend PV(K) |
| Synthetic short (via options) | `-S = -C + P - Ke^(-rT)` |
| Call option bounds | `S >= CAmer >= CEur >= max[0, S - Ke^(-rT)]` |
| Put option bounds | `K >= PAmer >= PEur >= max[0, Ke^(-rT) - S]` |
| Call value decomposition | `CEur = (S-K) + [K-PV(K)] + PEur` |
| Put value decomposition | `PEur = (K-S) + [PV(K)-K] + CEur` |

### Types of Calculations
- Testing put-call parity violations and constructing arbitrage strategies.
- Verifying option price bounds.
- Computing synthetic option/futures/stock positions using parity formulas.
- Early exercise analysis for American options (with and without dividends).
- Stub value calculations (3Com/Palm style).

### Review Questions (Chapter 6)

1. Q: Put-Call Parity when the underlying stock pays a continuous dividend yield of delta. State the corresponding formula.

2. Q: Exchange rate = 0.95 $/EUR, euro rate = 4%, dollar rate = 6%. A 1-year 0.93-strike European call on the euro costs $0.0571. Find the price of a 0.93-strike European put.

3. Q: Using the given December gold options on futures data (strike $320, futures price $318.10, 10 weeks to expiry, T-Bill rate 1.645%), verify whether put-call parity holds. (Table of calls/puts across strike prices provided.)
