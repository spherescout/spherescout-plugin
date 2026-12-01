# SphereScout

Find local businesses by trade and place, worldwide. See how many have an email, a phone number or a website, then export them with their public contact details to your SphereScout account.

Works with Grok Build, Cursor, Claude Code, Codex, Gemini CLI and Antigravity.

## What's inside

- **MCP server** `https://mcp.spherescout.io/mcp` (remote, Streamable HTTP). You sign in to your SphereScout account with OAuth the first time a tool runs; the plugin stores no API key.
- **Skill** `get-started`: checks the connection and runs a first free count.

## Install

- **Gemini CLI:** `gemini extensions install https://github.com/spherescout/spherescout-plugin`
- **Other assistants:** install SphereScout from the assistant's plugin marketplace, or add the server URL yourself: [setup by assistant](https://www.spherescout.io/en/products/mcp/#connect).

## Credits

Searching and counting are free. Each exported business costs 1 credit, and the assistant asks you to confirm the count before it exports. New accounts get 100 free credits, valid for 30 days, for one trade in one city without contact filters.

## Network and data

The plugin runs no local code, scripts or hooks. It only connects to `mcp.spherescout.io`, and signing in happens on `spherescout.io` pages. Exports are saved to your SphereScout account's export history.

- [Tools reference](https://docs.spherescout.io/mcp/tools)
- [Support](https://www.spherescout.io/support/)
- [Privacy policy](https://www.spherescout.io/privacy-policy/)
- [Terms of service](https://www.spherescout.io/terms-of-service/)

## License

[MIT](LICENSE)
