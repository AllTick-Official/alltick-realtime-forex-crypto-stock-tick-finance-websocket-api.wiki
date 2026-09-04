# AllTick WebSocket API

The AllTick WebSocket API provides continuous real-time financial market data through persistent WebSocket connections.

It is designed for applications that need continuously updated market information, including real-time quotes, tick data, order book updates, market monitoring, trading applications, and financial data visualization.

For the latest connection details, message formats, subscription parameters, authentication requirements, and supported operations, refer to the official AllTick API documentation.

[AllTick Official API Documentation](https://alltick.co/apis/en)

## When to Use the WebSocket API

The WebSocket API is suitable when an application needs a continuous stream of market data.

Common use cases include:

- Real-time market monitoring
- Real-time quote displays
- Tick data processing
- Order book monitoring
- Trading applications
- Financial dashboards
- Market data visualization
- Real-time alerts and notifications

## WebSocket Integration Flow

A typical WebSocket integration follows this process:

1. Obtain an AllTick API token.
2. Establish a WebSocket connection.
3. Authenticate the connection according to the current API specification.
4. Subscribe to the required symbols and data types.
5. Receive real-time market data.
6. Process incoming messages.
7. Maintain the connection using the required heartbeat mechanism.
8. Detect connection failures.
9. Reconnect when necessary.
10. Restore required subscriptions after reconnection.

## Authentication

AllTick WebSocket API access uses token-based authentication.

Keep API tokens secure and never publish them in public repositories, Issues, Discussions, screenshots, or source code.

Use a secure configuration mechanism such as environment variables or a secret management system.

Always follow the authentication requirements in the current official AllTick API documentation.

## Subscriptions

The WebSocket API uses subscriptions to specify which market data an application wants to receive.

A subscription may specify:

- Market
- Symbol
- Data type
- Other parameters required by the current API specification

Applications should subscribe only to the symbols and data types they actually need.

This helps reduce unnecessary network traffic and simplifies downstream data processing.

## Real-Time Quotes

WebSocket subscriptions can be used to receive supported real-time quote updates.

Depending on the market and instrument, quote data may contain information such as:

- Symbol
- Price
- Timestamp
- Volume
- Bid information
- Ask information

The exact response fields depend on the relevant market data service.

## Tick Data

Tick data represents individual real-time market updates.

Tick-level data can be useful for:

- Real-time market monitoring
- Quantitative research
- Event-driven systems
- Trading applications
- Market data processing

Applications should process incoming tick messages according to the response structure defined by the current API documentation.

## Order Book Data

The WebSocket API can provide real-time order book updates for supported markets and instruments.

Order book data may contain bid and ask levels.

The available market depth varies by market.

For example, supported services may provide different levels of order book depth for stocks, forex, commodities, and cryptocurrencies.

Always refer to the current API documentation for the exact depth and response format.

## Heartbeat

Long-lived WebSocket connections may require a heartbeat mechanism to keep the connection active.

Applications should implement the heartbeat behavior required by the current AllTick WebSocket API specification.

A robust client should:

1. Track the connection state.
2. Send heartbeat messages when required.
3. Detect missing responses or connection failures.
4. Close unusable connections.
5. Reconnect when necessary.

Do not hard-code heartbeat intervals from outdated examples. Use the current official documentation.

## Unsubscribe

Applications may need to remove previously created subscriptions.

When an application no longer requires a particular market data stream, it should unsubscribe according to the current WebSocket API specification.

This can help reduce unnecessary resource consumption and network traffic.

## Reconnection

Production WebSocket clients should expect temporary connection failures.

Recommended behavior includes:

- Detecting unexpected disconnections.
- Waiting before reconnecting.
- Using controlled retry intervals.
- Re-authenticating after reconnecting when required.
- Restoring required subscriptions.
- Avoiding unlimited rapid reconnect attempts.

A typical reconnection flow is:

```text
WebSocket Connection
        |
        v
Authentication
        |
        v
Subscription
        |
        v
Receive Real-Time Data
        |
        v
Connection Failure
        |
        v
Reconnect
        |
        v
Authentication
        |
        v
Restore Subscriptions
        |
        v
Receive Real-Time Data