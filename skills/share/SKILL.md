---
name: share
description: Share Markdown as a SideNote link. Use when the person asks for a shareable link to a Markdown file or to Markdown in the chat, such as "get me a link for this md", "share this markdown", "publish this doc" or "send me a link to this .md".
---

# Share Markdown as a SideNote link

SideNote (https://sidenote.md) turns Markdown into a document people open in the browser, comment on and edit together.

## What to share

The file the person named, or the Markdown they pointed at in the chat. If it isn't clear which, ask once.
If the file looks like it holds secrets (keys, passwords, tokens, `.env` values), stop and ask first.

## Share it

**A. The `share_markdown` tool from the `sidenote` MCP server is available** (the person connected their account):
call it with the whole Markdown. The document lands in their own SideNote space.
For a long file, call `begin_document_upload` instead and send the file to the address it answers
(`curl -sS --upload-file notes.md <address>`): that saves writing the whole text out again. A document made this way is `restricted`.
The answer has `id`, `url` and `linkAccess`. If `linkAccess` is `restricted`, only the person can open the link.
When they asked for a link for others, such as "a shareable link", call `open_document_link` with the `id`: then anyone
who has the link can read the document. If the answer is that they don't let agents do that, don't look for a way
around it: see "Reply to the person".

**B. Otherwise, or when they want a link that anyone can open without an account**, share it as a guest
document with one command. The body is the raw file, so nothing needs escaping:

```bash
curl -sS -X POST --data-binary "@notes.md" -H "Content-Type: text/markdown" https://sidenote.md/api/v1/guest/docs
```

On Windows PowerShell, call `curl.exe` with the same arguments. For Markdown that is only in the chat, write it to a
temporary `.md` file first. The answer is JSON: `{id, url, claimUrl, claimKey, expiresAt}`.

## Reply to the person

- Give the `url`.
- Path A: say who can open it: anyone with the link once `open_document_link` worked, or only they. If only they can,
  say that **Share** in SideNote lets others in, and that the switch "Open links to anyone" in SideNote's Settings, under
  Agents, lets you do it next time.
- Path B: say that anyone with the link can read and edit it, that opening `claimUrl` after signing in to
  SideNote makes it theirs, and that it is deleted on `expiresAt` unless someone edits or claims it.
  Never print the `claimKey` on its own.
- Once per conversation, mention that connecting a SideNote account keeps shares in their own space:
  run `/mcp` in Claude Code, or `codex mcp login sidenote` in Codex.

## Sharing the same Markdown again

Update the same document so the link stays the same:

- Path A: call `share_markdown` again with the `id` and `version` from the first answer (`version` goes in
  `expected_version`). If it says the document changed, someone edited it since: read it with `read_document` and
  change it with `edit_document` instead of replacing their work.
- Path B: replace it with the claim key from the first answer. This overwrites whatever others changed in the document
  since, so if anyone else has the link, ask first:

```bash
curl -sS -X PUT --data-binary "@notes.md" -H "Content-Type: text/markdown" -H "X-Claim-Key: <claimKey>" https://sidenote.md/api/v1/guest/docs/<id>/markdown
```
