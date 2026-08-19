# MCP server

AnswerRank runs a remote MCP server, so you can ask about your AI visibility from Claude, ChatGPT, Cursor, or any other MCP client instead of opening a dashboard.

Marketing page: [answerrank.so/mcp](https://answerrank.so/mcp)

## What you can ask

Once connected, plain language works:

- What is our answer share this month?
- Which questions did we lose to competitors?
- What should we fix first?
- Which cited pages are we missing from?
- Has our visibility moved since the last run?

## Available tools

| Tool | Returns |
|---|---|
| `list_brands` | Your brands, with the id of each one's latest analysis |
| `list_analyses` | Recent analyses with status and headline numbers |
| `get_score` | Answer Share, the pillar breakdown, and competitor mindshare |
| `get_opportunities` | High demand questions you are absent from |
| `get_content_opportunities` | Long tail topics to publish |
| `get_citations` | The third party pages cited for your category |
| `get_communities` | Forum threads worth participating in |
| `get_fixes` | The ranked playbook, including which items are done |
| `get_tracking` | History across runs for one brand |
| `run_analysis` | Starts a new analysis. Spends one credit |

Nine of the ten are read only and are marked as such, so well behaved clients can approve them without prompting. `run_analysis` is the one action that costs a credit, and it asks first.

## Connecting

Connect to MCP from the app sidebar to create a key, then add the server in your client. The marketing page has per client instructions.

Access requires an active paid plan.

## Notes

- Engines are reported generically as AI answers rather than by vendor name.
- Answer text comes back clean, without citation markers.
- Content opportunities generate on first request for an analysis, so the first call can take longer than the rest.

---

Related: [API reference](api.md) · [Tracking](../docs/tracking.md) · Back to [documentation index](../README.md)
