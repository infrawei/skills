# Chapter 3: A Short History of Incident Response

## Core Idea
Today's response models were built when incidents were single-system viruses and worms, security was a part-time job and who should respond was unsettled. Knowing that origin explains both why PICERL and NIST endure and where they strain on cloud, SaaS, supply chain and adaptive attackers.

## Frameworks Introduced
- **Schultz/CIAC guidelines (1990)**. "Responding to Computer Security Incidents: Guidelines for Incident Handling" (UCRL-MA-106650), E. Eugene Schultz Jr., LLNL, 23 July 1990; first formal IR methodology, six identifiable stages. Handling priorities: human life and safety; classified/sensitive data; other data; preventing system damage; minimizing disruption to computing resources.
- **SANS Step-by-Step guide (v1.5, May 1998)**, Stephen Northcutt. Six steps (preparation, identification, containment, eradication, recovery, follow-up); numbered steps broken into actions; each step opens with a Problem statement naming the failure it prevents; Emergency Action Card (ten actions); forms. Its contribution was packaging for generalists, which this book's Step-by-Step sections continue.
- **NIST SP 800-61 (2004)**: four steps (Preparation; Detection and Analysis; Containment, Eradication, Recovery; Post-Incident Activity), kept through Rev 1 (2008) and Rev 2 (2012). **Rev 3 (April 2025)** abandons it for the CSF 2.0 functions Govern, Identify, Protect, Detect, Respond, Recover.

## Key Concepts
- **Morris Worm (2 Nov 1988)**: about 6,000 hosts (~10% of the internet); Sendmail DEBUG, Finger overflow, weak RSH passwords; a replication bug caused repeated reinfection. The catalyst for formal IR.
- **CERT/CC**: created by DARPA at CMU/SEI on 17 Nov 1988, two weeks later, as a central point for coordination, advisories and vulnerability disclosure; none existed during the worm.
- **CIAC**: DOE's team (1989, LLNL), narrower mandate than CERT.
- **US Navy P-5239-19 (1996)**: expanded Schultz's work; direct basis for the SANS guide.
- Lineage: Schultz -> Navy -> SANS six-step (PICERL) -> NIST four-step.

## Mental Models
- Use history to separate durable principles (prepare, contain, learn) from era artifacts (one-host assumption, linear flow).
- Practical documentation (checklist plus the problem each action prevents) outlives clever models.

## Anti-patterns
- Treating a 1990s lifecycle as sufficient for cloud-distributed identity, SaaS dependencies and AI-orchestrated tooling.
- Assuming responders are dedicated; early models assumed generalist sysadmins.

## Key Takeaways
1. Frameworks in use today descend from Schultz (1990) through SANS; the durability is a strength and the source of the limits.
2. Coordinated response began as a reaction to one incident; expect the next gap to surface the same way.
3. Modern incidents involve adversaries who adapt during the response itself.

## Connects To
Ch 5 (PICERL and NIST in detail, shortcomings), Ch 6 (DAIR), Ch 4 (vocabulary).
