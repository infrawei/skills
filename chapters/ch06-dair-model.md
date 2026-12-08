# Chapter 6: A Dynamic Approach to Incident Response

## Core Idea
DAIR (Dynamic Approach to Incident Response, pronounced "dair") replaces start/stop steps with waypoints, outcomes and actions that recur and overlap, adds two new waypoints (verify and triage, scope), wraps contain/eradicate/recover in an iterative Response Actions Loop, and keeps decision makers involved throughout.

## Frameworks Introduced
- **DAIR waypoints**. Prepare, Detect, Verify and Triage, then the Response Actions Loop (Scope, Contain, Eradicate, Recover), then Debrief.
  - Prepare: make the Incident Response Team (IRT) ready.
  - Detect: threat hunting, incident discovery and preparation efforts; yields an Event of Interest (EOI).
  - Verify and Triage: verify the EOI is truly an incident and one worth responding to given organizational priorities; triage prioritizes by organizational objectives. Both actions happen concurrently because both need decision-maker input.
  - Scope: use TTPs and IOCs from detect and verify to find affected systems and potential impact (e.g., a phishing lure's domain reveals other systems touched).
  - Response Actions Loop: iterate contain, eradicate, recover, feeding new findings back into scoping. Repeat "until no new evidence of compromise is found" and IR team and decision makers are confident the incident is addressed.
  - Debrief: assess strengths and weaknesses of affected systems and of the response; capture metrics over time.
- **Coordinating with Decision Makers**. When: all waypoints. How: seek insight from stakeholders, management and executives on critical systems and data, acceptable disruption, regulatory/contractual obligations, notification requirements, thoroughness versus continuity.

## Key Concepts
- **Waypoint / outcome / action**: replace "steps"; detection continues while others happen; later findings can send you back.
- **Response Actions Loop**: not a sequence; an iterative analysis function using contain, eradicate, recover as needed with scoping integrated.
- **New waypoints**: verify and triage; scope (not explicit in PICERL or NIST).
- DAIR still embraces PICERL/NIST elements; it reshapes them.

## Mental Models
- Think of incident response as a set of overlapping, recurring actions, not a staircase.
- Use verify before mobilizing; use triage to decide where scarce effort goes.
- Use business context to choose methods, not just order.

## Anti-patterns
- Giving all compromised systems the same priority and imaging everything at once.
- Treating technical soundness as sufficient; actions that are right technically can be organizationally damaging.
- Exiting the loop on the first clean scan.

## Worked Example
IOCs found on 15 systems: 5 production database servers (about $500,000 revenue per hour; downtime triggers customer SLA notification) and 10 finance workstations (quarterly close in two weeks, no customer data, internal financial records). After consulting decision makers: live-response forensic collection on the databases with containment in a brief low-traffic maintenance window; network segmentation on the finance workstations with disruptive forensics deferred until after close. Loop example: one host contained after an unauthorized account IOC; analysis finds a malicious scheduled task; scoping then finds other hosts with similar tasks; only then eradicate and recover.

## Key Takeaways
1. Always verify and triage before committing the team.
2. Feed every analysis finding back into scope.
3. Loop until no new evidence and decision makers are confident.
4. Get business priorities from decision makers early and keep asking.
5. Debrief also covers the affected systems, not only the team's process.

## Connects To
Ch 1 (what a loop would have caught), Ch 4 (EOI, IOC, MTTR), Ch 5 (gaps DAIR addresses), Ch 7 Prepare, Ch 8 Detect, and the later chapters per waypoint; Ch 7 authority matrix includes Response Actions Loop exit decisions.
