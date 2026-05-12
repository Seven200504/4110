# Chapter Summaries: FIN4110 Options and Futures

## Chapter 1: Introduction

### Main Topics / Sections

1. **Course Overview** (Syllabus)
   - Topics: Forwards & Futures (Lectures 1-5), Options (Lectures 6-8), Student Presentations, Guest Speakers (Derivatives in China, Derivatives and AI)
   - Textbook: McDonald, *Derivatives Markets*, 3rd edition
   - Assessment: Assignments 20%, Final Exam 60%, Group Project 20%

2. **Definition of Derivatives**
   - A financial instrument whose value is determined by the price of something else
   - Not inherently risk-reducing or speculative -- depends on how and by whom it is used

3. **Basic Types of Derivatives and Their Payoffs**
   - **Forward / Futures (long):** payoff = S_T - F_{0,T}
   - **Call option (long):** payoff = max[0, S_T - K]
   - **Put option (long):** payoff = max[0, K - S_T]

4. **History of Derivatives Markets**
   - 17th century: tulip bulb options (Netherlands), rice forwards (Asia)
   - 1970s: Modern derivatives emerge (high volatility in rates and FX)
   - 1972: CME launches currency futures
   - 1973: CBOE founded; Black-Scholes-Merton pricing breakthrough
   - Late 1990s: Securitization and technological innovations drive rapid growth
   - 2009+: Micro E-mini futures, Bitcoin futures (CME/Cboe, 2017), ESG index derivatives (Eurex, 2019), AI-assisted trading (2020s)

5. **Exchange-Traded vs. OTC Markets**
   - Exchange-traded: standardized, clearing house settlement, public and highly regulated
   - OTC: customized, direct dealer negotiation, less regulated, larger total notional value

6. **Why Derivatives Matter**
   - Permit transfer of risk (like insurance)
   - Lower transaction costs, minimize taxes, avoid regulatory constraints, simplify credit issues
   - Three examples: tax reclaim on foreign dividends via swaps, CEO hedging restricted stock via futures, portfolio manager hedging via puts

7. **Who Uses Derivatives**
   - **Hedgers:** protect against adverse price changes
   - **Speculators:** profit from anticipating price changes
   - Empirical findings (Bartram, Brown, Fehle 2009): 60.3% of non-financial firms use derivatives; 45.2% use FX derivatives; 33.1% use interest rate derivatives

8. **Risks of Derivatives**
   - Valuation complexity; NAB $280M currency option loss (2004); 2007-2008 financial crisis
   - Derivatives = double-edged sword (facilitate risk management but can create/hide risk)
   - Warren Buffett: "derivatives are financial weapons of mass destruction"
   - Challenges: complex contracts, entangled counterparties, accounting opacity, illiquidity (mark-to-model)

### Key Definitions and Formulas

| Concept | Formula / Definition |
|---|---|
| Derivative | Financial instrument whose value depends on the price of another asset |
| Forward payoff (long) | S_T - F_{0,T} |
| Call payoff (long) | max[0, S_T - K] |
| Put payoff (long) | max[0, K - S_T] |
| Effective annual rate R | $1 invested for 1 year yields 1 + R |
| Continuously compounded rate r | $1 invested for 1 year yields e^r |
| Relationship | e^r = 1 + R, equivalently ln(1+R) = r |
| Future value (continuous) | FV = e^{rT} (invest $1 for T years at rate r) |
| Present value factor | PV = e^{-rT} |
| Bid price | Price at which dealer offers to buy (your selling price) |
| Ask/Offer price | Price at which dealer offers to sell (your purchase price) |
| Bid-Ask relationship | bid < offer (compensation for dealer providing immediacy) |
| Absolute pricing | Discounted cash flow using a risk-adjusted discount rate from preference theory |
| Relative pricing | Price by reference to a similar asset's market price (no-arbitrage) |
| Arbitrage | Zero net cost now, non-negative payoff in all states, positive payoff in at least one state (or negative cost now + non-negative future payoff) |

### Types of Calculations

- Converting between effective annual rate (R) and continuously compounded rate (r): r = ln(1+R), R = e^r - 1
- Present value of future cash flows: PV = Cash * e^{-rT}
- Forward / option payoff at expiration
- Cost computation with bid-ask spread and commissions

### Review Questions (End of Chapter)

1. **Q1 (Speculator identification):** Who is a speculator? -- Farmer, corn delivery truck driver, food manufacturer, or none. Tests the distinction between hedgers and speculators.

2. **Q2 (Hedging macro exposure):** A firm benefits from decreasing employment. Which derivative to hedge? -- Short/long economic futures vs. short/long interest rate futures. Tests matching exposure direction with hedge position.

3. **Q3 (Bid-ask + commission cost):** Cost of 100 shares given bid-ask $40.50-$41.25 and $20 commission per transaction. Tests knowledge that you buy at the ask (dealer's selling price) and account for commission.

---

## Chapter 2: Basics of Forwards, Futures, and Options

### Main Topics / Sections

1. **Forward Contracts**
   - Agreement for deferred delivery of an asset at a specified future date and price
   - Specifies: quantity/type of asset, delivery time and place, price
   - Both buyer (long) and seller (short) are obligated to perform
   - Example: 100 oz gold, December delivery at $450/oz (profit calculations for both sides)

2. **Futures Contracts**
   - Exchange-traded forward contracts with three key differences:
     - **Standardization** (increases liquidity but not tailored)
     - **Margins required:** initial margin deposit, maintenance margin threshold, margin call if balance falls below maintenance
     - **Marked-to-market daily:** gains and losses realized each day, not just at expiration
   - Detailed 5-day margin account example (wheat, 5000 bushels, $1.00/bushel, initial margin $1500, maintenance $1200)
   - Futures vs. Forwards: Equivalent when interest rates are not random (Appendix 5.B); small difference in practice for short-term contracts

3. **Option Contracts**
   - **European call:** right (not obligation) to buy the underlying at strike K on expiration date T
   - **European put:** right (not obligation) to sell the underlying at strike K on expiration date T
   - **American option:** exercisable anytime prior to (and including) expiration

4. **Option Notation and Payoffs**
   - Notation: C = call price, P = put price, S = underlying price, K = strike, T = expiration
   - Call payoff at expiration: C_T = max[0, S_T - K]
   - Put payoff at expiration: P_T = max[0, K - S_T]
   - Moneyness:
     - In-the-money: Call S_T > K, Put S_T < K
     - At-the-money: S_T = K
     - Out-of-the-money: Call S_T < K, Put S_T > K

5. **Options vs. Futures: Payoff and Profit Comparison**
   - Payoff = dollar amount received at expiration from following the strategy
   - Profit = payoff minus the upfront cost (option premium)
   - Long call vs. long future, short call vs. short future, long put vs. short future, short put vs. long future -- all compared with payoff/profit diagrams

6. **Hedging with Derivatives (Natural Gas Producer Example)**
   - **Short exposure:** producer likes low input prices, dislikes high prices
   - **Long future:** locks in buying price, eliminates both upside risk and downside benefit
   - **Cap (long call):** protects against price increases while preserving gains from price declines; "all-in" cost = strike + call premium
   - **Collar (long call + short put):** reduces cost of the cap by selling off some downside gains; creates both a cap and a floor on costs
   - Numerical example: Call K = $2.10, premium = $0.12; Put K = $1.80, premium = $0.065; Net collar cost = $0.055

7. **Speculative Positions: Vertical Spreads**
   - **Vertical spread:** options with same expiration but different strike prices
   - **Bullish vertical spread:** buy lower-strike call + write higher-strike call
   - **Butterfly vertical spread:** buy one low-strike call + write two mid-strike calls + buy one high-strike call

8. **Corporate Finance Application: WorldCom / MCI**
   - Offer value depended on WorldCom's 20-day average stock price
   - Three regions: price < $29, $29-$41, price > $41 -- each with different share exchange ratios
   - Replication: 1.2439 long puts (K=41) + 1.7586 short puts (K=29) + 1.2439 shares of WorldCom stock

### Key Definitions and Formulas

| Concept | Formula / Definition |
|---|---|
| Forward contract | Binding agreement for deferred delivery at a specified price F_{0,T} |
| Futures contract | Exchange-traded, standardized forward with margin and daily marking-to-market |
| Initial margin | Amount deposited when entering a futures position |
| Maintenance margin | Minimum margin account balance before margin call is triggered |
| Marked-to-market | Daily settlement of gains/losses on futures positions |
| European call payoff | max[0, S_T - K] |
| European put payoff | max[0, K - S_T] |
| Call in-the-money | S_T > K |
| Call at-the-money | S_T = K |
| Call out-of-the-money | S_T < K |
| Put in-the-money | S_T < K |
| Put at-the-money | S_T = K |
| Put out-of-the-money | S_T > K |
| Profit at expiration | Payoff - initial cost (premium for options; zero for forwards/futures at initiation) |
| Vertical spread | Same expiration, different strikes |
| Collar | Long call + short put (or vice versa, depending on the exposure being hedged) |
| Cap | A call option that sets a maximum price/cost |
| Floor | A put option that sets a minimum price/cost |

### Types of Calculations

- **Forward profit/loss:** (S_T - F_{0,T}) for long, (F_{0,T} - S_T) for short
- **Option payoff at expiration:** max[0, S_T - K] for calls, max[0, K - S_T] for puts
- **Option profit at expiration:** payoff - premium paid (for buyer)
- **Margin account tracking:** daily gains/losses, margin calls, balance reconciliation
- **Net futures payment:** sum of daily mark-to-market + final settlement = F_{0,T} * quantity
- **Collar net cost:** call premium - put premium
- **All-in cost with cap/collar:** strike + net premium cost
- **Vertical spread profit:** combine payoffs of multiple option positions

### Review Questions (End of Chapter)

1. **Q1 (Short forward profit):** Spot = $900, 3-month forward = $930, expiration spot = $920. Profit/loss to short position? Tests understanding that short profit = F_{0,T} - S_T = $930 - $920 = $10 gain.

2. **Q2 (Long call profit):** Spot = $900, strike = $930, expiration spot = $920. Profit/loss? Tests that call is out-of-the-money (S_T < K), so payoff = 0. Profit = 0 - premium. Since premium is not given, answer appears to be $0 or a loss equal to the premium.

3. **Q3 (Price decline benefits):** Which position does NOT benefit from price decline? Options: short put, long put, short call, short stock. Tests: short put loses when price falls (the put buyer exercises against you).

4. **Q4 (Negative correlation / natural hedge):** Explain how negative correlation between agricultural production and commodity prices creates a natural hedge. Tests conceptual understanding: when production is high, prices are low, and vice versa, partially offsetting revenue fluctuations.

5. **Q5 (Long call vs. forward for hedging):** Why use a long call instead of a forward to hedge variable costs? Tests: a call provides downside protection (capped cost) while preserving upside benefit from favorable price movements; a forward locks in a fixed price, eliminating both upside and downside.

---

## Potential Exam Question Types

Based on both chapters, exam questions would likely cover:

- **Payoff calculations:** Compute payoff and profit for long/short forwards, calls, puts at various spot prices
- **Moneyness classification:** Determine whether an option is in/at/out of the money
- **Interest rate conversions:** Convert between effective annual rate and continuously compounded rate; compute present/future values
- **Margin calculations:** Track margin account balances, determine when margin calls occur, compute net payments
- **Bid-ask spreads:** Calculate transaction costs including spread and commission
- **Hedging strategy selection:** Choose appropriate derivatives for given exposures; explain why one instrument is preferred over another (e.g., call vs. forward)
- **Conceptual understanding:** Definitions (hedger vs. speculator, absolute vs. relative pricing, no-arbitrage principle), history, exchange vs. OTC, risks of derivatives
- **Diagram reading and construction:** Draw or interpret payoff/profit diagrams for various positions and combinations
