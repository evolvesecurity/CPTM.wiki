# Phase 1 · Planning & Engagement (Continuous Planning)

> **Prev:** [[Introduction|Introduction]] · **Next:** [[Phase 2 · Reconnaissance & Asset Discovery|Phase-2-Reconnaissance-and-Asset-Discovery]]

## Objective

Establish the rules, scope, and frequency of testing, and create a foundation for ongoing collaboration between the testing team and the organization. In a continuous model, planning is **not a one-time task** but an ongoing activity that adjusts as the environment and requirements evolve.

## Process & procedures

**Define scope and assets.** Identify the systems, applications, networks, cloud tenants, and facilities in scope (the entire external and internal attack surface). Because the environment is dynamic, scope must update continuously: new internal, cloud, or web assets should be added to testing automatically once deployed. Scope should explicitly include **AI/LLM-integrated services, third-party dependencies, and supply chain components as first-class assets**, not afterthoughts.

**Set rules of engagement (RoE).** Define testing hours and blackout periods, agree on whether techniques like DoS or social engineering are allowed, and specify excluded sensitive systems. Because testing is continuous, RoE must cover urgent situations (e.g., who is notified if a critical issue is found at 2 AM) and how far testers may go in exploiting a finding (controlled data exfiltration vs. stopping at proof-of-concept).

**Legal and compliance alignment.** Put NDAs and formal authorization in place; many industries require all tests be authorized. For continuous testing, an umbrella agreement with periodic reviews often works best. Ensure the program helps fulfill requirements such as PCI DSS 11.3. NIST SP 800-115 emphasizes addressing legal considerations and obtaining proper approvals during planning.

**Communication plan.** Build a persistent, real-time communication strategy rather than one limited to kickoff and report delivery: dedicated ChatOps channels (Slack/Teams), regular check-ins, and escalation protocols for critical findings. Testers effectively become long-term partners with defenders (sometimes an **"Offensive SOC"** alongside the defensive SOC), so open communication and trust are essential.

**Resource and schedule planning.** Decide which work is automated (continuous or frequent) and when humans perform manual deep-dives, e.g., automated discovery and scans daily, with manual test sprints one week a month on rotating focus areas. Plan for tester skills and capacity, rotation to avoid fatigue, and knowledge transfer as team members change.

**Implementation & baseline.** At the start, perform a full baselining engagement (recon, exploit, etc.) to gauge current posture and produce an initial findings set and risk profile. The continuous program then maintains and improves on that baseline, driving risk continuously downward.

## Continuous aspect

Planning is revisited regularly. The scope document is living, reviewed (e.g., quarterly) to include new business units or technologies. RoE adapt to lessons learned; the communication plan grows to add stakeholders or integrate with incident response. **Phase 1 never truly ends:** it feeds every other phase by keeping everyone aligned as changes occur, echoing NIST 800-115's principle that proper planning precedes execution and that deviations should prompt review.