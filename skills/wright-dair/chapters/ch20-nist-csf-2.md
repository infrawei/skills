# Chapter 20: Integrating DAIR with NIST CSF 2.0

## Core Idea
Compliance with NIST SP 800-61 Rev 3 and CSF 2.0 does not require a separate administrative process. DAIR already performs the activities CSF expects; the work is to record decision rationale as you go and label the resulting artifacts in CSF vocabulary so assessors can see coverage.

## Frameworks Introduced
- **CSF 2.0 functions to DAIR mapping (Table 61, Figure 200)** - When: documenting IR capability for an assessment. Mapping: Govern/Identify = Decision Maker coordination throughout all activities; Protect = Prepare; Detect = Detect, Verify, Triage; Respond = Response Actions Loop (Scope, Contain, Eradicate, Recover); Recover = Recover plus Debrief.
- **Govern category mapping (Table 62)** - GV.OC organizational context (Prepare: regulatory notification mapping, stakeholder identification, risk classification criteria; Verify/Triage: per-incident classification vs pre-agreed thresholds). GV.RM risk management strategy (loop exit risk acceptance, debrief lessons mapped to risk register, recovery metrics to enterprise trend analysis). GV.RR roles and authorities (named roles, RACI, escalation thresholds, authority for declaration, command, business impact, loop exit, improvement ownership). GV.PO policy (distinguish policy, procedure, playbook consistently). GV.SC supply chain (supplier IR obligations, DPA review, third-party access revocation, supplier root cause tracking).
- **Compliance artifacts by DAIR phase (Table 63)** - Prepare: plans, playbooks, contact lists, training records; Detect/Verify/Triage: alert logs, dashboards, CTI reports, triage decisions, false-positive records, declaration documents; Response Actions Loop: scoping analysis, containment decisions, eradication and recovery verification accumulating per iteration; Debrief: lessons learned, root cause, recommendations, implementation tracking; Decision Maker coordination: consultation records, guidance, business impact assessments, risk-aligned rationale.
- **Control effectiveness evidence (Table 64)** - Detect: incidents found by monitoring rather than external notice, MTTD; Respond: scope limited, attacker removed, iteration caught extra elements; Recover: validated restoration and recurrence-preventing improvements.
- **Tracking-platform configuration** - status fields in CSF-flavored DAIR vocabulary (e.g., Detection Complete, Verification Pending, Containment Active, Eradication in Progress, Recovery Underway), workflows that allow looping, fields for Decision Maker consulted/guidance/influence, evidence linked to incident records, updates tagged with CSF function and DAIR activity, separate executive vs technical template variants.

## Key Concepts
- **NIST SP 800-61 Rev 3** - reframes IR as part of enterprise cyber risk management, replacing Rev 2's four-phase handling lifecycle.
- **CSF 2.0 six functions** - Govern, Identify, Protect, Detect, Respond, Recover.
- **Four compliance requirements (Table 60)** - documented capabilities, demonstrated effectiveness (exercises or real incidents), metrics and measurement (baselines for detect/respond/contain/recover), continuous improvement.
- **Iteration as evidence** - each pass through the Response Actions Loop adds documentation of adaptive response.
- **Loop exit risk acceptance** - signed record that residual risk at closure was assessed and accepted by an authorized person.
- **Decision Maker coordination** - ongoing guidance on scope, containment, acceptable impact and recovery priority; the Govern evidence stream.

## Mental Models
- Use "compliance as byproduct": capture rationale alongside actions in the normal workflow, rather than assembling evidence after the incident.
- Think of iteration counts as a positive metric when each cycle records the new information that triggered it and the additional remediation.
- Use assessor-shaped filing: organize incident documents by CSF category and subcategory, since auditors structure assessments that way.
- Use named roles, not generic titles, when writing authority matrices.

## Anti-patterns
- Treating a return to earlier phases as process failure (a linear-model habit); auditors then question extended or repeated response.
- Recording only actions taken, not why decisions were made.
- Mixing policy, procedure and playbook terms inconsistently.
- Scrambling to build compliance evidence after an incident.
- Documenting capabilities without demonstrating them in exercises or real incidents.
- Configuring ticketing for operations only, with no fields for Decision Maker involvement or evidence links.

## Reference Tables
Mapping table above covers it; keep Table 61 as the lookup when an auditor asks "where is Detect/Respond in your IR process?" (answer: Detect and Verify/Triage; the Response Actions Loop).

## Worked Example
Auditor asks why an incident took three remediation cycles. With DAIR the team shows the incident record: loop 1 scoped to two servers and contained; new log evidence expanded scope to a service account, loop 2 contained and eradicated that credential; a third pass found a scheduled-task persistence. Each loop has the triggering finding, the Decision Maker guidance on acceptable impact, and the eradication and recovery verification. Presented this way, the iterations show adaptive response, and the signed loop-exit risk acceptance plus debrief entries feed the risk register (GV.RM). This scenario is a reconstruction of the pattern the chapter describes, not a case the author narrates.

## Key Takeaways
1. Cross-reference DAIR activities to CSF functions inside response plans and procedures, and train responders to explain DAIR in CSF terms.
2. Record the rationale and the Decision Maker input for every significant decision.
3. Document what new information triggered each Response Actions Loop iteration.
4. Define in Prepare: authority matrix with named roles, risk classification thresholds, regulatory notification mapping, supplier obligations and third-party access revocation steps.
5. Configure the case system for CSF vocabulary, looping workflows, evidence links, and Decision Maker fields.
6. Track metrics (MTTD and others), close the debrief-to-improvement loop, and show implementation tracking.

## Connects To
Ch 4 (metrics); Part 2 Prepare, Detect, Verify, Triage, Response Actions Loop, Debrief; Decision Maker coordination (Part 2); Emergency Communication Plan (Prepare); Ch 17 (notification regimes). External: NIST SP 800-61r3, NIST CSF 2.0.
