## Mapping CPTM to Industry Frameworks & Standards

CPTM is rooted in the core principles of major security frameworks. This page maps CPTM to four key references (**NIST SP 800-115**, **MITRE ATT&CK**, **PTES**, and **Gartner CTEM**) and shows how it aligns with each and then **extends or exceeds** their requirements through a continuous, iterative approach.

## NIST SP 800-115

NIST SP 800-115 guides the planning and conduct of technical security assessments. CPTM aligns with its core stages and makes them continuous:

- **Phases (Planning, Execution, Post-Execution):** CPTM Phase 1 maps to NIST Planning; Phases 2–6 make up Execution; Phase 7 covers Post-Execution. Every element NIST expects is present.
- **Techniques & thorough coverage:** CPTM incorporates NIST's assessment techniques within its phases (network mapping and port/service ID in Phase 2, vulnerability scanning in Phase 4, password cracking and exploitation in Phase 5, social engineering in Phases 2 and 5) and schedules them recurrently.
- **Frequency & continuous improvement:** CPTM exceeds NIST by applying the cycle continuously rather than at a point in time, dramatically narrowing the gap between assessments.

**Verdict:** Fully aligned with NIST SP 800-115 and exceeds it by treating the NIST cycle as an iterative loop.

## MITRE ATT&CK

- **Threat modeling & the ATT&CK matrix:** Phase 3 explicitly uses ATT&CK to model adversaries and TTPs, ensuring test cases reflect real-world techniques.
- **Comprehensive adversary emulation:** Phases 2–6 collectively address ATT&CK's full tactic set (Initial Access, Execution, Persistence, Privilege Escalation, Lateral Movement, Collection, Exfiltration, Impact), i.e., the full kill chain, not just entry points.
- **Continuous ATT&CK coverage:** Because ATT&CK is frequently updated, CPTM's continuous nature keeps the threat model current, operationalizing ATT&CK in ongoing validation rather than a one-time reference.
- **MITRE ATLAS for AI/LLM:** For AI systems, CPTM supplements ATT&CK with **MITRE ATLAS**, giving AI attack surfaces the same structured treatment as traditional infrastructure.

**Verdict:** ATT&CK-aligned by design, extended to AI via MITRE ATLAS.

## PTES (Penetration Testing Execution Standard)

PTES defines the overall pen test lifecycle in seven phases. (Note: PTES and OWASP's **Web Security Testing Guide (WSTG)** are distinct: PTES defines the lifecycle, while WSTG provides detailed web-app test cases. CPTM draws on both.)

- **PTES 1: Pre-Engagement Interactions** maps to **[[CPTM Phase 1|Phase-1-Planning-and-Engagement]]**, treating pre-engagement as a continuous, living process.
- **PTES 2: Intelligence Gathering** maps to **[[CPTM Phase 2|Phase-2-Reconnaissance-and-Asset-Discovery]]**, with persistent recon extended to supply chain and AI endpoints.
- **PTES 3: Threat Modeling** maps to **[[CPTM Phase 3|Phase-3-Threat-Modeling-and-Attack-Planning]]**, embedded continuously and enriched with ATT&CK, ATLAS, and supply-chain scenarios.
- **PTES 4: Vulnerability Analysis** maps to **[[CPTM Phase 4|Phase-4-Vulnerability-Assessment-and-Analysis]]**, with ongoing automated and manual analysis across AI/LLM, APIs, and supply chain.
- **PTES 5: Exploitation** maps to **[[CPTM Phase 5|Phase-5-Exploitation-and-Adversarial-Simulation]]**, repeated whenever opportunities arise and extended with AI/API/supply-chain testing and purple teaming.
- **PTES 6: Post-Exploitation** maps to **[[CPTM Phase 6|Phase-6-Post-Exploitation-and-Impact-Analysis]]**, adding cloud-native privilege escalation and IAM abuse.
- **PTES 7: Reporting** maps to **[[CPTM Phase 7|Phase-7-Reporting-Remediation-and-Feedback]]**, adding real-time reporting, defined KPIs, and a structured remediation loop.

**Note on OWASP WSTG:** CPTM practitioners use OWASP WSTG as a continuous reference for web/app testing in Phases 4 and 5 (applying OWASP Top 10 checks on an ongoing basis). The **OWASP Top 10 for LLM Applications** extends this to AI systems, and the **OWASP API Security Top 10** applies specifically to API testing. Each resource addresses a specific technology layer; CPTM applies them in combination.

**Verdict:** Encompasses all seven PTES phases and exceeds them by running the cycle as an ongoing program.

## Gartner CTEM (Continuous Threat Exposure Management)

CTEM defines a five-stage program for ongoing exposure management, the strategic model for programs moving beyond periodic testing. CPTM maps directly to all five stages:

- **CTEM 1: Scoping** maps to **[[CPTM Phase 1|Phase-1-Planning-and-Engagement]]**, with continuous scope review including AI and supply-chain categories.
- **CTEM 2: Discovery** maps to **[[CPTM Phase 2|Phase-2-Reconnaissance-and-Asset-Discovery]]**: always-on recon via EASM, SBOM, AI endpoints, and secrets scanning.
- **CTEM 3: Prioritization** maps to **[[CPTM Phase 3|Phase-3-Threat-Modeling-and-Attack-Planning]]** and **[[Phase 4|Phase-4-Vulnerability-Assessment-and-Analysis]]**, with continuous threat modeling, KEV integration, and EPSS triage.
- **CTEM 4: Validation** maps to **[[CPTM Phase 5|Phase-5-Exploitation-and-Adversarial-Simulation]]** and **[[Phase 6|Phase-6-Post-Exploitation-and-Impact-Analysis]]**: continuous exploitation, adversarial simulation, and purple teaming.
- **CTEM 5: Mobilization** maps to **[[CPTM Phase 7|Phase-7-Reporting-Remediation-and-Feedback]]**, with real-time reporting, KPIs, remediation guidance, and automated retest.

By mapping formally to CTEM, CPTM positions itself as the **operational implementation layer** for enterprise exposure management. Where CTEM defines *what* continuous exposure management should achieve, CPTM defines *how* penetration testing delivers it. Organizations adopting CTEM strategically will find CPTM a natural, complete operational complement.

## How CPTM exceeds these standards

- **NIST 800-115** gave structure and thoroughness → CPTM implements it continuously for real-time risk reduction.
- **MITRE ATT&CK** gave breadth of attacker techniques → CPTM tests them in a rolling fashion (with ATLAS for AI), not sporadically.
- **PTES** gave a complete process → CPTM runs it in a loop so no phase is ever idle.
- **Gartner CTEM** gave the strategic model → CPTM operationalizes every stage at the practitioner level.

All four frameworks share one gap when applied traditionally: the gap **between** tests. CPTM all but eliminates it.