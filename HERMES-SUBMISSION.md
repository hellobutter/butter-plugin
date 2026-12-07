# Hermes marketplace submission

Do not open this pull request until `hellobutter/butter-plugin` is a public repository and `sha` is the full 40-character commit that contains this folder at the repository root. The catalog clones that commit. A branch name or a short SHA is rejected.

This folder is a portable Agent Plugin (`plugin.json`, `mcp.json`, `skills/butter-social/SKILL.md`). It has no `plugin.yaml`. On Hermes 0.23.6 a native `plugin.yaml` wins discovery and the loader never reads `plugin.json`, so the MCP server and the skill would not load. `requires_hermes` and the empty capability lists belong in the catalog entry below. The package registers no local tools, hooks, or middleware.

## Catalog file

Add `plugin-catalog/butter.yaml` to `NousResearch/hermes-agent`:

```yaml
name: butter
title: Butter
repo: https://github.com/hellobutter/butter-plugin
sha: "REPLACE_WITH_40_CHAR_SHA"
version: "1.0.0"
description: "The ultimate social media MCP: multi-account TikTok, Instagram, Threads, and X variants, scheduling, analytics, and automations through Butter OAuth."
maintainer: HelloButter
tier: community
category: tools
docs_url: https://hellobutter.io/mcp
requires_hermes: ">=0.21.6"
readme: true
platforms: []
capabilities:
  provides_tools: []
  provides_hooks: []
  provides_middleware: []
  requires_env: []
```

`tier` stays `community`. Nous sets `verified` or `official`. Leave `reviewed_scan_findings` unset.

## Pull request description

```markdown
## Butter — the ultimate social media MCP

Adds `plugin-catalog/butter.yaml`, pinning the public plugin at `hellobutter/butter-plugin` commit `REPLACE_WITH_40_CHAR_SHA`.

The package is a portable Agent Plugin (`plugin.json` + `mcp.json` + `skills/butter-social/SKILL.md`) plus `plugin.yaml`. It does not register local tools, hooks, or middleware. After the user signs in, Hermes calls the hosted server at `https://mcp.hellobutter.io/mcp`.

Surfaces: remote Streamable HTTP MCP and one skill. `requires_hermes` is `>=0.21.6` in both the catalog entry and `plugin.yaml`. The server is marked `untrusted`, so Hermes asks before a write.

### Rule 13

- Network: every tool call goes to `https://mcp.hellobutter.io`, which acts as the signed-in Butter user. That can read the workspace, change settings, compose variants from the user's clips, run comment, DM, and phone automations, and publish to TikTok, Instagram, Threads, X, and YouTube Shorts.
- Credentials: Butter OAuth in the browser. This package stores no API key and does not read Hermes credential files. Sign-in needs a person and should fail cleanly when nobody is present.
- No shell commands, no background process, no telemetry, and no self-update in this package.
- The remote tool list is served at runtime and is not covered by the pinned commit.
- MCP works on any Butter plan, including Free. Posting and generation still follow that plan's quotas.
```

## Remaining steps

1. Publish the plugin folder as the root of public `hellobutter/butter-plugin` (`PUBLISH.md`).
2. Copy that commit's full SHA into `sha` above.
3. From a checkout of `NousResearch/hermes-agent`, add `plugin-catalog/butter.yaml` and open the pull request with the description above.
4. Wait for catalog CI (`hermes plugins validate` at that SHA) and maintainer review.
