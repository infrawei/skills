# Cheatsheet: deciding like Wright

## Decision rules
- When an event might not be an incident, verify and triage with decision makers before committing the team, because a response diverts resources and degrades systems.
- When you find one IOC, scope outward from it before eradicating, because a single-host view misses the incident.
- When the attacker is on several hosts, contain them all in one window, because one-at-a-time isolation alerts the attacker.
- When data destruction, exfiltration, safety systems or a regulatory clock is in play, contain immediately with the pre-approved action.
- When monitoring is mature and dwell time is long, prefer adaptive containment; when the attacker knows you are there, go active.
- Isolate first, then collect (DAIR default); capture memory before any state-changing action. Without alternate telemetry, collect connections first.
- Rebuild instead of cleaning for rootkits, kernel or firmware compromise, and when DCs or identity infrastructure were compromised.
- Treat decrypted systems as compromised until validated or rebuilt.
- Restore from a point before the attacker arrived, not before the encryption.
- Contact the cyber insurance carrier as early as possible, before engaging forensics firms or counsel, or costs may be denied.
- In BEC, do not wait for the supplier: bring in law enforcement and the bank fast; fund recovery drops sharply after 72 hours.
- In cloud, restrict exposed storage first, then investigate; snapshot before containment; revoke sessions as well as rotating keys; review IAM before compute.
- In OT, confirm process state with engineering before restricting anything; contain at the IDMZ.
- Leadership owns timing calls; IR recommends and records the decision, including overrides.
- Leave the loop only on written technical + business indicators and an attributed decision.

## Response Actions Loop: iterate again when
1. New IOCs come out of analysis.
2. An existing indicator reaches new systems, accounts or subsidiaries.
3. Eradication was incomplete or the host is reinfected.
4. Deep analysis moves the timeline (earlier compromise, memory findings, reverse engineering).
5. Business priorities or external obligations change (regulator, law enforcement, insurer).

## Containment choice
| Situation | Strategy |
|---|---|
| Ransomware or destruction underway, compliance clock, safety system at risk | Active (required) |
| Attacker aware of defenders; short dwell, immature monitoring | Active (favored) |
| Long dwell, mature monitoring; scope or sophistication unknown | Adaptive |
| Commodity malware on low-value asset; controlled deception | Passive possible |

## Thresholds and defaults
| Item | Default |
|---|---|
| KRBTGT reset | twice, wait at least max ticket lifetime (10 h default) between |
| Enhanced monitoring after recovery | ~30 days, scaled to severity |
| AAR | within days to 2 weeks, blameless |
| Summary report | 1-2 pages |
| Executive presentation | within 1-2 weeks, ~1 hour |
| Decisions summary | 24-48 h after presentation |
| Follow-up review | 30-90 days |
| Exercises | monthly tabletop, quarterly drill, annual full-scale |
| Security log retention | 90 days to 1 year, longer for APT concerns |
| MTTR reporting | by type, severity, P50 and P90; never MTTR alone |
| Patch priority | CVSS + EPSS + asset criticality + exposure + active exploitation |
| Ransomware briefings | every few hours early, then daily |

## Tells
- Responders asking "who can approve taking this offline?" means authorization was not set in Prepare.
- A clean verdict with no list of what was examined is not a verdict.
- Reinfection after rebuild means root cause was skipped.
- Gaps in Windows event record IDs mean someone deleted logs.
- A monitoring tool without maintained detection rules is an expensive log collector.
- "Under investigation" for days with no next-update time erodes executive trust: brief known / suspected / under investigation, plus when you will know more.
