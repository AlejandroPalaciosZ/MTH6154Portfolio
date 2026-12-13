# 4. Bonds
[Back to contents](../README.md)
## Summary
In Week 4, we looked at bonds, which are investments
that pay regular interest payments called coupons.
At the end of the bond's term, the investor also
receives a final repayment, known as redemption.

We learned how to calculate the present value of a
bond by discounting each coupon and the final
redemption payment.

$$
PV=\sum_{t=1}^{T}\frac{C}{(1+r)^t}
+\frac{RF}{(1+r)^T}
$$

We also looked at the no-arbitrage principle, which
means two investments with the same future cash flows
should have the same price. This helps us find the
fair price of a bond.

Another topic was bond yield, which is the interest
rate that makes the present value of the bond's
payments equal to its current price.

We also learned about spot rates, which are interest
rates for different investment periods. These allow
us to value payments using different rates depending
on when they are received.

$$
D(T)=\frac{1}{(1+s_T)^T}
$$

Finally, we looked at forward rates, which are
interest rates agreed today for a period in the
future. These can be calculated using spot rates.

$$
(1+f_{n_1,n_2})^{n_2-n_1}
=\frac{D(n_1)}{D(n_2)}
$$

Overall, this lesson showed how bonds are valued
and how different interest rates affect their prices.
## My example
Suppose I want to buy a bond with a face value of £750.
The bond pays an annual coupon rate of 3% and matures
in 4 years.

I want to calculate the present value of the bond
using a market interest rate of 4%.
### 1. Calculate the annual coupon
The annual coupon is 3% of the face value.

$$
C=750(0.03)
$$

$$
C=£22.50
$$

This means I receive £22.50 every year for 4 years.
At the end of Year 4, I also receive the £750
face value because the bond is redeemed at par.
### 2. Identify the cash flows
The bond pays:

- Year 1: £22.50
- Year 2: £22.50
- Year 3: £22.50
- Year 4: £772.50

The final payment includes the last coupon
and the £750 redemption payment.
### 3. Calculate the present value
Using the bond present value formula:

$$
PV=\sum_{t=1}^{T}\frac{C}{(1+r)^t}
+\frac{RF}{(1+r)^T}
$$

Since the bond is redeemed at par, $R=1$.

Substituting the values:

$$
PV=\frac{22.50}{1.04}
+\frac{22.50}{1.04^2}
+\frac{22.50}{1.04^3}
+\frac{772.50}{1.04^4}
$$

Discounting each payment:

$$
PV=21.63+20.80+20.00+660.34
$$

$$
PV\approx £722.78
$$

### 4. Comparing the present value with face value
The present value is lower than the £750 face value.

The difference is:

$$
750-722.78=£27.22
$$

This happens because the coupon rate of 3%
is lower than the market interest rate of 4%.
### 5. Conclusion

The bond has a present value of approximately
£722.78, even though it repays £750 at maturity.

This shows how the market interest rate affects
the value of a bond. When the market interest rate
is higher than the coupon rate, the bond's present
value is lower than its face value.

## Solved exercises
### Exercise 5a and 6
<img src="../images/Week%204%20Q5.png" width="600">

<img src="../images/Week%204%20Q6.png" width="600">
<details>
<summary><strong>Click to view solutions</strong></summary>
<br>
<img src="../images/Week%204%20Solutions.jpg" width="500">
</details>
<br><br>

## Spreadsheet

[04-Bonds.xlsm](../spreadsheets/04-Bonds.xlsm)

This spreadsheet shows how to calculate the present
value and yield of a bond using its coupon payments
and redemption value.

The blue cells can be changed to test different values:

- **B5:** Bond face value.
- **B6:** Annual coupon rate.
- **B7:** Years until maturity.
- **B8:** Market interest rate.
- **B9:** Quoted market price.
- **B10:** Redemption multiple.
- **G24:G35:** Spot rates for different years.

The maturity date is calculated automatically using
the settlement date and the number of years in B7.

Changing these inputs updates the bond calculations
and the price-yield chart.

The spreadsheet also has a Goal Seek button that
changes the market interest rate until the calculated
bond price matches the quoted market price.

I also used Excel's PRICE and YIELD functions to
check that they give the same results as my
calculations.

Overall, the model shows how coupon payments,
rest rates affect bond prices
and yields.