# WhyThread

WhyThread grades your server's tool definitions, shows how agents used your tools from the activity you connect, and helps answer "did people get what they wanted?" where recorded evidence supports it. Unknown outcomes stay unknown.

**[Connect WhyThread in Claude →](https://claude.ai/directory/connectors/whythread)**

Listed in Claude's directory as a **Community connector**, with **Interactive** cards. Sign in with your WhyThread account when prompted.

Try a first review without connecting production traffic:

Example prompts. The walkthrough is a local render; responses in a live session depend on the current connector.

> Review these MCP tool definitions and suggest concrete fixes.

Attach the definitions you want reviewed. The review is saved to your WhyThread workspace (your 20 most recent reviews are kept). To explore the cards first, ask:

> Show WhyThread's invented Stockroom example. Use only sample data.

## See the cards

[![WhyThread cards with invented Stockroom data](docs/assets/cards-demo-preview.png)](docs/assets/whythread-cards-demo.mp4)

**[Watch the short card walkthrough](docs/assets/whythread-cards-demo.mp4)** · [Screenshots and example prompts](docs/cards-demo.md)

The walkthrough uses the actual WhyThread card interface, rendered locally with invented data, with a simple step frame added around the cards: find a failed tool call, inspect the tools, and open its conversation evidence. It demonstrates the interface rather than a live Claude conversation. Unknown outcomes stay unknown.

## Other MCP apps

The hosted connector is at `https://whythread.com/mcp`. Add it to another app that supports remote MCP servers with OAuth sign-in. Whether interactive cards appear depends on the app.

## Claude Code plugin

```
/plugin marketplace add WhyThread/whythread
/plugin install whythread@whythread
```

Then say "WhyThread" in a session to get started. Details: [plugins/whythread](plugins/whythread/README.md).

- Support: https://whythread.com/mcp/support
- Privacy: https://whythread.com/mcp/privacy
- Terms: https://whythread.com/terms

The plugin in this repository is MIT-licensed. The hosted WhyThread service has its own terms.
