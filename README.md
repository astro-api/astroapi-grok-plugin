# Astrology API plugin

Birth charts, transits, synastry, horoscopes and astrocartography lines from [Astrology API](https://astrology-api.io), in Grok Bot, Cursor and Grok Build.

The plugin points your agent at the hosted MCP server `https://mcp.astrology-api.io/mcp` and adds one skill that teaches it which tool to use, how to collect birth data and how to handle an unknown birth time. You sign in with an Astrology API account in the browser. No API key is needed.

## Try it

```text
I was born on May 15, 1990 at 2:30 pm in New York. What does my natal chart say?
What are my transits today?
Compare my chart with my partner's: March 3, 1988, 8:10 am, Chicago.
Where do my Venus and Jupiter lines run?
Give me today's horoscope for Leo.
```

## Install

### Grok Bot and Cursor

Once the plugin is listed in the [marketplace](https://cursor.com/marketplace), search for **Astrology API**, add it and finish the sign-in in your browser.

Until then, add the server yourself:

- **Grok Bot:** Connect apps → Add a custom connector → Remote HTTPS, with the URL `https://mcp.astrology-api.io/mcp`.
- **Cursor:** add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "astrology": {
      "url": "https://mcp.astrology-api.io/mcp"
    }
  }
}
```

### Grok Build (terminal)

```bash
grok mcp add --transport http astrology https://mcp.astrology-api.io/mcp
```

### Other clients

Any MCP client that supports remote servers with OAuth can use `https://mcp.astrology-api.io/mcp`. See the [setup guide](https://astrology-api.io/p/mcp-astrology).

## Tools

All tools are read-only.

| Tool | What it returns |
| --- | --- |
| `find_place` | Coordinates and time zone of a city |
| `natal_chart` | Planets by sign and house, angles and major aspects |
| `transits` | Planets on a given day against a natal chart |
| `synastry` | Two charts compared, with the aspects between them |
| `horoscope` | Daily, weekly or monthly, personal or by sign |
| `astrocartography_lines` | Where each planet was rising, setting or culminating at birth |
| `account_status` | Plan, credits left and reset date |

Charts use the tropical zodiac and Placidus houses (Whole Sign near the poles). Results are for reflection and entertainment, not medical, legal or financial advice.

## Security and privacy

- **Network:** the plugin's only endpoint is `https://mcp.astrology-api.io/mcp`. Sign-in opens the Astrology API dashboard in the browser.
- **Credentials:** OAuth 2.1 with PKCE. Clients register through a client ID metadata document or dynamic client registration. The repository holds no keys or secrets.
- **Data sent:** the birth date, time and place used for a calculation, and the sign-in token. See the [privacy policy](https://astrology-api.io/privacy).
- **Code:** no hooks, scripts or binaries.
- **Cost:** the plugin is free. Calculations use credits from the user's Astrology API plan, and there is a free plan. Nothing is sold in chat.

## Test locally

```bash
mkdir -p ~/.cursor/plugins/local
git clone https://github.com/astro-api/astroapi-grok-plugin.git ~/.cursor/plugins/local/astrology-api
```

Clone into that folder rather than linking to a copy elsewhere: symlinks that point outside it are skipped. Then run **Developer: Reload Window** and check that the skill and the MCP server appear.

## Support

[astrology-api.io/contact](https://astrology-api.io/contact) · [Terms](https://astrology-api.io/terms) · [MIT license](LICENSE)
