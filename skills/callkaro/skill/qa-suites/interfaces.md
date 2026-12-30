# Interfaces
<!-- graph-summary: QA Suites test case and suite fields, pillars and sub-categories, the MCP tools and ck qa commands for cases, AI generation, suites, runs (tier or fixed epochs, re-running chosen cases), human runs and results. -->

You can work through the CallKaro MCP tools or the `ck qa` CLI. The fields matter more than the interface.
Both need the `simulations` permission: View to read, Create to change anything or start a run.

## 2.1 Test case fields

The API and CLI JSON use these snake_case names; MCP tools take the camelCase name in brackets.

| Field | Purpose | Required by this skill |
|---|---|---|
| `name` | Name in the fixed format ([6.1](write-tests.md#61-name)) | Yes |
| `test_type` (`testType`) | `ai` (simulated caller, default) or `human` (a person on a test call) | Yes |
| `tier` | `P0`–`P3`, default `P1`; sets epochs in tier mode ([5.2](plan-the-suite.md#52-tiers-epochs-and-pass-rules-phase-e)) | Yes |
| `pillar` | `Technical`, `Call Flow` (default), `Business`, `Humanization` | Yes |
| `sub_category` (`subCategory`) | Must belong to the pillar, else the pillar's first one is stored ([5.8](plan-the-suite.md#58-pillars-and-sub-categories)) | Yes |
| `persona` | Who the caller is: identity, background, language and tone, what they know and do not know. Joined ahead of `prompt` for the caller | Yes (AI) |
| `prompt` | Instructions to the simulated caller; for a human case, the tester's script | Yes |
| `success_criteria` (`successCriteria`) | Numbered checks for the grader; for a human case, what the tester listens for | Yes |
| `test_variables` (`testVariables`) | Values for every `{{variable}}` and every pre-call output field | Yes, whenever the version uses any variable |
| `test_functions` (`testFunctions`) | Mocks: `[{ "name": "<exact function name>", "mock": true, "response": <object> }]` (`mock` defaults to true; `false` runs the real function) | Yes, whenever the version has any in-call function |
| `expected_post_call` (`expectedPostCall`) | Post-call values the AI call must end with: `{ "<exact variable name>": <value> }`. Compared in code after the run; any mismatch makes the result a fail. Empty or missing ones are not checked ([6.3](write-tests.md#63-success_criteria-the-graders-checklist)) | Yes (AI), for every post-call field with a fixed expected value |
| `interruptions` | Moments where the caller cuts the agent off mid-sentence: `[{ "when": "<what the agent is saying>", "say": "<the caller's line>" }]`, up to 5, each once. If one never happens, a pass becomes `invalid`. The opening line can be cut only if the version allows it; the closing line never can | Only in a test about being interrupted |
| `simulator_model` (`simulatorModel`) | Model that plays the caller; must be in the allowed list, else 400. Empty falls back to `gpt-6-luna` | Set it, and use one model for the whole suite |

Each case also gets a `display_id` per pillar (`TEC-01`, `FLW-03`, `BIZ-02`, `HUM-01`) and a `source`
(`manual`, `ai`, `cli`). Invalid tier, pillar or type values are replaced by defaults, not rejected, so
check what was stored.

**Suite fields:** `name`, `ticket` (required, unique per agent ignoring case; a taken ticket is a 409),
`requirement` (what the suite proves), `test_case_ids`. Deleting a case removes it from every suite.

## 2.2 MCP tools

| Tool | Use |
|---|---|
| `inspect_agent_version` | Profile the version (phase A) |
| `list_agent_versions`, `get_agent` | Find version IDs |
| `clone_agent_version` | Clone before fixing ([fixing-and-regression.md](fixing-and-regression.md)) |
| `list_llm_models` (category `simulation`) | Allowed caller models and the category default |
| `get_qa_suites` | `agentId` → test cases, suites and runs (with per-run status and results) |
| `create_qa_test_case` | `agentId`, `name`, `testType`, `persona`, `prompt`, `successCriteria`, `testVariables`, `testFunctions`, `expectedPostCall`, `simulatorModel`, `tier`, `pillar`, `subCategory` |
| `update_qa_test_case` | `agentId`, `testCaseId` and only the fields to change (merged with the stored case) |
| `delete_qa_test_case` | `agentId`, `testCaseId` |
| `generate_qa_test_cases` | `agentId`, `requirement`, `pillar`, `count` (1–10, default 5), `versionId`: AI writes and **saves** new cases, and returns `reused` IDs of existing cases that already cover the requirement |
| `create_qa_suite` | `agentId`, `name`, `ticket`, `requirement`, `testCaseIds` |
| `update_qa_suite` | `agentId`, `suiteId` and only the fields to change; `addTestCaseIds` / `removeTestCaseIds` edit the case list without replacing it |
| `delete_qa_suite` | `agentId`, `suiteId` |
| `start_qa_run` | `agentId`, `suiteId`, `versionIds[]`, `epochs` (`"tier"` default, or 1–10), `testCaseIds[]` to re-run only those |
| `record_qa_human_run` | `agentId`, `suiteId`, `versionId`, `results: [{ testCaseId, isPass, note, callSid }]` |
| `set_qa_result_verdict` | `agentId`, `runId`, `testCaseId`, `verdict` (`pass`, `fail` or `reset`), `note` (required with pass or fail): mark one case of a finished run by hand |
| `get_qa_run_results` | `agentId`, `runId`, optional `testCaseId`: results with transcripts |

## 2.3 CLI

| Command | Use |
|---|---|
| `ck agents versions <agentId> --json` | Version IDs |
| `ck qa models [--json]` | Allowed caller models |
| `ck qa show <agentId> [--json]` | Counts, suites and recent runs |
| `ck qa cases <agentId> [--suite <suiteId>] [--json]` | List test cases with their real `_id` |
| `ck qa case-create <agentId> --name … [--type ai\|human --tier P0..P3 --pillar … --sub-category … --persona … --prompt … --criteria … --model … --variables <json\|@file> --functions <json\|@file> --interruptions <json\|@file> --expected-post-call <json\|@file>]` | Create a case |
| `ck qa case-update <agentId> <testCaseId> [same flags]` | Change only the passed fields; `--expected-post-call` replaces the whole set, `{}` clears it |
| `ck qa case-delete <agentId> <testCaseId> [--yes]` | Delete a case (also leaves every suite) |
| `ck qa generate <agentId> --requirement … [--pillar … --count <1-10> --versions <versionId>] [--json]` | AI drafts and saves new cases for one pillar |
| `ck qa suites <agentId> [--json]` | List suites with their real `_id` |
| `ck qa suite-create <agentId> --name … --ticket … [--requirement … --cases <id,id>]` | Create a suite |
| `ck qa suite-update <agentId> <suiteId> [--name --ticket --requirement --cases <id,id> --add-cases <id,id> --remove-cases <id,id>]` | Change a suite |
| `ck qa suite-delete <agentId> <suiteId> [--yes]` | Delete a suite |
| `ck qa run <agentId> --suite <suiteId> --versions <id,id> [--epochs tier\|<1-10>] [--cases <id,id>]` | Start AI runs, one per version (async; default `--epochs tier`) |
| `ck qa human <agentId> --suite <suiteId> --versions <versionId> --results <json\|@file>` | Record human verdicts: `[{"testCaseId","is_pass","note","call_sid"}]` |
| `ck qa verdict <agentId> <runId> --case <testCaseId> --pass\|--fail --note <reason>` | Mark one case of a finished run by hand, overriding the grader; `--reset` instead puts the grader's result back |
| `ck qa runs <agentId> [--json]` | List runs with status and pass counts (hand marks counted) |
| `ck qa results <agentId> <runId> [--case <testCaseId>] [--json]` | Read results with transcripts |

Commands and tools take the real `_id` of a case or suite, never the `display_id`. `ck qa generate` and
`ck qa human` take one version ID with `--versions` (the global `--version` flag prints the CLI version).

`ck qa run` spends credits: confirm with the user first, stating the number of simulated calls ([5.3](plan-the-suite.md#53-epoch-mode-always-ask-before-running)).
