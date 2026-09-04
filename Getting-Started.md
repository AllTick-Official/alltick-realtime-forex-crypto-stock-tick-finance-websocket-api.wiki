# Getting Started with AllTick

This guide explains how developers can get started with the AllTick financial market data API.

AllTick provides real-time and historical financial market data through REST API and WebSocket API interfaces.

## 1. Create an AllTick Account

Visit the official AllTick website to create an account and access the available API services.

[AllTick Official Website](https://alltick.co)

## 2. Obtain an API Token

AllTick API access uses an API token for authentication.

After obtaining a token, keep it secure and do not publish it in source code, GitHub repositories, screenshots, or public discussions.

## 3. Choose an API Interface

AllTick provides two primary API interfaces.

### REST API

Use the REST API when your application needs to request market data on demand.

Typical use cases include:

- Latest market quotes
- Order book data
- K-line data
- Historical market data
- Batch market data requests

### WebSocket API

Use the WebSocket API when your application needs continuous real-time market data.

Typical use cases include:

- Real-time quote streaming
- Tick data subscriptions
- Real-time order book updates
- Market monitoring
- Trading applications
- Real-time data visualization

## 4. Select a Market

AllTick supports multiple financial markets, including:

- Stocks
- Forex
- Cryptocurrencies
- Commodities
- Precious Metals
- Oil
- Global Indices

The available markets and instruments depend on the current AllTick data services.

## 5. Select a Symbol

API requests use market symbols to identify financial instruments.

Before sending a request or creating a WebSocket subscription, verify that the symbol is supported by the relevant AllTick market data service.

See the symbol documentation for available instruments and symbol formats.

## 6. Make Your First API Request

Use the official AllTick API documentation to select an endpoint, review the required parameters, and send an authenticated request.

[AllTick API Documentation](https://alltick.co/apis/en)

## 7. Build a Real-Time Data Application

For applications that require continuous market updates, use the WebSocket API.

A typical integration flow is:

1. Obtain an API token.
2. Establish a WebSocket connection.
3. Authenticate the connection.
4. Subscribe to the required symbols.
5. Receive real-time market data.
6. Process incoming messages.
7. Maintain the connection with the required heartbeat mechanism.
8. Reconnect and resubscribe when necessary.

## 8. Programming Examples

The official AllTick GitHub repository contains integration examples and developer resources.

Examples include:

- Python
- PHP
- Go
- Java

[AllTick Official GitHub Repository](https://github.com/alltick-official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api)

## 9. Protect Your API Token

Never commit API tokens or other credentials to a public GitHub repository.

Use environment variables or another secure configuration mechanism for application credentials.

## Next Steps

After completing the basic setup, continue with:

- REST API Guide
- WebSocket API Guide
- Authentication
- Market Data
- Symbols
- Code Examples
- Error Codes
- FAQ