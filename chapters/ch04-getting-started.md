# Chapter 4: Getting Started

## Core Idea
Shared vocabulary and honest metrics come before process. Events flow constantly, a few become Events of Interest, evidence of real compromise becomes IOCs, and the organization's own policy decides what counts as an incident. Speed metrics (MTTD, MTTR) mean little without a quality counterweight.

## Frameworks Introduced
- **Event waterfall (analogy)**. When: explaining triage load. How: events cascade continuously; analysts watch the flow or the pool at the bottom (SIEM/log store); filter to Events of Interest; correlate EOIs into aggregate EOIs.
- **IOC taxonomy: atomic / computed / behavioral** (after Hutchins et al., Lockheed Martin kill chain paper). When: choosing detection depth. How: atomic = single data point (file name, registry key, URL, IP; few false positives, trivially automated); computed = derived (file hash, regex on command line); behavioral = combined analysis of behavior, events and other IOCs against a baseline of normal.
- **MTTD / MTTR** (see Reference Tables).
- **Quality score complement to MTTR**. When: any team measured on closure speed. How: reviewer scores each ticket 1-10 on depth of analysis, idle time, related-system scoping, documented root cause, premature closure.

## Key Concepts
- **Incident**: adverse event in a system/network, or the threat of one. Classes: malicious (this book's focus), accidental, environmental.
- **Pre-incident investigative state**: many regulated orgs delay declaring an incident because the label triggers notification clocks; response work may begin before declaration.
- **Event**: any observable occurrence, including non-digital (a user report, an admin's observation).
- **Event of Interest (EOI)**: an event that warrants investigation; the definition is organization-specific.
- **IOC**: evidence of a successful compromise, tied to an intelligence source.
- **IOA (CrowdStrike term)**: detection of attacker intent/behavior regardless of tool; Wright treats it as practically the same as a behavioral IOC.
- **Incident response vs incident management**: response is the technical work (detect, analyze, contain, eradicate, recover); management is coordination, communication, resourcing, governance, documentation, remediation tracking. They run in parallel; small orgs combine them.

## Mental Models
- Use "events are objective, interpretation is subjective": the same 40,592 failed logins with no success is an EOI at one organization and background noise at another.
- Single events say little; read them in context ordered by time, source and system.
- Use atomic IOCs for cheap known-bad matching, behavioral IOCs to catch new tradecraft.

## Anti-patterns
- Rewarding low MTTR alone; it pushes closing tickets over investigating them.
- Inconsistent definitions of "occurred" and "resolved" across teams.
- Forgetting to pause the ticket clock during external holds (IT SLAs inflate MTTR).
- Declaring everything an incident, or nothing.

## Reference Tables
| Metric | Formula / meaning | Notes |
|---|---|---|
| MTTD | total time to detect all incidents / number detected | occurrence time = earliest observed IOC; retrospective, revised as evidence arrives |
| MTTR | total time to respond and resolve / number resolved | define "resolution" per type; includes waits on others |
| Total | time from occurrence to resolution = MTTD + MTTR | |

Segment MTTR by incident type, severity (P0-P3), percentiles (P50, P90), and time-to-containment versus time-to-resolution.

## Worked Example
A WordPress audit-log query groups failed logins by IP over 24 hours and finds 40,592 failures from one address, and a second query for successful logins from that IP returns an empty set. Whether this is an EOI worth investigating depends on policy. Wright's Sigma rule for the FortiOS CVE-2024-55591 admin-creation log pattern shows a keyword-style (atomic/computed) IOC turned into a detection.

## Key Takeaways
1. Define incident, EOI and "resolved" in writing and apply consistently.
2. Track occurrence, detection and resolution timestamps from day one, even in a spreadsheet; start with 3-5 incident categories.
3. Pair MTTR with a quality score and track both over time.
4. Report MTTR by percentile and by stage; surface external dependencies.
5. Keep a retention period for events long enough for historical context.
6. Know where response ends and management begins, and who does each.

## Connects To
Ch 5 (models), Ch 6 (DAIR: detect, verify and triage), Ch 7 (metrics to prove preparation value, ATT&CK vocabulary, Sigma/SIEM), Ch 8 (detect). External: Sigma, NIST SP 800-61r3, SANS SOC Survey 2025 (half of orgs do not track MTTD/MTTR).
