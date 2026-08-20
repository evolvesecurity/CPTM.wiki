# Introduction

> **On this page:** the problem with point-in-time testing, what CPTM is, and the frameworks it builds on.
> **Next:** [[Phase 1 · Planning & Engagement|Phase-1-Planning-and-Engagement]]

## The problem: the window of exploitability

In today's threat landscape, where new vulnerabilities and attack techniques emerge daily, security assessments can no longer be treated as a one-and-done annual exercise. Traditional penetration tests conducted once or twice a year yield valuable insight but leave long gaps during which untested changes and weaknesses accumulate. A deployment or code update between test windows can introduce critical vulnerabilities that remain undiscovered for months, creating a **"window of exploitability" (WoE)** that attackers can readily exploit.

For example, an organization that pen-tests only every June and December would leave any vulnerability introduced in July untested until the next cycle, potentially giving adversaries a five-month head start. This approach is increasingly inadequate for fast-paced IT environments and industries with high security requirements.

## The response: continuous testing

Continuous Penetration Testing moves from point-in-time tests to ongoing, iterative assessment so that security testing keeps pace with the speed of infrastructure change. The methodology runs frequent (often daily, weekly, or on-demand) cycles of scanning, probing, and validating defenses, so vulnerabilities are caught and remediated as soon as they surface. This keeps security posture robust even as organizations rapidly innovate and scale, and it aligns naturally with Agile and DevOps by embedding testing into the continuous delivery pipeline.

## Automation + human expertise

CPTM is a comprehensive framework, not a product. It combines two complementary layers:

- **Automation** runs around the clock to flag common issues and detect changes, providing real-time coverage of the full attack surface.
- **Human-led testing** brings creativity and adversarial thinking that tools alone cannot achieve: deep-dive analysis, business-logic abuse, and attack chaining.

Together they deliver a "best of both worlds" approach: continuous coverage with expert validation.

## Built on established frameworks

CPTM draws on respected standards for completeness and rigor, then extends them into a continuous model:

- **NIST SP 800-115:** overall structure and rigor in planning, execution, and reporting.
- **MITRE ATT&CK:** informs threat modeling and ensures coverage of adversary tactics and techniques (supplemented by **MITRE ATLAS** for AI systems).
- **PTES:** the full penetration testing lifecycle, from pre-engagement to reporting, embedded into a continuous loop.
- **Gartner CTEM:** CPTM maps to all five stages of Continuous Threat Exposure Management, serving as its operational implementation layer.

See [[Framework Mapping|Framework-Mapping]] for the detailed crosswalk.

By adhering to these frameworks CPTM ensures completeness and reliability; by extending them into a continuous model, it achieves a higher level of assurance than traditional methods. The following phases detail the full methodology; see the [[Home|Home]] page for the complete map.