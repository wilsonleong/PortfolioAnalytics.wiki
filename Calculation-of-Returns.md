# Portfolio Returns

Generally speaking, there are 2 types of returns that can be calculated:
* Money-weighted rate of return (MWRR), i.e. Internal Rate of Return (IRR)
* Time-weighted rate of return (TWRR), i.e. Modified Dietz Return
<br><br>In my portfolio performance calculations, I use IRR.

## Annualised Return
Accumulative Returns should be annualised when the period is beyond 1Y, so that they can be compared against different periods like for like.
<br><br>
Formula:
<br>![Annualised Return Calculation](https://github.com/wilsonleong/PortfolioAnalytics/blob/main/wiki/calc_annualisedreturn.png)

## Internal Rate of Return (IRR)
The IRR is a money-weighted calculation. It provides a more accurate calculation of returns on the investment as an investor.
<br><br>
The calculation is done by the XIRR function using the **scipy** library.

Formula:
<br>![IRR Calculation](https://github.com/wilsonleong/PortfolioAnalytics/blob/main/wiki/calc_irr.png)
<br><br>
Source: https://www.investopedia.com/terms/i/irr.asp

## Modified Dietz Return
Modified Dietz Return is a time-weighted calculation. This method is suitable for calculating returns for mutual funds as fund managers, because it emphasizes on the overall returns of the investment strategy, rather than the timing of cash flows (i.e. investors deposits & withdrawals).
<br><br>
Formula:
<br>![Modified Dietz Return Calculation](https://github.com/wilsonleong/PortfolioAnalytics/blob/main/wiki/calc_md.png)
<br><br>
Source: https://www.canadianportfoliomanagerblog.com/how-to-calculate-your-modified-dietz-rate-of-return/