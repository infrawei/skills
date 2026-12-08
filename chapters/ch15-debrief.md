# Chapter 15: Debrief Activity

## Core Idea
Debrief ends the active response (incident closure) and turns the incident into improvement (organizational learning). Transition occurs when the response actions loop yields no new information about the attacker, or leadership declares it resolved. Output: closed temp assets, authoritative incident record, metrics, an after-action review (AAR), reports, a stakeholder presentation, and an owned improvement plan.

## Frameworks Introduced
- **Debrief objectives**: incident closure + organizational learning.
- **Documentation depth ladder**: lightweight (ticket with detection source, systems, actions, resolution, lead approval) vs formal (multi-system, data exposure, executive decisions, breach notification). Define thresholds before incidents (external notification, privileged account, scope, hours of response). Phased debrief when resources are constrained.
- **Incident metrics**: MTTD, MTTR (optionally staged: containment, eradication, full recovery), Scope of Impact, Resource Utilization, Total Incident Lifecycle (MTTD + MTTR, initial compromise to verified resolution). Track consistently for internal trend, not external benchmarking.
- **AAR core questions**: what was supposed to happen; what actually happened; why (plan failure vs execution failure); what can we do better; what worked well; why did it work. Blameless, process-focused; each recommendation gets an owner and date; schedule follow-up.
- **Recommendations by timeline**: immediate (close ongoing risk before debrief ends), short-term (weeks to a few months), long-term strategic (roadmap and budget).
- **Two-report approach (DAIR)**: incident summary report (1-2 pages for leadership) plus technical incident response report (detail for security teams).
- **Executive reporting levers** (credited to John Strand): frame each recommendation as a lever with Opportunity, Benefit, Cost, Time, Resources, Compliance, Protections.
- **Presentation session**: one hour, within one to two weeks of concluding; summary of decisions in 24-48 hours; follow-up review at 30-90 days.
- **Debrief step-by-step** (8 steps): scope and doc requirements; temp assets; consolidate documentation; metrics; AAR; reports; present; drive improvement.

## Key Concepts
- **Temporary assets**: isolated systems, forensic images, temp accounts, monitoring configs; each gets an explicit retain, modify, or decommission decision.
- **Authoritative incident record**: tickets, chat, docs, and notes consolidated; timeline validated with responders; significant decisions recorded with alternatives and hindsight.
- **Blameless postmortem**: ask what failed, not who; handle individual performance separately.
- **Summary report contents**: metadata, overview, business impact, response summary, metrics vs baseline, risk/control assessment, recommendations, decisions required.
- **Technical report contents**: scope/method, environment, detection, timeline, attack analysis by phase, affected assets, control failures, IOCs by confidence, response actions, root cause, conclusions with unknowns, appendices. Separates fact from inference and states confidence.
- **Report-purpose questions**: audience, distribution, evidentiary standard, compliance (HIPAA, PCI DSS, GDPR), format.
- **Post-incident window**: Wright puts executive attention peak at roughly 30-45 days; build the prioritized improvements list during the response.

## Mental Models
- Use a ticket-plus-30-minute-debrief for contained commodity incidents; formal report for multi-system, privileged, or notifiable ones.
- A single incident's metrics mean little; the trend across incidents is the value.
- Present recommendations as decisions leadership can fund, not a wish list.
- "If you're going too fast to write it down, you're going too fast" (Northcutt, via Wright).

## Anti-patterns
- Letting temporary accounts, forensic storage, and alert-heavy monitoring persist by default.
- One report for all audiences; 150-page documents for executives.
- Debrief turning into blame or re-litigating decisions; mixing it with performance management.
- Recommendations without owners, dates, or follow-up review.
- Deferring the AAR for weeks; waiting past the attention window.
- Unreviewed legal exposure paralysis (never documenting) or over-documenting minor incidents.

## Reference Tables
Colonial Pipeline 2021 metrics (Table 35) as the model layout: MTTD 8 days, MTTR 8 days, containment under one day, eradication about two days (estimated), recovery 8 days, lifecycle 16 days; pair with a timeline-bucketed recommendation table (immediate / short / long, with rationale per row).

## Worked Example
Two contrasting debriefs. (1) Vanguard Point Advisors, SaaS account compromise via credentials leaked in a third-party breach; contained in under 15 minutes after an impossible-travel alert, two dashboard views, nothing exported. Policy thresholds not met, so the security manager ran a 30-minute AAR on four questions (what happened, what worked, why, what to improve) and recorded a Debrief Summary in the ticket with lead and management approval and a 30-day follow-up. Surprise finding: the platform was never federated to the SSO/MFA provider, contradicting an assumption; actions: audit all SaaS for SSO/MFA coverage, federate this one, train on credential reuse.
(2) Lakewood Medical Center ransomware, 847 systems, six days on paper, 14-day dwell, 21-day-old backup because backup jobs "succeeded" with zero files from a bad storage path and nobody had test-restored in 8+ months. The CISO ran three phases: consolidate documentation while responders were available; AAR with a visual timeline, redirecting "someone should have noticed" to "what process would surface this automatically"; then a three-page executive summary, a 47-page technical report, and a one-hour presentation with half for discussion. Roadmap by timeline with dollar figures; CFO approved immediate and short-term items; 30/60/90-day reviews; by day 90 backups validated weekly, MFA on all remote access, EDR full.

## Key Takeaways
1. Decide retain/modify/decommission for every temporary asset and account, and log it.
2. Let documentation depth follow pre-agreed thresholds.
3. Run the AAR within days to two weeks, blameless, with owners and dates on every recommendation.
4. Write two reports and present within one to two weeks; send decisions within 48 hours.
5. Prepare the improvement list during response to use the 30-45 day window.
6. Verify backups by test restore; "job succeeded" is not evidence.
7. Schedule 30/60/90-day reviews and escalate stalled items.

## Connects To
Ch 14 Recover (metrics, lessons handoff), Ch 13 Eradicate (root cause analysis), Ch 7 Prepare (IR plan, tabletop exercises), Ch 16 AI (report drafting). External: Lenny Zeltser incident report template (five questions), MITRE ATT&CK mapping in technical reports, ISAC sharing, HIPAA/PCI DSS/GDPR.
Source note: text has small inconsistencies: AAR says "six core questions" but Step 5 lists five; Lakewood is "Health Systems" in Ch 14 and "Medical Center" in Ch 15, and the responder surname differs (Park vs Pesce).
