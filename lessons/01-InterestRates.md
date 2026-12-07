# 1. Interest rates

[Back to contents](../README.md)

## Summary

In Week 1, we looked at how interest rates affect the growth of money. Simple interest only applies to the original amount, whereas compound interest also applies to interest already earned. Because of this, compound interest normally leads to more growth over time.

Simple interest is calculated using:
$$A=P(1+rt)$$
Compound interest is calculated using:
$$
A=P(1+r)^t
$$
We also looked at different compounding frequencies, such as annual, monthly and continuous compounding. The effective interest rate is useful because it lets us compare interest rates fairly, regardless of how often interest is added.

For interest compounded n times per year, the effective interest rate is:
$$
r_{\mathrm{eff}}=\left(1+\frac{r}{n}\right)^n-1
$$
For continuous compounding, the amount grows according to:
$$
A=Pe^{rt}
$$
## My example
Suppose I have £1,250 saved towards buying a new laptop in
3 years. I put the money into a savings account offering an
annual interest rate of 4.5%. I want to compare how much
money I would have if interest was compounded annually
or quarterly.
### 1. Annual compounding
Using the compound interest formula:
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
### 2. Quarterly compounding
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
### 3. Comparing the results
The difference between the two methods is:
$$
1429.59-1426.46=£3.13
$$
Quarterly compounding gives a slightly higher final
amount because interest is added more often. This means
the interest earned can start earning additional interest
sooner.
## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
