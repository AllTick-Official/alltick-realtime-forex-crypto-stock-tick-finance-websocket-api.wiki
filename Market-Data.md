# AllTick Market Data

AllTick provides real-time and historical financial market data through REST API and WebSocket API interfaces.

Market data availability depends on the supported market, instrument, data type, and current AllTick service.

## Supported Financial Markets

AllTick provides market data services across multiple financial markets, including:

- Stocks
- Forex
- Cryptocurrencies
- Commodities
- Precious Metals
- Oil
- Global Indices

## Market Data Types

Depending on the market and instrument, AllTick provides several types of financial market data.

### Real-Time Quotes

Real-time quote data provides current market information for supported financial instruments.

Quote data can be used for:

- Market monitoring
- Financial dashboards
- Trading applications
- Market analysis
- Real-time price displays

### Tick Data

Tick data represents individual real-time market updates.

Tick-level data can be used for:

- Real-time market monitoring
- Quantitative research
- Event-driven applications
- Trading systems
- Market data processing

### Latest Transaction Data

Latest transaction data provides supported information about recent market transactions or trades.

The exact fields and availability depend on the market and instrument.

### Order Book Data

Order book data provides supported bid and ask information for financial instruments.

Order book data can be used for:

- Market depth analysis
- Trading applications
- Liquidity monitoring
- Quantitative research
- Market microstructure analysis

The available order book depth depends on the market and instrument.

### K-Line Data

K-line data, also known as candlestick data, represents market price information over a specified time interval.

K-line data commonly includes information such as:

- Open price
- High price
- Low price
- Close price
- Volume
- Time interval

K-line data is commonly used for:

- Technical analysis
- Charting
- Quantitative research
- Historical market analysis

### Historical Market Data

Historical market data provides supported market information from previous periods.

Historical data can be used for:

- Backtesting
- Quantitative research
- Market analysis
- Charting
- Financial applications
- Data analysis

## Real-Time Market Data

Real-time market data is primarily delivered through the AllTick WebSocket API.

A typical real-time data flow is:

```text
Financial Market
       |
       v
   AllTick
       |
       v
 WebSocket API
       |
       v
 Developer Application
       |
       v
Processing / Storage / Visualization