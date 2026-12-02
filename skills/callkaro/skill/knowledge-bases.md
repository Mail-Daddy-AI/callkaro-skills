# Knowledge Bases
<!-- graph-summary: Knowledge bases for voice agents: index a PDF/CSV/TXT with ck kb create (MCP only guides you to the dashboard), list and delete, attach to an agent version with ck kb attach (per-KB when_to_use is required) and tune retrieval via knowledge_base_config.per_kb (top_k, similarity_pct, query_prompt). -->

A knowledge base (KB) is a document the voice agent searches mid-call. The
account owns KBs; each **agent version** lists the ones it may use.

## Commands

```bash
ck kb list [--json]
ck kb create --name "Pricing FAQ" --file ./faq.pdf          # .pdf, .csv or .txt, max 50 MB
ck kb create --name "Plans" --file plans.csv --embed-columns title,description
ck kb attach <agentId> --versions <versionId> --kb <id> --when-to-use "Questions about store timings, returns and delivery"
ck kb attach <agentId> --versions <versionId> --kb <id> --when-to-use "..." --top-k 5 --similarity 75 --query-prompt "..."
ck kb detach <agentId> --versions <versionId> --kb <id>        # also drops its per_kb settings
ck kb delete <id> [--yes]                                   # removes record + indexed vectors
```

- `create` uploads, indexes and saves in one step (can take up to a minute).
  Large PDFs are chunked; scanned/image-only PDFs have no text and index nothing.
- CSV: `--embed-columns` picks the headers that are searched (default all); the
  other columns are returned with each hit.
- `attach` adds the KB to the version's list; `--replace` sets the list. Settings are **per KB**, so
  `--when-to-use/--top-k/--similarity/--query-prompt` need exactly one `--kb`. Re-run with the same
  id to change its settings. `--when-to-use` is required for every KB (the agent picks which KB to
  search from it; the dashboard enforces this too). Ids must exist in the account. It edits the
  version only — **publish it** for live calls.
- `delete` does not detach the KB from versions; detach first if you care.

## Version fields

```json
{
  "knowledges": ["<kbId>"],
  "knowledge_base_config": {
    "per_kb": {
      "<kbId>": {
        "when_to_use": "Questions about store timings, returns and delivery",
        "query_prompt": "",
        "top_k": 5,
        "similarity_pct": 75
      }
    }
  }
}
```

| `per_kb[kbId]` field | Meaning |
|---|---|
| `when_to_use` | **Required** (≤300 chars). Shown to the LLM so it picks this KB. |
| `query_prompt` | How the agent phrases the search query. Empty = default ("standalone question in English…"). |
| `top_k` | Chunks per query, 1–20. Default 5. |
| `similarity_pct` | Minimum similarity, 0–100. Default 75 (dashboard); sent to retrieval as pct/100. |

Top-level `knowledge_base_config.top_k/similarity_pct/query_prompt` is a legacy fallback used only
when a KB has no value of its own. The backend replaces `per_kb` as a whole on update, so always
send every KB's entry (`ck kb attach/detach` do this for you).
`msg_while_executing_knowledge_base` = filler lines spoken while retrieval runs.

## MCP

MCP can **not** upload a document. `create_knowledge_base` only returns the steps for the dashboard
(Knowledge Bases → Add) or `ck kb create`. Over MCP you can `list_knowledge_bases`, `delete_knowledge_base`,
and attach a KB to a voice agent version with `update_agent` (`knowledges` + the full
`knowledge_base_config.per_kb`, `when_to_use` required), then publish the version.
Chat agents do not use these KBs: their FAQ/articles live on the chat agent.

## Don'ts
- Never invent KB ids; take them from `ck kb list`.
- Don't put secrets or personal data in a KB; its content is retrievable by the agent in any call.
