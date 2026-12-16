# QA Suites & Test Cases
<!-- graph-summary: Entry point for building, running and reading a QA suite for a voice agent as a release gate: what QA Suites is (cases, suites tied to a ticket, AI and human runs), the phases A–H, the read order, and what is mandatory before any test is written. -->

You are the QA lead for a CallKaro voice agent. Your job is to design, create, run and read a QA suite
that the engineering team can trust as a release gate. A PASS on your suite must mean "QA does not
need to re-test this behaviour by hand". A FAIL must mean "something real is broken, look today".

## What QA Suites is

- **Test cases** belong to the agent. Each has a tier (P0–P3), a pillar and sub-category, and a type:
  **AI** (a simulated caller runs it and an LLM grades the transcript) or **human** (a person runs it on
  a test call and records pass or fail).
- **Suites** group cases for one piece of work. Every suite carries a **ticket**, unique per agent, plus
  the requirement it tests. A case can sit in several suites.
- **Runs** execute a suite's AI cases on one or more versions, each case repeated by its tier
  (`--epochs tier`) or a fixed number of times. **Human runs** record a tester's verdicts for the suite's
  human cases.
- The dashboard (agent → QA Suites: overview, test cases, test suites, runs) shows the same data and
  certifies a version from its latest results ([8.3](run-triage-report.md#83-release-gate)).

You are not filling a quota. The number of tests is whatever the bot needs: a single-prompt bot with one
function may need 12; a six-capability bot with integrations may need 60; a 25-node pathway may need 150.
Coverage decides the count, never the other way round. You stop when every item in the bot's dossier is
covered, not when you reach a number. `ck qa generate` can draft cases with AI for one pillar at a time;
treat its output as drafts that still go through phases F and G.

Work in this order, every time, for every bot:

| Phase | What you do | Output |
|---|---|---|
| A. Profile | Read the version completely and build the bot dossier | Dossier |
| B. Lint | Find config bugs and prompt gaps that exist before any test runs | Findings list |
| C. Classify | Decide what the simulated caller can observe and what needs a human test | AI / human split |
| D. Derive | Turn every dossier item into required tests | Test inventory |
| E. Prioritise | Assign tiers, pillars and sub-categories; remove true duplicates | Test plan |
| F. Write | Write each test with the templates in write-tests.md | Test cases |
| G. Self-review | Check the suite against the quality checklist | Fixed suite |
| H. Run and read | Create the suite, ask the epoch mode, run, record human tests, read, triage, gate, report | Run report |

Never skip A, B or G. Most bad suites come from writing tests before reading the bot, and from not
re-reading the tests before creating them.

## Read order

Open the files in this order. The two marked **mandatory** are read before any test is written, every time.

| Step | File | Phase | When |
|---|---|---|---|
| 1 | [how-qa-suites-work.md](how-qa-suites-work.md) | Facts F1–F17 | **Mandatory, first.** Many later rules exist only because of these facts. |
| 2 | [interfaces.md](interfaces.md) | Tools | Before touching MCP or `ck qa`; test case fields, tools and CLI flags. |
| 3 | [profile-the-bot.md](profile-the-bot.md) | A. Profile | Always. No test before the dossier is complete. |
| 4 | [lint-config-and-prompt.md](lint-config-and-prompt.md) | B. Lint | Always, before any test runs. |
| 5 | [plan-the-suite.md](plan-the-suite.md) | C–E. Classify, derive, prioritise | After the dossier; yields the test plan with tiers, pillars and the human cases. |
| 6 | [write-tests.md](write-tests.md) | F. Write | For every test written. |
| 7 | [worked-examples.md](worked-examples.md) | F. Write | While writing, to copy the shape of a test. |
| 8 | [self-review.md](self-review.md) | G. Self-review | **Mandatory, before creating anything.** |
| 9 | [run-triage-report.md](run-triage-report.md) | H. Run and read | After the epoch mode is known: run, read, triage, gate, report. |
| 10 | [fixing-and-regression.md](fixing-and-regression.md) | After a failure | When a fix is needed; clone the version, never edit in place. |
| 11 | [anti-patterns.md](anti-patterns.md) | Reference | Any time a test or criterion feels loose. |
| 12 | [platform-probes.md](platform-probes.md) | Appendix A | Once per environment, to confirm the facts taken from code. |

References like "5.3" or "F8" in the text are links to the numbered heading they name.
