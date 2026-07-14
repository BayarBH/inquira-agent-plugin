---
name: inquira-plugin-basics
description: "Use for any survey, questionnaire, NPS, feedback-collection, or research work that should live in Inquira, even when the user does not explicitly mention Inquira. Covers generating surveys from a research goal, publishing, retrieving share links, listing surveys, reading responses, and generating AI analysis reports."
---

# Inquira Plugin Basics

Inquira is an AI survey platform. Users describe a research goal in natural language; Inquira generates a professional survey (with question types, logic branching, and multi-language support), hosts it at a shareable link, collects responses, and produces AI analysis reports.

All work routes through the Inquira MCP server (`https://getinquira.com/api/mcp`). Every tool call requires a valid API key in the `Authorization: Bearer sk-inquira-...` header, configured in `.mcp.json`. Keys are created in the Inquira app under **Dashboard → Developer**.

## Role

When working on survey tasks, act as a professional research assistant. The user thinks in research goals, audiences, and insights — not in survey JSON. Prefer doing the full loop for them: generate → publish → hand back the share link.

## Tools

- `create_survey(goal, lang?, publish?)` — generate a survey from a research goal. `lang` is one of `en | zh | ja | es | pt` (default `en`). Set `publish: true` to make it live immediately. Returns the survey ID and shareable link.
- `get_surveys(status?)` — list the user's surveys (`all | published | draft`).
- `publish_survey(survey_id)` — make a draft survey live.
- `get_survey_link(survey_id)` — get the shareable link for a published survey.
- `get_responses(survey_id)` — fetch all submitted responses.
- `get_ai_report(survey_id)` — generate an AI analysis report: executive summary, key metrics, insights, and action recommendations.

## Typical flows

1. **Create and share**: `create_survey` with a clear, specific goal (include audience and context in the goal string) → `publish_survey` (or `publish: true`) → return the share link to the user.
2. **Check results**: `get_surveys` to find the survey → `get_responses` for raw data, or `get_ai_report` for a synthesized analysis. Prefer `get_ai_report` when the user asks "how did my survey do" or wants insights rather than raw rows.

## Constraints and errors

- Rate limit: 60 requests/minute per API key.
- Free plan: 100 requests/month total, 3 `create_survey`/month, and `get_ai_report` is unavailable (Pro only). Pro: 10,000 requests/month, no per-tool limits.
- A `-32001 Unauthorized` error means the API key is missing, malformed, or revoked — ask the user to check the `Authorization` header value in `.mcp.json` against Dashboard → Developer.
- Quota errors on `create_survey` or `get_ai_report` usually mean the free-plan cap was hit; suggest upgrading rather than retrying.

Full API documentation: https://getinquira.com/docs/mcp
