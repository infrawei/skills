---
name: wright-dair
description: "Knowledge base from \"Dynamic Incident Response: A Framework for Security Teams\" by Joshua Wright (SANS, 2026). Use when applying the DAIR model (waypoints, verify and triage, scope, Response Actions Loop), planning containment, eradication or recovery, preparing an IR program, ransomware, cloud or OT response, or running a debrief."
---

<!-- argument-hint: [topic, framework name, or chapter number] -->

# Dynamic Incident Response: A Framework for Security Teams

| | |
|---|---|
| **Author** | Joshua Wright (SANS Institute) |
| **Size** | ~666 pages, 20 chapters |
| **Source** | [dynamicir.pdf](https://dl.dynamicincidentresponse.com/dynamicir.pdf) (free) |
| **License** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| **Skill** | Summarized and changed by [infrawei](https://infrawei.com/), 2026-12-08 |

> "Dynamic Incident Response: A Framework for Security Teams" by Joshua Wright, © 2026 The Escal Institute of Advanced Technologies, Inc. d/b/a SANS Institute, licensed under CC BY 4.0.

## How to Use This Skill

This is a reference for reasoning and advising. It never tells you to run commands or change systems: recommend actions to the people who own the systems, and let them make the change.

- **Without arguments**: load the core frameworks below.
- **With a topic** (e.g. `krbtgt`, `containment strategy`, `AAR`): find it in the Topic Index and read that chapter file before answering.
- **With a chapter** (`ch12`): load that file.
- For decisions, read [cheatsheet.md](cheatsheet.md) first; for methods, [patterns.md](patterns.md).

---

## Core Frameworks & Mental Models

### DAIR: waypoints, not steps (Ch 6)
Think of incident response as **waypoints, outcomes and actions**, not a stepped sequence with fixed start and end. Detection never stops; eradication work can surface TTPs that send you back to scoping. The waypoints:

1. **Prepare**: where most non-incident time goes. Decide authority, communications, playbooks, logging and access in advance, because decisions made beforehand are the ones that don't stall the incident (Ch 7).
2. **Detect**: ongoing; produces an **Event of Interest (EOI)**. Hunt behavior (top of the Pyramid of Pain); keep only logs that serve a detection use case (Ch 8).
3. **Verify and Triage**: a new waypoint, both actions **concurrent**. Verify the EOI is a real incident worth a response; triage it against business priorities. Outcome: Continue / Stop / Defer (Ch 9).
4. **Response Actions Loop**: **Scope, Contain, Eradicate, Recover**, repeated, not linear, "until no new evidence of compromise is found" and both the team and decision makers are confident (Ch 10).
5. **Debrief**: closure, blameless AAR, two reports, an owned improvement plan, metrics (Ch 15).

Around all of it sit the **decision makers**: management, data owners, legal, executives. Use them for what matters most, what disruption is acceptable, and which obligations apply. Technically sound actions taken without them can be organizationally damaging (Ch 6).

### Why DAIR over PICERL / NIST 800-61 (Ch 5)
The classic models are a fine start but imply a linear flow. DAIR keeps their phases and adds two waypoints (Verify and Triage, Scope) plus the loop and explicit decision-maker coordination. Use DAIR's vocabulary when the team needs to iterate; map to NIST CSF 2.0 functions for governance reporting (Ch 20).

### Verify before you mobilize (Ch 9)
Prefer a fast, documented verification over a full-team response to every alert. Absence of CTI is not absence of threat; use CTI as one input. A clean verdict must say what was examined, with which tools, over which window, and what was unreachable. Do not sweep the enterprise during verification; that is Scope's job.

### Scope from every IOC (Ch 11)
Use each IOC and TTP to find more systems: critical assets first, then lateral expansion, then an environment-wide sweep. Re-scope on every loop pass. Containment may precede or run in parallel with scope when an active threat requires it.

### Contain on pre-agreed terms (Ch 12)
- Strategy is **passive, active or adaptive**, chosen from attacker awareness, dwell time, monitoring maturity and asset value.
- Immediate containment for data destruction, exfiltration, safety systems and regulatory clocks, via actions pre-approved in Prepare.
- **Contain simultaneously**; one-at-a-time isolation tips off the attacker.
- Prefer EDR isolation; capture memory before state-changing actions; DAIR default is isolate first, then collect.
- Identity order: invalidate credentials, end sessions, revoke tokens, block re-authentication.

### Eradicate with two tracks and a root cause (Ch 13)
Run a time-boxed **short-form investigation** (Steve Armstrong's "dirty kebab") that is just enough to decide removal, and a **long-form** forensic track in parallel that never blocks restoration. Find the root cause (Five Whys for one chain, Four P's fishbone for many) or the attacker returns through the same door. For domain compromise reset KRBTGT twice, then privileged and service accounts, then users. Rebuild for rootkits, firmware or identity-infrastructure compromise.

### Recover as risk management (Ch 14)
Eradication is never certain, so recovery manages residual risk: restore from a point before the attacker arrived, scan IOCs last, get system-owner sign-off, use phased recovery when confidence is limited, and keep enhanced monitoring (commonly ~30 days). Leadership owns timing; IR recommends and records.

### Know when to stop (Ch 10)
Iterate the loop when one of the five triggers appears (new IOCs, scope expansion, reinfection, evidence revelations, changed business or external obligations). Leave only on technical and business indicators plus a written, attributed exit decision with residual risk.

### Debrief to change something (Ch 15)
Blameless AAR within days to two weeks; separate plan failures from execution failures. Summary report of 1-2 pages plus a technical report. Frame recommendations as **executive levers** (Opportunity, Benefit, Cost, Time, Resources, Compliance, Protections) on an immediate / short / long-term roadmap. The attention window closes in about a month.

### Special cases (Ch 16-19)
- **AI**: sanitize inputs, verify outputs, evidence from deterministic tools, human approval for state-changing commands, record provenance.
- **Ransomware**: call the insurer early; restore to before the attacker's arrival; rebuild compromised identity infrastructure; decryption runs in parallel with rebuild, never instead of it.
- **Cloud**: identity-first scoping; snapshot before containment; IAM before compute in eradication; log gaps cannot be filled later.
- **OT**: safety first, engineering validates; contain at the IDMZ; "fight through" when shutdown is worse than the attack.

---

## Chapter Index

| # | Title | Key Frameworks |
|---|-------|----------------|
| [ch01](chapters/ch01-supply-chain-calamity.md) | Case Study: Supply Chain Calamity | supply chain interdiction, response mistakes |
| [ch02](chapters/ch02-introduction.md) | Introduction | need for IR, changing demands |
| [ch03](chapters/ch03-short-history.md) | A Short History of Incident Response | Morris worm, CERT, model lineage |
| [ch04](chapters/ch04-getting-started.md) | Getting Started | incident, EOI, IOC types, MTTD/MTTR |
| [ch05](chapters/ch05-models-and-limitations.md) | IR Models and Their Limitations | PICERL, NIST 800-61 r2/r3 |
| [ch06](chapters/ch06-dair-model.md) | A Dynamic Approach to IR | DAIR, waypoints, decision makers |
| [ch07](chapters/ch07-prepare.md) | Prepare Activity | authorization tiers, Four Cs, logging, exercises |
| [ch08](chapters/ch08-detect.md) | Detect Activity | Pyramid of Pain, hunting, beaconing |
| [ch09](chapters/ch09-verify-and-triage.md) | Verify and Triage | Continue/Stop/Defer, CTI in verification |
| [ch10](chapters/ch10-response-actions-loop.md) | Response Actions Loop | iteration triggers, exit decision |
| [ch11](chapters/ch11-scope.md) | Scope Activity | progressive scoping, timeline reconstruction |
| [ch12](chapters/ch12-contain.md) | Contain Activity | passive/active/adaptive, simultaneous isolation, cloud containment |
| [ch13](chapters/ch13-eradicate.md) | Eradicate Activity | dirty kebab, root cause, AD reset, persistence removal |
| [ch14](chapters/ch14-recover.md) | Recover Activity | restore point, owner acceptance, phased recovery |
| [ch15](chapters/ch15-debrief.md) | Debrief Activity | AAR, two reports, executive levers |
| [ch16](chapters/ch16-ai-acceleration.md) | Accelerating IR with AI | sanitize, verify, MCP guardrails |
| [ch17](chapters/ch17-ransomware.md) | IR for Ransomware | HumOR, RaaS, 3-2-1-1-0, decryption assessment |
| [ch18](chapters/ch18-cloud.md) | IR for Cloud Systems | control/data plane logs, identity-first scoping |
| [ch19](chapters/ch19-operational-technology.md) | IR for Operational Technology | Purdue, island mode, fighting through |
| [ch20](chapters/ch20-nist-csf-2.md) | Integrating DAIR with NIST CSF 2.0 | CSF functions, loop exit risk acceptance |

## Topic Index

- **3-2-1-1-0 backups** → ch07, ch17
- **AAR / after-action review** → ch15
- **AI in IR, MCP, shadow AI** → ch16
- **Authorization tiers, escalation paralysis** → ch07, ch12
- **BEC, victim by proxy** → ch13
- **Beaconing** → ch08, ch16
- **Cloud containment, IAM, snapshots** → ch12, ch18
- **Communication, Four Cs, briefings** → ch07, ch17
- **Containment strategy (passive/active/adaptive)** → ch12
- **Cyber insurance, breach coach** → ch07, ch17
- **DAIR model, waypoints** → ch06
- **Decision makers** → ch06, ch09, ch14
- **Dirty kebab, short/long-form investigation** → ch13
- **EOI, IOC, IOA** → ch04, ch08
- **Executive levers, reports** → ch15
- **Exit decision** → ch10, ch20
- **Hunting, Pyramid of Pain** → ch07, ch08
- **KRBTGT, AD reset, account recreation** → ch12, ch13
- **Logging and retention** → ch07, ch08, ch18
- **Memory capture** → ch12, ch13
- **MTTD / MTTR** → ch04, ch15
- **NIST CSF 2.0, SP 800-61** → ch05, ch20
- **OT, Purdue, island mode, SIS** → ch19
- **PICERL** → ch05
- **Ransomware, RaaS, decryption** → ch17
- **Restore point, phased recovery** → ch14, ch17
- **Root cause, Five Whys, fishbone** → ch13
- **Scoping, timeline, event record ID gaps** → ch11
- **Supply chain compromise** → ch01, ch13
- **Tabletops and exercises** → ch07, ch16
- **Verification outcomes (Continue/Stop/Defer)** → ch09

## Supporting Files

- [glossary.md](glossary.md): key terms with definitions
- [patterns.md](patterns.md): techniques and methods
- [cheatsheet.md](cheatsheet.md): decision rules, thresholds, tells

---

## Scope & Limits

Covers the book's frameworks and decisions, not its full text. 204 figures were not read; the DAIR diagram and tables appear only as the text describes them.

**Dropped by Lindy filter**: command listings and CLI walkthroughs (Velociraptor, Volatility, az/aws/gcloud, PowerShell, Hayabusa, pdfid), vendor console tours (EDR, GuardDuty, Defender, Okta), AI model and product comparisons, survey statistics, prices, dollar figures, and case-study plot detail. Each tool section keeps only the question the tool answered and the data it used. Regulatory deadlines are summarized; verify against current law.

**Known text inconsistencies** (in the source): the Ch 14/15 Lakewood case changes names and backup dates between chapters, and the Ch 15 AAR is introduced as "six core questions" while the step-by-step lists five. The Ch 20 worked example is a reconstruction of the pattern, not a case Wright narrates.
