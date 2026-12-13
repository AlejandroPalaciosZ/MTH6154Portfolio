# 1. Interest rates

[Back to contents](../README.md)

## Summary

In Week 1, we looked at how interest rates affect the growth of money. Simple interest only applies to the original amount, whereas compound interest also applies to interest already earned. Because of this, compound interest normally leads to more growth over time.

Simple interest is calculated using:

$$A=P(1+rt)$$

Compound interest is calculated using:

$$A=P(1+r)^t$$

We also looked at different compounding frequencies, such as annual, monthly and continuous compounding. The effective interest rate is useful because it lets us compare interest rates fairly, regardless of how often interest is added.

For interest compounded n times per year, the effective interest rate is:

$$r_{\mathrm{eff}}=\left(1+\frac{r}{n}\right)^n-1$$

For continuous compounding, the amount grows according to:

$$A=Pe^{rt}$$

## My example
Suppose I have £1,250 saved towards buying a new laptop in
3 years. I put the money into a savings account offering an
annual interest rate of 4.5%. I want to compare how much
money I would have using simple interest, annual compounding
and quarterly compounding.
### 1. Simple interest
With simple interest, interest is only calculated on the
original amount invested.
Using the formula:

$$A=P(1+rt)$$

Substituting the values:

$$A=1250(1+0.045(3))$$

$$A=£1,418.75$$

### 2. Annual compounding
With compound interest, interest is also earned on interest
from previous years.
Using the formula:

$$
A=P(1+r)^t
$$

Substituting the values:

$$
A=1250(1.045)^3
$$

$$
A=£1,426.46
$$

### 3. Quarterly compounding
With quarterly compounding, interest is added 4 times
per year.
Using the formula:

$$
A=P\left(1+\frac{r}{n}\right)^{nt}
$$

Substituting the values:

$$
A=1250\left(1+\frac{0.045}{4}\right)^{4(3)}
$$

$$
A=£1,429.59
$$

### 4. Comparing the results
The final amounts are:
- Simple interest: £1,418.75
- Annual compounding: £1,426.46
- Quarterly compounding: £1,429.59 

The difference between simple interest and quarterly
compounding is:

$$
1429.59-1418.75=£10.84
$$

Quarterly compounding gives the highest final amount,
followed by annual compounding and then simple interest.
This is because compound interest earns interest on previous
interest, and more frequent compounding increases the
amount earned.
## Solved exercises
### Exercise 1 (a–b) and 6
<img src="../images/Week%201%20Q1.png" width="600">

<img src="../images/Week%201%20Q6.png" width="600">

<details>
<summary><strong>Click to view solutions</strong></summary>
<br>
<img src="../images/Week%201%20Solutions.jpg" width="500">
</details>
<br><br>

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx)

This spreadsheet compares how an investment grows using
simple interest, compound interest and continuous compounding.
It also shows how different compounding frequencies affect
the effective annual interest rate.

The yellow cells are the inputs that can be changed:

- **B6:** Starting investment amount.
- **B7:** Annual interest rate.
- **B8:** Number of years. (With a max of 50)
- **B9:** Number of times interest is compounded per year.

Changing these values updates the calculations and the
investment growth chart.

The chart compares the different methods over time.
It shows that compound interest grows faster than simple
interest because interest is earned on previous interest.
Increasing the compounding frequency also increases the
final amount for the same positive nominal interest rate.

The spreadsheet also compares effective annual interest
rates for different compounding frequencies, allowing
us to see how often interest is added affects the
actual yearly return.
