# WhyThread

WhyThread helps people who build MCP servers see how AI agents use them: it grades your server's tool definitions, connects your real traffic, and answers "did people get what they wanted?" with the conversations as evidence.

The hosted connector is at `https://whythread.com/mcp`. Add it to Claude, ChatGPT or any app that supports remote MCP servers, and sign in with your WhyThread account.

## Claude Code plugin

```
/plugin marketplace add WhyThread/whythread
/plugin install whythread@whythread
```

Then say "WhyThread" in a session to get started. Details: [plugins/whythread](plugins/whythread/README.md).

- Support: https://whythread.com/mcp/support
- Privacy: https://whythread.com/mcp/privacy

The plugin in this repository is MIT-licensed. The hosted WhyThread service has its own terms.
