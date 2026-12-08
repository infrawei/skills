# Chapter 1: Case Study: Supply Chain Calamity

## Core Idea
A linear, workstation-scoped PICERL response can be flawless on paper and still miss the whole breach. Analyst Sam followed every step, closed the ticket, and left the attacker with live credentials, a running EC2 instance and exfiltrated data, because nothing in his process made him ask what the attacker did with the access.

## Frameworks Introduced
None. The chapter is the motivating failure for DAIR (see Ch 5, Ch 6). It does show the attacker's repeatable process:
- **Supply-chain stealer playbook (character Pyrix)**. When: reading attacker tradecraft to anticipate scope. How: pick a popular-but-not-too-popular SDK; find the vendor's VPN/SSH/auth endpoints; credential-stuff, spray or buy access; escalate to the source code repo; add stealer code to the SDK installer; wait for installs. Target Linux/macOS developers to avoid Windows EDR.

## Key Concepts
- **Supply chain interdiction**: compromise of a vendor SDK/library so customers install the attacker's code.
- **Dev workstation as pivot**: private keys, shell history, cloud credentials and `known_hosts` give several routes into the network at once.
- **SOCKS pivot over a hidden service**: the stealer bound Tor's SOCKS listener to 0.0.0.0:9150, so internal systems saw connections from the victim's own IP.
- **Credential sprawl**: 14 credentials harvested from one dev server (env vars, config files, shell history) with no privilege escalation.
- **Attacker-owned infrastructure in the victim account**: an EC2 instance launched with stolen keys survives anything done to the workstation.
- **Tunnel vision**: scoping the incident to the host where it was noticed.

## Mental Models
- Use "what did the attacker do with this access?" as the first scoping question; removing the foothold is not the same as ending the incident.
- Think of a clean scan as evidence about one host only.
- A process that goes identification to recovery in one forward pass assumes the visible indicators are the full scope.

## Anti-patterns
- Jordan: killing processes and `rm -rf` of the SDK before reporting or preserving anything (destroyed evidence; no one told).
- Sam: treating an unexplained Tor-style SOCKS listener on 0.0.0.0:9150 as "not the focus".
- Sam: declaring containment and eradication from the host state alone, with no network, cloud or credential review.
- Never searching for the same SDK on other developer machines, never reading CloudTrail for Jordan's keys, never checking whether her SSH keys were used from elsewhere.
- Closing as SOFTWARE_ISSUE a ticket filed six days after the event.

## Worked Example
Jordan hits a port 8080 conflict, traces `ms` (MiniServe on loopback) and `ssupd` (renamed Tor, SOCKS on 0.0.0.0:9150) to an obfuscated `gilded-sdk-update` script, kills them and deletes `/opt/gilded`. Meanwhile Pyrix, who had implanted the installer via a Jenkins bug and bought VPN creds, already browsed her filesystem, took her SSH key, AWS keys and a MySQL password, tunneled SSH to three internal hosts, harvested 14 credentials, enumerated S3, launched his own EC2 instance and pulled 34.8 GiB of customer data plus the routing-algorithm source (about 200,000 customers). Six days later Sam verified no processes, ports or persistence on the workstation, ran an AV scan, recommended vendor contact and a watch list, and closed the ticket. The attacker kept working.

## Key Takeaways
1. Scope from the first IOC outward: other hosts with the same software, every credential on the box, cloud audit logs.
2. Rotate and review every secret that lived on a compromised workstation.
3. Check for attacker infrastructure inside your own cloud account.
4. An end-user's self-remediation is an incident report in disguise; make reporting easy and expected.
5. A single-pass playbook produces thorough documentation of the wrong scope.

## Connects To
Ch 2 (names the gap), Ch 5 (PICERL limits: no scoping or iteration), Ch 6 (scope waypoint, Response Actions Loop), Ch 7 (software inventory, SBOM, supply chain security).
