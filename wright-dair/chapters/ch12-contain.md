# Chapter 12: Contain Activity

## Core Idea
Containment is the inflection point from understanding the incident to acting against it. It has two jobs that pull against each other: stop the attacker's activity and preserve evidence. Modern estates (cloud, SaaS, remote workers, identity-centric) mean "unplug it" is rarely an option. Containment is chosen by strategy (passive, active, adaptive), timed by pre-agreed triggers, executed simultaneously across layers, then validated.

## Frameworks Introduced
- **Passive / Active / Adaptive containment**. Passive: limit damage without alerting the attacker (monitoring, honeypots); uncommon today, narrow use (commodity malware on low-value assets, controlled deception), expect to move to active on first sign the attacker knows. Active: decisive action (segmentation, system isolation, service disruption), accepting the attacker may accelerate. Adaptive: progressive restrictions and deceptive containment, escalating with attacker behavior and new intelligence.
- **Containment strategy factors (Table 16)**. Active required: data destruction or ransomware underway, regulated data on a compliance clock, safety-critical or high-availability system at risk. Active strongly favored: attacker shows awareness of defenders; short dwell time with immature monitoring. Adaptive strongly favored: long dwell time with mature monitoring; adaptive preferred when scope or attacker sophistication is unknown. Passive possible: commodity malware on a low-value asset, or a controlled deception environment.
- **Immediate containment triggers (Table 17)**: active data destruction, data exfiltration, safety or critical systems, regulatory timelines (HIPAA, PCI DSS, GDPR, NIS2, DORA, CRA). Leadership should map each trigger to a pre-approved action during Prepare.
- **Terminate or monitor**: end access now versus watch to learn; high-value, safety-critical or regulated targets lean immediate, strong backups and forensics allow longer monitoring.
- **Layered implementation**: network, host, application, identity.
- **Identity containment order**: invalidate credentials, then terminate sessions, then revoke refresh and persistent tokens, then conditional access to block re-authentication.
- **Prioritized collection / "isolate first, then collect"**: DAIR's default, adjustable per organization (see anti-patterns).

## Key Concepts
- **Simultaneous isolation**: contain all known compromised systems within a narrow window.
- **EDR isolation**: network quarantine that keeps the responder's management channel.
- **DNS sinkhole**: point attacker domains at an internal quarantine host to cut C2 and log attempts.
- **Session-vs-credential window**: time between password reset and session kill is residual attacker access; make it an SLA.
- **Back-channel logout**: IdP-initiated session termination across service providers; rarely supported; require it in RFPs (draft IETF Global Token Revocation).
- **Cloud security demarcation**: which containment actions the customer controls versus the provider. Verify per product, not per IaaS/PaaS/SaaS label.
- **Termination protection / deletion lock**: cloud control that blocks destroying evidence.
- **Clone-then-terminate**: event-triggered copy into a forensic account before an instance is removed.
- **Deny-and-log function**: replace a compromised serverless function's code with a handler that returns 403 and logs the event.

## Mental Models
- Use simultaneity: sequential isolation tips the attacker off and gives time to escalate or detonate.
- Think identity as the perimeter: in cloud and SaaS, credentials, tokens and consent grants are the persistence, so contain them first.
- Use quiet, coordinated containment before killing processes when adversary behavior is not understood (watchdogs respawn malware; human-operated ransomware groups have accelerated encryption on detection).
- A management plane can become the attack path (Stryker: attackers abused Intune to mass-wipe devices). Plan out-of-band comms and offline procedures.
- When the compromise is in a partner's systems (MOVEit, FNBO via PBI), contain at your own access boundaries: revoke API tokens, stop data feeds, assess exposure, coordinate externally.
- A host investigation is still warranted for BEC; infostealers and session-cookie theft often start on the endpoint.

## Anti-patterns
- One-at-a-time isolation; ignoring the credential-to-session gap.
- Resetting passwords but leaving refresh tokens, offline tokens, stateless JWTs without a deny list, or app-local sessions.
- Cutting internet access before credential revocation completes (cloud IdP cannot push updates; caches stay valid).
- Isolating a host before capturing connections when no flow, Sysmon or NDR data exists.
- Deleting a compromised service account instead of disabling it (destroys evidence; Sarah removed RBAC bindings and annotated it).
- Trusting tags attackers can edit; no RACI or tamper-resistant tag-change logging.
- Relying on WAF as a long-term fix; sinkholing a broad hosting domain (vercel.app); assuming DNS sinkholes work against DoH or hardcoded IPs.
- Revoking a user's credentials but leaving AI agent or MCP service principals and API keys active.
- Leaving temporary containment accounts undocumented.

## Reference Tables
| Token | Lifetime | Revocation | Risk |
|---|---|---|---|
| OAuth access | short (~1 h) | authorization server API | low |
| OAuth refresh | months | IdP token management | high |
| OAuth offline access | months or indefinite | IdP; may be app-specific | high |
| SAML assertion | minutes | expires; clear SP caches | medium |
| JWT | configured | none native; deny lists per resource server | high |

Containment validation channels (Table 24): network (C2 resumption, new tunnels), process (respawned malware, new persistence, odd parents), logs (failed auth, privilege escalation, unusual file access). Compare before and after; confirm activity stopped rather than shifted.

Cloud quick references: Table 21 (termination protection) and Table 22 (isolate via Security Groups/NACLs, NSGs, VPC firewall rules; snapshots; deletion locks); tag sets in Tables 19 and 20 (status, case ID, contained date, owner, evidence preserved). Remote-worker challenges (Table 23): shift to endpoint controls, MDM/MAM for BYOD, per-user VPN policies, ship replacement devices.

## Worked Example
**The Ransomware Rapid Response.** A desk analyst took a call about corrupted spreadsheets and a ransom note, escalated to Priority 1 under the playbook, isolated the laptop with EDR (management channel kept), verified status, disabled the user's identity account, revoked sessions and refresh tokens, timestamped everything, and handed off to the IR team, all in about ten minutes. 247 local files were encrypted; network shares were not reached.

**The Multi-Tenant Credential Exposure** (decision): an exposed read-only Kubernetes dashboard leaked secrets for three customers; cloud logs proved use of only one. The lead still got approval to disable all three accounts' keys at once, because the attacker had viewed all three. Then she tagged and termination-protected the two attacker-launched instances, snapshotted volumes, applied a quarantine security group (SSH from the IR jump box only, no egress), disabled the service account by removing RBAC bindings, and set alarms for key reactivation.

## Key Takeaways
1. Decide strategy with criteria written before the incident; the trigger-to-action map belongs in Prepare.
2. Contain simultaneously, with network, endpoint, identity and application teams on one clock.
3. Order identity actions: credentials, sessions, refresh tokens, conditional access; measure the gap. Create a session-type checklist in advance.
4. Prefer EDR isolation; use sinkholes with awareness of DoH and BYOD limits.
5. In cloud, verify demarcation, lock identity first, tag, protect, snapshot, and restrict who can change the tags.
6. Capture volatile data by your own data availability: with robust external telemetry isolate first; without it, collect connections before isolating.
7. Validate over time through network, process and log channels; document rationale, timestamps, alternatives, impact and chain of custody.
8. Pass new scoping needs back to Scope; send control-gap feedback to debrief.

## Connects To
Ch 7 Prepare (trigger map, RACI for tags, SLAs, AI integration inventory, remote-worker procedures); Ch 11 Scope (input; new findings re-trigger it); Ch 10 Response Actions Loop; Ch 13 Eradicate (KRBTGT and deeper credential remediation, artifact interpretation); Ch 14 Recover; cloud, OT and AI chapters. External: HIPAA, PCI DSS, GDPR Art. 33, NIS2, DORA, CRA, FIDO2, Sysinternals, WinPMEM/LiME.
