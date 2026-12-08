# Chapter 5: Incident Response Models and Their Limitations

## Core Idea
PICERL and NIST SP 800-61 are useful starting points, but share five gaps: weak scoping, linear flow, no resource prioritization, no explicit verification that an event is an incident, and no root cause analysis. Modern incidents expose all five.

## Frameworks Introduced
- **PICERL** (pronounced "Pick Earl"; Schultz 1990, refined by US Navy, CMU SEI, SANS). Steps: Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned. Usually drawn linear or stepped.
- **NIST SP 800-61 Rev 2 (2012), Incident Response Life Cycle**. Four phases: Preparation; Detection and Analysis; Containment, Eradication, and Recovery; Post-Incident Activity. Cyclic (lessons feed preparation); adds metrics and information sharing; thin on recovery guidance.
- **NIST SP 800-61 Rev 3**. Reframed as a CSF 2.0 community profile: Govern (GV), Identify (ID), Protect (PR), Detect (DE), Respond (RS), Recover (RC). Integrates IR with enterprise risk management but drops the step-by-step handling guidance and the circular life cycle.
- **Variants**: seven-step (adds re-test: Prepare, Identify, Contain, Eradicate, Restore, Learn, Test and Repeat), models adding a communication/documentation step, and the circular Virginia Tech model (closure returns to preparation). Minor PICERL tweaks that do not fix the shortcomings.

## Key Concepts
- **Scoping**: understanding the breadth of an incident; absent from both models.
- **Iteration**: NIST r2 only says to repeat detection and analysis when more hosts are found (Table 3-5 checklist); no loop through contain/eradicate/recover.
- **Resource prioritization**: aligning limited effort to business priority.
- **Incident verification**: confirming an event really is an incident worth the cost of a response.
- **Root cause analysis (RCA)**: finding the vulnerability that allowed the incident, not only the exploited instance.

## Mental Models
- Use the model as a starting point and test it against the five gaps.
- A single-step fix (change the weak password) is not RCA; RCA also asks about complexity policy, password auditing, remote access controls.
- Slow, unresponsive server: could be an incident or a misconfiguration; verify before mobilizing the IRT.

## Anti-patterns
- Implicit-only verification: pulling the IRT in for what is a performance issue.
- Treating a new user on one host as the whole incident without checking other hosts.
- Responding to all affected systems concurrently with no priority.
- Post-incident review that stops at lessons learned without RCA, producing repeat incidents.

## Reference Tables
| Gap | Effect |
|---|---|
| No explicit scoping | partial response (user added on many hosts, one found) |
| Linear flow | affected systems missed; no loop |
| No resource prioritization | wasted effort when many systems affected |
| No verification requirement | costly responses to non-incidents |
| No RCA | repeat incidents, unfixed vulnerability |

## Worked Example
An analyst finds an unauthorized user added to one system. Under PICERL the next step is containment of that host. Without scoping the analyst never learns the account was added on several systems.

## Key Takeaways
1. Judge any IR model on scoping, iteration, prioritization, verification and RCA.
2. These shortcomings are not model failures but products of how IR has changed since.
3. A modern model must be iterative and tied to business priority.
4. NIST r3 is better for program governance than for hands-on handling; keep r2-style practice detail from elsewhere.

## Connects To
Ch 1 (the failure), Ch 3 (lineage), Ch 6 (DAIR as the answer), later chapters on verify, scope, Response Actions Loop and debrief. External: NIST SP 800-61 r2/r3, CSF 2.0.
