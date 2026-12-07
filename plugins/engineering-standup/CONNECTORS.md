# Connectors

The standup skill uses `~~category` placeholders for whichever tool you connect in that category. For example, `~~source control` means GitHub, GitLab or any other version-control tool that has an MCP server.

## Connectors for this plugin

| Category | Placeholder | Included in `.mcp.json` | Other options |
|----------|-------------|-------------------------|---------------|
| Source control | `~~source control` | GitHub | GitLab, Bitbucket |
| Project tracker | `~~project tracker` | Linear | Jira, Asana, ClickUp |
| Chat | `~~chat` | — | Slack, Microsoft Teams |

Every connector is optional. With none connected, the skill still works: you describe what you did and it formats the standup for you.
