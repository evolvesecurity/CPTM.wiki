# Continuous Penetration Testing Methodology (CPTM)

**A comprehensive, iterative approach to security testing that operates year-round to protect against evolving cyber threats.**

Unlike traditional one-off annual penetration tests, which provide a "snapshot" of security at a single point in time, CPTM enables real-time visibility into vulnerabilities and continuous risk reduction. It combines automated, always-on coverage with expert human-led testing, and maps to industry standards (NIST SP 800-115, MITRE ATT&CK, PTES, and Gartner CTEM) while extending beyond them through continuous coverage and integration.

---

## Start here

If you're new, read the pages in order:

1. [[Introduction|Introduction]]: why continuous testing, and the "window of exploitability" problem
2. **The seven phases:** the CPTM testing lifecycle, listed in the next section below
3. [[Framework Mapping|Framework-Mapping]]: how CPTM aligns with and exceeds NIST, ATT&CK, PTES, and CTEM
4. [[Benefits vs. Annual Testing|Benefits-vs-Annual-Testing]]: the case for CPTM

## The seven phases

CPTM mirrors a traditional pen test but runs each phase continuously and iteratively (daily, weekly, or on every significant change) rather than once a year. Each phase feeds the next, and Phase 7 loops back into Phase 1.

1. **[[Planning & Engagement|Phase-1-Planning-and-Engagement]]:** scope, rules of engagement, cadence, baseline
2. **[[Reconnaissance & Asset Discovery|Phase-2-Reconnaissance-and-Asset-Discovery]]:** always-on attack surface, supply chain, AI/LLM, and NHI discovery
3. **[[Threat Modeling & Attack Planning|Phase-3-Threat-Modeling-and-Attack-Planning]]:** adversary profiles, attack paths, KEV/EPSS prioritization
4. **[[Vulnerability Assessment & Analysis|Phase-4-Vulnerability-Assessment-and-Analysis]]:** continuous scanning, API/cloud/AI/supply-chain assessment, validation
5. **[[Exploitation & Adversarial Simulation|Phase-5-Exploitation-and-Adversarial-Simulation]]:** attack runs, purple teaming, lateral movement, social engineering
6. **[[Post-Exploitation & Impact Analysis|Phase-6-Post-Exploitation-and-Impact-Analysis]]:** privilege escalation, exfiltration, impact demonstration, cleanup
7. **[[Reporting, Remediation & Feedback|Phase-7-Reporting-Remediation-and-Feedback]]:** real-time reporting, KPIs, retesting, continuous improvement

## Reference

- [[Tools by Category|Tools-by-Category]]: best-of-breed, tool-agnostic suggestions for each stage
- [[Sources & Contributors|Sources-and-Contributors]]: citations and the people behind the guide

---

## What CPTM is (and isn't)

CPTM is **not a single tool or product:** it is a framework that combines automation and human expertise in a repeatable process. Automated scanners and monitors run around the clock to flag common issues and changes, while skilled penetration testers regularly perform deep-dive analysis and attempted exploits to uncover complex weaknesses. The result is continuous coverage with expert validation: breadth from automation, depth from human adversarial thinking.

It is designed to be **tool-agnostic:** the focus is on *what* needs to be done and *how* to approach it, not on prescribing specific products. See [[Tools by Category|Tools-by-Category]] for suggested implementations.

> **Key takeaway for stakeholders:** Continuous penetration testing offers real-time insights and agile risk management that static annual tests cannot. CPTM is an investment in resilience, ensuring that as an organization's systems and threats evolve, its defenses and testing practices evolve in step.