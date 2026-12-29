# Phase H: Create, run, read, gate, report
<!-- graph-summary: Phase H: create the cases and the suite (ticket), run the smoke test then the suite by tier or fixed epochs, record human cases, read results in order (validity, mechanics, post-call, verdict), re-run invalid or failed cases, triage each failure to an owner, the release gate with the dashboard certification, and the report format. -->

## 8.1 Run and read

1. **Check existing cases and suites** (`ck qa show`, `ck qa cases`, MCP `get_qa_suites`). Do not
   duplicate them: reuse a case that already covers an item by adding it to your suite, update or replace
   weak ones, and say which. `ck qa generate` returns `reused` IDs for exactly this.
2. **Create** the cases, AI and human. Record each case `_id` against its name, tier and pillar.
3. **Create the suite** with the ticket the work belongs to and the requirement it proves
   (`ck qa suite-create --name … --ticket … --requirement … --cases …`). A ticket can hold only one suite
   per agent; if it is taken, add your cases to that suite instead. Then ask the epoch mode with its cost
   estimate ([5.3](plan-the-suite.md#53-epoch-mode-always-ask-before-running)), unless the user already gave it.
4. **Run the smoke test first**: one P3 case, 1 epoch
   (`ck qa run <agentId> --suite <id> --versions <vid> --cases <p3CaseId> --epochs 1`). If it fails, stop and
   report: the bot's base flow is broken and the rest of the suite would be noise. A `--cases` run shows in
   the dashboard as "<suite> · failed only" and does not count as a full suite run.
5. **Run the suite** with the chosen mode: `--epochs tier` (default) or `--epochs <n>`. List every version
   under test in `--versions`; each gets its own run.
6. **Wait for completion**: the run's status is `done` in `ck qa runs` ([F14](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). Pending or running results
   are not a verdict.
7. **Record human cases** after the tester's calls: `ck qa human <agentId> --suite <id> --versions <vid>
   --results @human.json`, one entry per human case with `is_pass`, a note and the `call_sid`. Only cases
   in the suite are accepted.
8. **Read every AI result in this order** (`ck qa results <agentId> <runId> --json`), not just the flag:
   1. **Validity.** INVALID if `analysis_status` is `invalid` ([F9](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)), or if the caller left its script (took
      another name, volunteered a fact the test checks for, ignored a scripted beat, hung up early contrary to its rules)
      whatever `is_performed_like_user` says ([F11](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)). Re-run invalid cases once with `--cases`; if the
      caller drifts again, fix the caller script.
   2. **Mechanics.** Function calls in the transcript match the criteria: names, arguments, order, count.
      No sentinel values leaked. Pre-call results in `functions_called` are as expected. `ended_by` fits
      the test ([F16](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)): the last agent turn closes and calls `end_call` where expected.
   3. **Post-call.** Fields set in `expected_post_call` carry `matched`; any `false` already made the result a
      fail. Check the rest against the expected post-call line in the criteria. For a mismatch, read the
      transcript first: the agent may be wrong, the field's description unclear, or the expected value wrong.
   4. **Verdict.** Only now read `is_pass`, `rating` and `summary`. A PASS that contradicts steps 2–3 is a
      **FAIL with loose criteria**: count it as FAIL and tighten the test.
   5. **Hand marks.** If `manual_status` is `pass` or `fail`, a person overrode the grader and the
      dashboard counts that mark. Report the case with the mark, and quote `manual_note` and who set it
      (the run's `manual` object). Never treat a hand-marked pass as a grader pass.
9. **Aggregate per case across the epochs that ran** and apply the pass rule ([5.2](plan-the-suite.md#52-tiers-epochs-and-pass-rules-phase-e)): a case passes
   when at least half its graded epochs pass (1 of 2, 2 of 3, 3 of 5); otherwise it fails. Invalid epochs
   are left out. Still read every failed transcript of a passing case: it shows what some real calls hit.
10. **Re-run what failed** after a fix with `--cases <failed ids>` on the new version, then the full suite
    before calling it done ([fixing-and-regression.md](fixing-and-regression.md)).
11. **Mark by hand only on the user's say-so.** `ck qa verdict <agentId> <runId> --case <id> --pass|--fail
    --note "<reason>"` changes what the dashboard certifies, so run it only when the user asks, and only
    when the transcript proves the grader wrong. Put the evidence in the note. A test defect is still fixed
    in the test ([8.2](#82-triage-every-failure-to-exactly-one-owner)): the mark corrects this run's
    result, it does not replace fixing the criteria.

## 8.2 Triage every failure to exactly one owner

| Cause | Typical evidence | Owner and fix |
|---|---|---|
| **Bot defect: prompt** | Bot invents data, breaks a rule, wrong branch, re-asks data | FDE: fix the prompt or capability prompt |
| **Bot defect: integration** | Wrong function arguments, function never called, wrong scope | FDE: fix function description, scope or prompt instruction |
| **Bot defect: config** | Lint finding reproduced (opening silent, end line mid-call) | FDE: fix the setting |
| **Voice setup** | A human Technical case fails (mis-heard words, wrong pronunciation, wrong gender) | FDE: fix the voice, transcriber or custom pronunciations |
| **Prompt gap** | Bot did something reasonable that the prompt never specified, and the safe default was breached | FDE + owner: decide the intended behaviour and write it into the prompt |
| **Test defect** | Criterion demands something the prompt never asked; mock shaped wrong or empty; caller script contradicts variables; caller drifted | You: fix the test, and say so |
| **Platform defect** | Repeated invalid results, mock not returned, a fact in [1.2](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around) not holding | Simulation engineering; mark the test BLOCKED, not FAIL |

Never "fix" a failing test by loosening its criteria unless triage proved it is a test defect.

## 8.3 Release gate

The dashboard **certifies** a version when its latest results meet all four conditions (P0 to P3 weigh
3, 2, 1, 2; invalid cases are left out):
- overall weighted accuracy ≥ 95%;
- zero P0 failures;
- every tested pillar ≥ 90%;
- P1 pass rate ≥ 95%.

The version is **ready to ship** only when, in addition:
- every P3 case passes and every P2 failure has been reviewed and signed off by name;
- no INVALID or BLOCKED result is hiding an untested P0 or P1 item;
- every human case in the suite has a recorded result on this version, after its latest commit;
- every config-lint finding of high severity is fixed or explicitly accepted.

## 8.4 Report format

Produce this report at the end of every suite run. Keep it factual; numbers before adjectives.

```markdown
QA SUITE REPORT: <agent> / <version> / <suite> (<ticket>) / <date>

VERDICT: READY | NOT READY | BLOCKED
<one line why>

Suite: <N> cases (AI <n>, human <n>; P0 <n>, P1 <n>, P2 <n>, P3 <n>); <total> simulated calls; <credits> credits
Epoch mode: tier | fixed <n>; tiers run below tier epochs: <list or none>
Runs: <runId per version>; human run: <runId or none>

Certification
| Condition | Value | Target | Met |
(weighted accuracy, P0 failures, lowest pillar, P1 pass rate)

Results by tier and pillar
| Tier / pillar | Cases | Passed | Failed | Invalid/blocked |

Failures (most severe first)
| Case | Tier | Pillar | Pass rate | What happened (turn reference) | Owner | Suggested fix |

Human cases
| Case | Sub-category | Result | Tester note | call_sid |

Config lint findings
| Severity | Finding | Setting / prompt line | Fix |

Prompt gaps
| Scenario | What the bot did | Decision needed |

Hazards
- <functions run with mock: false that touched real systems>

Coverage matrix
| Dossier item | Case IDs |
(every item listed; uncovered items marked UNCOVERED with reason)

Platform observations
- <any probe result or platform behaviour that differs from how-qa-suites-work.md>
```
