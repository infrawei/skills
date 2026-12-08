# Patterns: Dynamic Incident Response (Wright, 2026)

## Prepared-option policy ask (Ch 7)
**When to use**: you need a management decision on IR authority or policy.
**How**: bring a drafted proposal with the decision written out, not an open question.
**Trade-offs**: faster yes; you own the first draft's blind spots.

## Containment authorization tiers (Ch 7, 12)
**When to use**: before any incident, to prevent escalation paralysis.
**How**: Tier 1 SOC/IRT, Tier 2 service owner, Tier 3 executive; tier by impact, not seniority. Map each immediate-containment trigger to a pre-approved action.
**Trade-offs**: needs leadership time in Prepare; pays back in minutes during the incident.

## Out-of-band communication (Ch 7, 17)
**When to use**: always prepared; used when identity or mail may be compromised.
**How**: backup platform whose authentication does not depend on AD or Entra ID; offline copies of contacts, inventory and policy.
**Trade-offs**: one more thing to maintain and exercise.

## Hunt hypothesis catalog (Ch 7, 8)
**When to use**: running a hunting program.
**How**: ATT&CK-tied hypotheses, each with data source and cadence; hunt behavior (top of the Pyramid of Pain); feed findings back into detections.
**Trade-offs**: slower than IOC sweeps, finds what automation misses.

## Beaconing hunt (Ch 8, 16)
**When to use**: looking for C2 in proxy or flow data.
**How**: aggregate by destination, histogram the request times, look for fixed intervals (low variation in inter-request time).
**Trade-offs**: jitter defeats naive checks; use statistical spread, not exact intervals.

## Verify before engaging (Ch 9)
**When to use**: every EOI.
**How**: check evidence, CTI as one input, business context; decide Continue / Stop / Defer. On Stop: record reasoning and what was examined, add to the false-positive base, notify the reporter.
**Trade-offs**: costs minutes; saves a full-team false alarm.

## Progressive scoping (Ch 11)
**When to use**: after verification, and on every loop iteration.
**How**: critical assets first, then lateral expansion, then an environmental sweep with the IOCs found so far; reconstruct the timeline; look for event record ID gaps and timestomping.
**Trade-offs**: sweeps can tip off the attacker; coordinate with containment timing.

## Simultaneous containment (Ch 12)
**When to use**: attacker has presence on multiple systems.
**How**: isolate every known host in one window; prefer EDR isolation (keeps your channel); capture memory before state-changing actions; identity order: invalidate credentials, end sessions, revoke tokens, block re-auth.
**Trade-offs**: needs scope first; missed hosts stay live and alerted.

## Two-track investigation (Ch 13)
**When to use**: every eradication.
**How**: short-form ("dirty kebab") answers enough to remove; long-form forensics runs in parallel for legal, insurance and CTI and never blocks restoration.
**Trade-offs**: two workstreams to staff.

## Root cause before rebuild (Ch 13)
**When to use**: before declaring eradication.
**How**: Five Whys for one clear chain; Four P's fishbone for parallel causes or large teams; assign a remediation to each cause.
**Trade-offs**: rebuild without root cause invites reinfection through the same door.

## Persistence removal loop (Ch 13, 18)
**When to use**: every persistence mechanism found.
**How**: inventory, document, order by dependency, remove, re-enumerate, monitor. In cloud, IAM first (keys, roles, OAuth grants, MFA changes), then compute.
**Trade-offs**: slow; skipping re-enumeration is how attackers come back.

## Phased AD reset (Ch 12, 13)
**When to use**: domain compromise.
**How**: KRBTGT twice (wait at least the max ticket lifetime between), Tier 0, service accounts, users; DC machine accounts and trust passwords after KRBTGT; recreate accounts when the attacker could have modified objects. Reset from clean admin workstations.
**Trade-offs**: breaks service tickets and some apps; plan the window.

## Restore point by attacker arrival (Ch 14, 17)
**When to use**: restoring from backup or snapshot.
**How**: pick the newest backup that predates all attacker activity on the timeline, not the encryption date; test-restore; patch and harden; scan IOCs last.
**Trade-offs**: older backup means more data loss; recreate critical changes with data owners.

## Exit-decision record (Ch 10, 20)
**When to use**: leaving the Response Actions Loop.
**How**: technical indicators, business indicators, leadership input, residual risk, named decision-maker, date, written down.
**Trade-offs**: none worth skipping it for.

## AAR and two reports (Ch 15)
**When to use**: debrief.
**How**: blameless AAR within days to two weeks; 1-2 page summary report plus a technical report; recommendations framed as executive levers in an immediate / short / long-term roadmap; follow up at 30-90 days.
**Trade-offs**: attention fades after about a month; move fast.

## Sanitize, prompt, verify (Ch 16)
**When to use**: using AI in a response.
**How**: sanitize (RFC 5737 IPs, example.com, redact PII and keys); iterate prompts; evidence facts come from deterministic tools; human approves state-changing commands; note "AI-assisted, verified by X".
**Trade-offs**: speed vs hallucination and data leakage.

## Engineering-validated OT response (Ch 19)
**When to use**: OT incidents.
**How**: confirm process state with engineers before restricting; contain at the IDMZ (Level 3.5); compare running PLC logic against known-good project files; recovery is paced by engineering validation.
**Trade-offs**: slower than IT; safety outranks speed.
