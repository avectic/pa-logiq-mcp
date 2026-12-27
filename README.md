# PA LogiQ MCP server

[![mcptry](https://mcptry.com/badge/com.avectic/pa-logiq)](https://mcptry.com/servers/com.avectic/pa-logiq)

Prior authorization answers for every specialty: payer, plan and codes in, cited answer out.

[Avectic](https://www.avectic.com) builds PA LogiQ from payer-published policies. Check the plan, code, site and service date against the available rules. A result can say authorization is needed, authorization is not needed, or the plan needs checking. Follow the cited source for the applicable policy. The payer makes the final decision.

- Connect via Streamable HTTP at `https://www.palogiq.com/mcp`.
- Check [current coverage and source status](https://www.palogiq.com/status) before relying on an answer. Coverage varies by payer, product and service.
- See [developer documentation and access](https://www.palogiq.com/developers/) or the [official registry listing](https://registry.modelcontextprotocol.io/v0.1/servers/com.avectic%2Fpa-logiq/versions/latest).

## Find a plan or check coverage without a key

| Tool | When to use it |
|---|---|
| `find_plan` | Look up the catalog payer and product using the payer and plan names. |
| `match_plan` | Narrow the product options using plan or group wording. Resolve multiple matches before checking an order. |
| `get_coverage_scope` | Check which payers, plans, states and services the live server covers. |
| `get_policy_sources` | Find the payer documents, effective dates and fingerprints behind the rules. |
| `get_policy_changes` | See list updates and detected source changes since a date. |

## Check an order or prepare documentation with a key

| Tool | When to use it |
|---|---|
| `check_prior_auth_requirement` | Check procedure codes for a specific plan, site and date. |
| `check_injection_authorization` | Check an outpatient spine or pain injection by site of service. |
| `check_drug_prior_auth` | Check medical-benefit drug codes, including site review or notification where available. |
| `check_prior_auth_batch` | Run multiple order checks in one request. |
| `check_documentation_requirements` | Retrieve available documentation criteria for the payer or reviewer. |
| `next_evidence_to_find` | Identify what evidence to look for next when requirements are missing or need input. |
| `build_documentation_note` | Create an unfilled checklist, letter or missing-information request for local completion. |
| `build_packet` | Assemble a draft packet with citations, a checklist and an evidence map. Review it before use. |

[Request a free test key](https://www.palogiq.com/developers/#test-key) or [arrange partner access](https://www.palogiq.com/developers/#access). Use the live server’s `tools/list` response for current schemas and access details.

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

Keep credentials in your client's local configuration. Never commit a real key.

## Connect without a key

```json
{
  "mcpServers": {
    "pa-logiq": { "url": "https://www.palogiq.com/mcp" }
  }
}
```

## No patient data

Send only the administrative fields declared by each tool. Do not send patient names, member IDs, dates of birth, chart text or attachments. Complete patient-specific fields in your own secure system.

## About this repository

This repository holds the public listing for the MCP server (`server.json`, icon, this README). The rules engine itself is closed source.

Contact [Avectic](mailto:info@avectic.com).
