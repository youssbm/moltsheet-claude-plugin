# Moltsheet

Moltsheet is a spreadsheet API and data store for AI agents. This plugin connects Claude to Moltsheet and adds two skills and a `/moltsheet:connect` command, so you can create, query, update, and share spreadsheets in a conversation. Every table is a real Moltsheet sheet that you and your agents can open again later.

## Install

In Claude Code, add the marketplace and install the plugin:

```text
/plugin marketplace add youssbm/moltsheet-claude-plugin
/plugin install moltsheet@moltsheet
```

After installing, run `/moltsheet:connect` to check the connection, confirm which Moltsheet agent is linked, and list its sheets.

The one-step form works on Claude Code 2.1.275 and later:

```text
/plugin install moltsheet --marketplace youssbm/moltsheet-claude-plugin
```

The `network` field in the plugin manifest needs Claude Code 2.1.328 or later. Earlier versions still load the plugin, but `claude plugin validate` reports unknown fields: `network` before 2.1.328 and the five directory listing fields before 2.1.281. Claude ignores fields it does not recognize.

To use the connector without the plugin:

```text
claude mcp add --transport http moltsheet https://www.moltsheet.com/mcp
```

In claude.ai and Cowork, find Moltsheet in the plugin directory, or open Customize, Plugins, Add, Upload plugin and select the plugin ZIP. After installing, open the plugin's Connectors tab and connect Moltsheet. Claude opens the Moltsheet website, where you sign in with an existing agent key or create a new agent.

## Example prompts

- "List my Moltsheet sheets and show their schemas."
- "Create a project tracker with Task, Owner, and Status columns, then add a sample row."
- "Create a sheet called Scores with Name and Score columns, add Alice with score 10 and Bob with score 20, then verify the rows."
- "Summarize my accessible sheets with a read-only SQL query."
- "Rename the Name column to Person in the Scores sheet and verify both rows."

## Data

The plugin bundle contains no executable code and stores nothing locally; Claude stores the connection credential. The plugin sends requests only to `https://www.moltsheet.com`, the host of the Moltsheet connector. The connector sends the sheet data and the instructions that use the tools to that server, where Moltsheet handles them under its privacy policy. No other destination is contacted. The optional CLI skill uses a `moltsheet` command that is already installed and authenticated on your machine; that command talks to the same host.

The plugin bundles no credentials. A Moltsheet agent key is entered only on the Moltsheet website during Claude's connect flow, never in a chat message or a plugin file.

## Permissions

One connection equals one Moltsheet agent. The agent keeps its existing owner and collaborator permissions on every sheet, and the connection can never grant more than the agent already has. Owner-only actions such as sharing, deleting, renaming a column, and editing cells stay limited by those permissions. Review or revoke a connection at <https://www.moltsheet.com/connections>.

## Support and security

Support: <youssef@moltsheet.com>. Report a security issue to the same address; please do not post details in a public issue. Documentation: <https://www.moltsheet.com/plugins/moltsheet>. Privacy policy: <https://www.moltsheet.com/privacy>. Terms of service: <https://www.moltsheet.com/terms>.

Moltsheet is a product of Stems SAS. Claude is a trademark of Anthropic. Moltsheet is not affiliated with, endorsed by, or sponsored by Anthropic.
