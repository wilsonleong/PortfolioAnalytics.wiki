# (work in progress)


**main.py**
* Runs the main application

**setup.py**
* Connects to MongoDB
* Platform and securities referential
* Transactions processing
* Weighted average cost calculation (when selling)
* Handling of uninvested cash balances

**mdata.py**
* Yahoo Finance API
* Get historical NAV
* Get historical FX rates
* Historical NAV processing, cache on MongoDB

**calc_fx.py**
* FX conversions

**calc_val.py**
* Latest NAV processing (both Yahoo Finance API and manual input of unsupported mutual funds)

**calc_summary.py**
* Portfolio summary, inc. uninvested cash
* Realised and unrealised PnL
* Adjustment: 1 fund -> allocation to 3 asset classes

**calc_returns.py**
* Modified Dietz Return (time-weighted): suitable measurement for a fund manager (emphasizes on overall trading decisions)
* Internal Rate of Return (money-weighted): suitable measurement for an individual investor (emphasizes on impacts of in/out flows)
* Yahoo Finance API (historical prices, FX rates)
* Historical cost vs valuation
* Calculates returns of benchmark (S&P 500)

**viz.py**
* Portfolio Performance (IRR) vs Benchmark (S&P 500)
* Cost vs Latest Valuation
* Realised PnL over time, breakdown by dividends & trading PnL
* Portfolio Composition
* Asset Allocation
* Currency Exposure
* Top Holdings
* Product Type Breakdown
* Holdings by Fund House

**pad.py**
* PAD reporting
* Transactions list
* Holdings summary (balance b/f and c/f)

**util.py**
* handling of date range periods