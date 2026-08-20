> **Prev:** [[Phase 6 · Post-Exploitation & Impact Analysis|Phase-6-Post-Exploitation-and-Impact-Analysis]] · **Back to:** [[Phase 1 · Planning & Engagement|Phase-1-Planning-and-Engagement]] (the loop closes here)

## Objective

Deliver timely, actionable findings, support remediation, and feed lessons back into the cycle for continuous improvement. In CPTM, reporting is **not a one-time final document** but a continuous flow of information plus periodic summaries that keep both technical teams and executives informed, facilitated by a dynamic web portal or ticketing system. This phase turns discoveries into improvements and aligns with risk management and compliance.

## Process & procedures

**Real-time reporting of findings.** Critical, actionable findings are reported *immediately*, not held for a final report. A high-risk discovery (easily exploitable admin-level flaw, critical misconfiguration) triggers instant notification via the agreed mechanism: a ticket in the tracker, an encrypted email to the security officer, or a post in the engagement's Slack/Teams channel.

**Continuous reporting platform.** A dashboard/portal (often via a PTaaS platform) logs all findings and updates in real time. Stakeholders can log in any time to see open vs. closed vulnerabilities and trending metrics. This is a major shift from static PDF reports to live updates for executives and engineers.

**Formal reports & executive summaries.** Periodic summaries (monthly/quarterly) compile continuous findings for record-keeping, compliance, and leadership. They include the core KPIs (below), and at any point a complete pen test report can be generated to satisfy auditors or management.

**Remediation guidance & collaboration.** Testers collaborate on fixes rather than dropping findings, providing detailed guidance for each (patch, code fix, config change, or added control). In a continuous model testers and defenders work side by side year-round, yielding faster patching and more secure design over time.

**Retesting & validation.** When a fix ships, the team re-tests the issue to confirm it's truly closed and stays closed. For some classes, automated continuous validation applies, e.g., a script continuously verifies a previously-public S3 bucket remains private and alerts if it regresses.

**Metrics & continuous improvement.** The four core KPIs are:

- **MTTR (Mean Time to Remediation):** how quickly vulnerabilities are fixed after discovery.
- **Vulnerability Escape Rate:** how many vulnerabilities bypass earlier detection stages and reach production.
- **Coverage Rate:** percentage of in-scope assets assessed in a given period.
- **Detection Rate:** percentage of red-team techniques detected by the blue team (output of Phase 5 purple teaming).

Trend these over time and present to leadership quarterly to demonstrate maturity and guide investment.

**Alignment with defense & strategy.** Map findings to frameworks like **NIST CSF** or **ISO 27001** controls to show where weaknesses lie and guide risk management. Because CPTM becomes part of continuous risk evaluation, it's valuable beyond IT/security, reaching enterprise risk managers and auditors.

## Continuous aspect

Reporting and feedback form a continuous communication and improvement cycle: stakeholders have near real-time insight rather than waiting. By constantly feeding results back into **Phase 1 (Planning)** and **Phase 3 (Threat Modeling)**, CPTM becomes a learning system: over time, fewer repeat findings free the team to focus on advanced testing and edge cases, continually increasing security maturity. This is how CPTM surpasses find-and-fix: it cultivates an ongoing security mindset and adaptation process.

---

With all seven phases in place, CPTM covers the full lifecycle of security testing in a continuous loop. Each phase feeds the next, and this final phase loops back to planning, creating a virtuous cycle of improvement.