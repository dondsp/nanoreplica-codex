# Connect Codex to NanoReplica

Verified accounts · [Customer guide](https://mcp.nanoreplica.ai/docs) · 24 December 2026

Set up your connection, choose permissions and check your account before sharing an image.

## 1. Verify your account

[Sign in to NanoReplica](https://nanoreplica.ai/login) with your own registered account and verify your email. No invitation or paid plan is required. Open [MCP settings](https://mcp.nanoreplica.ai/access) to review your limits. If prompted, choose **Set up MCP settings**. This does not authorize an assistant.

Each person signs in and approves access separately. Use separate browser profiles on a shared computer.

## 2. Add the MCP server

Model Context Protocol (MCP) lets Codex request specific actions in Studio. In a compatible Codex setup, use the server URL and OAuth client ID below.

- Server URL — `https://mcp.nanoreplica.ai/mcp`
- OAuth client ID — `nanoreplica-codex-beta`

### Using the Codex command line?

Run this once to add the server. If your version does not support the client ID option, update Codex first.

`codex mcp add nanoreplica --url https://mcp.nanoreplica.ai/mcp --oauth-client-id nanoreplica-codex-beta`

## 3. Choose what to share

Choose **Continue with NanoReplica**. Check the account and permissions in your browser. Reading History, sharing previews in chat, reading credits, requesting downloads and preparing drafts are different permissions. Cancel if the request doesn’t match your intent.

Choose 10 minutes for a short session. Optional renewal keeps the same permissions for up to 24 hours, even after you close Studio. Connecting never approves a paid job.

## 4. Check your connection

> “Check which NanoReplica account is connected and list what I can do with my current permissions. Don’t retrieve images or prepare anything.”

These commands are for direct Codex setup. If your workspace offers the NanoReplica plugin, use its Connect option instead. Directory availability depends on publication and workspace settings. Never share passwords, login codes, tokens or private review links in a chat.
