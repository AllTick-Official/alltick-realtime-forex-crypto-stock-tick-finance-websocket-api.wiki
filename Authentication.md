# AllTick API Authentication

AllTick API access uses token-based authentication.

An API token is used by applications to authenticate requests to supported AllTick API services.

For the current authentication method, token format, request requirements, and security rules, always refer to the official AllTick API documentation.

[AllTick Official API Documentation](https://alltick.co/apis/en)

## Obtaining an API Token

Developers can obtain an API token through the official AllTick service.

The exact process may depend on the current AllTick account and API service.

After obtaining a token, store it securely before integrating the API into an application.

## Using an API Token

The API token must be provided according to the authentication requirements of the specific AllTick API interface.

Authentication requirements may differ between REST API requests and WebSocket connections.

Always use the current official API documentation as the authoritative reference.

## REST API Authentication

REST API requests require authentication according to the current AllTick API specification.

A typical request flow is:

1. Obtain an AllTick API token.
2. Select the required REST API operation.
3. Prepare the required request parameters.
4. Include the API token using the required authentication method.
5. Send the HTTP request.
6. Validate the response.
7. Handle authentication or API errors when necessary.

Do not rely on authentication examples from outdated documentation or third-party sources.

## WebSocket API Authentication

WebSocket API connections also require authentication according to the current AllTick API specification.

A typical connection flow is:

1. Obtain an AllTick API token.
2. Establish the WebSocket connection.
3. Authenticate the connection.
4. Confirm that authentication succeeds.
5. Subscribe to the required market data.
6. Receive real-time data.

After a WebSocket connection is lost and re-established, the application may need to authenticate again before restoring subscriptions.

Follow the current WebSocket API documentation for the exact authentication sequence.

## Protecting Your API Token

API tokens should be treated as private credentials.

Never publish an API token in:

- Public GitHub repositories
- Source code
- GitHub Issues
- GitHub Discussions
- Screenshots
- Documentation intended for public distribution
- Client-side applications where the token can be exposed

## Recommended Credential Management

For production applications, store API tokens outside the source code.

Recommended approaches include:

- Environment variables
- Secret management systems
- Secure server-side configuration
- Encrypted application configuration

For example, an application can load a token from an environment variable rather than placing the token directly in source code.

## Token Exposure

If an API token is accidentally exposed:

1. Stop using the exposed token.
2. Rotate or revoke the token if the service provides that capability.
3. Remove the credential from public source code.
4. Check Git history if the token was committed.
5. Replace the credential with a new secure token.
6. Review application logs and deployment configuration.

Removing a token from the latest version of a file may not remove it from Git history.

## Client-Side Applications

Avoid exposing private API tokens in client-side applications.

Applications such as browser-based websites or mobile applications may expose credentials to end users if tokens are embedded directly into client-side code.

When private credentials are required, consider using a server-side application or another secure architecture.

## Authentication Errors

Authentication-related failures may occur when:

- The API token is missing.
- The API token is invalid.
- The API token has expired or been revoked.
- Authentication parameters are incorrect.
- The request does not follow the current authentication requirements.

Applications should detect authentication failures and handle them appropriately.

See the Error Codes documentation for additional information.

## Security Best Practices

Follow these practices when using AllTick API credentials:

- Keep API tokens private.
- Never commit tokens to Git.
- Use environment variables or secure secret management.
- Do not share tokens in public support discussions.
- Rotate credentials when exposure is suspected.
- Avoid logging complete API tokens.
- Use server-side authentication when appropriate.
- Follow the current AllTick API security requirements.

## Related Documentation

- [Getting Started](Getting-Started)
- [API Overview](API-Overview)
- [REST API](REST-API)
- [WebSocket API](WebSocket-API)
- [Error Codes](Error-Codes)
- [AllTick Official API Documentation](https://alltick.co/apis/en)
- [AllTick Official GitHub Repository](https://github.com/alltick-official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api)