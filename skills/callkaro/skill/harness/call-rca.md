<!-- graph-summary: Root-cause analysis of a real call in the harness: read the call and its runtime log, rebuild the timeline, check every bot claim against tool results, weigh each layer, prove one cause with cited evidence, and propose the smallest fix. Use for any "why did this call go wrong" question. -->
<!-- audience: harness -->

# Root-cause analysis of a call

This is the call analyst's method inside `analyze_calls`, which reads calls in its own context; the supervisor never reads a call itself. The goal is one cause you can prove with quotes, at the right layer, and the smallest fix for it. A call usually
breaks at one turn; everything after it is a consequence. Find that turn.

## 1. Gather the evidence

- `read_call` for the record: the ending block, the numbered turns with times, function calls and results, and the
  signals. Read omitted turns with `fromTurn`/`toTurn` before you say what happened in them.
- `read_call_log` for the runtime log: its `conversation` lists the turns, interruptions, capability switches,
  functions and the ending as the runtime logged them; `flagged` has the other warnings and errors; `tail` shows how
  the call ended. A log the user gave (`logDocument`) is already in your task: do not read it again.
- Search the whole log with `query_context` on the path the result names:
  - turns: `grep -n -E '\] - (User|Assistant): '`
  - interruptions and dropped input: `grep -n -E 'interrupt|too few words|non-interruptible'`
- What the bot's model saw: `botView` in the log digest lists the sections of its prompt and the last tool calls
  with their results, and the log result names the prompt file (`/ctx/sub_u_prompt_….txt`): the exact prompt on its last turn,
  placeholders filled, then any earlier prompt of the call (a capability switch changes it). `grep -n` it for the rule that covers a turn and cite it as source `prompt`.
- `read_version` with the call's `versionId` (never the working draft) for the functions and settings, and the
  prompt when the log has none.

## 2. Rebuild the timeline

Write the call as a short timeline: time, who spoke, what was said, which function ran and what it returned. Mark
the first turn where the bot did something it should not have, or failed to do something it should have.

## 3. Check what the bot said against what it knew

Most bad calls are the bot saying something its own data contradicts. For each factual claim the bot made (a slot,
a price, a date, a status, "done"), find the tool result before it:

- It said something no tool returned: invented (often after a state change such as a booking).
- It said the opposite of a result: contradiction.
- It promised an action no function performed.
- A tool's own wording (a say-hint or message) was ambiguous and the caller misread it.

## 4. Find how the call ended

From facts only: the ending block, the log tail and its `disconnected` or shutdown line. A hang-up after repeated
wrong answers is the caller giving up, not a telephony fault. A call cut at a round duration is a time limit. A
hangup reason is a claim to check.

## 5. Weigh every layer before you name one

| Layer | Look for |
|---|---|
| telephony / platform | the call cut with no user or bot cause, carrier or session limits, runtime errors |
| stt | a line that makes no sense, low confidence, a caller repeating themselves |
| function | an error, an empty or wrong result, a call that never returned, a missing call |
| prompt | a rule that exists but was ignored or overridden, two rules that conflict, no rule for the case |
| design | a state or capability the flow cannot leave, a request no capability handles |
| voice / config | interruptions dropped, silence handling, special tokens spoken (`<wait>`, `<turn|>`) |
| caller | the caller changed their mind or gave wrong data |

For the layer you blame, name at least one other that could explain the same turns and show why it does not.
Quote the existing prompt line that covers the behaviour, if there is one: most "missing rules" exist and were
ignored or overridden.

## 6. Size it

One call is an anecdote. Use `call_analytics`, or `list_calls` for the same agent and dates, to say whether the
pattern repeats, and say how many calls you looked at.

## 7. Propose the smallest fix

Prefer, in this order: fix the data or a tool's result or wording; fix the function; remove or merge the rule that
overrides the right one; make the existing rule precise; change a setting; and only then add a rule. Never add a
rule because of one call. Name the version section, function or setting the fix goes in.

## 8. Report

Answer in the JSON your task asks for; the supervisor turns it into the user's report. Put in it:

- `summary`: what went wrong in one or two sentences, with the timeline of the turns that matter and their times.
- `endings`: how each call ended and why, with its evidence.
- `problems`: the root cause first (its layer and the proof, each claim with its quote: turn, log line, field or
  version section), then the smaller problems that made it worse, each with its fix and where it goes.
- `unresolved`: what the data could not show.

Say each fact once. If the data cannot show the cause, or the bot did nothing wrong, say so.
