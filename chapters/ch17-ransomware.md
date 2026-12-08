# Chapter 17: Incident Response for Ransomware

## Core Idea
Modern ransomware is multi-vector coercion (encryption, data theft, leaks, DDoS, harassment), not just encrypted systems. Layer ransomware-specific tactics on top of the generic DAIR waypoints. Preparation (identity/tier-0 hardening, attacker-proof backups, comms, tested recovery) decides the outcome; scoping must be whole-environment; recovery means rebuild and validate, not just decrypt.

## Frameworks Introduced
- **Attack differentiation (Table 51 indicators)** - When: during Verify/Triage, to decide comms and resourcing. How: encryption-only = rapid mass file modification, little prior attacker activity; data theft + encryption = long dwell, large outbound transfers, staging; extortion without encryption = threats citing stolen data, no encryption. Also consider pseudo-ransomware/wipers (no viable recovery path, no negotiation detail, decryption fails with valid keys).
- **Ransomware Scoping Checklist (Table 52)** - When: start of scoping, mandatory for outside responders. Categories: Incident Overview, Host Inventory, Host Data Sources, Network Data Sources, Security Systems, Cloud Logging (what exists, retention, backups unencrypted?, network diagrams?).
- **3-2-1-1-0 backup rule** - 3 copies, 2 media types, 1 off-site, 1 immutable or air-gapped, 0 errors on verified restore tests.
- **Decryption Assessment Process (8 steps)** - identify family; check resources (No More Ransom, vendor tools); validate tool vs. variant; test on samples and time it; plan execution; back up the encrypted data first; execute on dedicated systems with copies; validate and monitor. Run in parallel with backup restore/rebuild.
- **Exfiltration hunting (Table 53)** - archive artifacts (WinRAR ArcHistory, 7-Zip keys, password-protected 1-2 GB chunks), staging dirs (C:\Users\Public, C:\Perflogs, %TEMP%), transfer tools (rclone, WinSCP, FileZilla, Mega, cURL), deleted staging archives ($UsnJrnl, file system timeline).
- **Ransomware-specific metrics (Table 54)** - attacker dwell time, backup survival rate, data exfiltration confidence (high/medium/low/unknown), recovery method distribution (backup/rebuild/decrypt), encryption spread rate. Optional; pick a few and track consistently.

## Key Concepts
- **HumOR** - human-operated ransomware: hands-on-keyboard recon, privilege escalation, lateral movement, long dwell before encryption.
- **RaaS** - operators supply payload, infrastructure and negotiation platform; affiliates attack; revenue split (LockBit leak: 20/80, operators keep 20%).
- **IAB** - initial access broker selling footholds to affiliates; gap between compromise and encryption can be weeks or months.
- **Encryptionless extortion** - data theft only; response emphasizes notification, data classification, regulatory duties.
- **Multi-vector extortion** - encryption, data theft, leak-site posting, DDoS, harassment of execs/customers/regulators, combined for leverage.
- **Tier-0 assets** - domain controllers, IdPs, remote management, hypervisors, backup servers; what attackers use to push ransomware everywhere.
- **Holding statement** - pre-approved short message saying an issue is under investigation.
- **Break-glass accounts** - separately credentialed emergency access that works if SSO/IdP is down or untrusted.
- **Re-ransoming** - repeat extortion of a victim whose access or root cause was not eliminated, more likely after payment.

## Mental Models
- Use TTP-based detection, not hash IOCs, when payloads are built per victim (e.g., alert on unexpected vssadmin/wbadmin/bcdedit, not file hashes).
- Think of backups as insurance, not prevention: design them assuming the attacker holds domain admin.
- Use "can an attacker with domain admin destroy our backups?" as the tabletop test.
- Treat decrypted systems as compromised: decryption restores access to data, not a clean state.
- Treat a ransom payment as buying a promise from criminals, not a guarantee.

## Anti-patterns
- Scoping only to systems already encrypted.
- Backups reachable by domain admin credentials, push-based, or never restore-tested.
- Sharing unredacted ransom notes or screenshots: the victim ID opens the negotiation portal; leaks have made groups (Conti/JVCKenwood) end talks and publish data.
- Restoring from a point after attacker arrival (restore point must predate compromise, not just encryption).
- Restoring or reusing compromised domain controllers without rebuild.
- Optimistic recovery timelines; even with a decryptor, HSE (Conti) took about four months to restore critical services.
- Engaging forensics, outside counsel or remediation before notifying the cyber insurance carrier (costs may be denied).
- Understating breach scope in notifications (Blackbaud: delayed, understated disclosure, over $59M in penalties years later).
- Treating the response team as a resource to manage rather than people to support.

## Reference Tables
Ransom-process rules of thumb from the text: leadership briefings every few hours early, then daily; recovery updates daily then weekly. Recovery order: business criticality, then infrastructure dependencies (identity, DNS, network), data availability, regulatory deadlines, resources.

Rebuild (not restore) when: DCs or identity infrastructure compromised; backup integrity uncertain or may hold persistence; systems outdated (modernize); validating backups takes longer than rebuilding.

## Worked Example
Kadokawa (June 2024): BlackSuit hit the network, claimed 1.5 TB stolen, demanded $8.25M; compliance policy capped payment at $3M; Kadokawa paid about $2.98M in Bitcoin and BlackSuit leaked the data anyway (254,241 individuals exposed), likely amid group fragmentation. Stock fell over 20%; full service returned nearly two months after the attack. Lesson: payment does not close the data-exposure matter; keep notification templates and legal counsel ready for resurfacing.

## Key Takeaways
1. Prepare before anything else: pre-approved holding statements, a named spokesperson, a prepared Incident Commander, tested break-glass.
2. Harden tier-0, separate admin roles, phishing-resistant MFA for privileged access, monitor admin group and IdP changes. MFA alone does not cover AitM; reduce the value of stolen credentials (conditional access, PAM).
3. Make backups pull-based, network-isolated, immutable/air-gapped, on separate identity, and measure real restore times against RTO/RPO.
4. In triage, classify attack type, say what is known/suspected/under investigation, and plan weeks of response with outside legal, forensic and comms help.
5. Scope the whole environment, including data exposure and dwell time; hunt staging and exfiltration artifacts.
6. Check No More Ransom early, but expect modern families to be undecryptable; keep restore/rebuild running in parallel.
7. Plan for a long tail: regulatory timelines, insurance claims, stakeholder trust, and possible later leaks regardless of payment.

## Connects To
Ch 4 (metrics, MTTD/MTTR); Ch 16 (AI for defenders; chapter notes AI now lowers attacker skill barriers and runs attack phases); Part 2 DAIR waypoints Prepare, Verify/Triage, Scope, Eradicate, Recover, Debrief; Ch 18 (cloud backups and token attacks); Ch 19 (OT ransomware impacts). External: No More Ransom, CISA/ISACs, Veeam 3-2-1-1-0, breach rules (GDPR, HIPAA, NIS2, DORA, SEC 8-K).
