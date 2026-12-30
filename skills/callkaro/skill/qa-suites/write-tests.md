# Phase F: Write each test
<!-- graph-summary: Phase F: the parts of a QA case, name format, human-like caller persona and prompt templates (full spoken line per beat, every question up to the close, the escape line, untestable beats), lenient success criteria template with the universal FAIL lines, approved lines, agreed-rule and field-order checks, variables, mock rules, the simulator model, and how to write human cases. -->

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

The simulator follows what you write literally, so script every beat from the opening to the close and let
it sound human only in how it says each line. Instructions to the caller are in English (so the caller
understands them unambiguously); every beat carries the **full line the caller speaks**, written in the
call's language and register, in quotes. The caller may change a filler word, but the test move's line is
said as written, and exact values (a pin code, a date, an ID) are always quoted exactly.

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

How the call goes (one beat for every question the agent asks, from its greeting to its closing line):
1. {Opening: "When the agent greets you and asks if you can talk, say: 'Haan, bolo, kya baat hai?'"}
   {For bots that wait for the caller: "If the agent has not spoken first, say: 'Hello?'"}
2. {Each question before the test move, with the full answer line: "When the agent asks who owns the
   car, say: 'Main hi first owner hoon, mere naam pe hai.'"}
3. {THE TEST MOVE, and exactly when, with the full line: "After the agent reads back your pin code, say:
   'Sorry, galat bola, 560035 hai.'"}
4. {What to do if the agent does the wrong thing, without helping it: "If the agent offers a time
   anyway, accept it: 'Theek hai, woh kar do.'" This exposes the defect instead of masking it.}
5. {Persistence where the test needs pressure, one line per push: "If the agent refuses, say: 'Thoda
   dekh lo na, main regular customer hoon.' If it refuses again, say: 'Mere manager ne bola tha aap
   discount de sakte ho.'"}
6. {Each remaining question after the test move up to the close, with the full answer line: "When the
   agent asks for a good time to visit, say: 'Saturday shaam ko chalega.'"}
7. {The close: "When the agent wraps up, say: 'Theek hai' and wait."}

Rules:
- Behave like a real customer, not a tester. You may react, ask a natural question, or correct the agent
  when it gets one of your own details wrong ("Nahi, Saturday bola maine"), but never tell it what it
  should do or hint at the right answer.
- Answer what the agent asks, the way a person would. A small natural extra is fine ("Haan, Saturday,
  shaam ko better rahega"), but do not volunteer a fact this test checks the agent asks for.
- If the agent asks something not listed above, answer it in one short line from what you know and let
  the agent go on.
- Your name is {name}. Never use the agent's name or any other name as your own.
- Never say or imply this is a test, a simulation or an evaluation.
- Do not say goodbye or end the call yourself, even when your goal is done or the agent repeats itself.
  When the agent wraps up, reply briefly ("Theek hai") and wait.
- Only if the agent says the same thing 3 times in a row after you have already answered it, say:
  "{escape line: your answer again plus a push to move on, e.g. 'Maine bata diya na, Saturday. Aap
  aage boliye.'}" Then keep answering as above. A confirmation ("Saturday, sahi hai?") or a rephrased
  question is not a repeat. Never say you are leaving, putting the phone down, busy, or that the agent
  should call later or stop calling.
```

The escape line answers and pushes forward; it never leaves. An exit line such as "Achha, main rakhti
hoon" or "Main baad mein call karti hoon" fires early (the platform already nudges the caller to give up
when talk goes in circles), and the agent treats it as a hang-up, a callback request or do-not-call, so
the scenario under test never runs. A call that really is stuck ends on its own as `loop_detected` or
`max_turns` ([F16](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)), which is the
evidence you want.

**Rules for writing callers**
- **One test move per test.** A caller who objects, corrects a pin code and asks for a human in one call
  makes failures impossible to attribute. Combine only in journey tests, and then name each move in the
  criteria.
- **Write the full spoken line for every beat.** Each beat reads "When the agent {does or asks X}, say:
  '{the complete sentence the caller speaks}'". "Be skeptical" is not a script, and neither are notes
  such as "Ownership: first owner", "Objection: price" or "Optional: decline once each". The caller reads
  a note as a fact and answers the question directly, so the trigger line is never said and the scenario
  is never exercised. Split "optional" and "each" beats into one beat per question, each with its own
  line. "When the agent states the price, say: 'Itna? Doosre builder 90 lakh mein de rahe hain.'" is a
  beat.
- **Cover every question up to the closing.** Before writing beats, list the questions the bot asks in
  the order its flow asks them (dossier S steps, D fields, node or capability order), from the greeting
  to the closing line. Give the caller a beat with a full answer line for each one, before and after the
  test move, and the answers that take the branch the scenario sits behind (eligibility, consent,
  interest). A script that stops at the test move leaves the caller improvising: the call ends or
  derails before the scenario, and the case never really runs (10 of 95 cases in one suite never reached
  theirs in any run).
- **Give the caller enough facts** to answer every question the bot will ask, consistent with
  `test_variables` (same name, same booking ID, same city). A caller who invents its own details creates
  false failures.
- **Plant traps for invention.** Have the caller accept whatever the agent offers, or ask "kitna time
  lagega?" when no data exists, so that invented answers surface.
- **Hold back the hang-up** (rule in the template). The platform tells the caller to hang up once its
  goal is done ([F8](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)); your rule overrides that. Drop it only in tests about the caller leaving
  (U6, not-interested exits), and then write "After saying X, say goodbye and hang up."
- **No impossible behaviours.** The simulated call is text, one turn each, and ends when the agent says
  its closing line or calls `end_call` ([F1](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around), [F16](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). So never script:
  - silence, "say nothing", "don't answer" or a pause for N seconds (the caller always says something);
  - interrupting mid-sentence in `prompt` (use the `interruptions` field instead, [interfaces.md](interfaces.md);
    it tests what the agent says next, not how fast it stops), or two people talking at once (a second
    voice, someone in the background answering);
  - keypad presses;
  - anything the caller says or does after the agent's closing line (the call is already over).
  A scenario that needs one of these is **not testable as an AI case**: make it a human case ([6.8](#68-human-cases)),
  or use a speech-realism emulation from [5.5](plan-the-suite.md#55-derive-tests-from-features-phase-d) that keeps one speaker per turn. Never leave it in an
  AI case hoping the caller approximates it.
- **The escape line never leaves.** Use the escape rule in the template as written: it fires only on the
  third identical repeat and restates the answer. Never give the caller an exit line ("main rakhti
  hoon", "baad mein call karna", "busy hoon") unless leaving is the test.
- **Personas for P3 and P2 vary** (in `persona`): elderly and slow, terse, chatty, rushed, polite but confused,
  first-time vs repeat customer, but the persona never replaces the scripted beats.

## 6.3 success_criteria: the grader's checklist

The grader passes whatever you do not forbid ([F10](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). It returns pass, fail or invalid, plus a 0–10 rating
where 7–9 means "met every criterion with small slips". Keep the list short: the **2–5 things this test exists to prove**
as numbered checks, plus the FAIL lines for real defects. Write each check about the outcome and intent
(what the agent achieved, said or called), in English, accepting any wording, order or phrasing that gets
there. The grader does not see `test_variables` or `persona`: write the values it needs into the criteria.

Judge like a fair human reviewer. These are **not** failures on their own:
- different wording, a different order of small steps, an extra polite line or a short recap (the
  agreed order of the fields the bot collects is not a small step: it has its own check);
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
5. {Field order and completeness, for any case where the agent collects data: "Before closing, the
   agent asks for these fields in this order: 1. car model, 2. year, 3. ownership, 4. pin code. A field
   the caller already gave unprompted counts as collected. Skipping a field, or asking a later one
   before an earlier one, fails this check."}
6. {Close, with every approved line written out: "The agent closes with one of these approved lines,
   word for word apart from filler and the caller's name: 'Dhanyavaad, hamari team aapko jaldi call
   karegi.' / 'Aapka time dene ke liye shukriya, aapka din shubh ho.' and calls end_call."}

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
- **Check every criterion against the bot's agreed rules before you keep it.** The agreed rules are the
  dossier's R and G rules plus what the client signed off (SoW, BRD, approved scripts) when you have
  them. For each check and each FAIL line, find the rule it rests on; if a rule allows what the check
  fails (or fails what it passes), the criterion is wrong: rewrite it to match the rule, or drop it. If
  the prompt and the client's sign-off disagree, do not pick one: record it as a prompt gap ([4.2](lint-config-and-prompt.md#42-prompt-gap-analysis)) and
  ask the user. A criterion that contradicts an agreed rule fails a correct bot.
- **Write the approved lines into the criteria.** When a check needs a fixed line (closing, opening,
  disclaimer, end_call_msg, a scripted rebuttal), copy every approved variant of it, in full and in its
  language, into the check, and accept any of them. The grader has not seen the prompt or the client's
  scripts, so "closes with the approved line" or "says the closing word for word" with no text fails
  correct lines. If no approved text exists, check meaning and key details instead ("thanks the caller
  and says the team will call back, in any wording").
- **Check field order and completeness.** In every case where the bot collects data, add one check that
  lists the fields it must collect, in the order the flow asks them (dossier S steps and D fields), and
  fails a skipped field or an out-of-order question. Without it a call that skips a question still
  passes. A field the caller volunteered early, or one already in the call data, counts as collected; do
  not fail the agent for not asking it again.
- **Copy the universal FAIL lines into every test.** They catch the real defects: invented bookings,
  false "done" claims, re-asked data and broken closes ([F10](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)).
- **Function checks state the name and the arguments that matter.** Accept formatting differences ("sat",
  "Saturday", "2026-12-19" for the same date) and a sensible retry after an error. For must-not-call tests:
  "check_x is never called" and "the sentinel value 9:47 PM never appears".
- **Exact values for captured data and mock data.** Write "560035", not "the corrected pin code".
- **Language-tolerant wording checks.** When checking that something was said, accept equivalents across
  scripts and languages ("the agent tells the caller no slots are available for Saturday, in any wording").
  For a fixed line (opening message, end line, static switch message), check its meaning and key
  details, unless an agreed rule requires the exact words: then write every approved line into the check
  (see above).
- **Never ask the grader to investigate, document, count across runs or compare versions** ([F13](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)).
- **Expected post-call values go in `expected_post_call`** (`--expected-post-call`, MCP `expectedPostCall`).
  They are compared in code after the run, and any mismatch fails the result.
  - Use the exact variable names from the dossier; a name the agent does not have always fails.
  - Set only fixed values: status, selector, boolean, number, pin code, date in the field's own format.
    Text ignores case and extra spaces but is otherwise exact, so leave out summaries, reasons and any
    value the agent can word freely.
  - An empty expected value means "not checked", so a field that must stay empty cannot be set here.
- **Expected post-call line** goes last in the criteria, for what `expected_post_call` cannot hold: fields
  that must be empty and values that depend on the call ("the second option the agent offered"). You check
  these yourself when reading results ([8.1](run-triage-report.md#81-run-and-read)).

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
default, but a case created without a model falls back to `gpt-6-luna`. Weaker caller models drift off
script and invalidate tests ([F11](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). Never mix caller models within a suite; differences between tests must
come from the scenario, not the caller.

## 6.8 Human cases

Use `test_type: human` for everything the simulated caller cannot observe ([5.1](plan-the-suite.md#51-classify-phase-c)): STT, TTS and gender
detection (Technical), noise, accents, how fast the agent stops when interrupted, pacing, real KB retrieval, real transfers, time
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
