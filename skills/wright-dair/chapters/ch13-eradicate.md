# Chapter 13: Eradicate Activity

## Core Idea
Eradicate removes the attacker's presence and undoes their changes. It stops short of full recovery: it builds the understanding that makes Recover safe. Contain stops ongoing activity; Eradicate takes away access. Rebuilding without a root cause invites recompromise through the same vector, so investigate first, but run only as much investigation as the removal decision needs. Eradication is iterative: new IOCs or persistence found here feed another turn of the DAIR response actions loop.

## Frameworks Introduced
- **Short-form vs long-form investigation (parallel tracks)** - When: always during Eradicate. How: short-form is time-boxed analysis of contain-phase evidence, just enough to answer what the attacker did, how they got in, where else they are, and what must go so they cannot return (the "dirty kebab" idea: quick, imperfect, sufficient). Long-form (deep-dive forensics) continues in parallel for regulatory, legal, insurance and CTI needs; scope it with legal, compliance and risk management, ideally agreed in Prepare. Never hold restoration for the long-form track.
- **Five eradication questions** - Initial access vector (closed?), credentials compromised (rotated?), other systems accessed (also eradicated?), persistence mechanisms (all found and removed?), enabling vulnerability (patched?). Investigation exists to answer these.
- **Root cause analysis with the four P's** - When: any incident, to find what to fix rather than whom to blame. How: define the effect; group causes under People, Process, Product, Policy; fill each with findings; assign remediation per cause; prioritize changes that fix several causes. Categories overlap and are a brainstorming aid, not a strict taxonomy. Render as a fishbone (Ishikawa) diagram with the four P's instead of the classic six M's.
- **Five Whys** - Alternative to fishbone: ask "why?" about five times (3 to 7 is fine) down one causal chain. Use for a clear single primary cause, small team, low documentation overhead. Use fishbone when several parallel factors exist, stakeholders need a visual, or a cross-functional team is involved.
- **Eradication action categories** - Persistence removal, account/access remediation, credential rotation, system restoration, vulnerability remediation, defense-in-depth controls.
- **Persistence removal procedure** - Inventory mechanisms (type, system, path/registry location, processes) and document before removing (hashes, screenshots); order removal by dependency (kill watchdogs first); re-run the same enumeration to verify; keep monitoring for reappearance (a return means a missed component or reinfection).
- **Phased AD credential reset (tier model)** - Phase 1 Tier 0/1 privileged accounts (and cut unauthorized group members first); Phase 2 service accounts and identity infrastructure (Entra Connect, AD FS, AD CS); Phase 3 general users, staged, helpdesk warned. Then krbtgt twice, DC machine accounts, trust passwords.
- **Targeted removal vs rebuild** - Decide on severity, system criticality, availability of verified-clean sources.

## Key Concepts
- **Differential analysis** - Compare a known-good baseline to current state (services, processes, tasks, accounts, IaC vs deployed) to cut data down to what is new or changed.
- **IOC / EOI** - Indicators of compromise and events of interest, hunted across endpoints via telemetry tools.
- **LOLBins** - Legitimate system (or allowlisted third-party) binaries abused by attackers; defend with behavioral detection, not file deletion.
- **Fileless malware** - Memory-resident code; a reboot clears it but not the persistence mechanism that reloads it.
- **RMM abuse** - Legitimate remote-management tools (AnyDesk, TeamViewer, ScreenConnect) used as persistence; access runs through the vendor's cloud, so blocking needs removal or vendor revocation.
- **Golden Ticket / krbtgt** - Forged Kerberos tickets survive user password resets until krbtgt is reset; krbtgt keeps password history of two, hence two resets.
- **Boundary vs internal software** - Edge appliances (privileged vantage point) vs libraries and internal apps (attacker must move laterally).
- **Victim by proxy** - BEC where the supplier's mailbox is compromised and the victim's own systems show nothing.
- **Compensating controls** - Segmentation, virtual patching, monitoring for unpatchable systems; temporary, treated as technical debt.
- **Cloud control plane** - Management APIs/IAM where attackers persist in ways that survive rebuilds.

## Mental Models
- Use short-form when the question is "what must I remove to trust this system?"; use long-form when evidence standards, litigation or learning are the goal.
- Root cause analysis is about "what to fix," which is often not the person or the single obvious symptom. A weak password found one failure; the analysis found six missing controls.
- Passwords are not sessions: a password reset or account disable does nothing to existing tokens, sessions, OAuth grants, PATs or cached credentials. Revoke those explicitly.
- Think of identity as the persistence layer that outlives hosts: OAuth apps, mailbox rules, delegation, IAM roles, trusts and federation all survive both password resets and rebuilds.
- Remediate the trusted source first (IdP or trusted forest), then downstream environments.

## Anti-patterns
- Wipe-and-restore without root cause, then reinfection.
- Treating the endpoint-detected malware as the whole incident; memory analysis often shows lateral movement the alert missed.
- Blaming the visible actor; stopping at the first cause.
- Resetting passwords only (no session/token/OAuth revocation); mass single-step AD reset; one krbtgt reset.
- Resetting from an unverified-clean admin workstation: that hands new credentials to the attacker.
- Deleting a backup-restore target without confirming the backup predates compromise.
- Deleting replaced Tier 0 accounts instead of disabling and quarantining them (loses forensic evidence); deleting old API keys before new ones are deployed.
- Relying on a WAF as the fix; leaving compensating controls permanent.
- Hardening without updating the CMDB and change records, so routine ops re-enables settings.
- Spending days on an uncommon sample when it is not in VirusTotal, heavily packed, and the team is stuck: engage a specialist or retainer early.

## Reference Tables
Investigation technique by question (tools are examples; the data source is the durable part):
| Question | Source / technique |
|---|---|
| What did the attacker do over time? | Logs; Sigma rules (Hayabusa on EVTX); SIEM pivots |
| Is this host changed? | Live investigation plus differential analysis |
| Which other hosts show this IOC? | Endpoint telemetry hunt (Velociraptor, GRR, Osquery) |
| What was running, injected, connected? | Memory (Volatility, MemProcFS); process dumps for a single suspect |
| Who talked to whom, what left? | Flow data/VPC flow logs, DNS, proxy, firewall; PCAP degraded by TLS |
| What does the sample do? | Static (hash, strings, PE imports), dynamic (snapshot, monitor, run, review), sandbox |

Linux persistence checklist: at jobs, cron, git hooks, ld.so.preload/LD_PRELOAD, kernel modules, PAM, package-manager hooks, authorized_keys, sudoers, SUID/SGID, shell rc/profile, systemd units, udev rules.
Windows: Run keys, scheduled tasks, services, WMI subscriptions, startup folders, GPO scripts (enumerate with Autoruns; export before changing). Web shells: standalone, embedded, or config-level (php.ini auto_prepend_file); restart the web server afterward.

## Worked Example
Greystone Manufacturing: EDR flagged one process and C2 traffic on a senior engineer's contained workstation. Analyst Maya Rodriguez suspected more because the user held ICS designs and supplier pricing. From the whole-system memory image she found rundll32 spawned by svchost (injected PE via malfind, C2 to 123.188.115.243) and a fake smss.exe (parent PID 1, in C:\Windows\Fonts) holding SMB and RDP sessions to a file server and an engineering server. Its command line was encoded PowerShell (second-stage loader) and its handles showed a Run key plus the sensitive document folders. Output: kill two processes, remove update.dll, smss.exe and the Run key; scope two more servers; test for exfiltration. A cleanup became a multi-system incident.

## Key Takeaways
1. Answer the five eradication questions before removing anything; time-box that work and run long-form forensics in parallel.
2. Do root cause analysis (four P's fishbone or Five Whys) for what to fix, and feed the fixes to recover.
3. Document and baseline each persistence item, remove in dependency order, verify with the same enumeration, then watch for return.
4. Revoke sessions, tokens, OAuth grants, PATs, API keys and mailbox rules, not just passwords; rotate API keys new-before-old.
5. After a DC/DCSync-level AD compromise: tiered reset, krbtgt twice (wait at least max ticket lifetime, default 10h, or 24-48h if offline systems; verify repadmin replication), child domains before parent, DC machine accounts, trust passwords, remove unconstrained delegation. Create new Tier 0 accounts and disable/quarantine old ones when the attacker could have modified account objects.
6. Rebuild instead of clean for rootkits, kernel or firmware compromise, or uncertain scope, if a verified-clean source exists.
7. Patch the exploited CVE first (check CISA KEV), then scan for the same flaw elsewhere, then harden and update the CMDB.

## Connects To
Ch 12 Contain (supplies evidence, known-compromised credential and session revocation done there; Eradicate extends to the expanded scope); Scope (canonical attack timeline, Eradicate annotates it); Ch 14 Recover (backup validation, data-loss handling, production validation; handoff documentation); Ch 7 Prepare (legal evidence standards, change-bypass authority, CIS hardening); Debrief (converts eradicate-phase gaps into improvements). External: Sigma, Windows event 4768 (Kerberos TGT) monitoring, MITRE ATT&CK, CISA KEV/CVE, CIS Benchmarks, Microsoft tier model.
