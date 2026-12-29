
# Black-Scholes Option Pricing

## 1. Objective

- Calculate theoretical European call and put option prices.
- Implement the Black-Scholes formula using Python.
- Verify Black-Scholes prices using Monte Carlo simulation.
- Understand how increasing simulations affects pricing accuracy.

## 2. Input Parameters

| Parameter | Value |
|---|---:|
| Stock | AAPL |
| Starting Stock Price | $270.92 |
| Strike Price | $270 |
| Time to Expiry | 1 Year |
| Risk-Free Rate | 3% |
| Daily Log Return Volatility | 2.0016% |
| Annualized Volatility | 31.7752% |
| Dividend Yield Assumption | 0% |

Historical volatility was obtained from Project 4.

## 3. Important Concepts

### Option
An option is a contract that gives the buyer the right, but not the obligation, to buy or sell an asset at a predetermined price.

### Call Option
- Gives the buyer the right to buy a stock.
- Benefits from higher stock prices.
- Payoff = max(Ending Price - Strike Price, 0)

### Put Option
- Gives the buyer the right to sell a stock.
- Benefits from lower stock prices.
- Payoff = max(Strike Price - Ending Price, 0)

### Strike Price
The predetermined price at which the option holder has the right to buy or sell the stock.

### Premium
The amount paid to purchase an option.

### Payoff
The value of an option at expiration, before subtracting the premium.

Profit = Payoff - Premium

This simple profit calculation ignores financing costs and fees.

### European Option
An option that can only be exercised at expiration.

### American Option
An option that can be exercised at any time up to and including expiration.

### Risk-Free Rate
The theoretical return earned without taking investment risk.

We assumed a constant risk-free rate of 3%.

### Discounting
Converting future money into today's value.

Present Value = Future Value × exp(-r × T)

Example:
$100 received after one year is worth approximately
$97.04 today at a continuously compounded 3% interest rate.

## 4. Black-Scholes Model

A mathematical model used to calculate the theoretical price of European options.

### Formula

d1 = [ln(S/K) + (r + volatility²/2) × T] / (volatility × sqrt(T))

d2 = d1 - volatility × sqrt(T)

Call Price = S × N(d1) - K × exp(-rT) × N(d2)

Put Price = K × exp(-rT) × N(-d2) - S × N(-d1)

Where:

- S = Current stock price
- K = Strike price
- r = Risk-free rate
- T = Time to expiration in years
- Volatility = Annualized volatility
- N = Standard normal cumulative distribution function

### Cumulative Distribution Function (CDF)

Calculates the probability that a normally distributed value is less than or equal to a specified number.

Example:
N(0) = 0.5

This means 50% of the standard normal distribution lies below zero.

N(d1) acts as a weighting factor in option pricing.

N(d2) represents the risk-neutral probability that the call option expires above the strike price, under the model assumptions.

## 5. Monte Carlo Option Pricing

Monte Carlo estimates option prices by generating many possible future stock prices.

Steps:

1. Calculate risk-neutral simulation mean.
2. Calculate volatility over the expiry period.
3. Simulate ending stock prices.
4. Calculate call and put payoffs.
5. Calculate average payoffs.
6. Discount average payoffs to today's value.
7. Compare against Black-Scholes prices.

Simulation Mean = (r - volatility²/2) × T

Simulation Volatility = volatility × sqrt(T)

Random Return = random.gauss(Simulation Mean, Simulation Volatility)

Ending Price = Starting Price × exp(Random Return)

Option Price = Average Payoff × exp(-rT)

## 6. Black-Scholes Results

| Option | Theoretical Price |
|---|---:|
| Call | $38.27 |
| Put | $29.37 |

## 7. Monte Carlo Results (10,000 Simulations)

| Option | Monte Carlo Price | Percentage Error |
|---|---:|---:|
| Call | $37.72 | 1.44% |
| Put | $29.82 | 1.53% |

## 8. Monte Carlo Convergence

| Simulations | Call Error | Put Error |
|---:|---:|---:|
| 10,000 | 1.44% | 1.53% |
| 100,000 | 0.66% | 0.06% |
| 1,000,000 | 0.23% | 0.18% |

Increasing simulations generally improves the reliability of Monte Carlo estimates.

However, because simulations involve randomness, the observed error does not necessarily decrease every time.

## 9. Model Assumptions and Limitations

- Constant volatility.
- Constant risk-free rate.
- No dividends.
- Normally distributed log returns under the model.
- No transaction costs.
- European-style exercise.
- The calculated prices are theoretical and may differ from actual market prices.

## 10. Conclusion

Successfully implemented the Black-Scholes option pricing model and independently estimated European option prices using Monte Carlo simulation.

Both methods produced similar results, with pricing errors below 0.25% for one million simulations.
