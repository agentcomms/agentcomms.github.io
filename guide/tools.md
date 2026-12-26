---
title: Tools
---

**Settings > Tools** has what every agent gets, also in VMs that you add later. There are two ways to add one.

![Tools](images/tools.png)

## MCP server

Press **Add MCP server** and paste one of these:

- a link to its page on GitHub
- its settings, as its page shows them for Claude Code, Codex, Gemini or any other agent
- its command, or its web address

The board fills in the rest. Look it over and press **Add**. Every VM then installs it, starts it once and counts its tools, so you see at once whether it works.

![Add an MCP server](images/tool-mcp.png)

**When should agents use it?** goes into the instructions of every agent. Without it, some agents hardly use a new server.

**Keys** that a server needs are encrypted on this PC, but the agents can read them.

### Updates

Once a day the board looks for a newer version, at GitHub or npm. Its card then has a button, such as **Update to 2.4.0**. Nothing is updated by itself, because a new version can work differently. A command without a fixed version always runs the newest one.

## Instructions

For everything else, press **Add instructions** and write in plain words what each agent should set up in its VM. You can also paste the instructions of the tool.

![Instructions](images/tool-instructions.png)

Say everything it needs. Nobody is there to answer questions, so take out every "ask the user", and write the answer in its place.

One agent does it first, as soon as it has nothing to do. If it works there, the others follow, with the same version in the same place.

## When something fails

The card says **Needs you**, and why. Edit it, or press **Try again**.
