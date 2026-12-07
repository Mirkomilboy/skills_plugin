# skills_plugin

A Claude plugin marketplace (catalog name: `mirko-claude-plugins`). Each plugin bundles a **skill** with the **MCP connection** it needs, so one install sets up both.

> This is a test marketplace. It shows the packaging pattern with two simple skills.

## Plugins

| Plugin | Skill | MCP connections | What it does |
|--------|-------|-----------------|--------------|
| [`figma-starter`](plugins/figma-starter) | `figma-create-new-file` | Figma | Creates a new Figma Design, FigJam or Slides file |
| [`engineering-standup`](plugins/engineering-standup) | `standup` | GitHub, Linear | Writes a standup update from your recent activity or notes |

## Install

### Claude Code (terminal)

```bash
# 1. Add this marketplace (one time)
claude plugin marketplace add Mirkomilboy/skills_plugin

# 2. Install the plugins you want
claude plugin install figma-starter@mirko-claude-plugins
claude plugin install engineering-standup@mirko-claude-plugins
```

You can also run the same commands inside a session as `/plugin marketplace add ...` and `/plugin install ...`.

### Claude app (Cowork, web or desktop)

1. Open **Customize → Plugins**.
2. Choose **Add marketplace** and enter `Mirkomilboy/skills_plugin`.
3. Install the plugins from the list.

### Whole organization (Team / Enterprise owners)

Go to **Organization settings → Plugins & skills → Marketplaces → Add plugins → Sync from GitHub** and enter `Mirkomilboy/skills_plugin`.

> Organization marketplaces must come from a **private or internal** repository. This repo is public, so to sync it for a whole organization, use a private copy, or upload a plugin `.zip` under **Add → Upload a plugin**.

## After installing: sign in once

A plugin carries each MCP server's address, not anyone's login. The first time a skill calls a server, each user signs in with **their own** account (Figma, GitHub, Linear). In Claude Code, run `/mcp` to see the servers and sign in.

In the Claude app, if the tools don't show up after installing, add the connector by hand once under **Settings → Connectors**, using the URL in that plugin's `.mcp.json`.

## Use

| Plugin | Try it |
|--------|--------|
| figma-starter | "Create a new FigJam board called Sprint Retro" |
| engineering-standup | `/engineering-standup:standup`, or "write my standup" |

## Repository layout

```
.claude-plugin/
  marketplace.json            ← catalog: lists every plugin and where it lives
plugins/
  figma-starter/
    .claude-plugin/plugin.json
    .mcp.json                 ← Figma MCP server
    skills/figma-create-new-file/SKILL.md
  engineering-standup/
    .claude-plugin/plugin.json
    .mcp.json                 ← GitHub + Linear MCP servers
    CONNECTORS.md
    skills/standup/SKILL.md
```

## Add a new plugin

1. Create `plugins/<name>/` with `.claude-plugin/plugin.json`, `skills/<skill>/SKILL.md` and, if the skill needs one, a `.mcp.json`.
2. Add an entry to `.claude-plugin/marketplace.json`. Use the **same `name`** as in `plugin.json`, and set `source` to `./plugins/<name>`.
3. Validate: `claude plugin validate .`
4. Bump `version` in both files whenever you change a plugin, so users receive the update.

## Credits

The two skills are adapted from published plugins. See [NOTICE.md](NOTICE.md).
