# 5. Stochastic Rates
[Back to contents](../README.md)
## Summary
In Week 5, we looked at stochastic interest rates,
which are interest rates that are random rather than
fixed. This means we cannot know exactly how much
an investment will be worth in the future.

We first looked at a fixed random interest rate,
where one rate is chosen and stays the same
throughout the investment period.

$$
P(1+R)^n
$$

We then looked at varying interest rates, where
the interest rate can change each year. The final
amount depends on the different rates applied
over the investment period.

$$
S_n=\prod_{i=0}^{n-1}(1+R_i)
$$

We also learned how to calculate the expected value
and variance of an investment. The expected value
tells us the average amount we would expect, while
the variance measures how much the possible results
differ from this average.

$$
\mathbb{E}(PS_n)=P(1+\mu)^n
$$

We also looked at regular deposits, where money is
added to an investment over time. The accumulated
value depends on the previous balance, the new
deposit and the interest rate for that year.

$$
A_n=(A_{n-1}+P_{n-1})(1+R_{n-1})
$$

Finally, we looked at log-normal distributions,
which can be used to model random interest-rate
growth and calculate the probability of reaching
a particular investment value.

Overall, this lesson showed how random interest
rates affect investment growth and how we can
measure the uncertainty in future values.
## My example

Suppose I invest £2,000 in a savings account for
2 years. However, I do not know what interest rate
I will receive.

The interest rate is randomly selected at the start
and stays the same for both years.

The possible interest rates are:

| Interest rate | Probability |
|---|---|
| 3% | 25% |
| 5% | 50% |
| 7% | 25% |

I want to calculate the expected final value
of my investment.

### 1. Calculate the final value for each rate

Using the compound interest formula:

$$
P(1+R)^n
$$

**If the interest rate is 3%:**

$$
2000(1.03)^2=£2,121.80
$$

**If the interest rate is 5%:**

$$
2000(1.05)^2=£2,205.00
$$

**If the interest rate is 7%:**

$$
2000(1.07)^2=£2,289.80
$$

### 2. Calculate the expected value
To find the expected value, I multiply each
possible final amount by its probability and
add the results together.

Using:

$$
\mathbb{E}[P(1+R)^n]
$$

Substituting the values:

$$
\mathbb{E}[P(1+R)^2]
=0.25(2121.80)+0.50(2205)+0.25(2289.80)
$$

$$
=530.45+1102.50+572.45
$$

$$
\mathbb{E}[P(1+R)^2]=£2,205.40
$$

### 3. Calculate the expected interest earned
The initial investment was £2,000.

$$
2205.40-2000=£205.40
$$

### 4. Conclusion
The expected final value of my investment is
£2,205.40, meaning I would expect to earn
£205.40 in interest.

However, this amount is not guaranteed because
the interest rate is random.

This example shows how we can calculate the
expected value of an investment when there
are different possible interest rates.

## Solved exercises

### Exercise 2 and 4a
<img src="../images/Week%205%20Q2.png" width="600">

<img src="../images/Week%205%20Q4.png" width="600">
<details>
<summary><strong>Click to view solutions</strong></summary>
<br>
<img src="../images/Week%205%20Solutions.jpg" width="500">
</details>
<br><br>

## Spreadsheet
[05-StochasticInterestRates.xlsx](../spreadsheets/05-StochasticInterestRates.xlsx)

This spreadsheet shows how an investment grows when
interest rates change randomly each year.

The model uses RANDARRAY to generate random numbers,
which are used to select different interest rates
based on their probabilities.

The blue cells can be changed to test different values:

- **B6:** Initial investment amount.
- **B7:** Number of years (1–5).
- **B8:** Number of simulations.
- **B9:** Histogram bin width.
- **A12:A14:** Possible annual interest rates.
- **B12:B14:** Probability of each interest rate.

The spreadsheet runs multiple simulations and calculates
the final investment value for each one.

It then calculates the average, standard deviation,
minimum and maximum of the simulated values.

The histogram shows how the final investment values
are distributed across the simulations. The model also compares the simulated average with
the theoretical expected value.

Overall, the spreadsheet shows how random interest
rates affect investment growth and how simulations
can help us understand the possible outcomes.