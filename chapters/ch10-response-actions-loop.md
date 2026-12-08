# Chapter 10: Response Actions Loop

## Core Idea
The Response Actions Loop is DAIR's core operating cycle: scope, contain, eradicate and recover are repeated as many times as it takes, because each pass reveals facts that demand another pass. New discoveries are expected learning, not failure. The loop ends on a documented, attributed decision, not when the team is tired.

## Frameworks Introduced
- **Response Actions Loop** (scope, contain, eradicate, recover). When to use: every verified incident. How: begin with scope usually, but contain may precede or run in parallel when an active threat requires it; sequence follows incident state, not a fixed order. Each iteration deepens each activity:
  - Scope: widen or narrow breadth (more hosts, new IOCs, missed lateral paths, data repositories).
  - Contain: from isolating hosts, blocking IPs and disabling accounts, to segmentation by lateral-movement pattern, application restrictions, and deceptive containment that keeps visibility.
  - Eradicate: from obvious malware and accounts to deep persistence, behavioral-monitoring backdoors, supply chain, living-off-the-land.
  - Recover: from backups, credential resets and patches to root-cause fixes, monitoring, policy and architecture changes.
- **Five iteration triggers**: (1) new IOCs from analysis, (2) scope expansion (an existing indicator reaches new systems, accounts, subsidiaries), (3) incomplete eradication or reinfection, (4) evidence-analysis revelations (memory forensics, earlier compromise dates, reverse engineering), (5) changing business priorities and external obligations (regulators, law enforcement, insurers).
- **Exit decision**: technical indicators plus business indicators plus leadership input, recorded in writing.

## Key Concepts
- **Iteration trigger**: any new information that changes understanding of scope, containment, eradication or recovery; treat every new fact as a candidate.
- **OODA contrast**: Boyd's loop optimizes one person's decision speed; the Response Actions Loop optimizes team-wide thoroughness at the process level.
- **Decision documentation**: what was done, when, who authorized it, and why.
- **Impact assessment**: business functions affected, users affected, revenue impact, workarounds, tracked across all four activities.
- **Documentation continuity**: link findings across iterations so one coherent narrative results.
- **Residual risk acceptance**: uncertainty leadership knowingly takes on at exit.

## Mental Models
- Use "iteration" instead of "failure": a single pass fails because understanding is partial.
- Think of the loop as the team's learning cycle; every pass should be more sophisticated than the last.
- Law enforcement or regulator contact can change the loop at any point (preserve a system, defer containment to observe, set notification deadlines).
- Tailor communication: executives get business impact, risk reduction and resource needs; IT and security get implementation, monitoring and validation detail; users get disruption, workarounds and timelines.

## Anti-patterns
- Linear single-pass response that eradicates only what the first report named.
- Treating a second cycle as proof of bad planning (the stakeholder-patience trap).
- Exiting by implied agreement instead of a named decision.
- Excessive documentation demands that slow active response, or none that survive shift handoffs.
- Ignoring team fatigue across iterations; no rotation or rest.
- Reconstructing impact data after closure, when memory fades and log retention expires.

## Worked Example
No single narrative. The chapter contrasts a linear response (one threat report leads to one fix and related threats are never found) with an iterative one (successive passes uncover multiple related threats). Concrete triggers it names: a PowerShell script found in a registry value prompts searching for the same registry change elsewhere; a service account found in marketing turns out active in finance systems holding regulated data; malware contained in one segment appears in a subsidiary acquired in a merger.

## Key Takeaways
1. Expect multiple passes; plan for them in budget, staffing and expectations.
2. Treat every new fact as a possible trigger and ask which of the four activities it changes.
3. Keep a decision log (what, when, who, why) plus an impact log, in an access-controlled central system.
4. Capture impact as it happens; regulators such as DORA expect incident impact and costs afterward.
5. Exit only when technical signs (no new IOCs in scoping, no attacker activity in monitoring, eradication verified, systems normal) and business signs (objectives met, risk acceptable, cost-benefit) agree.
6. Record the exit decision: decision-maker, indicators, residual risks accepted, date and time. Naming the person can improve the decision.
7. Rotate staff and explain progress to stakeholders each cycle.

## Connects To
Ch 9 Verify and Triage (entry gate); Ch 11 Scope, Ch 12 Contain, Ch 13 Eradicate, Ch 14 Recover (per-activity depth); debrief. External: Boyd's OODA loop, DORA (EU 2022/2554), cyber insurance conditions.
