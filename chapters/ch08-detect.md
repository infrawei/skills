# Chapter 8: Detect Activity

## Core Idea
Detect is where an Event of Interest (EOI) is first noticed, by machine, by a human, or by an outside party. The job is to combine methods so no single blind spot decides what you see, to collect only data that serves a detection use case, and to hand a documented EOI to Verify and Triage. Detect does not decide whether the incident is real.

## Frameworks Introduced
- **Four detection methodologies** (signature, behavioral, machine learning, hybrid). When to use: choosing how to cover a threat class. How: signatures for known threats at machine speed and low false positives; behavioral baselines for what signatures miss (mass encryption, off-hours access, living-off-the-land, insider misuse); ML for scoring and correlation at scale; layer all three and map rules to MITRE ATT&CK techniques instead of indicators.
- **Active vs. passive detection**. Passive = learning via reports or alerts; active = threat hunting for EOIs. Hunting lowers Mean Time to Detect (MTTD).
- **Pyramid of Pain** (David Bianco, 2013). When to use: a hunter facing Rossouw's "tyranny of infinite choice" (no alert, no starting point). How: rank artifacts by adversary cost to change (hashes and IPs at the bottom, TTPs at the top). Leave low levels to automation; hunt up toward beaconing, process-creation chains, lateral movement.
- **Detection-driven collection**. When to use: data volume or retention cost is outrunning analyst capacity. How: start from use cases and work back to sources; tier storage hot/warm/cold; filter known-good noise at the source; dispose deliberately instead of sampling or aggregating; correlate low-confidence signals into one alert; tune constantly in a retained test environment.
- **Human-in-the-loop (HITL)**. ML surfaces and prioritizes; humans make final classification and response calls, and their decisions become retraining labels.

## Key Concepts
- **Signature-based detection**: matches known patterns (hashes, byte strings, domains); precise but blind to novel variants.
- **Behavioral detection**: flags deviation from a baseline; needs tuning against false positives.
- **Baseline scoping**: build "normal" per business unit, because an organization-wide baseline averages away the differences that make anomalies visible.
- **Model drift**: ML accuracy decays as attacker techniques and the environment change.
- **Model evasion**: adversaries craft inputs that land just under classifier thresholds.
- **EOI (Event of Interest)**: the unit Detect produces and hands off.
- **MTTD / MTTR**: time to detect / time to respond; SOAR targets MTTR.
- **Encrypted Traffic Analysis (ETA)**: uses packet sizes, timing, direction and handshake attributes when payloads are hidden.
- **JA4+ fingerprints**: TLS handshake fingerprints that identify the client application (e.g., AnyDesk) without decrypting.
- **Purple teaming**: red demonstrates, blue watches telemetry and builds detections live.

## Mental Models
- Use signatures for the known and behavior for the unknown; neither alone.
- Think of a hunt as picking the level of the pyramid where a hit hurts the adversary most, not where the search is easiest.
- A detection's method matters less than the technique it detects.
- Use detection use cases as the filter for log retention: no use case, little reason to keep the source.
- Treat an outside report as a lead to verify, not as proof, however well known the sender.
- A SOC that cannot track its own red team on a known internal host will do worse against a real adversary.

## Anti-patterns
- Relying only on signature detection (misses novel threats).
- One organization-wide behavioral baseline.
- Treating ML output as a verdict; skipping retraining and drift checks.
- "Collect everything and hope"; degrading data by sampling or aggregating at ingestion.
- Hunting hashes and IPs by hand.
- Dismissive or slow replies to employee reports (kills the reporting culture, even for false alarms).
- Assuming a researcher is legitimate because you recognize the name.
- Ignoring log gaps, cleared event logs, or changed audit policy (evasion indicators).
- Relying on ephemeral container or serverless evidence without centralized collection.

## Worked Example
**The SIEM Wizard.** Hunter Lucia ran a recurring beaconing hunt from her team's documented hunting program. She aggregated seven days of proxy logs by destination URL with a time histogram and request count. Most URLs looked human (business-hours bursts) or like known updaters. api.cloudserv-cdn.com showed exactly 2,016 requests, perfectly spaced at five minutes (:05, :10, ...). All came from one finance workstation. Threat intel showed the domain registered three weeks earlier through a registrar often abused, on suspect hosting. She documented the pattern, domain age, interval and host, and escalated the EOI to verify and triage to decide whether it was real or had a benign explanation.

**The External Breach Hunter** (decision, not plot): the researcher's email arrived via the security.txt channel. The tier-1 analyst checked that URLs were real company infrastructure, that the named accounts existed and violated the adm_firstname.lastname convention, that the logged source IPs geolocated where the company has no presence, and that the report was specific and reproducible. Then he escalated with the validated summary.

## Key Takeaways
1. Layer signature, behavioral and ML detection; map rules to ATT&CK behaviors.
2. Scope baselines to business units.
3. Define detection use cases first, then collect only the data they need.
4. Hunt TTPs and behavior; automate hash and IP matching.
5. Make hunting a documented program (hypotheses, sources, cadence, last-run date).
6. Acknowledge every employee report promptly and kindly; validate third-party reports on multiple factors.
7. Hand off a documented EOI (source, timestamps, assets, indicators); run a false-positive prefilter first, but leave incident verification to Ch 9.

## Connects To
Ch 7 Prepare (detection infrastructure, hunting program, security.txt, awareness training); Ch 9 Verify and Triage (receives the EOI; CTI enrichment and continue/stop/defer live there); Ch 11 Scope (incident-specific IOC sweeps, anti-forensic techniques); cloud and AI chapters for deeper cloud detection and AI assistance; debrief for staffing decisions. External: MITRE ATT&CK, Zeek, RITA, JA4+, RFC 9116, Pyramid of Pain.
