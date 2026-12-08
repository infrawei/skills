# Chapter 7: Prepare Activity

## Core Idea
Preparation is where most of the team's non-incident time should go. It has three objectives: organizational readiness (policies, plans, authority, communications), team capability (skills, playbooks, relationships, tools, access, practice), and proactive prevention and detection (CTI, software management, hardening, monitoring, logging, asset knowledge). Decisions made in advance are the ones that do not stall an incident.

## Frameworks Introduced
- **Three preparation areas**: Prepare the organization; Prepare the incident response team; Proactive prevention and detection. Chapter ends with a three-part Step-by-Step checklist (8 + 8 + 12 items) mirroring these.
- **Policy / plan / playbook split**. Policy = what the organization decided (set by leadership: ransom, legal involvement, disclosure). Plan = who does what and when (roles, delegated authority, escalation, communications). Playbook = how to respond to a specific incident type or tool.
- **Prepared-option approach to management**. When: you need a policy decision. How: bring a drafted proposal (e.g., engage legal for confirmed incidents involving public disclosure, insurance claims or law enforcement) instead of asking an open "when do you want legal?"
- **Containment authorization tiers**. When: to remove "escalation paralysis". How: Tier 1 SOC/IRT (isolate endpoints, disable user accounts, block known-bad IPs); Tier 2 service owner (isolate servers/services, disable service accounts, broader firewall rules, activate IR retainer); Tier 3 executive (shut down production, isolate network segments, regulated or public-facing impact, engage law enforcement/regulators). Tier by impact, not seniority.
- **Four Cs of incident communication** (adapted from Simon Brown's C4 model): Coherent, Consistent, Concise, Converted (tailored to audience). Lead updates with what changed, impact, action needed.
- **RACI matrix** (Responsible, Accountable [one per activity], Consulted, Informed) plus an **IR authority matrix** (decision, authority, delegate, documentation required): eight sample decisions such as incident declaration, material containment, scope expansion, Response Actions Loop exit (technical closure versus residual risk acceptance), regulatory notification, post-incident improvement ownership, public communications.
- **3-2-1-1 backup rule**: three copies, two media, one off-site, plus one immutable or air-gapped copy.
- **Threat hunting program elements**: hypothesis catalog (ATT&CK-tied), target data sources, cadence, audit trail, feedback loop into detection rules.
- **Detection engineering activities**: rule development, testing (Atomic Red Team), tuning, coverage tracking against ATT&CK, lifecycle management.

## Key Concepts
- **Preparation paradox**: value is most visible when it is needed least; frame as risk reduction and measure with MTTD, drill performance and tabletop coordination.
- **Risk tolerance thresholds and classification criteria**: low/medium/high/critical, or level-0..n or color; factors are systems/users affected, data type, business impact, regulatory triggers, lateral movement potential. Broad matrix (InvGate priority matrix) suits seasoned responders; specific decision-tree rubric (CISA scoring) suits less experienced ones.
- **Incident communications plan**: channels, contact list, reporting SLAs, emergency communication plan (ECP) kept as one governed document, reviewed at least annually and exercised.
- **Cyber insurance**: carrier terms (breach coach, panel vendors, notification order) can shape response; carrier interest in minimizing claim cost can conflict with thorough remediation.
- **Dark periods**: gaps with no reliable evidence (misconfigured logging, short retention, deliberate log destruction) per Heather Barnhart.
- **Shadow IT**: SaaS and cloud bought outside procurement; find it via recurring billing and expense reports.
- **ASM (attack surface monitoring)**: asset inventory answers "what do we have?"; ASM answers "what can an attacker see?"
- **BAS (breach and attack simulation)**: automated, scheduled adversary simulation answering "did our controls detect and block it?"
- **Detection-engineering line to keep**: "A monitoring tool without well-maintained detection rules is an expensive log collector."

## Mental Models
- Use the prepared-option approach to spend management's time only on yes/no/adjust.
- Use impact (not seniority) to set who can approve an action.
- Think of packet capture versus flow data as "what exactly was sent" versus "who talked to whom, when, how much".
- Use CVSS with asset criticality, exposure, EPSS (probability of exploitation) and active-exploitation intelligence; CVSS alone ignores organizational context.
- A hardened-baseline deviation is itself an IOC (attackers must disable controls).
- Log for normal so you can find evil: baselines make anomalies visible.

## Anti-patterns
- Learning that policy is missing mid-incident (ransom, law enforcement, disclosure, who may take servers offline).
- Backup platform or chat tool authenticating against the same directory the attacker may control.
- Backup failures alerting one person; ransomware crews disable backups and wait for old ones to age out.
- A SIEM that is a "very expensive log sink": no analysts, no tuning, sources with no use case.
- Router-sampled flow data (often 1:1000 or coarser) treated as complete; firewall flow is usually unsampled.
- EDR gaps in third-party, legacy and cloud systems.
- Policy stored on attacker-accessible systems or shared during ransom negotiation; insurance carrier's breach coach treated as your own counsel.
- Documents never exercised (stale contacts, playbooks that assume contracts that no longer exist).
- Single-person institutional knowledge (the "Sarah's departure" tabletop inject).
- Keeping security.txt contact routed to a generic help desk.
- Full packet capture as default: expensive, defeated by TLS, PFS and post-quantum crypto.

## Reference Tables
Reporting SLA (sample, adapt labels):
| Impact | Initial report | Full report |
|---|---|---|
| Critical | 1 hour | 24 hours |
| High | 2 hours | 48 hours |
| Medium | 4 hours | 72 hours |
| Low | 2 days | 5 business days |

Regulatory clocks cited: GDPR 72 hours to the supervisory authority; SEC four business days after determining materiality; NIS2 24 hours early notice, 72-hour full report; CRA early warning 24 hours, notification 72 hours, final vulnerability report 14 days or incident report one month; PCI DSS report to acquiring bank and brands, forensic investigator typically required; DORA staged reports with a final one including RCA; HIPAA and US state breach laws vary. (Today: verify dates against current law; CRA reporting from Sept 2026.)

Asset inventory categories: hardware, software, data, cloud resources, network architecture, third-party connections, critical assets (keep an offline copy and a path to the authoritative owner).

Exercise cadence: monthly tabletop, quarterly technical drill, annual full-scale; contact lists reviewed quarterly; each playbook exercised at least yearly with a review offset about six months; policies reviewed annually.

Communication channel factors: authentication/MFA, confidentiality, mobility, retention, availability, access logging, thread clarity, data provenance, rich sharing. Keep a tested backup platform with independent authentication.

## Worked Example
Two cases. (1) Meridian Financial: new IR lead Dana meets IT ops, legal and HR monthly and includes them in quarterly tabletops. Exercises expose a stale vendor list, a 24-hour insurance notification clock, and HR termination procedures that conflict with evidence preservation. Seven months in, an analyst flags a senior accountant staging customer records; Dana calls HR (who reveals a pending resignation), then legal (evidence preservation, law-enforcement referral). Within two hours: remote access quietly disabled, data hold drafted, leave paperwork ready. (2) Warren Health: Isaac integrates a healthcare ISAC feed (STIX 2.1 indicators) into the NDR; 36 hours after the ISAC publishes a C2 IP, the NDR flags four-hour beaconing from a billing workstation. Isolated within an hour; a phishing attachment two days earlier had established persistence but no lateral movement or patient data access. The PowerSchool breach is the counterexample: breach ten days after detection (about 62 million students) with incomplete notification, no downstream communication toolkit, and a ransom payment whose deletion assurance proved false.

## Key Takeaways
1. Write containment authorization tiers, a RACI and an authority matrix before you need them, and test them with tabletop injects that force a containment decision.
2. Get the cyber insurance policy, add your IR firm to the panel, keep an offline copy, and have independent legal counsel.
3. Use immutable or air-gapped backups with separate credentials, and test restores against RTO and RPO.
4. Cover EDR fully, add Sysmon (tuned, e.g. SwiftOnSecurity baseline) where EDR is thin, and favor flow data, NDR and eBPF over blanket packet capture.
5. Fund detection engineering, threat hunting and adversary simulation (Atomic Red Team, then BAS) as ongoing practices.
6. Keep inventory plus ASM so scope is not limited to what you already knew; retain security logs 90 days to one year (longer for APT cases) and protect them from tampering.
7. Prove preparation's worth with drill performance, closed gaps, detection improvements and documentation currency; after a real incident, use the cost of the gap to get it funded.

## Connects To
Ch 1 (missing plan, supply chain), Ch 4 (MTTD/MTTR, EOI, IOC), Ch 6 (DAIR prepare waypoint, decision makers), Ch 8 Detect (detection tooling feeds it), later scope/contain/recover chapters (inventory, backups, authority matrix, playbooks), Ch 16 (AI-drafted policies, playbooks, tabletop scenarios). Standards: MITRE ATT&CK, STIX 2.1, RFC 9116 (security.txt), CIS Benchmarks/DISA STIGs, NIST CSF, ISO 27001, Sysmon, NetFlow/IPFIX/sFlow, Sigma.
