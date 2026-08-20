> **Prev:** [[Phase 1 · Planning & Engagement|Phase-1-Planning-and-Engagement]] · **Next:** [[Phase 3 · Threat Modeling & Attack Planning|Phase-3-Threat-Modeling-and-Attack-Planning]]

## Objective

Continuously identify and enumerate all potential attack vectors in the environment, maintaining an up-to-date view of the attack surface through both passive intelligence gathering and active scanning. Reconnaissance is not a one-off preliminary step but an **always-on discovery process** that catches changes in real time: new servers, domains, accounts, or software deployments.

## Process & procedures

**External attack surface monitoring.** Use External Attack Surface Management (EASM) tooling to continuously map the internet-facing footprint (domains, IP ranges, company names), surfacing unknown or unmanaged assets such as new subdomains, cloud instances, APIs, and third-party services. Monitor DNS registrations, SSL certificates, cloud metadata, and IP space, and watch for leaked credentials or data on dark-web sites and pastebins.

**Internal asset discovery.** Run scheduled network scans (authenticated, agent-based, or unauthenticated) to find new hosts, devices, open ports, or topology changes. Integrate with cloud/virtualization APIs to list instances and containers as they are created, and alert whenever a new host joins the domain or a critical service is enabled.

**OSINT and threat intelligence.** Continuously gather open-source intelligence about the organization and its industry, monitoring new exploits affecting in-use software, attacker forums and threat-intel feeds, and breach/credential dumps that could feed password-spraying tests. Recon blends into mapping the **threat landscape**, not just the IT assets.

**Supply chain & dependency discovery.** Extend recon to the software supply chain: continuously enumerate third-party libraries, open-source dependencies, SaaS integrations, and CI/CD components. **Syft** generates an SBOM from images and repos; **Grype** scans those SBOMs against vulnerability databases. Any newly introduced or silently updated dependency should surface automatically, eliminating supply-chain blind spots before they become breach vectors (cf. Log4Shell, SolarWinds-style compromises).

**AI/LLM & agentic endpoint discovery.** Explicitly enumerate exposed model inference APIs, RAG pipeline components, vector databases, and LLM-backed chatbots/agents. Any AI service accepting external input is new attack surface. Pay particular attention to **agentic AI on protocols like MCP (Model Context Protocol):** each MCP server, tool integration, and OAuth-delegated capability is a novel lateral-movement and data-exfiltration path. **MITRE ATLAS** provides a taxonomy for mapping AI-specific vectors.

**Non-Human Identity (NHI) discovery.** Modern environments hold far more machine identities than human ones: service accounts, API keys, OAuth tokens, CI/CD credentials, cloud IAM roles, and integration secrets. Enumerate NHIs to find dormant accounts, over-permissioned tokens, long-lived credentials needing rotation, and excessive OAuth scopes. **TruffleHog** and **Gitleaks** cover secrets in repos; cloud IAM consoles, CloudTrail analysis, and Entra ID auditing surface machine-identity sprawl. NHI findings feed directly into later privilege-escalation and lateral-movement testing.

**Vulnerability intelligence (lightweight, continuous).** Continuous port scans (e.g., **Nmap**) reveal newly exposed database ports or services. Periodic banner grabbing and service fingerprinting build a version knowledge base, so when a new critical CVE lands, every affected host is flagged immediately.

**Covert reconnaissance.** As in PTES intelligence gathering, CPTM may include social-media profiling (inadvertent employee disclosures on LinkedIn/Twitter) and periodic physical-security recon where in scope, performed regularly, not just at engagement start.

## Continuous aspect

Reconnaissance becomes ongoing monitoring; automation is mandatory. Tools running 24/7 detect changes and notify the team instantly. The moment a developer exposes a new web port, assessment can begin. No asset stays "unknown" or "untested" for long. Integrating recon with configuration management and DevOps pipelines means new releases automatically trigger scans on updated components. This operationalizes NIST 800-115's Discovery activity as a repeated, real-time process delivering true visibility into the environment.