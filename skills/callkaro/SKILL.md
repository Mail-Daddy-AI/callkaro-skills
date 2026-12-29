---
name: callkaro
description: >
  Operate CallKaro voice and chat AI agents with the ck CLI. Use for creating,
  testing, calling with, or analyzing agents; managing versions, numbers,
  outbound phone number strategies (rolling caller IDs), batches, workflows,
  contacts, secrets, QA Suites (voice agent test cases, suites, AI and human
  test runs), chat simulations, analytics, embed widgets, and KPI Manager
  (KPI metrics, RCA, scheduled KPI reports). Also produces CallKaro
  deliverables without the CLI: the standard Scope of Work (SoW) PDF from a
  client BRD/PRD/requirements, the QA test-case Excel workbook with
  certification scorecard for a bot, and bot flow diagrams (PNG or HTML).
---
# CallKaro skill graph

Use `ck` to build and operate CallKaro voice and chat agents. Start with
[How to Work](skill/INSTRUCTIONS.md), then open only the nodes needed for the
task. Links between nodes are graph edges; follow them when their detail is
relevant.

Keep these invariants: check authentication first, prefer JSON read commands,
discover IDs instead of inventing them, use `--versions` for version selection,
and obtain explicit confirmation before a command spends credits or starts real
calls/messages. If a command prints a notice that a newer CLI is available,
tell the user and offer to run `ck update`; do not upgrade without their OK.

## Deliverables (no `ck` or login needed)

Three standalone document tasks live under the Deliverables group below; they
only need Python/Node, not an account. Open the one that matches the ask:
a client BRD/PRD to a SoW PDF — [SoW Generator](skill/deliverables/callkaro-sow-generator/overview.md);
test cases and a certification scorecard for a bot — [QA Testbook](skill/deliverables/voicebot-qa-testbook/overview.md);
a call/bot flow picture — [Flow Diagram](skill/deliverables/conversational-flow-diagram/flow-diagram.md).
The invariants above (auth first, credits confirmation) apply to `ck` commands, not to these.

## Nodes

<!-- BEGIN AUTO-GENERATED SKILL GRAPH -->

Every linked file is a graph node. Follow links inside a node only when relevant.

### Core operations

- [Analytics](skill/analytics.md) — ck analytics overview / performance / version commands, their filters and output fields, and which one answers: agent health, A/B winner, cost, why calls fail.
- [Audit Strategies (AI Auditor)](skill/audit-strategies.md) — Create and manage AI-auditor strategies that score a sampled share of an agent's calls against free-text instructions; commands, filters, models, and the rule not to invent filter values.
- [Auth & Account](skill/auth.md) — Sign-in, register, logout, whoami and config; whoami is the auth gate before any workflow, and it shows the credits balance.
- [Batch Calls](skill/batches.md) — Create or schedule batch calls from a CSV (format rules, row-count confirmation), monitor status, re-dial unreached rows, download results. Creating a batch starts real calls immediately.
- [Calls — placing, history, live queues](skill/calls.md) — Place a single call (use --test while iterating), list, get and export call history with filters (up to 1,000 calls per list, export for more or for transcripts), the API rate limits, read raw call logs, and inspect live call queues.
- [Advanced chat agents](skill/chat-agents-advanced.md) — Advanced WhatsApp chat agents (agentMode advanced): role, goal, instructions, rebuttals and a step flow the model follows; flowGraph shape, every step type, value sources, a full create example, editing and publish checks.
- [Workflow chat agents](skill/chat-agents-workflow.md) — Workflow WhatsApp chat agents (agentMode workflow): a code-run graph with no prompt or model; flowGraph shape, every step type, code-step runtime, sources and counters, a full create example, editing and publish checks.
- [Chat agents](skill/chat-agents.md) — Chat agents are a separate entity from voice agents: the three agent types (Basic, Advanced, Workflow), ck chat-agents usage, WhatsApp number assignment, safe creation, functions, pinned values and versions.
- [Chat Audit Strategies (WhatsApp AI Auditor)](skill/chat-audit-strategies.md) — Create and manage AI-auditor strategies for WhatsApp chat agents and run manual audit batches; commands, contact filters, daily limits, and the new-messages-only rule.
- [Contacts (CRM)](skill/contacts.md) — CRM contacts and their attributes: define attributes first, import and export CSV, assign contacts to a workflow or an agent, and the protection of hand-set values from workflows.
- [How to Work — operating instructions for AI agents using CallKaro](skill/INSTRUCTIONS.md) — Start here. The operating loop, session preamble, agent authoring order, decision rules that prevent damage, standard playbooks (build from a doc, build from scratch, debug a bad agent) and when to ask the user.
- [Knowledge Bases](skill/knowledge-bases.md) — Knowledge bases for voice agents: index a PDF/CSV/TXT with ck kb create (MCP only guides you to the dashboard), list and delete, attach to an agent version with ck kb attach (per-KB whentouse is required) and tune retrieval via knowledgebaseconfig.perkb (topk, similaritypct, queryprompt).
- [KPI Manager](skill/kpi-manager.md) — KPI Manager per voice agent: data sources, KPI metrics with targets, the RCA prompt and model, Auto RCA, Include test calls (count or leave out test calls), the scheduled KPI report (recipients, IST window, gap), RCA preview and on-demand runs, metric history, building reports from JSON (ck kpi report variables/save/list/primary), report preview, PDF export and delivery log; the ck kpi commands and the rules for safe edits.
- [KPI Report Format](skill/kpi-report-format.md) — The JSON format of a KPI report for ck kpi report save and the MCP save tool: elements (charts, tables, text), chart types and their axes, variable refs and bases, compare with previous period, text style, ${token} text, custom variables, page style (UI features), layout and limits, with two complete examples.
- [Phone Numbers](skill/numbers.md) — Phone numbers: list, browse the buyable catalog, buy, release and spam-flag; assigning a number to an agent (outbound caller ID, inbound); the WhatsApp number pool, which has no buy.
- [Outbound Phone Number Strategies](skill/outbound-strategies.md) — Outbound phone number strategies (Rolling Strategy in the dashboard): an ordered list of up to 10 numbers with working hours, days and daily limits that an agent dials from instead of one outbound number; how each call picks its number, the super strategy every agent without its own uses, the fallback to the outbound number, ck outbound-strategies commands, assigning to agents, and the rule that edits apply to every agent on the strategy.
- [Account Secrets](skill/secrets.md) — The account secrets vault: list names, set, rename and remove secrets, and the xsecrets reference syntax used in function headers and code. Never put a credential in an agent payload.
- [Sharing & Demo Links](skill/share-links.md) — Shareable links for agents: ck agents demo-link (voice agent demo page, short ?t= link with prefilled variables, version pinning) and ck chat-agents test-link (WhatsApp/website chat test page, --reset to revoke). MCP getagentdemolink, getchatagenttestlink, resetchatagenttestlink. Anyone with a link can use the agent on your account.
- [Team Members & Permissions](skill/team.md) — Team members and permissions: ck team permissions (the central list of permission keys with what each unlocks), list/add/update/remove members, custom roles, grant/revoke, the no-escalation rule, passwords via Forgot password. MCP tools listpermissions, updateteammember (adding a member is dashboard/CLI only).
- [WhatsApp Campaign & Template Stats](skill/whatsapp-stats.md) — Read-only WhatsApp stats: list campaigns and their status/send counts, one campaign's delivery/read/reply/click totals and daily series, and template link-click stats. Sending, cancelling and template changes are not available here.
- [WhatsApp Message Templates](skill/whatsapp-templates.md) — Create, list, edit and delete WhatsApp message templates with ck whatsapp templates / template-create / template-edit / template-delete or the MCP tools. A JSON spec is checked deterministically first (dry run), then saved to Meta; status is checked later. Covers the spec format, variables and examples, buttons, click tracking, limits and common rejections.
- [Embed Widgets](skill/widgets.md) — Embed widgets put an agent on a website or app: the chat, omni and voice types and which agent each needs, ck widgets commands, omni settings (chips, pre-chat, history, voice agent, Call us teams, launcher), install code, and the rule that edits go live on every embed.
- [Workflows + Contacts together](skill/workflows-and-contacts.md) — End-to-end recipe for using workflows with contacts: define attributes, gather ids, build the graph, load contacts, test on one number, verify, then scale.
- [Workflows](skill/workflows.md) — Build and run workflow graphs per contact: every node type (Send Call, Wait, Conditions, WhatsApp, API, Update Contact, and the Inbound Call, Cancel Workflow and Resume Where They Were nodes for call-backs), the trigger window that keeps every node inside set hours, the rules that bite, commands, versions (draft, publish, which leads run on which), A/B testing between versions (split, rules, JS, results), generating a graph from a request using real ids, editing, and reading results.

### Voice Agents

- [Voice Agents — the core entity](skill/voice-agents/agent-overview.md) — The agent versus version split, the four prompt types (basic, advanced, multi-prompt, pathway), the minimum viable agent, core commands, and the errors the server enforces.
- [CallKaro Agents & Versions — Complete Reference](skill/voice-agents/AGENT-VERSION-REFERENCE.md) — Router for the agent and version field reference: which document (agent or version) a key belongs to, UI-only fields, and which topic node to open (script, capabilities, functions, LLM and post-call, voice, call settings, variables and memory, versioning, payloads, field index). Read first, then open only the node you need.
- [Call Memory, Voice Rotation & Live Call Context](skill/voice-agents/call-memory-and-rotation.md) — Give an agent memory of earlier calls with the same contact (xcallhistory in functions), switch to a different voice on retries, and let the customer's system push context into a live call (POST /call/context); fields, ck agents memory / voice-rotation / live-context commands, usage patterns and traps.
- [Creating & Updating Agents](skill/voice-agents/create-update.md) — Create, update, export and import agents with the ck CLI: reading the platform defaults for the scenario first (ck defaults, filtered), the validation contract, a safe type-0 starter template, version-level versus agent-level patches, and cloning.
- [Writing Advanced Function Code](skill/voice-agents/function-code.md) — Rules for advanced function code: in-call Python (typed scalar parameters, status-dict returns, helpers) and post-call JavaScript (context fields, mandatory functionscalled log, forbidden APIs).
- [Functions — giving the agent abilities](skill/voice-agents/functions.md) — Choosing function types (end, transfer, hold, booking, in-call, pre/post-call, WhatsApp), basic versus advanced, secrets in functions, where to attach a function, and writing its description as a trigger.
- [IVR Nodes — deterministic TTS + DTMF before the LLM starts](skill/voice-agents/ivr-nodes.md) — IVR nodes run pure text-to-speech and DTMF digit collection before any LLM capability activates. Pathway agents (systempromptType 3) only. Use for automated menus, language selection, consent gates, and any fixed-script sequence at the start of a call. Covers nodetype "ivr", ivrconfig fields, routing, post-call static values, wait nodes (nodetype "wait", a timed silence between an IVR node and an LLM or IVR node), endcall nodes, and authoring rules.
- [Writing Agent Prompts](skill/voice-agents/prompts.md) — How to write a good prompt: the 8 sections, multi-prompt structure, the 5 snippets, rules that stop prompts breaking, Indian-language and persona conventions, closing lines and update rules.
- [Recommended Voice Agent Settings](skill/voice-agents/recommended-settings.md) — The recommended value of every voice-agent setting (language and silence, VAD, interruption, endpointing, LLM, voice, transcriber, filler, call start/end, call settings, call memory, post-call strategy) with its field name, and the rules for using them: fill them on create, keep them when re-sending a whole object, never push them onto a live agent unasked.
- [Reference: Call Initiation, Behaviour & Call Settings](skill/voice-agents/reference/call-settings.md) — Field reference for opening and ending a call (speakfirst, endcallmsg, time limits), silence, language switching, gender and VAD, and call settings (noise, voicemail, DTMF, transfers, webhook).
- [Reference: Capabilities & Pathway Nodes](skill/voice-agents/reference/capabilities-and-pathways.md) — Field reference for capabilities[] on multi-prompt (type 2) and pathway nodes (type 3): transitions, per-capability models/functions/post-call, the expression grammar for conditiontype 1, and save-time normalisation.
- [Reference: Complete Version Field Index](skill/voice-agents/reference/field-index.md) — Every version field with its type, default and the reference topic that explains it. Use it to find which reference node to open for a field.
- [Reference: Advanced Pre-call Protocols & Email Helpers](skill/voice-agents/reference/functions-advanced-code.md) — Advanced pre-call functions (the two protocols chosen by updatecalldata) and the email helpers available in advanced function code.
- [Reference: Functions (types, fields, predefined, conditions)](skill/voice-agents/reference/functions-reference.md) — Field reference for functions[]: timings and authoring styles, constraints for every custom function, field sets per variant (in-call, post-call, transfer, etc.), predefined functions, and conditions[] for post-call and assignment functions.
- [Reference: LLM, Temperature, Caching & Post-call Analysis](skill/voice-agents/reference/llm-and-postcall.md) — Field reference for models, temperature, caching strategy, and post-call analysis: variables, strategy, dispositions, conversion rules.
- [Reference: Minimal Payloads](skill/voice-agents/reference/minimal-payloads.md) — Minimal working create/update payloads for each prompt type (basic, multi-prompt, pathway), to copy from.
- [Reference: Agent Type, Script Fields & How a Call Runs](skill/voice-agents/reference/script-and-types.md) — Version field reference for the prompt type (systempromptType 0-3) and which script fields are live, the script fields (systemprompt, role, goal, callFlow, snippets, variable namespaces, language and persona rules), and how a call runs.
- [Reference: Variables, Filler, Call Memory, Voice Rotation & WhatsApp](skill/voice-agents/reference/variables-memory-whatsapp.md) — Field reference for variable formatting and sources, knowledge bases, filler, pronunciation, switchable languages/agents, call memory, voice rotation and live call context (agentMemory), and WhatsApp functions and chat-agent handoff.
- [Reference: Versioning, Publishing & Pre-flight Checklist](skill/voice-agents/reference/versioning-and-preflight.md) — How versions, commits, publishing, A/B routing and cloning work at field level, plus the pre-flight checklist to run before publishing.
- [Reference: Voice (TTS) & Transcriber (STT) Fields](skill/voice-agents/reference/voice-and-transcriber-fields.md) — Exact keys, models and provider-specific fields for voiceconfiguration / secondaryvoiceconfiguration and transcriber / secondarytranscriber.
- [Client Regression — branch coverage & verification discipline](skill/voice-agents/regression.md) — Branch library to cover when building from a PRD (happy path, wrong number, DND, transfer, callback, upload error and more), the four rules behind most regressions, two-pass verification and an audit checklist for live agents.
- [Behaviour Snippets — default texts](skill/voice-agents/snippets.md) — The verbatim default text of the five behaviour snippets (response style, security, function calling, language switch, hold). Open when you need to edit one.
- [Verifying a Built or Updated Agent](skill/voice-agents/verify-and-review.md) — Check a built or updated agent before publishing: does it deliver the request, update-without-damage rules, and function review (duplicates, scope, credentials, transfer fields, fix in place or redo).
- [Versions, Publishing & A/B Testing](skill/voice-agents/versions.md) — Versions, commits and publishing, cloning a sibling version, ratio, rule-based and JavaScript-routed A/B tests, and the safe iteration recipe that avoids editing production in place.
- [Voice (TTS) & Transcriber (STT) — choosing them](skill/voice-agents/voice-and-transcriber.md) — How to choose a voice and transcriber: find real voices with ck voices, pick by language and gender, the two traps, and verifying after writing.

### QA Suites

- [Anti-patterns seen in real suites (never do these)](skill/qa-suites/anti-patterns.md) — Nineteen test and criteria mistakes seen in real suites and why each gives false results; check when a test feels loose.
- [Fixing and regression](skill/qa-suites/fixing-and-regression.md) — After a failure: clone the version, fix the right field for the agent type, run old and new side by side in one suite run, re-run failed cases then the full suite, and turn incidents into tests.
- [How QA Suites actually work](skill/qa-suites/how-qa-suites-work.md) — What an AI run and a human run are and do, the platform facts F1–F17 (static and empty mocks, pre-call and on-connected handling, caller hang-ups, invalid results, the grader's verdict and rating, what the grader sees, how calls end, KB placeholder), and what is still unverified. Mandatory first read.
- [Interfaces](skill/qa-suites/interfaces.md) — QA Suites test case and suite fields, pillars and sub-categories, the MCP tools and ck qa commands for cases, AI generation, suites, runs (tier or fixed epochs, re-running chosen cases), human runs and results.
- [Phase B: Lint the configuration and the prompt](skill/qa-suites/lint-config-and-prompt.md) — Phase B: configuration lint checklist (opening, end lines, functions vs prompt, transfer, capabilities, pathway, language, post-call) and prompt gap analysis, run before any test.
- [Phases C–E: classify, derive, prioritise](skill/qa-suites/plan-the-suite.md) — Phases C–E: what the simulated caller can't observe (human cases), tiers P0–P3 with tier epochs and pass rules, the epoch-mode question, tests to derive by bot type and feature, the universal negative pack U1–U12, suite sizing, and the pillar and sub-category for each test.
- [Appendix A: Platform probe tests](skill/qa-suites/platform-probes.md) — Appendix A: probe cases to run once per environment to confirm the facts taken from code (mock defaults, KB placeholder, post-call functions, call-end reasons, turn cap, opening, grader inputs) and settle the open unknowns (capability visibility, hand-offs, inbound prompts).
- [Phase A: Profile the bot (the dossier)](skill/qa-suites/profile-the-bot.md) — Phase A: which inspect commands to run and the dossier template (use case, structure, rules, guardrails, functions, data, variables, post-call fields) whose numbered items become coverage items.
- [QA Suites & Test Cases](skill/qa-suites/qa-suites-playbook.md) — Entry point for building, running and reading a QA suite for a voice agent as a release gate: what QA Suites is (cases, suites tied to a ticket, AI and human runs), the phases A–H, the read order, and what is mandatory before any test is written.
- [Phase H: Create, run, read, gate, report](skill/qa-suites/run-triage-report.md) — Phase H: create the cases and the suite (ticket), run the smoke test then the suite by tier or fixed epochs, record human cases, read results in order (validity, mechanics, post-call, verdict), re-run invalid or failed cases, triage each failure to an owner, the release gate with the dashboard certification, and the report format.
- [Phase G: Self-review before creating anything](skill/qa-suites/self-review.md) — Phase G: the coverage, per-test and suite checklist to pass before creating any case or suite. Mandatory.
- [Worked examples](skill/qa-suites/worked-examples.md) — Worked QA cases to copy the shape of: a function-error test with its ck qa commands, a capability test, a guardrail attack, a pathway boundary test, a sizing example and a human case.
- [Phase F: Write each test](skill/qa-suites/write-tests.md) — Phase F: the parts of a QA case, name format, human-like caller persona and prompt templates (full spoken line per beat, every question up to the close, the escape line, untestable beats), lenient success criteria template with the universal FAIL lines, approved lines, agreed-rule and field-order checks, variables, mock rules, the simulator model, and how to write human cases.

### Chat Simulations

- [Chat Simulations & Test Cases](skill/chat-simulations/chat-simulation-playbook.md) — Entry point for testing a WhatsApp chat agent with simulations: which voice phases to reuse and what changes for chat, the chat test templates, the run-and-read order, and the release gate.
- [How chat simulation works](skill/chat-simulations/how-chat-simulation-works.md) — What a chat simulation run does, the verified facts C1–C12 (user speaks first, the 0000000000 test contact, mocks on by default and switchable off to run real code, nothing sent, 7/10 pass mark, grading failures), the Workflow-agent facts W1–W5 (code steps mocked by key, button taps, counters), the test case fields, ck chat-sim commands and MCP tools. Mandatory first read for chat tests.

### Deliverables

- [SoW Generator — client BRD to the standard Scope of Work PDF](skill/deliverables/callkaro-sow-generator/overview.md) — Turn a client BRD, PRD, script or description into the standard CallKaro Scope of Work PDF (cover, contents, Purpose, then Flow, Variables, Dispositions, Guardrails, Rebuttals, Objection Handling, optional Calling Logic / KPI / API / Reporting, FAQs). Workflow, writing rules and the PDF build command. Needs no ck login.
- [The standard CallKaro SoW (what every document contains)](skill/deliverables/callkaro-sow-generator/references/sow_standard.md) — What every CallKaro SoW contains: the fixed skeleton, the standard sections with their columns and how to fill each, a wording template for the Purpose paragraph, adapting to other bot types, and a content-quality checklist.
- [SoW spec JSON format](skill/deliverables/callkaro-sow-generator/references/spec_format.md) — Spec JSON the SoW renderer reads: cover, purpose, sections, columns, cell blocks (bullets, numbered), inline markup and defaults.
- [Flow Diagram — house style, build and delivery](skill/deliverables/conversational-flow-diagram/flow-diagram-style-and-render.md) — House style (colours, node shapes, board sections), how to build flow.json and lay out, render the diagram to PNG or self-contained HTML, checks before delivery, and the rules. Use after the flow outline is confirmed.
- [Flow Diagram — bot flow as PNG, HTML or PDF (extract and confirm)](skill/deliverables/conversational-flow-diagram/flow-diagram.md) — Make a hand-drawn-style bot flow diagram (one PNG or one self-contained HTML) from an agent JSON, SoW/PRD/BRD, sample flow or prompt: when to use it, questions to ask, input modes and reading an agent JSON, then confirming the outline. Needs no ck login.
- [QA Testbook — Voice AI Bot QA workbook (Excel) per bot](skill/deliverables/voicebot-qa-testbook/overview.md) — Generate the CallKaro Voice AI Bot QA Testing Framework Excel workbook (four pillar sheets, scorecard with the 95% certification gate, scoring, thresholds) pre-filled with test cases for a bot from its SoW, agent JSON or description. Needs no ck login.
- [QA Framework reference (what the template encodes)](skill/deliverables/voicebot-qa-testbook/references/framework.md) — The QA workbook framework: sheet structure, pillar columns, the four pillars and their categories, P0/P1/P2 weights, scoring, the 95% certification gate and a per-pillar coverage checklist.
- [QA testbook spec JSON format](skill/deliverables/voicebot-qa-testbook/references/spec_format.md) — Spec JSON the QA workbook builder reads: bot details, cases per pillar sheet, the eight case fields and extra thresholds.

<!-- END AUTO-GENERATED SKILL GRAPH -->
