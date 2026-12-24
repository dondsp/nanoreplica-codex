# NanoReplica MCP Help for Codex

Ask Codex how to choose a NanoReplica Studio, check the cost of a clip, or recover an expired download. The plugin includes five guides and a reference for all 18 MCP tools. Anyone can read the guides without a NanoReplica account.

## Import in ChatGPT

If your account offers plugin uploads, you can import a personal copy.

1. Download [NanoReplica-1.1.0.zip](https://github.com/dondsp/nanoreplica-codex/releases/download/v1.1.0/NanoReplica-1.1.0.zip). Keep the ZIP intact.
2. Open [Plugins](https://chatgpt.com/plugins) and choose **Add → Upload plugin archive**.
3. Choose the downloaded ZIP and select **Add plugin**. You can skip the custom MCP server option.
4. Open **NanoReplica** and choose **Connect**. Under **Settings**, check that **Use NanoReplica MCP Help** is on. Choose **Try in chat** to ask a question.

This creates a copy for your account. Share this installation page with others. A personal plugin link can fail to open for another account. Check [Releases](https://github.com/dondsp/nanoreplica-codex/releases) for updates.

## Install in Codex

Use a recent Codex CLI with plugin support. Add the marketplace and install the help plugin.

```sh
codex plugin marketplace add dondsp/nanoreplica-codex --ref v1.1.0
codex plugin add nanoreplica@nanoreplica-help
codex plugin list --marketplace nanoreplica-help
```

Open a new conversation and select **NanoReplica MCP Help**. If your workspace restricts third-party plugins, ask your administrator about access or use the [web guide](https://mcp.nanoreplica.ai/docs).

## Try a question

- “How do I connect Codex to NanoReplica? Just explain the steps.”
- “Which Studio should I use for a talking portrait? What kind of audio does it accept?”
- “Why might a video quote exceed my allowance when I have enough credits?”
- “My download expired. Do I need to pay to generate the image again?”

## What you can access

The plugin only adds a help skill. Installation grants no access to your NanoReplica account, images, wallet or spending permissions. All registered users with an active account and verified email can [connect to NanoReplica MCP](https://mcp.nanoreplica.ai/docs) separately. You choose the permissions and approve each paid job in NanoReplica. Keep credentials, sign-in codes and private review links out of chat and public issues.

## Read the guides

The bundled articles reflect the 24 December 2026 customer guide. See the online versions for the latest information.

[Getting started](https://mcp.nanoreplica.ai/docs) · [Studios](https://mcp.nanoreplica.ai/docs/studios) · [Tool directory](https://mcp.nanoreplica.ai/docs/tools) · [Credits and limits](https://mcp.nanoreplica.ai/docs/credits) · [Troubleshooting](https://mcp.nanoreplica.ai/docs/help)
