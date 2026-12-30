# Altworthy MCP Server

Find alternatives to Big Tech apps. Check which company owns a product and compare prices and licenses across up to four products.

[Official setup guide](https://github.com/robertkeus/altworthy-mcp) · [Tool reference](https://altworthy.com/agents)

## Configuration

Altworthy hosts the server at `https://altworthy.com/mcp`. For clients that use `mcpServers` and support Streamable HTTP, merge this entry into your existing configuration.

```json
{
  "mcpServers": {
    "altworthy": {
      "type": "http",
      "url": "https://altworthy.com/mcp"
    }
  }
}
```

For Claude Code, run

```sh
claude mcp add --transport http altworthy https://altworthy.com/mcp
```

## Examples

| Tool | Arguments | What to check |
|------|-----------|---------------|
| `find_alternatives` | `{"app":"gmail","limit":3}` | Three options to research before switching email providers |
| `get_owner` | `{"product":"signal"}` | The company and dated sources for the ownership record |
| `compare_products` | Select up to four products in your assistant | Price and license differences, including facts that are still unknown |

## Access

Ten lookup tools work without an account or API key. The daily limit is 1,000 products returned per person or address. Sending a product, suggesting a correction and checking a submission require OAuth. Queries go to Altworthy. Use product names and leave private account details out.
