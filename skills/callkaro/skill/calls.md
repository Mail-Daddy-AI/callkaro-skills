# Calls — placing, history, live queues
<!-- graph-summary: Place a single call (use --test while iterating), list, get and export call history with filters (up to 1,000 calls per list, export for more or for transcripts), the API rate limits, read raw call logs, and inspect live call queues. -->

## Place a single call

```bash
ck calls make --agent <agentId> --to 9198XXXXXXXX [--test] \
  [--var name=Jatin --var city=Delhi] [--metadata '{"lead_id":"42"}'] \
  [--versions <versionId>] [--commit <commitId>]
```

- `--test` marks it a test call — **use this by default** while iterating; omit
  it only when the user explicitly wants a real production call.
- **A real call costs credits and phones a real human. Always confirm with the
  user before running without `--test`.**
- Metadata: repeatable `--var k=v` and/or `--metadata '{json}'` (merged; `--var`
  wins). These become in-call variables the agent's prompt can reference.
- The number format is with country code, `+` optional: `919812345678`.
- Common errors surfaced by the dialer: `VERIFICATION_REQUIRED` (the destination
  number must be OTP-verified first — user does this in the dashboard) and
  `DND_NUMBER` (destination is on Do-Not-Disturb). Relay these to the user.

## Call history

```bash
ck calls list [--limit 50] [--json] [filters…]
ck calls get <callId> [--json]        # one call; --json includes transcript + recording URL
ck calls export [filters…] [--file out.csv] [--email you@x.com] [--fields a,b] [--include-chat]
```

Filters (shared by `list` and `export`, all comma-separable):
`--type inbound,outbound,outbound-api,outbound-scheduled,outbound-test,agent-test`
· `--agent <ids>` · `--versions <ids>` · `--start YYYY-MM-DD` · `--end YYYY-MM-DD`
· `--batch true|false` · `--hangup <reasons>` · `--duration 0,1-10,11-30,31-60,>60`
· `--to <number>` · `--converted true|false` · `--lead <id>` · `--buylead <v>`

Export writes CSV locally; if the dataset is too large the server says so — re-run
with `--email` and it's mailed instead. There is **no call delete** — by design.

### How many calls one request returns

- `ck calls list --limit <n>` returns **one page of at most 1,000 calls**: the
  newest ones that match the filters. The server cuts a larger `--limit` down to
  1,000, and there is no page flag. Without `--json` the last line
  (`N of TOTAL calls`) shows how many match in all.
- **Up to 100** calls come back in full. **Above 100**, each call leaves out its
  five large fields to keep the response small: the transcript
  (`transcription`), `chat_history`, `configuration`, `in_call_variables` and
  `post_call_detail`. Everything else is there: numbers, agent, version,
  duration, hangup and disposition reasons, credits, recording URL, `post_call`
  values, `call_metadata` and `functions_called`.
- So: ask for up to 1,000 when you need those summary fields, and keep
  `--limit` at 100 or less when you need the transcripts in the same response.
- For more than 1,000 calls, or transcripts for more than 100, use
  **`ck calls export`** (add `--include-chat` for transcripts), not repeated
  `list` or `get` calls. One request returns up to **5,000** calls as CSV. Above
  5,000 the server refuses the direct download (the CLI says "Export too
  large"): re-run with `--email` and the whole file is mailed, with no row limit.
- Narrow first with `--start`/`--end`, `--agent`, `--hangup` and the other
  filters; for counts and rates use [analytics](analytics.md) instead of
  downloading calls and counting them.

### Rate limits

Every `ck calls …` command (list, get, export, logs, make) counts toward
**20 requests a minute**. That is 20 at once, then one more every 3 seconds.
`list` has no page flag, so repeating it returns the same newest calls again:
change the filters (for example the date range) or use `export`. The limits for all command groups, and what to do on
a 429, are in [How to Work](INSTRUCTIONS.md) under "Rate limits".

Useful JSON fields on a call: `name` (type), `from`, `to`, `agent.name`,
`versionId.versionName`, `call_duration` (s), `hangup_reason`,
`disposition_reason`, `conversion_status`, `total_credits`,
`recording.recordingUrl`, `recording.transcription`, `recording.chat_history`.

## Reading the raw call log

```bash
ck calls logs <callId> [query]
```

Runs a shell-style query over the call's raw execution log (agent process log —
different from `recording.transcription`, which is the conversation transcript).
`query` supports `grep`, `awk`, `sed`, `cut`, `sort`, `uniq`, `head`, `tail`, `wc`
and pipes, e.g.:

```bash
ck calls logs <callId>                                         # default: grep -v _trace.py | tail -100
ck calls logs <callId> "grep -iE 'error|warning' /call.log"    # just the problems
ck calls logs <callId> "grep -v _trace.py /call.log | tail -50" # drop connection noise, last 50 lines
ck calls logs <callId> "sed -n '100,200p' /call.log"           # page through a large log
ck calls logs <callId> "awk -F' - ' '{print \$2}' /call.log | sort | uniq -c"  # count lines per level
```

The log is downloaded fresh each run (never written to disk) and referenced as
the virtual file `/call.log`; the query runs in a sandboxed shell, not a real
one. If there's no log yet, the command says so — retry shortly for a very
recent call, otherwise it has expired (logs are kept 7 days).

## Live queues (ongoing calls)

```bash
ck ongoing status [--json]        # queued call counts + paused state per agent
ck ongoing pause  [--agent <id>]  # pause dialing (whole account, or one agent)
ck ongoing resume [--agent <id>]
ck ongoing clear  [--agent <id>]  # DROP queued calls — destructive, confirm first
```

Use `pause` as the emergency brake when a batch is misbehaving; `clear` throws
the queue away permanently.
