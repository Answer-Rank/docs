# API reference

A small HTTP API is available for connected tools, including the [WordPress plugin](wordpress-plugin.md).

**Full reference: [github.com/Answer-Rank/api](https://github.com/Answer-Rank/api)**, covering every endpoint, response shapes, error semantics, and credit rules. This page is the short version.

## Connection

| | |
|---|---|
| Base URL | `https://answerrank.so/api/v1` |
| Auth | `Authorization: Bearer <key>` on every request |
| Format | JSON, GET requests |

Keys are created in the app under Connect to MCP and require an active paid plan. In this API a brand is a project, and results always come from that brand's latest completed analysis.

## List brands

```
GET /api/v1/brands
```

```json
{
  "brands": [
    {
      "id": "proj_abc123",
      "name": "Acme",
      "kind": "own",
      "domain": "acme.com",
      "category": "project management software",
      "latest_run_id": "run_xyz789"
    }
  ]
}
```

`kind` is `own` or `competitor`, matching the classification in the app. A `latest_run_id` of `null` means the brand has no completed analysis yet.

## Content opportunities

```
GET /api/v1/brands/{brand_id}/content-opportunities
```

```json
{
  "opportunities": [
    {
      "id": "copp_123",
      "topic": "best mold test kit for basements",
      "keywords": ["best mold test kit for basements"],
      "reason": "A comparison page for basement specific kits. currently won by RivalCo",
      "priority": 82,
      "volume": null,
      "intent": "transactional",
      "format": "comparison",
      "difficulty": 35,
      "demand_signal": 0.7
    }
  ]
}
```

`topic` is the buyer question to write toward. `priority` runs 0 to 100, highest first. `volume` is always null, because exact query volumes for AI assistants do not exist and inventing them would be dishonest.

## Score

```
GET /api/v1/brands/{brand_id}/score
```

Returns the latest analysis: Answer Share, the AnswerRank Score, the question count, presence per engine, all six pillars, and competitor mindshare.

## Errors

| Status | Meaning |
|---|---|
| 401, 403 | Missing, invalid, or revoked key |
| 404 | Brand not found for this key |
| 409 | The brand has no completed analysis yet. The message is safe to display |
| 402 | The account's plan does not include this |

## Practical notes

- Content opportunities are generated on the first request for an analysis, so that first call can take up to about thirty seconds. Results persist, so a retry returns immediately.
- Opportunity ids are stable across requests, so deduplicate on `id` when importing into a queue.
- The data changes only when a new analysis runs. Polling more than daily gains nothing.

---

Related: [WordPress plugin](wordpress-plugin.md) · [MCP server](mcp.md) · Back to [documentation index](../README.md)
