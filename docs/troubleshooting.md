# Troubleshooting

## Client cannot connect

Confirm the client supports remote Streamable HTTP MCP servers and uses:

```text
https://hub.arzbin.com/mcp
```

## Tool list is empty

Restart the MCP client, then run the client's refresh or reconnect command for MCP servers.

## Requests are throttled

Arzbin MCP is anonymous and rate-limited. Use the authenticated REST API for heavier usage:

<https://www.arzbin.com/developers/api>

## A value differs from another market

Arzbin data is indicative market data. Actual executable prices can vary by source, city, venue, spread, trade size, payment method, and freshness.

## Registry publishing

The Official MCP Registry entry uses:

```text
com.arzbin/market-data
```

The HTTP proof file is hosted at:

```text
https://www.arzbin.com/.well-known/mcp-registry-auth
```
