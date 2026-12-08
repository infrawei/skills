# Chapter 14: Recover Activity

## Core Idea
Recover is not "remove containment and power things on". It is an orchestrated, validated return to production that balances restoration urgency against recompromise risk. Eradication certainty is never complete, so recovery is a risk-management exercise backed by enhanced monitoring. IR is usually Informed/Consulted (RACI); IT ops and system owners are Responsible/Accountable for execution.

## Frameworks Introduced
- **Recovery objectives** (six + metrics): pre-restoration verification, system validation testing, system owner acceptance, enhanced monitoring, coordinated production restoration, containment action removal, metrics capture. When: every recovery. How: run in this order; owner sign-off and monitoring precede the production cutover.
- **Pre-Restoration Verification Checklist** (Table 32). When: before any system returns. How: confirm root cause remediation; apply outstanding OS/firmware/app patches; verify persistence removal; confirm backup predates initial compromise; confirm rebuild used trusted media; confirm EDR/firewall/logging; run the IOC scan last so it reflects the final hardened config.
- **Phased vs Coordinated recovery**. Phased: restore small groups, validate between phases; use when eradication confidence is low, dependencies are few, or capacity is limited. Coordinated: parallel restore in one planned window; use when systems are tightly coupled, dependencies documented, and phased would extend impact unacceptably.
- **Recovery step-by-step** (7 steps): pre-restoration verification; validation testing; owner acceptance; enhanced monitoring; coordinated restoration (sequence, timing, strategy, coordination, cloud, user comms, data loss); containment removal; metrics capture and handoff to debrief.

## Key Concepts
- **Pre-restoration verification**: revalidates eradicate Step 8 exit criteria per system plus recovery-only checks (backup and rebuild integrity).
- **System owner acceptance**: business-side test plus written sign-off; establishes a baseline and transfer of accountability.
- **Enhanced monitoring**: elevated logging, IOC-specific detection rules, and a defined duration (thirty days is common practice, org-specific).
- **Recovery RACI**: IT ops/system owners execute; IR validates restore point, credential/config consistency, hardening, containment lifting, monitoring readiness.
- **Containment action removal**: incremental, per system, after validation; some measures (e.g. C2 DNS sinkhole) stay permanently.
- **Eradication verification uncertainty**: residual risk is irreducible; treat verification as an activity feeding go/no-go per step.
- **IR coordinator / technical project manager**: tracks sequence and handoffs; a Gantt chart expresses resource constraints in business language.
- **Handoff criteria**: explicit conditions to move restoration -> validation -> acceptance -> production.

## Mental Models
- Use phased recovery when you doubt eradication; the monitoring window is the practical test of eradication.
- Restore foundations first: AD, DNS, core network, then database/load-balancer dependencies, then apps. "When troubleshooting... always check DNS" (the DNS haiku).
- IR advises on timing; leadership decides. Record the recommendation and the decision if they overrule you.
- Documented owner sign-off is the defense against "it broke after IR touched it".

## Anti-patterns
- Restoring from a post-compromise backup or snapshot.
- Applying no patches to systems that sat offline for weeks.
- Running the IOC scan before final patching/hardening.
- Enabling verbose auditing (Event 4688, auditd execve) without sizing log forwarding.
- Overpromising restoration times to users; IR team messaging users directly instead of communication leads.
- Removing containment before the system is validated, or all at once.
- Letting business pressure skip validation without a written record of who decided.

## Reference Tables
Enhanced monitoring sources (Table 33), durable ones: Windows Security log (4624/4625/4672/4648 logon and privilege; 4720/4722/4738/4728/4732 account and group changes; 4697/4698 service and scheduled task creation; 4719 audit policy change; 1102 log cleared; 4769 Kerberos ticket; 4662 object access); PowerShell 4104 script block / 4103 module logging; Sysmon 1, 3, 7, 8, 9, 17-18, 19-21, 22; Linux auditd + auth.log; CloudTrail / Azure Activity and Sign-in / GCP Cloud Audit Logs. Linux auditd starter rules: watch /etc/passwd, shadow, group, sudoers, sshd_config, authorized_keys, hosts, resolv.conf with `-w ... -p wa -k <key>`, plus `-a always,exit -F arch=b64 -S execve -k exec`. Windows: `auditpol /set /subcategory:... ` for Logon, Process Creation, Account Lockout, group/user account management; verify with `auditpol /get /category:*`.

## Worked Example
Lakewood Health Systems, ransomware on domain controllers at three sites. Initial access via vulnerable VPN appliance eighteen days before encryption; attackers also encrypted the primary backup repository, leaving only weekly snapshots synced to an offline archive. Responder's decisions:
1. Timeline vs backups: newest backup (7 days old) was post-compromise; the two-week-old one already had attacker AD access; only the three-week-old (Nov 20) predated all activity.
2. Pre-restoration: test-restored NTDS.dit to an isolated VM, confirmed VPN patched, service credentials rotated, IOC scan clean, documented.
3. Phase 1: PDC emulator first; the team verified the core domain services and replication health, and the domain owners turned on Kerberos and credential-validation auditing.
4. Phase 2: secondary DCs one at a time, `repadmin /replsummary` between each. Stale computer objects from the old backup were documented for IT to recreate, not allowed to delay DC restore.
5. Phase 3: AD-dependent servers (RADIUS, CA, clinical) with owner acceptance; workstations rebuilt from gold images, user data from unaffected shares. A service account rotated after the backup date broke the radiology app; enhanced DC logging exposed the failed auths; vendor reset cost one day. Total eight days.
Lessons carried to debrief: immutable/air-gapped backup tier (3-2-1-1-0, 90+ days of protected weeklies), complete service account inventory with rotation dates, pre-staged gold images, authentication dependency in BCP.

## Key Takeaways
1. Pick the backup/snapshot from the incident timeline, not from recency; prove integrity by test restore.
2. Run IOC scanning last, after patching and hardening.
3. Get owner acceptance and sign-off in writing before cutover.
4. Turn on elevated logging and IOC-specific detections for roughly thirty days; confirm logs actually arrive.
5. Restore in dependency order (AD/DNS first), phased unless dependencies force coordination.
6. Remove containment per system, log each removal, and decide which controls become permanent.
7. Capture per-system timestamps, issues, and hours while fresh, and hand them to debrief Step 3.

## Connects To
Ch 12 Contain (containment inventory), Ch 13 Eradicate (Step 8 exit criteria, root cause), Ch 15 Debrief (Step 3 consolidation, AAR), Ch 7 Prepare (backups, gold images, comms templates). External: NotPetya/Maersk (150 DCs wiped, one surviving DC backup in Ghana, rebuild via parallel teams and out-of-band comms), AWS us-east-1 Dec 2021 DNS outage, 3-2-1-1-0 backup rule, UAT.
