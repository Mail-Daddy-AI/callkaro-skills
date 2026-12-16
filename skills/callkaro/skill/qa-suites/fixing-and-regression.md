# Fixing and regression
<!-- graph-summary: After a failure: clone the version, fix the right field for the agent type, run old and new side by side in one suite run, re-run failed cases then the full suite, and turn incidents into tests. -->

- **Never edit the version under test in place.** Clone it (`clone_agent_version`), change the clone,
  then run the old and new versions side by side: `ck qa run <agentId> --suite <id> --versions <old>,<new>`
  starts one run per version on the same cases. A fix that breaks another behaviour shows up immediately.
- **Fix the bot in the right field for its type.** Basic: `systemprompt`. Advanced: `role`, `goal`,
  `instructions`, `callFlow`, `guardrails`, `rebuttals`. Multi Prompt: the capability's `system_prompt`,
  flags or scoped functions; `systemprompt` is shared context only. Pathway: the node prompt, its
  transitions or extract variables. Function and capability arrays are full replacements, so read the
  current version first and send complete arrays.
- **Re-run the failed cases first** (`--cases <ids>`) to confirm the fix, then **the full suite**, not just
  the cases that failed. The dashboard marks results from older commits of the version out of date.
- **Re-record human cases** whose behaviour the fix touches (voice, transcriber, pronunciations, prompt
  lines they listen for).
- **Every production incident becomes a test** before its fix ships, in the suite of the ticket that fixes it.
- **Rebuild the dossier on every structural change** (new capability, node, function, guardrail, variable,
  post-call field), then add the tests its rules require. Delete cases whose target no longer exists
  (`ck qa case-delete`; this also removes them from every suite) and say so in the report.
