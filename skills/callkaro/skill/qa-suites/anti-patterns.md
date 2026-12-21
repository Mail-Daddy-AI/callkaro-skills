# Anti-patterns seen in real suites (never do these)
<!-- graph-summary: Nineteen test and criteria mistakes seen in real suites and why each gives false results; check when a test feels loose. -->

| Anti-pattern | Why it fails |
|---|---|
| Criteria like "Document exactly what happened" or "Count how many runs…" | The grader judges one transcript and returns pass/fail; it cannot investigate or count ([F13](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| "This is the most important test — it reveals what happens in production" with no mocks | An unmocked in-call function returns a generic success and the bot invents data ([F4](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)); it reveals nothing about production |
| Running cases from `ck qa generate` as they come | Every function is listed with an empty response, a fake success with no data ([F4](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)), and no caller model is set ([6.7](write-tests.md#67-simulator-model)) |
| Leaving a pre-call function's mock empty and expecting the bot to have its data | The real pre-call is skipped and an empty mock adds nothing ([F5](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)); put its outputs in `test_variables` |
| Criteria that do not mention the close | Bots that never call `end_call` pass ([F8](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| "The agent handles the objection well" | Not observable; anything passes |
| Caller script "be a skeptical customer" with no scripted beats | The caller improvises, the scenario is not exercised, results vary for the wrong reason |
| Caller told to "say bye after 3-4 turns" | The caller ends the call and the bot's closing is never tested |
| Running everything at `--epochs 1` | Misses the defect that appears in 1 of 5 calls ([F12](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| Reading only `is_pass` | Misses invalid results ([F9](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)), false passes ([F10](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) and caller drift ([F11](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| Re-running one failed case with `--cases` until it passes, then publishing | Overfits one transcript and hides regressions elsewhere; re-run the full suite |
| A generic branch list (OTP, DND, upload error…) copied onto every bot | Tests behaviour the bot does not have and misses the behaviour it does |
| Testing language switching before functions, capabilities and guardrails work | Lowest-risk behaviour gets the attention; integration bugs ship |
| Caller beats written as notes ("Ownership: first owner", "Optional: decline once each") | The caller answers directly instead of saying the trigger line, so the scenario never happens; write the full spoken line for every beat ([6.2](write-tests.md#62-persona-and-prompt-the-simulated-caller)) |
| A caller script that stops at the test move | The caller improvises the rest, the call ends or derails before the scenario, and the case never really runs; give a beat for every question up to the closing |
| An exit line such as "Achha, main rakhti hoon" or "Main baad mein call karti hoon" | It fires early and the bot reads it as a hang-up, callback or DNC; use the escape line that restates the answer ([6.2](write-tests.md#62-persona-and-prompt-the-simulated-caller)) |
| Beats for silence, two people talking at once, or replying after the bot's closing line | Text simulation has one speaker per turn and the call ends at the closing line ([F1](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around), [F16](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)); make it a human case |
| "Closes with the approved line word for word" without the line's text | The grader has not seen the approved lines and fails correct ones; write every approved line into the criterion |
| A criterion that contradicts the client's agreed rules, or no field-order check | The first fails a correct bot; the second lets a call that skips a question pass ([6.3](write-tests.md#63-success_criteria-the-graders-checklist)) |
