# A short walkthrough of WhyThread's cards

[Watch the silent walkthrough (MP4)](assets/whythread-cards-demo.mp4) · [Connect WhyThread in Claude](https://claude.ai/directory/connectors/whythread)

This is the actual WhyThread card interface, rendered locally with an **invented Stockroom scenario**, with a simple step frame added around the cards. Two conversations contain three tool calls, including one order-lookup timeout. These are demonstration records, not customer traffic. No live Claude conversation, source connection or model-generated response is demonstrated.

The numbers are computed from those invented records. There are no recorded user outcomes or costs, so those remain unknown.

Example prompts. The walkthrough is a local render; responses in a live session depend on the current connector.

## 1. Find the failure

Example prompt:

> Show WhyThread's Pulse for the invented Stockroom example.

![Pulse card showing invented activity and the order lookup failure](assets/card-pulse.png)

Pulse separates recorded activity from whether someone got what they wanted. A completed tool call alone does not prove a successful user outcome.

## 2. Inspect the tools

Example prompt:

> Which tools failed in the invented example?

![Tools card separating the order lookup timeout from completed calls](assets/card-tools.png)

The order lookup timed out once. The other two invented calls completed. That describes technical status; it does not establish user satisfaction.

## 3. Open the evidence

Example prompt:

> Open the conversation behind that order lookup failure.

![Evidence card showing the invented question and failed order lookup](assets/card-evidence.png)

The card shows the recorded question and tool step. A missing record would not prove that an agent skipped a tool.

## Try your own server

Start with definitions you choose to share:

> Review these MCP tool definitions and suggest concrete fixes.

When you want to inspect your own recorded activity, follow WhyThread's source setup. Enter source credentials only on the private setup page, never in chat. Text storage and sharing with AI apps are separate choices; review both before connecting a source.

[Setup and support](https://whythread.com/mcp/support) · [Privacy](https://whythread.com/mcp/privacy)
