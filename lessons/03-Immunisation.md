# 3. Immunisation

[Back to contents](../README.md)

## Summary

In Week 3, we looked at immunisation, which is used to protect
against changes in interest rates. We learned that even if assets
and liabilities have the same present value, their values might
change differently when interest rates change.

We looked at duration, which measures the average time of cash
flows, weighted by their present values. It also helps us
understand how sensitive an investment is to changes in
interest rates.
$$
D=\frac{\sum_{t=1}^{n}t\,PV(CF_t)}{PV}
$$
We also learned about convexity, which measures how the
relationship between present value and interest rates changes
as interest rates move.
$$
C=\frac{\sum_{t=1}^{n}t(t+1)\,PV(CF_t)}{PV(1+r)^2}
$$
Finally, we looked at Redington immunisation, where we try to
match the present value and duration of assets and liabilities,
while making sure the assets have greater convexity.
$$
PV_A=PV_L
$$
$$
D_A=D_L
$$
$$
C_A>C_L
$$
Overall, this lesson showed how duration and convexity can
help us choose assets that protect future liabilities against
small changes in interest rates.
## My example

Suppose I need to pay £1,000 in 3 years. I have an
investment that will pay me £500 in Year 1 and £600
in Year 2.

I want to compare the present value and duration of
my assets and liability using an interest rate of 5%.

### 1. Present value of the assets

I discount each payment back to today.

$$
PV_A=\frac{500}{1.05}+\frac{600}{1.05^2}
$$

$$
PV_A=476.19+544.22=£1,020.41
$$

### 2. Present value of the liability

The liability is £1,000 due in 3 years.

$$
PV_L=\frac{1000}{1.05^3}
$$

$$
PV_L=£863.84
$$

The assets have a higher present value than the liability,
so they are not matched.

### 3. Duration of the assets

Duration measures the average timing of the cash flows,
weighted by their present values.

$$
D_A=\frac{1(476.19)+2(544.22)}{1020.41}
$$

$$
D_A\approx1.53\text{ years}
$$

### 4. Duration of the liability

Since the liability is a single payment in Year 3,
its duration is simply:

$$
D_L=3\text{ years}
$$

### 5. Conclusion

The assets have a higher present value than the liability,
but their durations are different.

This means the assets and liability will react differently
when interest rates change.

To immunise the liability, I would need to adjust my
assets so their present value and duration match the
liability, while also checking the convexity condition.
## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx): what it
does, which cells to change and what to look at.
