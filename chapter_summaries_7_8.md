# Chapter Summaries: FIN4110 Options and Futures

---

## Chapter 7: Binomial Models

### Main Topics / Sections

1. **One-Period Binomial Models**
   - Binomial assumptions for stock price movements
   - No-arbitrage condition (u > R > d)
   - Replicating portfolio construction (delta shares + bonds)
   - Risk-neutral pricing / NPV formula
   - Interpretation of p (risk-neutral probability) and delta (hedge ratio)

2. **Two-Period Binomial Models**
   - Two-period tree structure (uu, ud, dd states)
   - Backward induction pricing (solving from expiration backwards)
   - General formulas for two-period trees
   - Dynamic replication (synthetic option) requiring portfolio rebalancing

3. **Arbitraging Mispriced Options**
   - Three-period tree example (S=80, K=80, u=1.5, d=0.5, R=1.1)
   - Strategy: sell real call, buy synthetic call, pocket the difference

4. **Options on Dividend Paying Stocks**
   - Continuous dividend yield delta
   - Adjusted formulas with theta = e^(delta*h) (dividend growth factor)
   - Modified risk-neutral probability p_div and delta

5. **American Options on Dividend Paying Stocks**
   - Early exercise decision rule: compare continuation value vs. immediate exercise payoff
   - Numerical example with S=45, u=1.2, d=1/1.2, theta=1.03, R=1.025, K=40

6. **Options on Currencies**
   - Foreign interest rate acts like a dividend yield
   - Currency price dynamics in domestic terms
   - Formulas with Rf (foreign rate) and Rd (domestic rate)

7. **Options on Futures**
   - Futures price dynamics (uF, dF)
   - Futures payoff: uF - F or dF - F (not uS or dS)
   - Formulas with p_future = (1-d)/(u-d)

---

### Key Definitions and Formulas

#### One-Period Model

| Quantity | Formula |
|----------|---------|
| Hedge ratio (delta) | delta = (Cu - Cd) / [S(u - d)] |
| Bond position | B = (u*Cd - d*Cu) / [R(u - d)] |
| Call price (replication) | C = delta*S + B |
| Risk-neutral probability | p = (R - d) / (u - d) |
| Call price (NPV form) | C = [p*Cu + (1-p)*Cd] / R |

- **p** = probability of up-move in a risk-neutral world (NOT the actual probability)
- **delta** = sensitivity of option price to stock price change; number of shares to hedge one option

#### Two-Period Model

- Cu = [p*Cuu + (1-p)*Cud] / R
- Cd = [p*Cud + (1-p)*Cdd] / R
- C = [p*Cu + (1-p)*Cd] / R = [p^2*Cuu + 2p(1-p)*Cud + (1-p)^2*Cdd] / R^2

#### Dividend Paying Stocks

- theta = e^(delta*h) (number of shares one share grows into after dividend reinvestment)
- p_div = (R/theta - d) / (u - d)
- delta = (Cu - Cd) / [theta * S * (u - d)]
- B = (u*Cd - d*Cu) / [R(u - d)]
- C = delta*S + B = [p_div*Cu + (1-p_div)*Cd] / R

#### Currencies

- p_curr = (Rd/Rf - d) / (u - d)
- delta = (Cu - Cd) / [Rf * S * (u - d)]
- B = (u*Cd - d*Cu) / [Rd(u - d)]
- C = delta*S + B = [p_curr*Cu + (1-p_curr)*Cd] / Rd

#### Futures

- p_future = (1 - d) / (u - d)
- delta = (Cu - Cd) / [F(u - d)]
- B = [(1-d)*Cu + (u-1)*Cd] / [R(u - d)]
- C = B = [p_future*Cu + (1-p_future)*Cd] / R
- This is equivalent to the dividend case with theta = R

---

### Types of Calculations

1. **One-period option pricing**: Given S, K, u, d, R, compute call/put price via replication or risk-neutral pricing
2. **Hedge ratio (delta) computation**: Calculate shares needed to replicate one option
3. **Two-period backward induction**: Price options at each node working backwards from expiration
4. **Dynamic replication**: Track how the replicating portfolio must be rebalanced as stock price changes
5. **Arbitrage profit calculation**: Sell overpriced option, buy synthetic, compute upfront profit
6. **American option early exercise check**: At each node, max(continuation value, immediate exercise value)
7. **Dividend-adjusted pricing**: Modify delta and p for continuous dividend yield
8. **Currency option pricing**: Adapt formulas with foreign and domestic interest rates
9. **Futures option pricing**: Use futures-specific payoff and risk-neutral probability

---

### Review Questions / Practice Problems

**Question 1a**: One-period binomial European put. S=$100, K=$95, r=8%, h=0.5, u=1.3, d=0.8. Price the put. (Multiple choice: $5.76, $7.47, $9.81, $12.52)

**Question 1b**: If observed put price is $8, what is the arbitrage? (Buy/sell put, buy/sell synthetic -- multiple choice)

**Question 2**: IBM call option (S=$100, K=$50, R=1.08). Compare call values under three different volatility scenarios:
- (a) u=1.2, d=0.95
- (b) u=1.4, d=0.6
- (c) u=1.4, d=0.4
Explain why the call value changes or does not change.

**Question 3**: Two-period binomial (S=100, K=75, R=1.20, u=1.5, d=0.5):
- (a) Price European call and American call; check for early exercise
- (b) Verify European put = 3.125, American put = 6.25; explain early exercise optimality
- (c) Verify put-call parity holds for European but not American options

---

## Chapter 8: Black-Scholes Model

### Main Topics / Sections

1. **From Binomial to Black-Scholes**
   - Letting n (number of periods) go to infinity
   - Continuously compounded returns become normally distributed
   - Terminal stock price ST becomes lognormally distributed
   - Consistency requirements for u, d parameterization by matching mean and variance
   - Formulas for u, d calibration using mu, sigma, q, T, n

2. **Black-Scholes Formula for European Call**
   - C = S*N(d1) - K*e^(-rT)*N(d2)
   - d1 = [ln(S/K) + (r + sigma^2/2)*T] / (sigma*sqrt(T))
   - d2 = d1 - sigma*sqrt(T)
   - N(x) = cumulative standard normal distribution function
   - Interpretation: C = delta_call*S + B_call (same replication form as binomial)

3. **Black-Scholes Formula for European Put**
   - P = K*e^(-rT)*N(-d2) - S*N(-d1)
   - Can be derived from put-call parity
   - P = delta_put*S + B_put

4. **Black-Scholes with Dividend Yield**
   - C = S*e^(-delta*T)*N(d1) - K*e^(-rT)*N(d2)
   - P = K*e^(-rT)*N(-d2) - S*e^(-delta*T)*N(-d1)
   - d1 = [ln(S*e^(-delta*T)/K) + (r + sigma^2/2)*T] / (sigma*sqrt(T))

5. **Black-Scholes for Currency Options**
   - rf = foreign risk-free rate, rd = domestic risk-free rate
   - C = S*e^(-rf*T)*N(d1) - K*e^(-rd*T)*N(d2)

6. **Black-Scholes for Futures Options**
   - Uses futures price F (or S)
   - C = S*e^(-rT)*N(d1) - K*e^(-rT)*N(d2)

7. **Delta Hedging**
   - Delta of call: N(d1) in (0, 1)
   - Delta of put: N(d1) - 1 in (-1, 0)
   - Delta of stock = 1, delta of bond = 0
   - Portfolio delta: sum(Ni * delta_i)
   - Delta neutral: sum(Ni * delta_i) = 0
   - Worked example: hedging a written call with stock

8. **Gamma (second-order sensitivity)**
   - Gamma = d(delta)/dS (rate of change of delta)
   - Positive for long calls/puts, negative for short calls/puts
   - Gamma of stock and T-bill = 0
   - Portfolio gamma: sum(Ni * Gamma_i)

9. **Delta-Gamma Hedging**
   - Using two options to neutralize both delta and gamma simultaneously
   - Example: sell 40-strike call, buy 1.2408 units of 45-strike call, buy 0.1749 shares

10. **Theta (time decay)**
    - Sensitivity of option price as time to expiration decreases
    - Call theta always negative (loses value as time passes)
    - Put theta can be positive or negative

11. **Vega and Rho**
    - Vega: sensitivity to volatility changes (most important Greek after delta)
    - Rho: sensitivity to interest rate changes (generally small impact)

12. **Implied Volatility**
    - Back out sigma from market price using BS formula
    - At-the-money options give best implied volatility estimates
    - Volatility smile/smirk: BS underprices OTM puts, overprices OTM calls

13. **Limitations of Black-Scholes / Understanding Market Prices**
    - Transaction costs and imperfect replication
    - Stochastic interest rates (minor issue)
    - Violations of lognormality: jumps, stochastic volatility, fat tails
    - Research frontier: structural models for volatility smirk patterns

---

### Key Definitions and Formulas

#### Core Black-Scholes Formulas

**European Call (no dividends):**
```
C = S*N(d1) - K*e^(-rT)*N(d2)
```
where:
```
d1 = [ln(S/K) + (r + sigma^2/2)*T] / (sigma*sqrt(T))
d2 = d1 - sigma*sqrt(T)
```

**European Put (no dividends):**
```
P = K*e^(-rT)*N(-d2) - S*N(-d1)
```

**With continuous dividend yield delta:**
```
C = S*e^(-delta*T)*N(d1) - K*e^(-rT)*N(d2)
d1 = [ln(S*e^(-delta*T)/K) + (r + sigma^2/2)*T] / (sigma*sqrt(T))
```

**Currency options:**
```
C = S*e^(-rf*T)*N(d1) - K*e^(-rd*T)*N(d2)
```

| Input Parameter | Description |
|----------------|-------------|
| S | Current underlying price |
| K | Strike price |
| T | Time to expiration (years) |
| r | Annual continuously compounded risk-free rate |
| sigma | Annual standard deviation of continuously compounded return |

#### Greeks Summary

| Greek | Definition | Call Sign | Put Sign |
|-------|-----------|-----------|----------|
| Delta (delta) | dC/dS | Positive (0 to 1) | Negative (-1 to 0) |
| Gamma (Gamma) | d^2C/dS^2 | Positive (long) / Negative (short) | Same as call |
| Theta (Theta) | dC/dt | Always negative | Can be +/- |
| Vega | dC/d(sigma) | Positive | Positive |
| Rho | dC/dr | Positive | Negative |

| Asset | Delta | Gamma |
|-------|-------|-------|
| Stock | 1 | 0 |
| Bond/T-bill | 0 | 0 |
| Portfolio | sum(Ni * delta_i) | sum(Ni * Gamma_i) |

#### Key Concepts

- **Delta hedging**: Hold -delta shares per written call to be delta neutral; needs rebalancing as delta changes
- **Gamma risk**: Delta changes as stock price moves; gamma measures how much rebalancing is needed
- **Delta-Gamma hedging**: Use two different options to neutralize both delta and gamma
- **Implied volatility**: The sigma that makes BS formula price = market price
- **Volatility smile/smirk**: Implied volatility varies by strike; BS underprices OTM puts (and ITM calls), overprices OTM calls (and ITM puts)

---

### Types of Calculations

1. **Black-Scholes call/put pricing**: Given S, K, T, r, sigma, compute d1, d2, N(d1), N(d2), then C or P
2. **Delta computation**: Delta_call = N(d1), Delta_put = N(d1) - 1
3. **Delta hedging**: Determine number of shares needed to neutralize portfolio delta
4. **Delta-neutral portfolio construction**: Solve N_shares such that portfolio delta = 0
5. **Gamma computation and interpretation**: How much delta changes per $1 stock move
6. **Delta-Gamma hedging**: Solve for positions in two options to achieve both delta and gamma neutral
7. **Option price with dividend yield**: Use adjusted d1 formula with S*e^(-delta*T)
8. **Currency option pricing**: Use rf in place of dividend yield
9. **Implied volatility extraction**: Given market price, solve for sigma
10. **Hedging P&L analysis**: Track profit/loss from delta-hedged position under stock price changes

---

### Review Questions / Practice Problems

**Question 1**: Show that Black-Scholes formulas for call and put satisfy put-call parity: C + K*e^(-rT) = P + S.

**Question 2**: S&P 500 portfolio floor. Current S&P 500 = 390, dividend yield = 3.3%, sigma = 15%, r = 7%, from July 1 to December 31 (T = 0.5). Find cost of a 370-strike put floor. (Multiple choice: $6.55, $5.89, $3.39, $9.20)

**Question 3**: Greeks analysis for call and put with S=50, K=50, T=1:
- (a) Sign of Delta, Gamma, Theta, Vega for the call
- (b) Sign of Delta, Gamma, Theta, Vega for the put
- (c) Effect of 30% stock price decrease on call Greeks (increase/decrease/unclear)
- (d) Effect of 30% stock price decrease on put Greeks (increase/decrease/unclear)

**Question 4**: True/False with brief explanation:
- (a) Under BS assumptions, options on same underlying with same maturity must have same implied volatility across all strikes.
- (b) When interest rates are negative, it is dominated to exercise an American put until maturity.
- (c) The delta of a long position of any option is positive.
