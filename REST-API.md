# AllTick REST API

The AllTick REST API provides request-based access to financial market data.

It is designed for applications that need to retrieve market information on demand, including real-time quotes, order book data, K-line data, and other supported market data.

For the latest endpoint definitions, request parameters, authentication requirements, and response formats, always refer to the official AllTick API documentation.

[AllTick Official API Documentation](https://alltick.co/apis/en)

## When to Use the REST API

The REST API is suitable when an application needs to request market data at specific times rather than maintain a continuous real-time connection.

Common use cases include:

- Retrieving the latest market quote
- Retrieving the latest transaction data
- Querying order book data
- Querying K-line data
- Retrieving historical market data
- Requesting data for multiple symbols
- Initializing application data before starting a real-time stream

## REST API Request Flow

A typical REST API integration follows this process:

1. Create an AllTick account.
2. Obtain an API token.
3. Select the required market and symbol.
4. Select the appropriate API operation.
5. Prepare the required request parameters.
6. Send the authenticated HTTP request.
7. Receive the API response.
8. Validate the response and handle errors.
9. Process the returned market data.

## Authentication

AllTick API access uses token-based authentication.

Applications should keep API tokens secure.

Do not publish API tokens in:

- Public GitHub repositories
- Source code
- Screenshots
- GitHub Issues
- GitHub Discussions
- Public documentation
- Client-side applications where the token would be exposed

Use environment variables or another secure configuration mechanism when storing credentials in an application.

See the official documentation for the current authentication method.

## Market Data Available Through REST API

Depending on the supported market and instrument, REST API access may include:

### Real-Time Quotes

Retrieve the latest available quote information for a supported financial instrument.

### Transaction Data

Retrieve supported latest transaction or trade-related market information.

### Order Book

Retrieve supported bid and ask levels for a financial instrument.

The available market depth depends on the market and instrument.

### K-Line Data

Retrieve candlestick data for supported instruments and time intervals.

K-line data is commonly used for:

- Charting
- Technical analysis
- Quantitative research
- Historical analysis

### Historical Market Data

Retrieve supported historical market information for research, analysis, charting, and application development.

## Symbols

REST API requests generally require a symbol or instrument identifier.

The available symbols depend on the market and current AllTick data services.

Before making a request, verify that the requested symbol is supported.

See the Symbols documentation for more information.

## Request Parameters

The exact request parameters depend on the API operation.

Typical parameters may include information such as:

- Symbol
- Market
- Time interval
- Start time
- End time
- Data limit

Always use the parameter definitions in the current official API documentation rather than relying on examples from older versions.

## Response Handling

Applications should validate API responses before processing market data.

Recommended handling includes:

1. Check whether the request was successful.
2. Check the API response status or error code.
3. Validate required response fields.
4. Handle missing or unexpected data.
5. Store or process the returned data according to application requirements.

## Rate Limits and Usage Restrictions

API request limits and usage restrictions may vary depending on the AllTick service or account plan.

Do not assume that a limit described in an older example applies to the current service.

Refer to the official AllTick API documentation for current limits and restrictions.

## REST API and WebSocket API

REST API and WebSocket API serve different purposes.

| Requirement | REST API | WebSocket API |
| --- | --- | --- |
| Request data on demand | Recommended | Not required |
| Historical data | Recommended | Not typically used |
| K-line queries | Recommended | Not typically used |
| Continuous real-time updates | Not ideal | Recommended |
| Real-time subscriptions | Not ideal | Recommended |
| Multiple real-time symbols | Possible through requests | Recommended through subscriptions |

Many applications can use both interfaces.

For example:

- REST API can provide historical or initial data.
- WebSocket API can provide subsequent real-time updates.

## Example Integration Architecture

A typical application may use the following architecture:

```text
Application
    |
    +-- REST API
    |     |
    |     +-- Historical Data
    |     +-- K-Line Data
    |     +-- Latest Data
    |
    +-- WebSocket API
          |
          +-- Real-Time Quotes
          +-- Tick Data
          +-- Order Book Updates