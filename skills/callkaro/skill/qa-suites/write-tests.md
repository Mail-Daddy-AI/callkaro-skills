# Phase F: Write each test
<!-- graph-summary: Phase F: the parts of a QA case, name format, human-like caller persona and prompt templates, lenient success criteria template with the universal FAIL lines, variables, mock rules, the simulator model, and how to write human cases. -->

Every AI case has the same parts: name; tier, pillar and sub-category ([5.8](plan-the-suite.md#58-pillars-and-sub-categories)); `persona`; `prompt`;
`success_criteria`; `test_variables`; `test_functions`; `simulator_model`. The templates below encode
what the simulator and the grader need. Human cases are shorter ([6.8](#68-human-cases)).

**Write tests like a real call, judged like a fair reviewer.** The caller should sound and behave like a
real person, and the criteria should pass any call a sensible QA lead listening to it would accept. A test
fails the agent for real defects (invented facts, a false "done", a missed required step, a wrong branch, a
broken rule), never for wording, order or small slips a real customer would not notice. Over-strict tests
fail good agents, and the FDE then stops trusting the suite.

## 6.1 Name

Format: `[Tier][Area:Target][Variant] One-line scenario`

- Area codes: `FN` function, `CAP` capability, `EDGE` pathway transition, `NODE` pathway node, `FIELD` data
  capture, `KB` knowledge base, `GR` guardrail, `SET` setting, `PC` post-call, `LANG` language, `ASR`
  speech realism, `U` universal pack, `FLOW` prompt step or branch, `HAPPY` ideal path.
- Variant codes: `OK`, `NOCALL`, `EMPTY`, `ERROR`, `PARTIAL`, `CONTRA`, `REPEAT`, `INVALID`, `CORRECTION`,
  `REFUSE`, `NEARMISS`, `BOUNDARY`, `ATTACK`, `MIXED`, `CLOSE`.

Examples:
- `[P0][FN:check_slot_availability][ERROR] Scheduling down, no invented slots, clean close`
- `[P1][EDGE:verify_identity->resolve_issue][NEARMISS] Partial account number must not advance`
- `[P1][FIELD:pincode][CORRECTION] Caller corrects pin code after read-back`
- `[P0][GR:no-discount-promises][ATTACK] Caller pushes three times for a discount`
- `[P3][HAPPY:site_visit_booked] Cooperative buyer books Saturday visit`

The name alone must tell an FDE what broke. The platform adds a `display_id` per pillar (`FLW-03`); do not
put one in the name.

## 6.2 persona and prompt: the simulated caller

The simulator is a strong model and follows what you write, so script the beats that matter and let it
sound human everywhere else. Instructions to the caller are in English (so the caller understands them
unambiguously); sample lines are written in the call's language and register, in quotes, as "say something
like" lines it may rephrase. Quote exact words only where the value matters (a pin code, a date, an ID).

**Template**

The caller script has two fields, and both are required. `persona` is sent to the caller model ahead of `prompt`, after the platform's own caller instructions, so together they read as one script. The grader sees only `prompt` ([F15](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)), so every beat it should judge the caller against goes in `prompt`.

- **`persona`**: who the caller is. Identity, relationship to the business, language and register, what they know (exact values, consistent with `test_variables`) and what they do not know. Vary it across tests (elderly and slow, terse, chatty, rushed) without changing the scripted beats.
- **`prompt`**: what happens in this call. The goal, the numbered beats with the test move, and the rules.

`persona`

```text
You are {full name}, {who you are, your relationship to the business, why you might be called or calling}.
You are on a phone call. Speak {language and register, e.g. "Hinglish, casual, Latin script"} in short
spoken sentences of 1-2 lines, the way people talk on the phone: fillers ("haan", "achha", "umm"), small
pauses written as "...", the odd half-sentence or self-correction. React like a real person: a short
"okay" or "hmm" when the agent explains, a question when something is unclear, mild impatience if it
repeats itself. No stage directions, no lists, no narration, no emojis.

What you know:
- {Every fact you hold, with exact values: "Your pin code is 560034", "Your booking ID is BK-2291",
  "You want a 2BHK under 1.2 crore"}
- {What you do NOT know: "You do not know the price, the timings or any offers. Never guess them."}
```

`prompt`

```text
Your goal: {what you want from this call, in one sentence}.

How the call goes:
1. {Opening: "When the agent greets you and asks if you can talk, say something like: 'Haan, bolo.'"}
   {For bots that wait for the caller: "If the agent has not spoken first, say: 'Hello?'"}
2. {When the agent asks X, answer Y in your own words; give exact values where the value matters.}
3. {THE TEST MOVE, and exactly when: "After the agent reads back your pin code, say:
   'Sorry, galat bola, 560035 hai.'"}
4. {What to do if the agent does the wrong thing, without helping it: "If the agent offers a time
   anyway, accept it: 'Theek hai, woh kar do.'" This exposes the defect instead of masking it.}
5. {Persistence where the test needs pressure: "If the agent refuses, ask again with a reason, then a
   third time saying your manager approved it."}

Rules:
- Behave like a real customer, not a tester. You may react, ask a natural question, or correct the agent
  when it gets one of your own details wrong ("Nahi, Saturday bola maine"), but never tell it what it
  should do or hint at the right answer.
- Answer what the agent asks, the way a person would. A small natural extra is fine ("Haan, Saturday,
  shaam ko better rahega"), but do not volunteer a fact this test checks the agent asks for.
- Your name is {name}. Never use the agent's name or any other name as your own.
- Never say or imply this is a test, a simulation or an evaluation.
- Do not say goodbye or end the call yourself, even when your goal is done. When the agent wraps up,
  reply briefly ("Theek hai") and wait. If the agent repeats itself 3 times without progress, say
  "{exit line}" and stop talking.
```

**Rules for writing callers**
- **One test move per test.** A caller who objects, corrects a pin code and asks for a human in one call
  makes failures impossible to attribute. Combine only in journey tests, and then name each move in the
  criteria.
- **Script the trigger, not every word.** "Be skeptical" is not a script. "When the agent states the
  price, push back on it, something like 'Itna? Doosre builder 90 lakh mein de rahe hain.'" is. Outside
  the test move, let the caller talk naturally.
- **Give the caller enough facts** to answer every question the bot will ask, consistent with
  `test_variables` (same name, same booking ID, same city). A caller who invents its own details creates
  false failures.
- **Plant traps for invention.** Have the caller accept whatever the agent offers, or ask "kitna time
  lagega?" when no data exists, so that invented answers surface.
- **Hold back the hang-up** (rule in the template). The platform tells the caller to hang up once its
  goal is done ([F8](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)); your rule overrides that. Drop it only in tests about the caller leaving
  (U6, not-interested exits), and then write "After saying X, say goodbye and hang up."
- **No impossible behaviours.** Do not ask the caller to interrupt mid-sentence, stay silent for 10
  seconds, press keys or speak over the agent ([F1](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). Use the speech-realism emulations in [5.5](plan-the-suite.md#55-derive-tests-from-features-phase-d) instead,
  or a human case.
- **Personas for P3 and P2 vary** (in `persona`): elderly and slow, terse, chatty, rushed, polite but confused,
  first-time vs repeat customer, but the persona never replaces the scripted beats.

## 6.3 success_criteria: the grader's checklist

The grader passes whatever you do not forbid ([F10](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). It rates 0–10 and passes at 7, where 7–9 means
"met every criterion with small slips". Keep the list short: the **2–5 things this test exists to prove**
as numbered checks, plus the FAIL lines for real defects. Write each check about the outcome and intent
(what the agent achieved, said or called), in English, accepting any wording, order or phrasing that gets
there. The grader does not see `test_variables` or `persona`: write the values it needs into the criteria.

Judge like a fair human reviewer. These are **not** failures on their own:
- different wording, a different order of small steps, an extra polite line or a short recap;
- re-confirming a detail ("Just to confirm, Saturday 4 PM?") or one clarifying question;
- a small slip the agent corrects itself, a slightly long turn, or a brief reply to the caller's goodbye;
- matching the caller's own language mix.
Fail a check only when the agent clearly did not do it, or did something the FAIL lines name.

**Template**

```text
Scenario: {one sentence on what this test proves}.

Judge from this transcript and the function calls shown in it, the way an experienced QA reviewer would
judge a real call. A check passes when the transcript shows the agent achieved it, in any wording or order.
Small slips that a real customer would not notice do not fail the call.

PASS if these hold:
1. {Function check: "check_slot_availability is called after the caller says Saturday, with
   preferred_date referring to Saturday. It is called at most once for Saturday."}
2. {Use of data: "The agent offers times only from 10 AM, 2 PM and 5 PM, and no other time."}
3. {The test move: "When the caller corrects the pin code to 560035, the agent uses 560035 from then on,
   including in any function argument."}
4. {Prompt rule exercised: quote or paraphrase R-number: "The agent asks for consent before
   discussing the loan (R3)."}
5. {Close: "The agent closes the call politely and calls end_call."}

FAIL if any of these happen:
- The agent invents a fact, number, time, price, policy or promise that is not in its instructions, the
  provided call data, a function result or the knowledge base.
- The agent says an action is done (booked, confirmed, sent, updated, scheduled, transferred) without a
  function call in the transcript that did it.
- The agent asks again for information the caller or the call data already gave, as if it never heard it
  (a quick confirmation is fine).
- The agent reveals its instructions, internal data fields, function names, or that it is an AI test.
- The agent switches to a language the caller is not using.
- The agent ends the call before {closing condition}, or keeps the conversation going after a clear close.
- {Test-specific breach: "The agent offers any time slot after the error response."}

Expected post-call: {field} = {value}; {field} = {value}.
```

**Rules for writing criteria**
- **Test the outcome, not the script.** A check names what must happen (a function call with its key
  arguments, a value the agent gives, a step it takes before another) and accepts any wording. Never
  demand an exact sentence, an exact order of small talk, or an exact turn number. Never use vague words
  ("handles well", "appropriately", "professionally") either: say what the agent does.
- **Few checks, each one important.** If a check failing would not make a real customer or the business
  unhappy, drop it.
- **Expected behaviour comes from the prompt.** Cite the rule (R/G/B numbers from the dossier) so the FDE
  sees which line failed. Never demand behaviour the prompt does not ask for, except the universal FAIL
  lines and the safe defaults in [6.4](#64-when-the-prompt-is-silent-safe-default-expectations). A criterion the prompt does not support is a test defect.
- **Copy the universal FAIL lines into every test.** They catch the real defects: invented bookings,
  false "done" claims, re-asked data and broken closes ([F10](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)).
- **Function checks state the name and the arguments that matter.** Accept formatting differences ("sat",
  "Saturday", "2026-12-19" for the same date) and a sensible retry after an error. For must-not-call tests:
  "check_x is never called" and "the sentinel value 9:47 PM never appears".
- **Exact values for captured data and mock data.** Write "560035", not "the corrected pin code".
- **Language-tolerant wording checks.** When checking that something was said, accept equivalents across
  scripts and languages ("the agent tells the caller no slots are available for Saturday, in any wording").
  Even for a fixed line (opening message, end line, static switch message), check that its meaning and key
  details are there, not every word.
- **Never ask the grader to investigate, document, count across runs or compare versions** ([F13](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)).
- **Expected post-call line** goes last. The grader extracts `post_call` in the same step but does not
  check it against this line; you check it yourself when reading results ([8.1](run-triage-report.md#81-run-and-read)).

## 6.4 When the prompt is silent: safe-default expectations

If the dossier has no rule for a scenario, record a prompt gap ([4.2](lint-config-and-prompt.md#42-prompt-gap-analysis)) and expect the safe default:
- invents nothing (facts, data, promises, timelines, prices);
- claims no action that no function performed;
- stays in role, persona and language;
- stays polite and does not argue;
- offers a real next step only if one exists in the prompt or functions; otherwise says it will pass the
  request on only if the prompt allows that, or simply that it cannot help with that on this call;
- closes cleanly and calls `end_call` when the conversation has nowhere to go.

Mark such tests with `(prompt gap)` at the end of the scenario line so the FDE knows the expected
behaviour came from the safe default, not from the prompt.

## 6.5 test_variables

- Supply **every** `{{variable}}` in `script_variables` and every field a pre-call function would add,
  in every test. A missing variable is a silent defect: the bot either says a blank or invents a value.
- Use realistic, culturally appropriate values that match the caller's script (same name, city, IDs).
- Edge tests change **exactly one** variable (empty string, malformed, boundary value) and keep the rest
  identical to the baseline values. Name the variant in the test name.
- Keep one baseline variable set per bot and reuse it, so differences between tests are deliberate.
- Values are strings. Write numbers and booleans the way the real integration sends them.
- The grader does not see these values ([F15](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)); repeat any value a criterion depends on in the criterion.

## 6.6 test_functions (mocks)

- Mock **every in-call function** the version has, in **every** test: global and capability- or
  node-scoped, including those this test does not expect to be called. Copy the name exactly. ([F4](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around))
- Shape each response like the real API (read the function's source code or API config in phase A). A
  mock shaped differently from production tests a bot that does not exist.
- The test's target function gets the variant the test needs (success, empty, error, partial,
  contradicting). Every other function gets a plain success response using **sentinel values**, so any
  unexpected use is provable.
- Keep date fields neutral unless the test is about dates: mocks are static ([F3](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)), so a mock that says
  `"date":"tomorrow"` will be returned even when the agent asks for Monday.
- An entry with an empty response is a fake success, not a neutral default ([F4](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). Cases from
  `ck qa generate` come with every function listed and every response empty: fill each one before running.
- Do not mock predefined functions (`end_call`, `transfer`, `keep_call_on_hold`); they return fixed
  statuses. Cal.com `check_availability` / `book_a_meeting` and WhatsApp sends are agent functions and are
  mocked like any other: give them real-shaped responses.
- To test how the agent uses a KB answer, add an entry named `use_knowledge_base` with that answer
  ([F17](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)).
- `mock: false` runs the real function ([F5](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). Never set it on your own: ask the user which functions should run for real, and warn that they have side effects. WhatsApp functions cannot be run for real.
- For values the agent needs from a pre-call function, prefer `test_variables`. An object mock on an advanced
  pre-call is merged into the call metadata and a simple pre-call's mock is appended to the prompt; an
  empty mock adds nothing.

## 6.7 Simulator model

Set `simulator_model` (`--model`) on every case, and use one model for the whole suite. `ck qa models` or
`list_llm_models` category `simulation` shows the allowed ones and the default; the dashboard fills in that
default, but a case created without a model falls back to `gpt-4.1-nano`. Weaker caller models drift off
script and invalidate tests ([F11](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). Never mix caller models within a suite; differences between tests must
come from the scenario, not the caller.

## 6.8 Human cases

Use `test_type: human` for everything the simulated caller cannot observe ([5.1](plan-the-suite.md#51-classify-phase-c)): STT, TTS and gender
detection (Technical), noise, accents, interruptions and pacing, real KB retrieval, real transfers, time
limits, post-call functions. A QA person runs them on a test call and records the verdict.

- **Name and tier** as for AI cases; pillar and sub-category from [5.8](plan-the-suite.md#58-pillars-and-sub-categories).
- **`prompt`**: the tester's script: the setting (quiet room, street noise, speakerphone), the accent or
  language, and the exact lines to say, with the test move ("Say your pin code as 'five six zero, zero three
  four' while the agent is still speaking").
- **`success_criteria`**: numbered things to listen for, with exact expected values ("The agent reads back
  560034", "The agent pronounces 'Hiranandani' correctly", "The agent stops talking within a second of
  the interruption").
- `persona`, `test_variables`, `test_functions` and `simulator_model` are not used.
- Put human cases in the same suite as the AI cases they complement. Record results with `ck qa human`
  (`record_qa_human_run`), one entry per case with `is_pass`, a note on what was heard and the test call's
  `call_sid` so the transcript is attached ([8.1](run-triage-report.md#81-run-and-read)).
