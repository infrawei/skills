# Chapter 18: Incident Response for Cloud Systems

## Core Idea
In the cloud the identity is the perimeter and the API is the attack surface. Visibility exists only if the customer turned it on beforehand (shared responsibility), and attackers persist through IAM, images, functions and network config rather than host implants. Response adapts DAIR with: logging and pre-provisioned permissions in Prepare, identity-first scoping, isolate-don't-terminate, and API-level eradication across all regions.

## Frameworks Introduced
- **Control plane vs data plane logging (Table 56)** - When: Prepare and Scope. Control plane (IAM, admin, resource management events) is on by default; data plane (object reads, OS/flow logs, queries, token and session activity) is off by default. Control plane shows what was configured, data plane shows what was done with it.
- **Responder permission model** - global read-only for all responders (AWS SecurityAudit, Azure Security Reader, Google Security Reviewer); a dedicated forensics account/project/subscription with elevated rights only there; write actions via one of: automated service accounts, just-in-time elevation (Azure PIM, IAM Identity Center, IAM Conditions), or alerted break-glass accounts with post-incident review (Table 55).
- **Cloud scoping sequence** - (1) compromised identities (users, keys, service accounts, AWS roles); (2) effective permissions, including inheritance and policy evaluation; (3) affected resources and metadata-service credential paths; (4) network connectivity to other clouds, orgs or on-prem.
- **AWS policy evaluation order** - explicit deny anywhere wins; then SCPs, resource-based, identity-based, permission boundaries, session policies. Admin on paper may be blocked in practice.
- **VM isolation pattern** - keep the VM running, deny all in/out except a forensics subnet, flow logs on, snapshot first.
- **Persistence review by layer** - IAM first, then compute/workloads, then networking.
- **Automated response** - detection triggers a function that isolates the host, enables flow logs and snapshots volumes; same steps scripted for manual use.

## Key Concepts
- **Management/control plane** - the API layer for identity, administration and resource lifecycle.
- **Data plane** - activity inside resources (objects, queries, OS processes).
- **Lag time and retention** - delays before logs arrive, and how far back they exist (e.g., Entra ID audit/sign-in logs 30 days premium, 7 days free).
- **Instance metadata service** - lets a VM obtain role or service-account credentials; a compromised workload can pivot to the management plane.
- **Role assignment / binding** - Azure ties identity+role+resource; Google binds member to role on a hierarchy level; permissions inherit downward.
- **Session token theft** - bypasses MFA and login-event detection; revoking credentials does not kill live tokens.
- **CSPM** - posture management showing exposure and over-broad permissions across providers.
- **Cloud-native detection** - GuardDuty (AWS), Defender for Cloud (Azure), Security Command Center (Google); today these are the built-in starting points.

## Mental Models
- Use "identity first" scoping: what can this identity reach, after inheritance, SCPs and boundaries?
- Think of cloud persistence as API-level, not host-level: faster to plant, invisible to endpoint tools.
- Treat cross-cloud identity federation (one Entra ID/Okta across clouds) as automatic scope expansion until proven otherwise.
- Treat billing and budget alerts as legitimate detections: cryptomining on GPU instances in unused regions often surfaces as the bill.
- Use cloud itself for IR: infrastructure-as-code forensic workstations per case, object-lock WORM evidence storage, flow logs, containerized Velociraptor.

## Anti-patterns
- Terminating a compromised instance before snapshotting (volatile data gone).
- Rotating credentials without revoking active sessions (AWS: deny-before-time inline policy; Azure: revoke sessions in Entra ID; Google: invalidate OAuth tokens).
- Concluding from CloudTrail/Activity Log alone; missing data-plane and flow-log evidence.
- Checking one region; attackers use unused regions. Enumerate all regions, including Lambda/functions.
- Requesting access during an active incident; permissions must be pre-staged.
- Relying only on cloud-native detection: it misses living-off-the-land use of valid permissions, data-plane theft without logging, and has no org baselines.
- Discovering logs were never enabled: they cannot be reconstructed.

## Reference Tables
Persistence checklist (IAM first): attacker-created service accounts, new access keys, elevated role assignments, OAuth consent grants, MFA changes/attacker devices. Compute: backdoored images/launch templates, startup/user-data scripts (re-run on every boot), poisoned container registry (compare digests), scheduled/event-triggered serverless functions. Network: NSG/ACL opening, persistent VPN tunnels, DNS changes.

Public-storage fix: AWS Block Public Access (overrides ACLs and policies), Azure disable anonymous blob access, Google public-access prevention plus removing allUsers bindings. Check legacy ACLs too (access granted if either ACL or IAM allows). Verify from an unauthenticated context.

## Worked Example
CircleCI (January 2023): malware on an engineer's laptop stole an SSO session token already past MFA. The attacker reached production and exfiltrated customer secrets (env variables, API tokens, keys); all customers were told to rotate every secret. Decisions and lessons: MFA does not stop token-based access, so session-token theft belongs in scoping; when a platform you trust with credentials is breached, the incident extends to every downstream integration; investigation relied on session logs and data-plane activity, not host forensics.

## Key Takeaways
1. Enable and centralize logs now; prioritize data-plane logging for sensitive stores, and set retention for long-dwell threats.
2. Pre-provision responder access: read-only everywhere, forensic account, chosen write path (automation, JIT or break-glass).
3. Restrict exposed storage first, investigate exposure second; scanners find misconfigurations within hours.
4. Isolate by network control and snapshot before any shutdown.
5. Eradicate IAM persistence first, revoke sessions, then sweep images, startup scripts, functions, networks in every region.
6. Script isolation, flow-log and snapshot steps so responders do not mistype under pressure.
7. Add runtime visibility for serverless and ephemeral containers; it may be the only evidence.

## Connects To
Ch 17 (cloud backups/snapshots as ransomware targets); Ch 16 (AI-driven SOC); Part 2 Prepare, Detect, Scope, Contain, Eradicate and Debrief activities; MITRE ATT&CK mapping in Defender for Cloud. Cloud debrief questions: identity and access, resources, networking, data exfiltration. External: Mandiant M-Trends, Google Threat Horizons, AWS IAM policy evaluation docs.
