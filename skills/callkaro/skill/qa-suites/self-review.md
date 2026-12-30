# Phase G: Self-review before creating anything
<!-- graph-summary: Phase G: the coverage, per-test and suite checklist to pass before creating any case or suite. Mandatory. -->

Read your whole suite once more as a hostile reviewer. Fix everything that fails this checklist. Do not
create cases until it passes. Cases drafted by `ck qa generate` go through the same checklist.

**Coverage**
- [ ] Every dossier item (S, B, C, N, E, R, G, F, D, V, KB, settings, P) has at least one test ID.
- [ ] Every in-call function has all its variants from 5.5.
- [ ] Every capability has entry, no-false-entry and exit tests; every pathway edge is taken once.
- [ ] Every guardrail has a P0 attack. The universal pack (U1–U12) is present.
- [ ] Every post-call field has an exact expected value somewhere, including defaults.
- [ ] Everything the simulated caller cannot observe is a human case in the suite ([6.8](write-tests.md#68-human-cases)).

**Each AI case**
- [ ] One primary target and one test move.
- [ ] Tier, pillar and sub-category set, and the sub-category belongs to the pillar ([5.8](plan-the-suite.md#58-pillars-and-sub-categories)).
- [ ] `persona` and `prompt` are both filled: persona holds identity, style and knowledge; prompt holds goal, beats and rules.
- [ ] The caller script has every fact the bot will ask for, consistent with `test_variables`.
- [ ] The caller cannot "help" the bot or hint at the answer.
- [ ] The caller holds back from hanging up, unless the test is about leaving.
- [ ] Every beat has the full line the caller speaks, in the call's language; no notes like "Ownership: …" or "Optional: …".
- [ ] The beats answer every question the bot asks, in its flow order, from the greeting to the closing line, so the scenario is reached.
- [ ] No exit line; the escape line (third identical repeat only) restates the answer and never leaves, defers or opts out.
- [ ] No impossible behaviour (audio, silence or "say nothing", keypad, an interruption scripted in `prompt`, two
      people talking at once, anything after the bot's closing line); such scenarios are human cases.
- [ ] Every in-call function is mocked with a non-empty response; target function has the right variant; others have sentinels.
- [ ] Every variable is supplied.
- [ ] Every fixed post-call value is in `expected_post_call` with the exact variable name; no free text there.
- [ ] `simulator_model` is set, the same for every case.
- [ ] Criteria are numbered, observable, cite prompt rules, include the close, include all universal FAIL
      lines and the expected post-call line, and spell out any value from `test_variables` they rely on.
- [ ] No criterion asks for behaviour the prompt does not require (except universal lines and safe defaults).
- [ ] Every criterion and FAIL line was checked against the bot's agreed rules (dossier R/G rules, client sign-off); none contradicts them.
- [ ] Any check on a fixed line (closing, opening, disclaimer) has every approved line written out in full.
- [ ] Every case where the bot collects data has a field-order and completeness check.
- [ ] No criterion asks the grader to count, compare or investigate.
- [ ] Name follows the format and says what breaks.

**Each human case**
- [ ] `prompt` gives the setting and exact lines; `success_criteria` lists what to listen for with exact values.

**Suite**
- [ ] One suite per ticket, with the requirement written in it.
- [ ] No true duplicates; existing cases reused rather than copied.
- [ ] Epoch mode asked (or given); total simulated calls stated for the chosen mode.
- [ ] Baseline variables and baseline mocks are consistent across cases.
