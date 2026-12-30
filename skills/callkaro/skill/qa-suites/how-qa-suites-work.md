# How QA Suites actually work
<!-- graph-summary: What an AI run and a human run are and do, the platform facts F1–F17 (static and empty mocks, pre-call and on-connected handling, caller hang-ups, invalid results, the grader's verdict and rating, what the grader sees, how calls end, KB placeholder), and what is still unverified. Mandatory first read. -->

Read this section before writing anything. Many rules later in this skill exist only because of these facts.
Each fact says where it comes from: **runs** (seen in real results) or **code** (read from the Node QA
Suites controller and the Python simulator, not yet probed live). Anything unknown is listed separately
with a safe default.

## 1.1 What happens in a run

- `ck qa run` (MCP `start_qa_run`) takes a suite, one or more versions and an epoch mode. It creates
  **one run per version**. Only `test_type: ai` cases run; a suite with only human cases is recorded with
  `ck qa human` instead.
- Every epoch of every AI case is one simulated call and one result row. With `--epochs tier`, P0 runs 5
  times, P1 and P2 3 times, P3 twice; a fixed number 1–10 applies to every case. One start is capped at
  5000 simulated calls. Passing case IDs (`--cases`) re-runs just those cases of the suite.
- Each simulated call is a **text conversation** between two LLMs, run by the Python simulator:
  - the **agent**: the version's real prompt, capabilities or nodes, functions and models (per-capability
    models are honoured);
  - the **simulated caller**: the platform's caller instructions, then the case's `persona`, then its
    `prompt`, played by `simulator_model`. An empty `simulator_model` falls back to `gpt-6-luna`
    (code), so set it on every case.
- The opening follows the version's speak-first setting, as in a live call (code): `2` says the fixed
  opening message (variables filled), `1` has the agent's model generate the greeting, and `0` has the
  caller pick up with a fixed "Hello?" before the agent speaks. The caller's script therefore starts by
  answering the agent's greeting; never script the caller's first line as the pickup.
- When the call ends, Node runs **post-call extraction and grading in one LLM call** on a fixed grader
  model, `gpt-6-luna` (not the version's post-call model): the version's post-call fields plus the
  verdict, judged against `success_criteria` (F7, F10, F15).
- Every result row contains:
  - `status` (`pending`, `running`, `done`) and `epoch`;
  - `analysis_status` (`pass`, `fail` or `invalid`), `is_pass`, `rating` (0–10) and `summary`: the
    grader's own answer, except that an `expected_post_call` mismatch turns its pass into a `fail` (the
    summary then starts with "Post-call values did not match" and the rating stays the grader's);
  - `manual_status` (`pass`, `fail` or empty), `manual_note` and `manual_at`: set when a person marked the
    result by hand;
  - `is_performed_like_user`: the grader's view of whether the caller followed its `prompt`;
  - `transcript`: each turn, with the function calls the agent made on that turn (name, arguments,
    result, `is_mock`);
  - `functions_called`: every function with its `stage`: `pre_call` and `in_call` ones with whether each
    ran, failed or was mocked, and the version's post-call functions as `post_call`, marked not run;
  - `ended_by`, `total_turns`, `duration_seconds` (estimated from the words spoken);
  - `post_call`: each extracted field with a value and the extractor's comment, plus `expected` and
    `matched` for the fields the case sets in `expected_post_call`;
  - `credits` (customer cost) and, with the logs permission, `logfile_url`.
- Results are tied to the version's latest commit when the run started. The dashboard marks a suite out
  of date once the version has newer commits.
- A **hand mark** (the Pass/Fail switch on the dashboard's run page, `ck qa verdict`, MCP
  `set_qa_result_verdict`) overrides the grader for one case of one finished run. It covers every epoch of
  that case in that run, needs a written reason, and is what accuracy, certification and reports count.
  The grader's answer stays in `analysis_status`, and a reset brings it back. Each run in `get_qa_suites` /
  `ck qa runs --json` lists its marks in `manual` (`status`, `by`, `at`, `note` per test case id).
- A **human run** (`ck qa human`, MCP `record_qa_human_run`) stores one verdict per human case: pass or
  fail, a note, and optionally the `call_sid` of the test call, whose transcript then shows with the result.

## 1.2 Verified behaviour you must design around

| # | Fact | What it means for you |
|---|---|---|
| F1 | No audio (runs). No STT, TTS, VAD, noise, accents, interruption timing (how fast the agent stops), silence timers, voicemail or DTMF. | Never write an AI test that depends on them. Write them as **human cases** (`test_type: human`), including every Technical case for STT accuracy, TTS accuracy and gender detection. You can emulate the *text effects* of speech in AI cases ([5.5](plan-the-suite.md#55-derive-tests-from-features-phase-d), speech realism). |
| F2 | In-call function mocks work (runs): the mock is returned verbatim to the agent. A string response is returned as `{"status":"success","message":<string>}`; an object is returned as-is (code). | Mock every in-call function, in every test. |
| F3 | A mock is **static** (runs): one fixed response per function, whatever arguments the agent sends. | You cannot script "first call empty, second call has slots" in one test. Split sequences into separate tests, and never write criteria that expect the mock to change with arguments. |
| F4 | Every agent function is **mocked unless its `test_functions` entry has `mock: false`** (code). With no entry the agent gets `{"status":"ok","result":"Mock result for <name>"}`; with an entry whose response is empty it gets `{"status":"success","message":""}`. `end_call`, transfers, hold, language switch and `use_knowledge_base` return their own fixed status. | Both defaults are fake successes with no data, so the agent invents. Give every in-call function a real-shaped response. Cases from `ck qa generate` list every function with an empty response: fill them. |
| F5 | **`mock: false` runs the real function** with the arguments the agent sends; if it throws, the agent receives `{"status":"error","message":<error>}`. **WhatsApp functions are always mocked**, default `{"status":"success","message":"Template sent successfully"}`. Pre-call functions are mocked by default too: their real code is skipped, an object mock is merged into the call metadata for advanced pre-calls (update call data), a simple pre-call's mock is appended to the system prompt, and an empty mock adds nothing. An advanced pre-call that runs for real and fails aborts the call (`call_setup_failed`). (Code.) | Use `mock: false` only when the user asks, after asking which functions; it has real side effects (writes, SMS, CRM updates). Otherwise mock everything and put pre-call outputs in `test_variables` (or an object mock). |
| F6 | `on_connected` functions run when the call connects, mocked unless `mock: false`, and appear as the first agent turn of the transcript with their function calls (code). | Assert them from that first turn; mock them like in-call functions. |
| F7 | Post-call extraction runs on every connected call and its values are returned in `post_call` (runs). It is skipped when the call did not connect. Custom post-call functions do not run; `functions_called` lists them as not run (code). | Every post-call field can and must be asserted with an expected value: set fixed ones in `expected_post_call`, so a mismatch fails the case by itself. Post-call functions are not tested by QA Suites; put them on a human case or check them on a test call. |
| F8 | The platform tells the simulated caller to say goodbye and hang up once its goal is done or it would realistically leave (`ended_by: user_hangup`) (code). Earlier runs showed agents that never called `end_call` and graders that did not notice (runs). | Unless a test is about the caller leaving, the caller script must NOT hang up first, so the agent's own closing and `end_call` get tested. Criteria must check the close explicitly. |
| F9 | A result is `analysis_status: invalid` (and `is_pass: false`) when the grader failed (summary "Failed to run LLM analysis on simulation results."), the call did not connect ("The simulated call did not connect."), no result came back in time ("No result came back from the simulation."; 15 minutes pending or 2 hours running), the run could not start ("Could not start the simulation."), the simulation stopped on an error (`agent_error`, `simulator_error`, `simulator_no_reply`, `call_setup_failed`, `cancelled`; not graded), the grader judged that the caller went off its script (`is_performed_like_user` false), or the caller hung up (`user_hangup`) when its `prompt` did not tell it to. The summary of these last ones starts with the reason, then the grader's view (code). | An invalid result says nothing about the bot. Classify it INVALID, not FAIL, and re-run those cases with `--cases`. |
| F10 | The grader passes whatever the criteria do not forbid (runs). A real run passed a bot that "confirmed" a booking with no booking function, re-asked for known details and never ended the call. The grader returns an explicit verdict, `pass`, `fail` or `invalid` (the test did not run as scripted), and the status comes from it; the 0–10 `rating` is shown alongside (7–9 means "met every criterion with small slips"), and decides only when the grader gives no verdict (code). | Criteria must be exhaustive, evidence-based, and include the universal FAIL lines (section [6.3](write-tests.md#63-success_criteria-the-graders-checklist)). Anything you leave as a vague expectation can slip and still pass. |
| F11 | The simulated caller can drift (runs): one took the agent's own name, yet `is_performed_like_user` came back true. That flag is judged against the case's `prompt` only (code). | Caller scripts must pin identity and behaviour tightly. Read transcripts for drift yourself; do not trust `is_performed_like_user` alone. |
| F12 | Behaviour varies between epochs (runs): 1 of 5 identical runs invented a wait estimate and a "priority booking". | Tier epochs catch this, but every epoch costs credits, so the user chooses the epoch mode (section [5.3](plan-the-suite.md#53-epoch-mode-always-ask-before-running)). |
| F13 | The grader judges one transcript at a time (code). | Never write criteria that count across epochs, compare runs, or ask the grader to "document" or "investigate". Criteria are pass/fail checks, not research questions. |
| F14 | Results arrive one by one (code). A run's `status` goes `queued` → `running` → `done`; each result row has its own `status`. | A run is complete only when its status is `done` (`ck qa runs`). Partial results are not a verdict. |
| F15 | The grader sees `success_criteria`, the case's `prompt`, the agent's instructions (its prompt with `{{variables}}` unfilled), how the call ended, and the transcript with each turn's function calls, arguments and results (code). It judges by the criteria only; the instructions tell it where a fact the agent said came from. It does not see `persona`, `test_variables`, `functions_called` or `post_call`. | Write expected values into the criteria ("pin code 560034", not "the pin code from the call data"). Check `post_call` and pre-call results yourself when reading results. |
| F16 | Calls end on their own (code): `agent_end_call`, `agent_transfer_call`, `agent_warm_transfer` (the agent called it and says one closing line), `end_call_msg_match` (an agent line contained an `end_call_msg` phrase), `user_hangup`, `max_turns` (20 caller turns), `loop_detected` (both sides repeated themselves on two exchanges in a row), `call_setup_failed`, `simulator_error`, `simulator_no_reply` (the caller gave an empty line twice in a row), `agent_error`, `cancelled`. `time_limit` is not applied. | Read `ended_by` with every result. `max_turns` or `loop_detected` on a test that should close means the bot never closed. Time limits go to human cases. |
| F17 | The knowledge base is not searched (code): `use_knowledge_base` returns `{"status":"knowledge_base_result","answer":"Relevant information from the knowledge base."}`. A `test_functions` entry named `use_knowledge_base` replaces that placeholder. | AI cases can test that the agent uses a KB answer (mock `use_knowledge_base` with it), never that retrieval finds it. Real KB grounding goes to human cases. |

## 1.3 Not yet verified: use the safe default until a probe confirms

| Unknown | Safe default until probed |
|---|---|
| Which capability or node was active per turn? Results do not name it; capability switches show as `switch_capability` function calls (code). | Infer from behaviour, `switch_capability` calls and which scoped functions are called. Design tests so the active capability is provable from the transcript. |
| Do `switchableAgents` / `switchableLanguages` hand-offs happen? `change_agent` runs its real code; `change_conversation_language` returns "Language switched." without changing anything (code). | Test that the hand-off message and condition are honoured in text; treat the actual hand-off as a human case. |
| Inbound bots: the simulator builds every system prompt as an outbound call (code). The effect on inbound-only prompt behaviour is unknown. | Test inbound-specific openings (`speakfirst_inbound`) as human cases. |
| Do Cal.com and other predefined booking functions run for real with `mock: false`? | Keep them mocked; put real booking on a human case. |

If you run a probe and learn the answer, state it in your run report so the team can update this table.
