# WhyThread for Claude Code

WhyThread helps people who build MCP servers see how AI agents use them. This plugin connects Claude Code to the hosted WhyThread connector at `https://whythread.com/mcp` and adds two helpers:

- `/whythread:connect` reviews your MCP server's tool definitions, saves the review to your WhyThread workspace, and gives you the steps to record your server's real traffic.
- `review-outcomes` (a skill) answers questions such as "did people get what they wanted?" from recorded conversations, and cites the conversation IDs behind each answer, or says the outcome is unknown.

## Install

For Claude on the web or desktop, [connect WhyThread from the Claude directory](https://claude.ai/directory/connectors/whythread). The commands below install the Claude Code plugin.

```
/plugin marketplace add WhyThread/whythread
/plugin install whythread@whythread
```

The first WhyThread tool call opens a browser sign-in with your WhyThread account (OAuth). You approve the requested permissions there: `workspace:read` and `workspace:write`.

## What it reads, sends and saves

- The plugin runs no local code, reads no local files and starts no processes. It adds the remote connector, one command and one skill.
- When Claude calls a WhyThread tool, the tool arguments (for example, the tool definitions you ask it to review) go to whythread.com, and the results come back into your Claude conversation.
- WhyThread saves tool reviews, goals, source selections and connection status to your account. Tools that save something are marked as write tools, so Claude can ask before running them.
- Don't enter keys or passwords in chat. WhyThread asks for source credentials only on its own setup pages.
- An invented sample workspace is labelled as invented. Unknown outcomes stay unknown.

## Privacy

Operated by Commit Muse LLC, United States. Saved records follow the retention and count limits in the privacy policy. Only your 20 most recent tool reviews are kept; saving another removes the oldest. Disconnecting a source keeps saved history. Preserved archives and private backup copies are explained in the policy.

Terms of Service: https://whythread.com/terms.

Connector privacy page: https://whythread.com/mcp/privacy. It covers what is stored, token lifetimes, how long reviews are kept, and how to disconnect or delete your data.

## Support

Setup guide and contact: https://whythread.com/mcp/support

## License

The plugin files in this folder are MIT licensed (see `LICENSE`). The hosted WhyThread service has its own terms.
