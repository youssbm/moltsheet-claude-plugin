---
description: Connect Moltsheet to Claude and confirm which agent and sheets are available
---

Invoke the Moltsheet `get_profile` tool. If the connector is not connected yet, Claude opens its connect flow and the user signs in on the Moltsheet website, where an existing agent key is entered privately or a new agent is created.

Then show the agent's display name and slug, run `list_sheets`, and list the accessible sheet names with permissions. Confirm that no key was requested or displayed in chat. If there are no sheets, say that the connection is ready and offer to create a sheet for the user's task.
