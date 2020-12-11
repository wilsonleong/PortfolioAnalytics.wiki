# Portfolio Returns

Generally speaking, there are 2 types of returns that can be calculated:
* Time-weighted rate of return (TWRR), i.e. Modified Dietz Return
* Money-weighted rate of return (MWRR), i.e. Internal Rate of Return (IRR)

## Annualised Return
Accumulative Returns should be annualised when the period is beyond 1Y, so that they can be compared against different periods like for like.

## Modified Dietz Return
Modified Dietz Return is a time-weighted calculation. This method is suitable for calculating returns for mutual funds as fund managers, because it emphasizes on the overall returns of the investment strategy, rather than the timing of cash flows (i.e. investors deposits & withdrawals).

## Internal Rate of Return (IRR)
The IRR is a money-weighted calculation. It provides a more accurate calculation of returns on the investment as an investor.
<p>
The calculation is done by the XIRR function using the scipy library.

Formula:<br>
![](https://github.com/wilsonleong/PortfolioAnalytics/blob/main/calc_irr.png)
<br>Source: https://www.investopedia.com/terms/i/irr.asp