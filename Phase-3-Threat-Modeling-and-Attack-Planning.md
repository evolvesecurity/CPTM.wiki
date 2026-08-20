> **Prev:** [[Phase 2 · Reconnaissance & Asset Discovery|Phase-2-Reconnaissance-and-Asset-Discovery]] · **Next:** [[Phase 4 · Vulnerability Assessment & Analysis|Phase-4-Vulnerability-Assessment-and-Analysis]]

## Objective

Turn reconnaissance data into a coherent model of likely attacks and prioritize targets. Testers consider the organization's critical assets, plausible threat actors and their tactics, and where to focus effort for maximum impact, so testing mimics real-world threats rather than chasing random vulnerabilities.

## Process & procedures

**Business & asset prioritization.** Identify the "crown jewels" (critical databases, sensitive data, mission-critical APIs) and map how an attacker might reach them. Maintain a living understanding of business processes and data flows so testing concentrates on systems whose compromise would be most damaging. This is a continuous **asset value assessment**, updated as systems and priorities change.

**Adversary modeling (attacker profiles).** Define and revisit relevant adversaries (financially motivated externals, insiders with credentials, industry-targeting APTs) and their likely TTPs. The **MITRE ATT&CK** matrix is invaluable here: map which tactics (Initial Access, Privilege Escalation, Lateral Movement, etc.) and techniques apply, and ensure testing covers as many as possible (e.g., recurring phishing simulations and password-policy testing for "phishing" and "valid accounts").

**AI/LLM threat scenarios.** Using **MITRE ATLAS**, model prompt injection (direct and indirect via RAG), model inversion, training/fine-tuning data poisoning, insecure model-API configuration, and excessive agency granted to LLM agents. For agentic AI on **MCP** and similar frameworks, model tool-call injection, OAuth token theft via malicious MCP servers, and privilege escalation through over-permissioned capabilities. The **OWASP Top 10 for LLM Applications** provides the taxonomy; every LLM component from Phase 2 should have at least one adversary scenario before Phase 4.

**GenAI-accelerated adversary modeling.** Assume attackers use generative AI to accelerate operations: AI-assisted recon, higher-converting personalized phishing, automated exploit generation for new CVEs, and adaptive lateral-movement tooling. The practical implication is to recalibrate assumed attacker pace and sophistication **upward**, include AI-augmented adversary profiles, and shorten testing cadence to match the compressed time between disclosure and exploitation.

**Supply chain threat scenarios.** Model dependency confusion, compromised CI/CD steps (malicious GitHub Action, poisoned build container), and typosquatted packages. For each critical integration, map the **blast radius** of a compromise: affected systems, exposed data, and detection time. **SLSA** and the **CISA Secure Software Development Framework** provide reference structures.

**Attack path analysis.** Chart sequences from entry point to high-value target (e.g., exposed dev server → weak password pivot → unpatched internal DB → data exfiltration). Document these hypothetical paths for testing in Phase 5. Update frequently: new vulnerabilities open paths, and fixes close them.

**Risk rating & prioritization.** Assign each threat/vulnerability a rating by likelihood and impact. The **CISA KEV Catalog** (confirmed active exploitation) and **EPSS** (30-day exploitation probability) are essential inputs; cross-reference both against the asset inventory in real time so any KEV-listed vulnerability on in-scope systems jumps to the top of the queue. Findings feed the enterprise risk register continuously.

**Test plan formulation.** Build a continually refreshed plan: which tools/techniques for which scenario, required infrastructure (e.g., phishing servers, exfiltration test payloads), and timing. Keep it flexible; new intel can reshape it. This mirrors PTES's Threat Modeling phase, performed repeatedly as new information arrives.

## Continuous aspect

The threat model is a living model, refined every cycle. Each test yields new information (e.g., "the blue team detected us in 2 hours; how would a real attacker adapt?") that adjusts the model. Regular sessions (monthly/quarterly) review emerging campaigns and internal changes (like adopting container orchestration) and fold them into upcoming tests. By continuously integrating behavior frameworks like **ATT&CK and ATLAS**, CPTM keeps testing as dynamic as the threat environment, exceeding NIST 800-115's static target-analysis guidance.