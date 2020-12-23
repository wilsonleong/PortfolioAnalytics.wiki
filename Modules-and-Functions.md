## main.py
This module runs the main application. The process goes like this:
1. Setup: update platform and security referential, cash balances -> cache on DB
2. Setup: process new transactions
3. Market data: collect the latest (including intra-day) NAV of supported stocks, ETFs and mutual funds with existing holdings -> cache on DB
4. Market data: collect the latest (including intra-day) FX rates -> cache on DB
5. Market data: collect historical EOD USDHKD exchange rates -> cache on DB
6. Market data: collect historical EOD market data of supported stocks, ETFs and mutual funds including those already sold -> cache on DB
7. Calculations: compute portfolio summary and IRR%s -> cache on DB
8. Visualisations: load cached data from DB and plot various charts



## setup.py
This module handles the following:
* Connects to MongoDB
* Platform and securities referential
* Transactions processing
* Weighted average cost calculation (when selling)
* Handling of uninvested cash balances

#### Functions: processing
`InsertPlatform(PlatformName, Currency)`
<br>This function inserts a record to the **Platform** table.

`InsertSecurity(db, SecurityCode, SecurityAssetClass, SecurityAssetType, SecurityCategory, SecurityName, SecurityCcy, SecurityFXCode, BBGPriceMultiplier, FundHouse, YahooFinanceTicker)`
<br>This function inserts a record to the **Security** table.

`InsertTransaction(db, Platform, Date, Type, BBGCode, CostInPlatformCcy, PriceInSecurityCcy, Quantity, Dividend=None, Comment=None)`
<br>This function inserts a record to the **Transactions** table.

`UpdateLatestFXrates()`
<br>This function collects the latest FX rates (via Yahoo Finance API) of a list of predefined currency pairs. NOTE: Previously, the data was collected via Bloomberg Terminal API, hence the data field names.

`UpdateLatestBullionRates()`
<br>This function collects the latest precious metal rates (via Yahoo Finance API) of a list of predefined commodities.

`InitialSetup()`
<br>This function runs the initial setup of the following:
* Platforms
* Securities

`InsertHistTransactions(start_date=datetime.datetime(2020,12,1)`
<br>This function inserts transactions from the specified start date (old records are removed first).

#### Functions: return data/objects
`ConnectToMongoDB()`
<br>This function establishes the connection to the MongoDB.

`GetPlatformCurrency(platform)`
<br>This function gets the currency of the specified platform.

`GetSecurityCurrency(security)`
<br>This function gets the currency of the specified security.

`GetWeightedAvgCost(TransactionDate, BBGCode, Quantity, Platform)`
<br>This function gets the weighted average cost for the specified security and platform, returned in the specified platform's currency.

`GetWeightedAvgCostPerUnitInSecCcy(bbgcode, platform)`
<br>This function gets the weighted average cost per unit for the specified security and platform, returned in the security's currency using the latest FX conversion rates.

`GetAllTransactions()`
<br>This function gets all the transactions on the DB, returned as a pandas data frame.

`GetSecurities()`
<br>This function gets all the full list of security referential on the DB, returned as a pandas data frame.

`GetYahooFinanceTicker(bbgcode)`
<br>This function converts a Bloomberg ticker code (unique identifier - supports all instruments) into Yahoo Finance ticker (does not support most mutual funds), in order to call the Yahoo Finance APIs.

`GetTransactionsETFs()`
<br>This function gets the list of transactions of those instruments supported by Yahoo Finance, i.e. stocks, ETFs, and very limited mutual funds. NOTE: The naming of this function is because only ETFs were in scope originally.

`GetETFDataDataRanges(bbgcode)`
<br>This function gets the start and end dates for the security (supported by Yahoo Finance), so that historical prices can be collected for specified dates only.

`GetBankAndCashBalances()`
<br>This function gets the separate data source (XLSX) for bank, cash, and gold balances.



## mdata.py
* Yahoo Finance API
* Get historical NAV
* Get historical FX rates
* Historical NAV processing, cache on MongoDB

#### Functions: processing

`UpdateLastNAV()`
<br>This function gets the latest NAV for the list of predefined securities, and stores it on the same file.

`ProcessHistoricalMarketData(bbgcode=None, platform=None, start_date=None)`
<br>This function processes the historical market data for the list of supported instruments:
* collects the historical data for relevant date ranges (based on transactions)
* fills dates of market holidays with the previous prices
* saves the data on MongoDB

`ProcessHistoricalUSDHKD()`
<br>This function collects the historical USDHKD rate and stores it on MongoDB.

`ProcessHistoricalSPX()`
<br>This function collects the historical S&P 500 closing price and stores it on MongoDB.

#### Functions: returns data/object

`Ccypair2YFTicker(ccypair)`
<br>This function converts a currency pair into Yahoo Finance ticker.

`GetLatestPrice(ticker, display_log=False)`
<br>This function gets the latest price of the specified security.

`GetHistoricalData(bbgcode=None, start_date=None)`
<br>This function collects the cached historical data of the specified security from MongoDB.

`GetHistoricalUSDHKD()`
<br>This function collects the cached historical USDHKD rate from MongoDB (for converting into base currency HKD).

`GetHistoricalSPX()`
<br>This function collects the cached historical S&P 500 closing price from MongoDB (for bench-marking portfolio returns against).



## calc_fx.py
* FX conversions

`ConvertFX(ccy_source, ccy_target)`
<br>This function returns the FX conversion rate, using latest live rate from Yahoo Finance API (to be called during initialisation only).

`GetFXRate(target_ccy, original_ccy)`
<br>This function returns the FX conversion rate, using cached data from MongoDB (available for predefined list of currencies only).

`ConvertTo(target_ccy, original_ccy, original_amount)`
<br>This function converts the amount from one currency to another, using cached data from MongoDB (available for predefined list of currencies only).



## calc_val.py
* Latest NAV processing (both Yahoo Finance API and manual input of unsupported mutual funds)

`ProcessLastNAV()`
<br>This function processes the latest NAV (both from Yahoo Finance API for stocks & ETFs, as well as manual input source for mutual funds), gets the latest FX conversion rates from security currency to platform currency, and stores it on MongoDB.

`GetLastNAV()`
<br>The function collects the cached latest NAV data along with FX conversion rates from MongoDB (to feed into the portfolio summary computation).



## calc_summary.py
* Portfolio summary, inc. uninvested cash
* Realised and unrealised PnL
* Adjustment: 1 fund -> allocation to 3 asset classes

#### Functions: processing

`GetPortfolioSummary()`
<br>This function computes the portfolio summary; it also adjusts for Allianz Income & Growth by splitting this fund into 3 separate asset classes

`GetPortfolioSummaryIncCash()`
<br>This function computes the portfolio summary, including cash and gold balances.

`CalcPortfolioSummaryAndCacheOnDB()`
<br>This function calls the computation of portfolio summary (original, adjusted), and portfolio summary including cash/gold, and cache them on MongoDB.

#### Functions: returns data/object

`GetHistoricalRealisedPnL()`
<br>This function returns the historical **realised PnL**.

`GetPortfolioSummaryFromDB(summary_type='Original')`
<br>This function collects the cached portfolio summary from MongoDB.

`GetPnLUnrealised()`
<br>This function returns the **unrealised PnL**.

`TopHoldings()`
<br>This function returns the top holdings in the consolidated portfolio.



## calc_returns.py
* Internal Rate of Return (money-weighted): suitable measurement for an individual investor (emphasizes on impacts of in/out flows)
* Yahoo Finance API (historical prices, FX rates)
* Historical cost vs valuation
* Calculates returns of benchmark (S&P 500)

#### Functions: processing

`CalcIRRAndCacheOnDB()`
<br>This function calculates the IRR (Internal Rate of Return) of a predefined list of date ranges for the entire consolidated portfolio, and caches them on MongoDB.

#### Functions: returns data/object

`CalcIRR(platform=None, bbgcode=None, period=None)`
<br>This function calculates the IRR (Internal Rate of Return) of the specified platform, ticker, and date range.

`GetIRRFromDB()`
<br>This function collects the cached IRR from MongoDB.

`CalcPortfolioHistoricalValuation(platform=None, bbgcode=None, start_date=None)`
<br>This function calculates the historical valuation of the specified platform, ticker, and start date - this is used in the plot over time of cost vs valuation.

`CalcPortfolioHistoricalCost(platform=None, start_date=None, base_ccy='HKD')`
<br>This function calculates the historical investment cost of the entire portfolio (or specified platform) - this is used in the plot over time of cost vs valuation..

`GetSPXReturns()`
<br>This function returns the S&P 500 performance for a predefined list of date ranges - this is used in the bench-marking of the portfolio performance.



## viz.py
* Portfolio Performance (IRR) vs Benchmark (S&P 500)
* Cost vs Latest Valuation
* Realised PnL over time, breakdown by dividends & trading PnL
* Portfolio Composition
* Asset Allocation
* Currency Exposure
* Top Holdings
* Product Type Breakdown
* Holdings by Fund House

`DisplayPnL()`
<br>This function displays a summary of realised and unrealised PnL in plain text format in the console

`DisplayPortfolioSummary()`
<br>This function displays a summary of the portfolio in plain text format in the console

`DisplayReturnPct()`
<br>This function displays the portfolio returns, bench-marked against S&P 500 returns.
![DisplayReturnPct()](https://github.com/wilsonleong/PortfolioAnalytics/raw/main/screenshots/PortfolioPerformance.png)

`PlotPortfolioComposition()`
<br>This function plots a donut chart of the portfolio composition by predefined categories
![PlotPortfolioComposition()](https://github.com/wilsonleong/PortfolioAnalytics/raw/main/screenshots/PortfolioComposition.png)

`PlotAssetAllocationCurrencyExposure(group_small_items=0.01)`
<br>This function plots a donut chart of asset allocation and currency exposure; it can group items below a threshold into a single group.
![PlotAssetAllocationCurrencyExposure(group_small_items=0.01)](https://github.com/wilsonleong/PortfolioAnalytics/raw/main/screenshots/AssetAllocationAndCurrencyExposure.png)

`PlotPortfolioCompositionBy(by='SecurityType', inc_cash=True)`
<br>This function plots a donut chart of the portfolio broken down by a specified data field, e.g. Product Type / Fund House.
![PlotPortfolioCompositionBy(by='SecurityType', inc_cash=True)](https://github.com/wilsonleong/PortfolioAnalytics/raw/main/screenshots/PortfolioCompositionBySecurityType.png)

`PlotCostvsVal(period='6M', platform=None)`
<br>This function plots the historical investment cost against valuation.
![PlotCostvsVal(period='6M', platform=None)](https://github.com/wilsonleong/PortfolioAnalytics/raw/main/screenshots/CostVsValuation.png)

`PlotTopHoldings()`
<br>This function plots the top holdings in the portfolio, displayed in both HKD value and % of portfolio total.
![PlotTopHoldings()](https://github.com/wilsonleong/PortfolioAnalytics/raw/main/screenshots/TopHoldings.png)

`PlotRealisedPnLOverTime(period='6M')`
<br>This function plots a stacked bar chart of realised PnL (dividends vs capital gains) over the specified period.
![PlotRealisedPnLOverTime(period='6M')](https://github.com/wilsonleong/PortfolioAnalytics/raw/main/screenshots/Last_6M_RealisedPnL.png)

`PlotPerformanceOfHoldings(period='3M')`
<br>This function plots the performance of top holdings over a specified period.
![PlotPerformanceOfHoldings(period='3M')](https://github.com/wilsonleong/PortfolioAnalytics/raw/main/screenshots/TopHoldingsPerformance.png)

`PlotLeadersAndLaggers(period=None, top_n=5)`
<br>This function plots the gainers and losers over a specified period.
![PlotLeadersAndLaggers(period=None, top_n=5)](https://github.com/wilsonleong/PortfolioAnalytics/raw/main/screenshots/GainersAndLosers.png)



## pad.py
* PAD reporting
* Transactions list
* Holdings summary (balance b/f and c/f)

`GetTransactionList(DateFrom, DateTo)`
<br>This function generates the list of transactions based on input start and end dates - to be pasted into PAD declaration form.


`GetHoldingsSummary(DateFrom, DateTo)`
<br>This function generates the list of portfolio holdings including balance b/f and balance c/f - to be pasted into the PAD declaration form.



## util.py
* handling of date range periods

`GetStartDate(period=None)`
<br>This function returns the start date based on the input period (YTD, 1W, 1M, 3M, 6M, 1Y, 3Y, 5Y).

