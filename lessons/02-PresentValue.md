# 2. Present Value
[Back to contents](../README.md)
## Summary
In Week 2, we looked at present value, which tells us how
much money received in the future is worth today. We
calculate this by discounting future payments using an
interest rate.

$$
PV=\frac{V}{(1+r)^t}
$$

We also looked at cash flows, where we receive or pay
different amounts over time. To find their total present
value, we discount each payment $a_t$ and add them together.

$$
PV=\sum_{t=1}^{n}\frac{a_t}{(1+r)^t}
$$

A perpetuity is when the same payment is received every
year forever. Where:

$$
PV=\frac{a}{r}
$$

We also learned how to compare payments made at different
times by comparing their present values.

Finally, we looked at rates of return and IRR. IRR is the
interest rate that makes the net present value (NPV)
of an investment equal to zero.

$$
NPV=\sum_{t=0}^{n}\frac{CF_t}{(1+r)^t}
$$

Overall, this lesson showed how we can use present value
and interest rates to compare different payments and
investments.

## My example
Suppose I am considering an investment that costs £1,500
today. The investment will pay me £600 at the end of each
year for the next 3 years.

I want to find out whether the investment is worth it,
assuming an annual interest rate of 5%.
### 1. Present value of the payments
To find the present value, I discount each future payment
back to today using:

$$
PV=\sum_{t=1}^{n}\frac{a_t}{(1+r)^t}
$$

Substituting the values:

$$
PV=\frac{600}{1.05}
+\frac{600}{1.05^2}
+\frac{600}{1.05^3}
$$

$$
PV=571.43+544.22+518.30
$$

$$
PV=£1,633.95
$$

### 2. Net present value (NPV)
The investment costs £1,500, so I subtract this from
the present value of the future payments.

$$
NPV=PV-\text{Initial Investment}
$$

$$
NPV=1633.95-1500
$$

$$
NPV=£133.95
$$
### 3. Conclusion
The NPV is positive, meaning the present value of the
payments is higher than the initial investment.

This means the investment would be worthwhile at a
5% required rate of return, as it gives £133.95 more
in present value than it costs.

## Solved exercises
### Exercise 1 and 4
<img src="../images/Week%202%20Q1.png" width="600">

<img src="../images/Week%202%20Q4.png" width="600">
<details>
<summary><strong>Click to view solutions</strong></summary>
<br>
<img src="../images/Week%202%20Solutions.jpg" width="500">
</details>
<br><br>

## Spreadsheet
[02-PresentValue.xlsm](../spreadsheets/02-PresentValue.xlsm)

This spreadsheet shows how future payments are discounted
to find their present value. It also calculates the net
present value (NPV) and internal rate of return (IRR)
of an investment.

The blue cells can be changed to test different values:
- **B4:** Annual interest rate.
- **B6:** Annual perpetuity payment.
- **B7:** Future payment amount.
- **B8:** Time until the future payment.
- **B14:B19:** Investment cash flows.

Changing these inputs updates the present value
calculations, NPV and IRR.

The spreadsheet also has a Goal Seek button that
automatically changes the interest rate until NPV
equals zero. This allows us to compare the result
with the IRR calculated using Excel's IRR function.

Overall, the model shows how interest rates affect
present values and how NPV and IRR can be used
to compare investments.
