# Chapter 11: Scope Activity

## Core Idea
Scope is an activity DAIR adds that traditional models lack. It turns "we have an incident" into "we know the breadth and depth of it" by taking the IOCs from detection and verification and searching for them everywhere. Skipping it yields eradication of known hosts while other compromised systems remain, and repeated compromise.

## Frameworks Introduced
- **Scoping questions**: isolated or widespread? Which systems are compromised or clean? What is the timeline and attacker dwell time? What data or resources were accessed or exfiltrated? Multiple vectors or persistence mechanisms?
- **IOC taxonomy for sweeps**. Technical: file-based (hashes, names, paths), network (IPs, domains, URLs, signatures, NDR anomalies), process and service (names, scheduled tasks, command lines, random names), registry and configuration (including WMI subscriptions, plist files), account-based (rogue accounts, privilege escalation). Behavioral: temporal patterns (synchronized logons, beacon intervals), data movement (off-hours bulk transfers, unusual system pairs), lateral movement (pass-the-hash, RDP, WMI remote execution, many-host auth bursts).
- **Enterprise-wide hunting** (IOC-driven sweep during a verified incident, distinct from Detect's standing hunt program). How: SIEM or log aggregation first; EDR queries across endpoints; without EDR, inventory tools, active or authenticated scans, network scans, custom PowerShell or shell scripts; best, platforms combining endpoint, network and log data for overlapping coverage.
- **Progressive scoping** (when resources cannot cover everything). Phases: critical asset prioritization (domain controllers, file servers, databases, sensitive data), lateral expansion (same segment, recent auth from compromised accounts, shared admin credentials), environmental sweep (all systems, possibly days or weeks).
- **Timeline reconstruction**: find the earliest artifact, patient zero and initial vector; map lateral movement and privilege escalation; date persistence deployment; date sensitive data access or exfiltration (regulators ask). Scope owns the canonical attack timeline; later activities annotate it.

## Key Concepts
- **Patient zero**: first compromised system; may be unconfirmed in early iterations.
- **Visibility gap**: unmanaged, BYOD, shadow IT, legacy, embedded, ICS, IoT and printers with little or no logging.
- **Anti-forensics**: log deletion or flooding or replay, timestomping, encryption and obfuscation, living-off-the-land binaries.
- **Alternative timestamp sources**: $MFT metadata, backups, network timestamps.
- **Windows event record ID gaps**: sequential IDs expose deleted entries.
- **Flow sampling**: switches often sample at 1:1000 or more, hiding short or low-volume C2.
- **Cloud audit logs**: provider equivalents (CloudTrail, Azure activity log, GCP logging) trace identities and resources.
- **Canonical IOC inventory**: one list handed to every later activity.

## Mental Models
- Use scope's output as the input contract for contain, eradicate and recover: scoped system list, IOC inventory, timeline.
- Think of each IOC as a search key: one found artifact, then query the whole estate for its siblings.
- Where logs do not exist (PLCs such as the S7-1200, which lacks syslog), network flow is the evidence.
- In dynamic cloud, scope images, registries and IaC templates as well as running systems, and scope fast because deallocation destroys evidence.
- Scope can run in parallel with contain, eradicate and recover in later iterations, or jump straight to recover when only root-cause context changed.

## Anti-patterns
- Fixing the host in front of you without sweeping for its IOCs (NovaFlow: analyst Jordan found process ssupd on a dev system, never searched elsewhere).
- Trusting a log set that may be tampered with; ignoring gaps, odd file sizes and log-clear events.
- Relying on signatures against packed or encrypted payloads instead of behavior and memory forensics.
- Using default sampled flow data to declare an ICS device untouched.
- Unvalidated automation over large data; skipping a false-positive record.
- Scoping only recent symptoms when the timeline may span weeks or months.

## Reference Tables
Cloud audit log quick reference (Table 14): query events with `aws cloudtrail lookup-events`, `az monitor activity-log list`, `gcloud logging read`; each supports filtering by resource, principal and time range (AWS lookup-attributes, Azure --caller and --resource-id, GCP protoPayload.authenticationInfo.principalEmail).

## Worked Example
**The Cloud Storage Exfiltration.** A Defender for Cloud alert flagged a new blob container created at 11:47 PM Saturday with no change order. Priya (1) listed 47 blobs, about 8.2 GiB of payroll, customer PII, IP and legal data mirroring the file-server layout, uploaded in 20 minutes; (2) pulled the creation event: caller was the svc-automation service principal but from an external IP; (3) queried everything that caller did in 7 days: enumerated roles and VMs, listed storage keys, created a role assignment, changed a network security rule, created a VM, then the container; (4) traced uploads to that new VM on an internal IP; (5) logged IOCs by category (account, network, cloud resource, file, behavioral). Extending the search to 90 days showed external access from 11 days before the first operations she had seen, plus Contributor granted on a second resource group, widening scope beyond production. She briefed the incident commander with timeline, resources, data sensitivity and containment recommendations.

**The LinkedIn Attachment** (method): in an isolated workstation, hash and file-type the PDF, run pdfid.py to see six URIs and no scripts, extract them with pdf-parser.py, then record the PDF hash, three URLs and two filenames as scoping indicators for the sweep.

## Key Takeaways
1. Inventory IOCs by category first; sweep the estate with logs, then EDR, then scans or scripts.
2. Prioritize critical assets, then lateral neighbors, then everything.
3. Build and keep extending the timeline: patient zero, vector, lateral movement, persistence dates, data access.
4. Document visibility gaps explicitly and substitute other evidence (flow data, auth logs).
5. Counter anti-forensics: look for log manipulation, use corroborating sources, check $MFT, review command lines.
6. In cloud, trace identities and resources through audit logs and scope quickly.
7. Hand off scoped systems, IOC inventory and timeline to the next activities.

## Connects To
Ch 8 Detect (standing hunts, anti-forensic previews); Ch 9 Verify and Triage (IOC source, CTI pivots); Ch 10 Response Actions Loop (re-entry on new IOCs); Ch 12 Contain; Ch 13 Eradicate (annotates timeline); Ch 14 Recover; Ch 19 OT scoping; cloud chapter; debrief. External: MITRE ATT&CK, Zeek/ICSNPP, Dragos, Malcolm.
