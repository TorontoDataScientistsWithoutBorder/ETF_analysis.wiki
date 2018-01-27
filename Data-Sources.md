# ETF information

One data source for ETF information is the [AlphaVantage](https://www.alphavantage.co/) API, although it has some missing data (e.g. no datapoints on weekends)

## Python
Dow Jones time series data from AlphaVantage:
```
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
closing_price = data.ix['Close']
closing_price.head(10)
```
## R

# Benchmark

We will use a 60/40 stock/bond portfolio as a benchmark. 

## Python


## R



## 