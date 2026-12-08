# Chapter 9: Verify and Triage Activities

## Core Idea
DAIR adds an explicit activity that PICERL and NIST SP 800-61 only imply: verify and triage. Verification is a gate that decides whether the incident is real before the broader team and executives are engaged. Triage then works with decision makers to set response actions and resources from a risk classification. Both happen before the Response Actions Loop (Ch 10).

## Frameworks Introduced
- **Verify, then Triage** (two actions). Verify: use Detect's information to judge validity and assign an initial risk impact classification. Triage: with decision makers, choose response actions and assign resources.
- **Continue / Stop / Defer** (verification outcomes). Continue: real, escalate and engage the broader team. Stop: not real, close with documented reasoning. Defer: not enough information, request more from the reporter or other sources.
- **Four-level initial risk classification**: Low (minor anomaly), Medium (needs investigation, no operational disruption), High (confirmed, affects operations or data integrity), Critical (executive escalation, immediate containment). Organizations may substitute their own; VERIS, FAIR and NIST SP 800-30 are options for quantification.
- **CTI in verification** (three uses): enrich EOIs, inform risk classification, pivot to related indicators. Weigh attribution confidence, relevance to the organization, attacker capability, typical impact.
- **Circumstantial vs. behavioral indicators**: infrastructure common to benign and malicious use (cheap registrars, free CDN tiers, Let's Encrypt) raises suspicion but rarely confirms intent; TTP-level matches (naming conventions, tooling artifacts, action sequencing in CISA or vendor reports) support attribution. Say which class a finding rests on when briefing executives.

## Key Concepts
- **Gating function**: verification prevents spending resources, and decision-maker trust, on non-incidents.
- **Decision makers**: managers, executives, data owners, legal counsel, business unit leaders with authority over the response.
- **Incident record fields**: identifier, title, handler ID, summary, classification, evidence references.
- **Local false-positive knowledge base**: documented benign sources that shorten future verification.
- **EOI vs. IOA**: an indicator of attack does not always rise to an Event of Interest worth investigating.
- **Proving a negative**: one credible indicator proves compromise; clean requires showing coverage of the attack surface.
- **Pristine documentation**: notes kept focused on the incident so opposing counsel cannot attack their integrity.

## Mental Models
- Use verification as triage for the team's attention: it exists to limit incidents that need further work to those likely to matter.
- Think of the same IOC as having different risk depending on who is behind it; CTI changes interpretation, not the evidence.
- Absence of intelligence is not absence of threat; CTI is one input, never the sole test.
- Document as you go, because memory of commands, times and decisions fades. If you type too fast to take notes, you are going too fast.
- In triage, the analyst informs and recommends; the decision maker owns the allocation.

## Anti-patterns
- Going from detection straight into response actions without the gate.
- Closing on a plausible story without CTI enrichment (the "new vendor tool" reading of a 36-hour-old domain).
- Treating obfuscated code, or an unusual alert, as proof; or treating recognizable sender names as verification.
- Relying on CTI pivoting alone, or sweeping the whole enterprise for pivoted IOCs during verification (that belongs to Scope).
- Accepting the vendor's breach figure without independent evidence.
- Writing documentation after the fact, or mixing unrelated notes into incident notes.
- Closing a no-finding investigation without recording scope, tools, time windows and unreachable sources.

## Reference Tables
| Stop-closure checklist | |
|---|---|
| Reasoning | what triggered it, evidence that ruled out compromise, window and data sources examined |
| Knowledge base | add the benign source |
| Notify | original reporter and downstream teams |
| Close | classification such as false positive, authorized activity, duplicate |

## Worked Example
**The Unresponsive WordPress Site.** A recurring help desk ticket (server down, rebooted, closed, down again) was flagged by a sharp analyst. The IRT pulled Apache logs and saw many requests to an odd file in wp-includes returning very large responses. Engineering could not explain the file; its contents were obfuscated PHP. Obfuscation alone is not proof, since some plugins obfuscate for licensing. So they hashed the file and got CTI matches to known PHP webshell families, and they confirmed the file was absent from the official release manifest for that WordPress version. Together those two facts confirmed the incident (Continue).

**The Unpaid Toll** (a Stop): an SMS toll-scam reached an AP clerk. Domain and TLS certificate were both created hours earlier; the clerk had not clicked (phone history confirmed), and proxy logs showed no visits. Classified as an IOA but not an EOI, the domain and IP were added to the threat intel platform, and the ticket closed.

**Third-party vendor breach (triage)**: the IRT pulled API gateway logs, SSO events and CASB telemetry, reconciled against its own system of record, and estimated fewer affected records than the vendor claimed. It classified High (GDPR 72-hour exposure), flagged the discrepancy, and briefed the accountable VP with Legal advising. Resources and budget were granted, and the analyst's role shifted to coordination and documentation.

## Key Takeaways
1. Verify before engaging the broader team; state Continue, Stop or Defer explicitly.
2. Start documentation at verification and keep it incident-only.
3. Enrich EOIs with several CTI sources and the local false-positive base before classifying.
4. Brief decision makers in plain language: impact, policy context, recommendation, readiness for questions.
5. Gather independent evidence on third-party breaches before triage.
6. For a clean verdict, record exactly what was examined; the record defends the conclusion.
7. Track false-positive rates and re-opened Stop/Defer cases to improve upstream detection.

## Connects To
Ch 8 Detect (supplies the EOI); Ch 7 Prepare (tracking platform, management support, escalation paths); Ch 10 Response Actions Loop (next); Ch 11 Scope (enterprise-wide IOC hunt after verification, TTP search informed by CTI); debrief (tuning). External: PICERL, NIST SP 800-61, VERIS, FAIR, NIST SP 800-30, GDPR notification timelines, CISA advisories.
