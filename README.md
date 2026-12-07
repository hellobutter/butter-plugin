# Butter

The ultimate social media MCP. Repurpose source clips into variants and distribute them across many TikTok, Instagram, Threads, and X accounts: scheduling, analytics, and automations, from the signed-in workspace.

This plugin points at Butter's hosted MCP server. It does not include server code, API keys, or other secrets. Sign-in is Butter OAuth. MCP works on any Butter plan, including Free. Posting and generation still follow the plan's quotas.

- Server: `https://mcp.hellobutter.io/mcp`
- Docs: https://hellobutter.io/mcp
- Privacy: https://hellobutter.io/privacy-policy
- Support: support@hellobutter.io

## Install

Add the plugin from the marketplace, or connect the server URL above in Cursor, Grok Bot, or Grok. The client registers itself and opens Butter's sign-in page. A workspace on any plan, including Free, with at least one client and one connected account is enough to exercise the tools.

Gemini CLI: `gemini extensions install https://github.com/hellobutter/butter-plugin`. The extension connects `https://mcp.hellobutter.io/mcp` and Gemini CLI handles the Butter sign-in.

## Try it

1. Ask who you are signed in as.
2. List your clients and accounts. Do not change anything.
3. Show posting progress for one account.
4. Ask what is ready to publish, and publish only after you confirm it on a test account.

Hermes loads this folder as a portable Agent Plugin (`plugin.json`, `mcp.json`, and `skills/butter-social/SKILL.md`). There is no `plugin.yaml` here: Hermes treats that file as a native plugin and would skip the MCP server.

## What this plugin does

It does not contain server code, and it does not update itself. After OAuth, tool calls go to `https://mcp.hellobutter.io`, which acts as the signed-in Butter user. That can read the workspace, change settings, generate variants, run automations, and publish to TikTok, Instagram, Threads, X, and YouTube Shorts, or drive the user's phones. Publishing asks for an explicit confirmation. There is no telemetry in this package and no API key to store. Sign-in needs a person; do not start it from an unattended run.

## License

MIT. See [LICENSE](LICENSE).
