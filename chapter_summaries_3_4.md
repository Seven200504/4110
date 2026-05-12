# Chapter Summaries: Forwards (Ch.3) and Swaps (Ch.4)

## Chapter 3: Forwards

### Main Topics / Sections

1. **Different Ways to Buy a Stock** (Outright purchase vs. forward contract)
2. **Cash-and-Carry Trade** (Arbitrage when forward is overpriced: short forward, buy spot, borrow)
3. **Reverse Cash-and-Carry Trade** (Arbitrage when forward is underpriced: buy forward, short spot, lend)
4. **No-Arbitrage Forward Price (No Dividends)**
5. **Calendar Spreads** (Relationship between forward prices with different delivery dates)
6. **Is the Forward Price Unbiased?** (Forward price as a biased predictor of future spot)
7. **Transaction Costs** (Bid-ask spreads, borrowing vs. lending rates, no-arbitrage region)
8. **Forward Pricing with Discrete Dividends**
9. **Continuous Dividends** (Dividend yield conversion, share accumulation via reinvestment)
10. **Forward Pricing with Continuous Dividends**
11. **Stock Index Futures** (S&P 500 definition, cash settlement, $250 multiplier, pricing)
12. **Index Arbitrage** (Trading the mispricing between index and futures)
13. **Using Index Futures** (Hedging a portfolio, hedging with index futures)
14. **Imperfect Hedge** (Optimal hedge ratio using beta, hedged variance)
15. **Currency Futures** (No-arbitrage pricing with domestic/foreign rates)

---

### Key Definitions

- **Forward price (no dividends)**: The fair price that makes an investor indifferent between outright purchase and a long forward position.
- **Cash-and-carry arbitrage**: Short the forward, buy the spot asset, borrow at risk-free rate. Generates risk-free profit if Ft,T > St * e^(r(T-t)).
- **Reverse cash-and-carry arbitrage**: Buy the forward, short the spot, invest proceeds at risk-free rate. Generates risk-free profit if Ft,T < St * e^(r(T-t)).
- **Calendar spread**: The relationship between forward prices on the same asset with different delivery dates.
- **Dividend yield (d)**: Annual dividend / share price.
- **Continuous dividend rate (delta)**: delta = ln(1 + d).
- **Stock index future**: A futures contract whose payoff is based on a stock index (S&P 500, Nasdaq, etc.), cash-settled, multiplier = $250.
- **Currency future**: Obligation to exchange foreign currency at a specified rate. Foreign interest rate is analogous to a dividend yield.
- **Optimal hedge ratio (H*)**: The number of futures contracts that minimizes the variance of a hedged portfolio. H* = -(Ip / N) * beta_p.

---

### Key Formulas

| Formula | Description |
|---|---|
| Ft,T = St * e^(r(T-t)) | No-arbitrage forward price (no dividends) |
| Ft,T2 = e^(r(T2-T1)) * Ft,T1 | Calendar spread (no dividends) |
| Ft,T = e^(r(T-t)) * Pt - D * e^(r(T-t')) | Forward price with discrete dividend D paid at t' |
| Ft,T = Pt * e^((r-delta)(T-t)) | Forward price with continuous dividend yield |
| delta = ln(1 + d) | Convert annual dividend yield to continuous rate |
| x = e^(-delta(T-t)) | Shares to buy today to end with exactly 1 share at T |
| It = (sum ni * Pi) / constant | S&P 500 index definition |
| Profit(buyer) = 250 * (IT - Ft,T) | Index futures buyer profit |
| H* = -(Ip / N) * beta_p | Optimal hedge ratio |
| sigma^2_hedged = sigma^2_p * I^2_p * (1 - rho^2) | Variance of hedged portfolio |
| Ft,T = Pt * e^((rd - rf)(T-t)) | Currency forward price |
| Expected Return(forward) = (alpha - R) * S0 | Expected return from long forward contract |

---

### Types of Calculations That Appear

- Compute fair forward price given spot price and interest rate.
- Determine if an arbitrage opportunity exists (compare Ft,T to St * e^(r(T-t))).
- Calculate risk-free arbitrage profit from cash-and-carry or reverse cash-and-carry.
- Calendar spread: compute forward price for one delivery date given another.
- Convert annual dividend yield (d) to continuous rate (delta).
- Determine how many shares to buy today to own exactly 1 share at time T with dividend reinvestment.
- Price a stock index future given index level, interest rate, and dividend yield.
- Compute profit/loss on index futures positions given initial and final index levels.
- Calculate initial margin for futures contracts (notional value x margin rate).
- Perform index arbitrage: buy/sell futures, short/buy index, lend/borrow proceeds.
- Calculate optimal hedge ratio (H*) using portfolio beta.
- Compute hedged portfolio variance and assess hedging effectiveness (R^2 = rho^2).
- Price currency futures/forwards given spot exchange rate and two interest rates.

---

### Review Questions

1. Name some advantages that futures contracts have over forward contracts.
2. Explain the impact transaction costs have on the ability to make arbitrage profits in forward and futures markets.
3. Multiple choice: Suppose we see a sudden increase in the total number of S&P 500 Index Futures contracts shorted. What does this indicate about the stock market direction? (Answer: Cannot tell from this alone.)
4. Multiple choice: S&P 500 futures price = 1200, buy 4 contracts on margin, 10% initial margin, notional value = $250 x price. What is the initial margin value? (Calculation: 4 x 250 x 1200 x 10% = $120,000.)

---

---

## Chapter 4: Swaps

### Main Topics / Sections

1. **Definition of Swaps** (Derivative contract exchanging future cash flows)
2. **Commodity Swaps** (Natural gas example: strip of futures vs. swap, physical vs. cash settlement, market value of swap)
3. **Currency Swaps** (Euro/dollar debt example, series of forwards vs. swap, hedging exchange rate risk)
4. **Zero Coupon Bonds** (Pricing, extracting zero-coupon prices from coupon bonds, relationship to risk-free rate)
5. **Forward Prices on Zero-Coupon Bonds** (Cash-and-carry pricing for bond forwards)
6. **LIBOR and SOFR Rates** (LIBOR phase-out, SOFR as replacement, determination methodology)
7. **CME 3-Month SOFR Futures** (Contract specifications, settlement price, payoff calculation, hedging lending rates)
8. **Interest Rate Swaps** (Plain vanilla swap structure, fixed vs. floating payer, net payment calculation, converting fixed to floating rate loans)
9. **Swap Pricing** (Determining the fixed swap rate using a strip of SOFR futures, present value condition)

---

### Key Definitions

- **Swap**: A derivative contract in which two parties agree to exchange future cash flows or settlement obligations based on an underlying asset or reference rate.
- **Commodity swap**: Fixed price exchanged for floating (spot) price on a commodity over multiple settlement dates.
- **Currency swap**: Exchange of fixed payments in one currency for fixed payments in another currency.
- **Zero-coupon bond**: A bond that pays $100 at maturity with no intermediate coupon payments.
- **SOFR (Secured Overnight Financing Rate)**: Transaction-based overnight rate derived from the U.S. Treasury repo market; replaced LIBOR.
- **LIBOR (London Interbank Offered Rate)**: Former benchmark rate, phased out after manipulation scandals and declining interbank lending.
- **SOFR futures**: Exchange-traded derivatives with payoff based on annualized compounded average of overnight SOFR over a reference quarter.
- **Plain vanilla interest rate swap**: Fixed-for-floating interest rate swap on the same notional principal.
- **Fixed rate payer**: Receives net payment = N x (1/n) x (r_float - r_fixed).
- **Floating rate payer**: Receives net payment = N x (1/n) x (r_fixed - r_float).
- **Market value of swap**: Zero at inception; later equals the difference in PV of payments between original and new swap rates.

---

### Key Formulas

| Formula | Description |
|---|---|
| P0t = 100 * e^(-r(0,t)*t) | Zero-coupon bond price |
| r(0,t) = (1/t) * ln(100 / P0,t) | Zero-coupon rate from bond price |
| Bond Price = sum(Ci * P0i) | Coupon bond as portfolio of zero-coupon bonds |
| Settlement Price = 100 - R_SOFR | SOFR futures settlement price (R_SOFR in %) |
| Payoff(long) = [100 - R_SOFR - F] x $2,500 | SOFR futures payoff at expiration |
| Lending Rate = 100 - F | Locked-in annualized lending rate from long SOFR futures |
| Net to fixed payer = N x (1/n) x (r_float - r_fixed) | Net payment per period in interest rate swap |
| r_fixed = Sum[(100 - F0,t) * e^(-r(0,t)*t)] / [100 * Sum(e^(-r(0,t)*t))] | Swap fixed rate from futures strip |
| Ft,T = Pt * e^((rd - rf)(T-t)) | Currency forward/futures price |
| Swap Market Value = PV(original payments) - PV(new payments) | Market value after inception |

---

### Types of Calculations That Appear

- Extract zero-coupon bond prices from a set of coupon bond prices (solve system of equations).
- Compute zero-coupon rates given bond prices.
- Price a coupon-paying bond as a portfolio of zero-coupon bonds.
- Calculate forward price on a zero-coupon bond using cash-and-carry.
- Determine the locked-in lending rate from SOFR futures price (100 - F).
- Calculate SOFR futures payoff given realized SOFR rate.
- Verify hedged lending return using SOFR futures + actual lending.
- Compute periodic payments (fixed, floating, net) in an interest rate swap.
- Determine the appropriate fixed swap rate using a strip of SOFR futures (PV of net cash flows = 0).
- Calculate the market value of an existing swap when the futures curve changes.
- Price a currency forward and design hedging transactions (borrowing/lending in each currency).
- Compute the present value of a commodity swap given forward prices and interest rates.
- Determine the fixed price of a forward-starting swap (e.g., 2-year swap beginning in 1 year).

---

### Review Questions

1. (Currency forward + hedging) Given yen and euro interest rates and spot exchange rate:
   - a. Compute the two-year forward exchange rate (yen per euro).
   - b. Design exact borrowing and lending transactions today to eliminate currency exposure for a forward obligation to deliver 1 million euros.

2. (Oil swap valuation) Given oil forward prices ($20, $21, $22 for 1/2/3 years) and interest rates (6.0%, 6.5%, 7.0%):
   - a. What is the present value of a 3-year oil swap?
   - b. What is the PV of a 2-year swap beginning in one year, and what is its fixed swap price?

3. (Forward vs. futures hedging risk) When hedging a known foreign currency cash outflow:
   - Explain the nature of daily settlement (marking-to-market) risk with futures vs. forwards.
   - Is the company better off with futures or forwards when: (1) the foreign currency falls rapidly, (2) the foreign currency rises rapidly?

---

## Exam Focus Summary

For **Chapter 3**, be prepared to:
- Derive the no-arbitrage forward price from first principles (construct cash-and-carry or reverse cash-and-carry table).
- Compute forward prices with discrete and continuous dividends.
- Perform index arbitrage calculations (identify mispricing, set up the arbitrage, compute profit).
- Calculate optimal hedge ratios and evaluate hedging effectiveness.
- Price currency forwards given two interest rates.
- Understand the effect of transaction costs (bid-ask, borrowing/lending spread, per-trade cost) on the no-arbitrage region.

For **Chapter 4**, be prepared to:
- Back out zero-coupon bond prices from coupon bond prices.
- Calculate SOFR futures settlement prices and payoffs.
- Compute cash flows for plain vanilla interest rate swaps (fixed leg, floating leg, net).
- Derive the fixed swap rate from a strip of futures prices (PV condition).
- Value a swap mid-life when the futures/forward curve changes.
- Design hedging strategies using swaps (converting floating-rate loans to fixed, managing currency exposure).
- Compare forward vs. futures hedging with respect to daily settlement risk.
