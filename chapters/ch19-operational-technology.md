# Chapter 19: Incident Response for Operational Technology

## Core Idea
In OT the physical process and human safety outrank data confidentiality. IT reflexes (isolate, block, reimage) can cause more damage than the threat. Verify and triage with engineering context first, prefer controlled operation ("fighting through the attack", island mode), and treat recovery as engineering validation of logic and process, not server restoration.

## Frameworks Introduced
- **Six interlocking OT constraint areas (Figure 192)** - safety, skill sets, system designs, support, cybersecurity controls, security incident response. When: before any containment choice; a decision in one area constrains all others.
- **Purdue model (PERA)** - Level 0 physical process; 1 PLCs/RTUs; 2 HMIs and local SCADA; 3 site operations (historians, engineering workstations, domain services); 3.5 industrial DMZ (the IT/OT boundary, remote access gateways); 4 enterprise IT; 5 internet-facing. Use in IR to locate where activity occurred, which trust boundaries were crossed, and which systems can affect the process. Underpins ISA/IEC 62443 and ISA-95.
- **Traditional vs non-traditional OS assets** - Windows/Linux HMIs, engineering workstations, historians (high-value pivots, EDR possible) vs embedded PLCs, DCS, RTUs, relays, VFDs, SIS (no agents, limited logs). Inventory them separately; evidence sources differ (Table 58).
- **OT evidence sources (Table 59)** - engineering workstation logs/project files, PLC memory/logic/firmware, SPAN/TAP packet captures with protocol-aware tools, HMI logs and operator commands, historians, remote access systems, authentication services.
- **Island mode / OT cyber-safe state** - deliberately isolate the OT network from IT, internet and vendor remote access while the process runs under local control; also the gateway to a controlled safe shutdown.
- **DAIR applied to OT** - early Verify/Triage with engineers decides whether activity is a real operational threat before any disruptive action.
- **Five ICS Cybersecurity Critical Controls (SANS)** - (1) ICS-specific incident response, (2) defensible control system network architecture, (3) OT network visibility and monitoring, (4) secure remote access, (5) risk-based vulnerability management.

## Key Concepts
- **ICS vs OT** - ICS (SCADA, DCS, PLCs) is the older term; OT is the broader preferred one.
- **Fighting through the attack** - keep controlled operation while investigating, rather than shutting down.
- **Living-off-the-land in OT** - valid credentials, approved engineering software, allowed remote access and native industrial protocols (Modbus, DNP3, EtherNet/IP, PROFINET, ICCP); often no malware.
- **Controller integrity** - verified logic and runtime values; unauthorized logic or setpoint changes are a verified operational incident.
- **SIS** - independent safety layer that drives the process to a safe state; response must preserve it.
- **HILF** - high-impact, low-frequency framing; the author says it no longer holds because connectivity and trusted pathways make high-impact events more common.
- **Locard's exchange principle** - every interaction leaves traces, in OT in controller memory, project files, relay configs and traffic.
- **Operator visibility** - HMI view of the process; losing it is itself an incident.

## Mental Models
- Use verification before containment: OT tolerates few false positives, and a contained malware sample may be unable to reach C2, spread or touch control.
- Think of the IDMZ (Level 3.5) as the preferred containment point: cut the attacker's path upstream, leave operators their local view and control.
- Use stable OT traffic as an advantage: baseline normal industrial communications, then anomalies stand out even with basic monitoring.
- Think of network visibility as the primary scoping source when endpoints cannot run agents.
- Judge OT recovery by trust in control integrity, visibility and protective functions, not by speed.

## Anti-patterns
- IT-style immediate isolation, automated blocking or rebuild of OT assets without engineering input.
- Reacting to an EDR alert that cannot see process state or controller logic.
- Treating OT response as an extension of enterprise playbooks.
- Island mode first used under pressure and untested.
- Bringing a controller online with unverified logic.
- Hunting only malware; ignoring unauthorized use of trusted tools and protocols.
- Relying only on host telemetry of Windows OT systems.

## Reference Tables
Impact comparison (Table 57): IT = apps unavailable, data corruption or loss; OT = critical infrastructure outage possibly region-wide, loss of control or manipulation of the physical process, personnel safety and loss of life.

OT scoping toolkit: firewall/security logs for connections into control zones and PLC subnets; packet captures and flow logs for write commands, program downloads, config changes; engineering validation of PLC logic against known-good baseline project files. Key scoping question: did activity reach systems that can influence control logic, safety functions or engineering workflows (an engineering workstation may manage several lines)?

Recovery order: rebuild supporting Windows OT systems from trusted media/images (engineering workstations, historians, authentication, patch and remote access servers), restore project files, licenses and dongles/adapters/cables; reload controller logic from validated repositories, verify firmware, compare running logic with offline files, checksums, I/O mappings, communications; plant walkthrough; documented startup sequence.

## Worked Example
Refinery HMI (author's account): a transient USB carried commodity malware onto a new Windows HMI, which attempted outbound C2. Monitoring caught it fast; the HMI sat on a segmented network with no internet path, so the malware could not reach C2, spread or touch control systems. With engineering, the plan was increase monitoring, sinkhole the C2 traffic, remove during the next maintenance window. An onsite IT technician, seeing the endpoint alert, disconnected the HMI. Operators lost visibility, control and safety functions of that asset and had to go to the plant floor in PPE for manual control. The malware did no harm; the containment did. Contrast: at a hydroelectric facility the author's team cut connectivity at the Level 3.5 IDMZ instead, which ended the attacker's remote session while embedded HMI panels kept generation stable.

Oldsmar (2021): remote session via TeamViewer changed the sodium hydroxide setpoint from 100 ppm to 11,100 ppm; the operator saw the cursor move and reversed it. The plant had end-of-life OS, one shared remote password, no firewall, no alerting. Detection and triage depended entirely on a human who knew normal.

## Key Takeaways
1. Safety and process control first; evaluate every response action for physical impact.
2. Verify with engineering before restrictive actions; capture evidence and process state first.
3. Pre-plan and exercise island mode, and tabletop scenarios: loss of view, logic manipulation, vendor remote compromise, abuse of industrial protocols.
4. Invest in passive, protocol-aware network monitoring and baseline normal traffic.
5. Keep known-good controller logic baselines, system images and project repositories, and verify them in recovery.
6. Tighten remote access (time-limited, MFA where feasible, jump hosts) and IT/OT segmentation; debrief on architectural trust relationships.
7. Include engineering, operations and safety personnel in triage and debrief.

## Connects To
Ch 17 (ransomware reaching OT); Part 2 Verify/Triage, Scope, Contain, Eradicate, Recover, Debrief; PICERL contrast; Ch 20 (CSF Respond/Recover functions). External: Purdue/PERA, ISA/IEC 62443, ISA-95, IEC 61511, SANS Five ICS Cybersecurity Critical Controls, CISA AA21-042A (Oldsmar), CISA/NSA/FBI living-off-the-land advisory (AA24-038A).
