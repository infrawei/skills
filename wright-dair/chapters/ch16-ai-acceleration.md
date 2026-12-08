# Chapter 16: Accelerating Incident Response with AI

## Core Idea
Generative AI shortens the slow, text-heavy parts of IR (code explanation, log triage, report and playbook drafting, tabletop design, query writing, forensic tool orchestration) when used by skilled analysts. It generates wrong answers as confidently as right ones, so everything is a hypothesis until verified, and choosing a platform is a data-handling decision before a cost decision. Chapter is dated early 2026; the durable parts are the principles.

## Frameworks Introduced
- **Deployment options** (Table 44). Commercial frontier: highest capability, data leaves the org, minimal setup. Open-weight in a cloud you control: moderate capability, data goes to your cloud provider only. Open-weight local: data stays on your infrastructure, highest setup cost, best for highly regulated data. Common answer: hybrid (commercial for low-sensitivity, local for regulated).
- **Sanitization before commercial prompts**: replace real IPs with RFC 5737 TEST-NET (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24), domains with example.com/.net/.org, redact PII, credentials, API keys, anonymize names if analysis allows. Reduces, never eliminates, risk (re-identification, e.g. Netflix Prize).
- **Chapter progression**: prompting foundations, foundational (web chat), intermediate (structured prompts), advanced (MCP, agents), operational considerations.
- **Structured prompt anatomy**: role/objective, instructions/constraints, reasoning steps (CoT), output format, examples (one/few-shot), context, summary restating key constraints (recency bias). Markdown headers plus XML-style tags to separate instructions from data.
- **Quick prompting techniques**: iterative prompting, delimiters, structured output (JSON), assigned role, chain of thought, "ask what you need".
- **Verification protocol**: cross-reference official docs; compare multiple models; test in isolation; treat AI as a starting point; log what was verified and how.
- **Protocol SIFT trust mechanisms**: inference constraint, human in the loop, forensically sound tools, auditability.
- **ReAct cycle**: reason, act with a tool, observe, repeat until done or human needed.
- **Capability-building**: prompt libraries (version-controlled), skill files, use-case documentation, scaffolded training, cross-training.

## Key Concepts
- **Hallucination**: confidently stated falsehood; the core risk.
- **Non-determinism**: same prompt, different output; complicates validation and reproducibility.
- **Shadow AI**: pasting sensitive incident data into whatever AI service is handy; can turn an incident into a disclosure event.
- **Context window**: fixed input limit; enterprise logs exceed it, so use agentic/iterative processing or pre-filter.
- **MCP (Model Context Protocol)**: client/server standard letting a model call tools (SIEM, CTI, ticketing). Components: MCP client, MCP server, underlying applications.
- **Prompt injection**: attacker-planted instructions inside data (logs, service descriptions, CTI text); models struggle to separate data from instructions.
- **Inference constraint**: boundary between model reasoning and deterministic tool output; evidence facts must come from tools.
- **Human-in-the-loop (HITL)**: analyst approves each generated command/query; read-only by default.
- **Guardrails**: provider refusal policies; malware analysis sits in a gray zone and platforms differ.
- **Twine/.twee**: plain-text format for branching interactive tabletop scenarios.

## Mental Models
- Use AI for first-pass triage and draft production; use deterministic tools and humans for conclusions.
- Treat AI log findings as hypotheses to confirm against raw timestamps; models are weak at precise arithmetic.
- Ground tabletop scenarios in sanitized real logs to defeat "this isn't realistic".
- Treat MCP servers like privileged packages: vet, least-privilege, sandbox, pin, maintain an internal registry.
- Revisit elaborate prompts periodically; newer models may need less structure.

## Anti-patterns
- Pasting real incident data into free-tier or unreviewed platforms.
- Using unverified AI output in legal documents, regulatory attestations, or material communications.
- Accepting a single model's code explanation without cross-checking.
- Using an AI report or playbook unreviewed (invented details, bad commands, wrong tone).
- Letting MCP grant more than the analyst's own rights (e.g. password reset); skipping audit logs.
- `curl | bash` MCP installs, auto-updating tools, no version pinning.
- Letting the model interpret raw binary evidence instead of parsing tools.
- Relying on AI-generated queries as complete threat hunting; confining AI skill to a few early adopters.

## Reference Tables
AI capability vs limitation (Table 43): pattern recognition (false patterns), synthesis (misread relationships), abstraction (oversimplification), rapid processing (speed is not accuracy), translation for audiences (omissions, wrong tone). Suggested training ladder (Table 49): foundational (decode a script, find an obvious log attack, critique an AI executive summary); intermediate (multi-stage malware by sequential prompts, draft report from sanitized notes, detection rules validated against good and bad samples); advanced (unknown log format, multi-source workflow, adversarial prompting to induce wrong analysis).

## Worked Example
Obfuscated C# loader. Prompt 1 (file attached): explain behavior; model flags a large byte array as a likely hidden second stage in a web shell loader but cannot say what it does. Follow-up: how is array `a` used. The code XORs bytes with a 64-char key, loads the result with Assembly.Load, instantiates class "SharPy", invokes Run. Model reports the XORed bytes start with MZ plus .NET metadata, with strings showing Base64 + XOR decoding, CSharpCodeProvider runtime compilation, and reflection: an in-memory compile-and-execute stager. Next iterations: detection ideas, artifacts, non-technical summary. Verification still required (docs, second model, isolated execution). Companion cases: proxy-log beaconing, where the model chose coefficient of variation of request intervals and wrote a Python script (typosquat domain ~5s interval CV 0.02, unknown domain ~60s CV 0.004); and M365 sign-in JSON, where it surfaced five failed sprays from AWS ranges then a success via Azure CLI.

## Key Takeaways
1. Decide data policy first: what incident data may reach which platform; sanitize otherwise; local models for regulated data.
2. Start with foundational uses: code explanation, log orientation, SIEM query generation, audience translation.
3. Prompt iteratively; save good structured prompts in version control and as skill files.
4. Verify every AI finding against source, and record "AI-assisted, verified by X" plus which claims are hypotheses.
5. For MCP: enforce the same RBAC as direct access, log all tool calls, require approvals, defend against prompt injection and supply chain risk.
6. For forensics, let the AI choose and order vetted tools while the tools produce the evidence; keep it read-only with approvals and full audit logs.
7. Train the whole team on a scaffolded path; preserve AI interaction logs where they drove conclusions.

## Connects To
Ch 7 Prepare (tabletop exercises, playbooks), Ch 15 Debrief (reports, Zeltser template, two-report approach), Ch 8 Detect, Ch 9 Verify and Triage, Ch 11 Scope (log analysis, hunting), DAIR waypoints in the playbook prompt (Detect, Verify, Triage, Scope, Contain, Eradicate, Recover, Debrief). External: MCP, ReAct (Yao et al.), Protocol SIFT / SIFT Workstation (Sleuth Kit, Volatility, Zimmerman tools, Plaso), Sigma rules, MITRE ATT&CK, RFC 5737, NIST SP 800-61. Wright discusses the Sept 2025 GTG-1002 AI-orchestrated espionage report while noting disputes about its evidence; read it as an early indicator that attacker speed and scale will rise.
