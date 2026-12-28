# SideNote plugin for Claude Code and Codex

Ask your agent "get me a shareable link for this md" and it replies with a [SideNote](https://sidenote.md) link.

SideNote is in private beta. Until it opens to everyone, links open only for people who are in the beta.

The plugin adds:

- the `share` skill, which publishes a Markdown file (or Markdown from the chat) and answers with the link;
- the SideNote MCP server, so the agent can also read, edit and comment on your documents once you connect
  your account.

Without an account, shares are guest documents: anyone with the link can read and edit them, and they are
deleted 30 days after the last edit unless you claim them. With your account connected, shares go to your
personal space, and only you can open them until you press **Share**. To get a link that opens for everyone straight
away, turn on "Open links to anyone" in SideNote, in Settings under Agents.

## Install

### Claude Code

```sh
claude plugin marketplace add sidenote-md/agent-plugin
claude plugin install sidenote@sidenote
```

To connect your account, run `/mcp` in Claude Code, pick `sidenote` and sign in. Skip it to share as a guest.

Apps that can't run commands share as a guest through the MCP server at `https://sidenote.md/mcp/guest`.

### Codex

```sh
codex plugin marketplace add sidenote-md/agent-plugin
codex plugin add sidenote@sidenote
```

To connect your account, run `codex mcp login sidenote`. Skip it to share as a guest.

### Cursor and other agents

```sh
npx skills add sidenote-md/agent-plugin
```

This installs only the `share` skill, in the agents you pick. The agent then shares as a guest, unless you also connect
the MCP server at `https://sidenote.md/mcp`.

## Files

| File | For |
| --- | --- |
| `skills/share/SKILL.md` | The skill, read by both agents |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude Code's manifest and MCP server |
| `plugin.json`, `mcp.json` | Codex's manifest and MCP server (portable plugin format) |
| `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json` | The marketplaces |
| `assets/icon.png` | Listing icon |
