# Publish hellobutter/butter-plugin

This folder is the whole public plugin. The GitHub repository root must be these files, not the Butter product repo.

The package follows the Cursor plugin layout:

- `.cursor-plugin/plugin.json` is the manifest. `name` is `butter`.
- `mcp.json` points at `https://mcp.hellobutter.io/mcp` and contains no secrets.
- `assets/logo.svg` is the square logo on a solid plate.
- `README.md` and `LICENSE` (MIT) sit at the root.

Run this from a machine whose `gh` login can create a public repository in the `hellobutter` org. Do not commit a token into the plugin.

```bash
set -euo pipefail

WORKDIR=$(mktemp -d)
git clone --depth 1 --filter=blob:none --sparse https://github.com/hellobutter/butter.git "$WORKDIR/butter"
git -C "$WORKDIR/butter" sparse-checkout set integrations/butter-plugin

mkdir "$WORKDIR/butter-plugin"
cp -R "$WORKDIR/butter/integrations/butter-plugin/." "$WORKDIR/butter-plugin/"
cd "$WORKDIR/butter-plugin"

git init
git add .
git commit -m "Publish the Butter MCP plugin"
git branch -M main

gh repo create hellobutter/butter-plugin \
  --public \
  --description "Butter MCP plugin for Cursor and Grok. Points at https://mcp.hellobutter.io/mcp." \
  --source . \
  --remote origin \
  --push
```

If the repository already exists, skip `gh repo create` and push the same folder:

```bash
git remote add origin https://github.com/hellobutter/butter-plugin.git
git push -u origin main
```

After it is public, submit it at https://grok.com/marketplace/submit-a-plugin and https://cursor.com/marketplace/publish. The logo URL can be the raw file `assets/logo.svg` on that repository. The website field is https://hellobutter.io/mcp.
