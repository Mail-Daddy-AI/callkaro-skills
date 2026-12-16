# Appendix A: Platform probe tests
<!-- graph-summary: Appendix A: probe cases to run once per environment to confirm the facts taken from code (mock defaults, KB placeholder, post-call functions, call-end reasons, turn cap, opening, grader inputs) and settle the open unknowns (capability visibility, hand-offs, inbound prompts). -->

Run these once per environment, and again after any simulator or QA Suites release. They test the
platform, not a bot, so use a small dedicated probe agent and a suite with its own ticket (for example
`PROBE-<date>`). Record results in the run report under "Platform observations" and update
[how-qa-suites-work.md](how-qa-suites-work.md): a fact marked (code) that the probe confirms becomes (runs);
an unknown in [1.3](how-qa-suites-work.md#13-not-yet-verified-use-the-safe-default-until-a-probe-confirms) that the probe settles moves into [1.2](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around).

| Probe | Setup | What to look for |
|---|---|---|
| Mock defaults | One in-call function with no `test_functions` entry, one with an empty response | The two default results in [F4](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around) |
| Mock argument sensitivity | Two calls with different arguments | Confirms [F3](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around) still holds |
| Pre-call mock | Advanced pre-call with an object mock; simple pre-call with a text mock | The agent uses the mocked values ([F5](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| on_connected | An `on_connected` function with a mock | It shows in the first agent turn ([F6](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| KB placeholder | Probe agent with a KB containing one invented fact ("The office cat is named Tofu"); one case without and one with a `use_knowledge_base` mock | Without the mock the agent never says "Tofu"; with a mock saying Tofu it does ([F17](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| Post-call function | `custom_post_call` posting to a harmless request-capture endpoint | No request arrives ([F7](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| Bot-ended call | Caller script that never ends the call; prompt that ends after one exchange | `ended_by: agent_end_call` ([F16](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| Turn cap | Caller script that never ends and an agent that keeps asking questions | `ended_by: max_turns` at 20 caller turns |
| time_limit | `time_limit` 30 seconds, long conversation | The call is not cut short |
| Opening | Outbound agent with speak-first off, then on with a message | Who produces the first turn |
| Grader inputs | Criterion that can only be judged from `test_variables`, `persona` or `post_call` | The grader cannot judge it ([F15](how-qa-suites-work.md#12-verified-behaviour-you-must-design-around)) |
| Capability visibility | Multi Prompt agent with a capability-scoped function | Whether `switch_capability` calls show every switch |
| Hand-offs | `switchableLanguages` or `switchableAgents` configured | Whether the hand-off changes the agent's language or prompt |
| Inbound prompt | Inbound agent with an inbound-only opening rule | Whether the rule is honoured |
