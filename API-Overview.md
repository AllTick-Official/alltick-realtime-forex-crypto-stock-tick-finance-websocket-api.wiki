# AllTick API Overview

AllTick provides financial market data APIs for developers and applications that need real-time or historical market data.

The API platform provides two primary interfaces:

- REST API
- WebSocket API

Both interfaces are designed to provide access to financial market data across multiple markets and instrument types.

## REST API

The AllTick REST API provides request-based access to financial market data.

REST API requests are suitable when an application needs to retrieve data on demand rather than maintain a continuous data stream.

Common use cases include:

- Latest market quotes
- Latest transaction data
- Order book data
- K-line data
- Historical market data
- Batch market data requests

For endpoint definitions, request parameters, authentication requirements, and response formats, refer to the official AllTick API documentation.

[AllTick API Documentation](https://alltick.co/apis/en)

## WebSocket API

The AllTick WebSocket API provides continuous real-time market data through persistent connections.

WebSocket is suitable for applications that need continuously updated market information.

Common use cases include:

- Real-time quotes
- Tick data
- Real-time order book updates
- Market monitoring
- Trading applications
- Financial dashboards
- Real-time data visualization

A typical WebSocket integration includes:

1. Establish a WebSocket connection.
2. Authenticate the connection.
3. Subscribe to one or more symbols.
4. Receive real-time market data.
5. Process incoming messages.
6. Maintain the connection using the required heartbeat mechanism.
7. Reconnect and resubscribe when necessary.

## Supported Financial Markets

AllTick provides market data services across multiple financial markets, including:

- Stocks
- Forex
- Cryptocurrencies
- Commodities
- Precious Metals
- Oil
- Global Indices

The exact instruments and data availability depend on the relevant AllTick market data service.

## Market Data Types

Depending on the market and instrument, AllTick may provide several types of market data.

### Real-Time Quotes

Real-time quote data provides current market information for supported financial instruments.

### Tick Data

Tick data represents individual market updates and can be used for real-time market monitoring and data processing.

### Order Book Data

Order book data provides available bid and ask levels for supported markets and instruments.

The available market depth depends on the specific market.

### K-Line Data

K-line, also known as candlestick data, represents market price information over a specified time interval.

K-line data is commonly used for:

- Technical analysis
- Charting
- Quantitative research
- Historical market analysis

### Historical Market Data

Historical market data can be used for research, analysis, charting, and other applications that require market information from previous periods.

## API Authentication

AllTick API access uses token-based authentication.

Applications should keep API tokens secure and should never publish tokens in source code, GitHub repositories, screenshots, or public discussions.

See the authentication documentation for the current authentication method and request requirements.

## Choosing REST API or WebSocket API

Choose the interface based on the application's data requirements.

| Requirement | Recommended Interface |
| --- | --- |
| Request data on demand | REST API |
| Retrieve K-line data | REST API |
| Retrieve historical data | REST API |
| Receive continuous real-time data | WebSocket API |
| Subscribe to market updates | WebSocket API |
| Monitor multiple symbols in real time | WebSocket API |

Some applications may use both interfaces.

For example, an application can use REST API requests to retrieve historical or initial data and WebSocket subscriptions to receive subsequent real-time updates.

## Developer Resources

Developers can use the official AllTick resources to continue integration:

- [Getting Started](Getting-Started)
- [AllTick API Documentation](https://alltick.co/apis/en)
- [AllTick Official GitHub Repository](https://github.com/alltick-official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api)

## Related Topics

- REST API
- WebSocket API
- Authentication
- Market Data
- Symbols
- Code Examples
- Error Codes
- FAQ