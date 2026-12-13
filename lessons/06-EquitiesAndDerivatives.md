# 6. Equities and Derivatives

[Back to contents](../README.md)

## Summary
In Week 6, we looked at shares and financial derivatives.
Shares represent ownership in a company, while derivatives
are contracts whose value depends on another asset,
such as a share.

We first looked at forwards, which are agreements to
buy or sell an asset at a fixed price in the future.
Unlike options, forwards are obligations, meaning
the contract must be fulfilled. The fair forward
price is calculated using the current share price
and the discount factor.

$$
F=\frac{S}{D(T)}
$$

We then looked at options, which give the buyer the
right, but not the obligation, to buy or sell an asset
at a fixed price. A call option gives the right to buy,
while a put option gives the right to sell. European
options can only be exercised at expiry.

The payoff of a European call option is:    $(S(T)-K)^+$

The payoff of a European put option is: $(K-S(T))^+$

We also looked at log-normal distributions, which
can be used to model random investment growth
and calculate the probability of reaching a
particular future value.

$$
S_n\sim\mathrm{LogNormal}(n\mu,n\sigma^2)
$$

Overall, this lesson showed how shares, forwards
and options work, and how their values depend on
changes in the underlying asset price.

## My example
Suppose I am interested in buying shares in a company.
The current share price is £80, and I want to see
what happens if the share price increases in the future.

I will compare a forward contract and a European
call option.
### 1. Calculate the fair forward price
The current share price is £80, the interest rate
is 4% and the contract expires in 2 years.

Using the formula:

$$
F=\frac{S}{D(T)}
$$

With continuous compounding:

$$
D(T)=e^{-rT}
$$

Substituting the values:

$$
F=\frac{80}{e^{-0.04(2)}}
$$

$$
F=80e^{0.08}
$$

$$
F\approx £86.66
$$

This means I can agree today to buy the share
for £86.66 in 2 years.
### 2. Calculate the forward payoff
Suppose the share price increases to £95
when the contract expires.

The payoff from the long forward is:

$$
S(T)-F
$$

Substituting the values:

$$
95-86.66=£8.34
$$

This means I gain £8.34 because I agreed to
buy the share for less than its market value.
### 3. Calculate the call option payoff
Now suppose I buy a European call option with
a strike price of £85.

The call option gives me the right to buy
the share for £85 when the option expires.

Using the formula:

$$
(S(T)-K)^+
$$

If the share price increases to £95:

$$
(95-85)^+=£10
$$

The call option has a payoff of £10.
However, if the share price falls to £75:

$$
(75-85)^+=£0
$$

I would not exercise the option because
buying the share for £85 would be more
expensive than buying it in the market.
### 4. Comparing the results
The main difference is that a forward is
an obligation, while a call option gives
me the choice to buy the share.

If the share price increases, both contracts
can have positive payoffs.

However, if the share price falls, the
forward can have a negative payoff, while
the call option payoff cannot be negative.

### 5. Conclusion

This example shows the difference between
forwards and call options.

A forward means I must buy the share at
the agreed price, while a call option
allows me to choose whether to buy it.

The call option payoff cannot be negative,
although buying the option would normally
have an initial cost.

## Solved exercises

### Exercise 3 and 4
<img src="../images/Week%206%20Q.png" width="600">
<details>
<summary><strong>Click to view solutions</strong></summary>
<br>
<img src="../images/Week%206%20Solutions.jpg" width="500">
</details>
<br><br>

## Spreadsheet

[06-EquitiesAndDerivatives.xlsx](../spreadsheets/06-EquitiesAndDerivatives.xlsx)

This spreadsheet shows how forward contracts and
European call and put options work.

The model calculates the fair forward price and
shows how the payoffs change depending on the
share price at expiry.

The blue cells can be changed to test different values:

- **B6:** Current share price.
- **B7:** Option strike price.
- **B8:** Time to expiry.
- **B9:** Continuously compounded interest rate.
- **B10:** Price increment, which controls the range
  and spacing of share prices in the charts.
- **B11:** Share price at expiry.

Changing these inputs updates the calculations
and the payoff charts.

The spreadsheet includes three charts showing
the payoffs of call options, put options and
forward contracts.

Overall, the model shows how the payoffs of different contracts depend on the share price and how the fair forward price is calculated.
