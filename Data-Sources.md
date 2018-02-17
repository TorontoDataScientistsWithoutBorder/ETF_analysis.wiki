# ETF information

A few sources for stock/ETF information are the [AlphaVantage](https://www.alphavantage.co/) API and [Quandle](https://www.quandl.com/). Note that free sources of financial data tend to rely on services such as Yahoo and Google finance, which are not 100% reliable, are subject to random changes/downtime, and do have missing data.

## Python
Dow Jones time series data from [AlphaVantage](https://www.alphavantage.co/):
```
import pandas as pd

dow_jones = pd.read_json('https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=DJI&interval=1min&apikey=ZCAUR16ZHUV4JQLL')
dow_jones.head(10)
```
Pandas Datareader (pip install)
```
import pandas_datareader as pdr

tickers = ['AAPL', 'MSFT', 'SPY']
data_source = 'yahoo'
start_date, end_date = "2016-12-31", "2017-12-31"
data = pdr.DataReader(tickers, data_source, start_date, end_date)

#Get closing prices
closing_price = data.loc['Close']
closing_price.head(10)
```

[Quandle](https://www.quandl.com/) is also an option. Simply sign up to get an API key, then pip install it. 
```
import quandl
quandl.ApiConfig.api_key = $YOUR_API_KEY
quandl.get("WIKI/AAPL", start_date="2016-12-31", end_date="20017-12-31", collapse="daily").head(10)

```
## R

### libraries:

* install.packages("quantmod")
* install.packages("PerformanceAnalytics")

### Datasets
* library `quantmod`: 
    - 1. FRED = Federal Reserve Economic Data
    - 2. Yahoo
```
getSymbols(tsy.2y, src = "FRED")
getSymbols(tickers.top3.can.real.est.etf, src = "yahoo")
```

# Benchmark

We will use a 60/40 stock/bond portfolio as a benchmark. E.g. investing 60% into Vanguard FTSE Canada All Cap (VCN.TO), 40% into the BMO Aggregate Bond ETF (ZAG):

## Python
```
ETF = pdr.DataReader('VCN.TO','yahoo','2016-12-31','2017-12-31')
Bond = pdr.DataReader('ZAG','yahoo','2016-12-31','2017-12-31')
portfolio = pd.concat([ETF['Close'] * 0.6, Bond.loc['Close'] * 0.4], axis=1)
portfolio.columns = ['VCN.TO','ZAG']
portfolio
```

## R

## 

## References

[Stock Price Prediction in LSTM](https://github.com/NourozR/Stock-Price-Prediction-LSTM)