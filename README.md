# PA LogiQ MCP server

[![mcptry](https://mcptry.com/badge/com.avectic/pa-logiq)](https://mcptry.com/servers/com.avectic/pa-logiq)

PA LogiQ by [Avectic](https://www.avectic.com) answers one question for agents and software: **does this order need prior authorization, and what is the source?** Payer, plan, codes and date go in; a cited answer comes out: auth needed, no auth needed, or check the plan, with the payer document, page and effective date.

It is a deterministic rules engine built from payers' own published prior authorization lists. No guessing and no model in the answer path.

- **Endpoint:** `https://www.palogiq.com/mcp` (MCP Streamable HTTP)
- **Registry name:** `com.avectic/pa-logiq` in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- **Docs and access:** https://www.palogiq.com/developers/

## Tools

| Tool | Access | What it does |
|---|---|---|
| `find_plan` | Free | Turns the payer and plan as printed on an insurance card into the exact plan name the answer tools use, or lists the closest plans. |
| `get_coverage_scope` | Free | Which payers, plans and rule tables PA LogiQ covers today, with counts. Start here. |
| `get_policy_changes` | Free | What changed in our payer rule lists since a date, and any cited payer document the watcher saw change. Poll it instead of re-checking orders. |
| `get_policy_sources` | Free | The payer documents behind the rules for one payer: list name, effective date, rule count and fingerprint. |
| `check_prior_auth_requirement` | Partner key | Per code: auth needed, no auth needed or check plan, with the reviewing entity and the cited source. |
| `check_injection_authorization` | Partner key | The same answer for spine and pain injections, by site of service. |
| `check_drug_prior_auth` | Partner key | Infusion and injectable drugs on the medical benefit: the same answer per drug code, plus whether the payer also reviews the site of care or wants notification only. |
| `check_prior_auth_batch` | Partner key | A whole worklist: up to 50 orders in one call, each answered like check_prior_auth_requirement. |
| `check_documentation_requirements` | Partner key | What the chart must show under a payer or reviewer policy: each requirement cited and marked met, not met, missing or waiting on a fact. Only source-verified requirements with Avectic's internal approval are served; that approval is not clinical review. |

Every answer carries a trust block (confidence and why) and a rules snapshot id. All tools are read-only. Free test key (25 answers, no card): https://www.palogiq.com/developers/#test-key. Pricing: https://www.palogiq.com/pricing/. An answer is charged only when it settles at least one code; every check plan answer is free. Status and coverage map: https://www.palogiq.com/status

## Use it in Cursor

This repo carries a `.mcp.json`, so Cursor can add PA LogiQ as a plugin. Or add it yourself in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "pa-logiq": {
      "url": "https://www.palogiq.com/mcp",
      "headers": { "Authorization": "Bearer <your PA LogiQ key>" }
    }
  }
}
```

The four discovery tools work without a key. For the answer tools, get a free test key (25 answers, no card) at https://www.palogiq.com/developers/#test-key.

## Connect

```json
{
  "mcpServers": {
    "pa-logiq": { "url": "https://www.palogiq.com/mcp" }
  }
}
```

## No patient data

PA LogiQ accepts only administrative fields (payer, plan, codes, site, date). Any undeclared field, such as a name or date of birth, is refused. The usage log keeps the tool, the outcome, the client name and the payer when it is one we publish; never codes, plan names, dates or IP addresses. Answers are not a coverage decision; the payer decides.

## About this repository

This repository holds the public listing for the MCP server (`server.json`, icon, this README). The rules engine itself is closed source.

Questions: ryan@avectic.com
