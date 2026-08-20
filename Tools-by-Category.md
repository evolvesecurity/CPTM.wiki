## Tool-Agnostic Best Practices & Suggested Tools by Category

> CPTM does not rely on any specific vendor or product. It prescribes **what** must be done and lets organizations choose the **tools** that fit their environment, budget, and expertise. The suggestions below are "best-of-breed" examples; swap them freely, as long as the underlying *capabilities* (continuous discovery, scanning, exploitation, and monitoring) are fully realized across every attack surface.

## Reconnaissance & asset discovery

**External footprint & OSINT:** **Shodan** and **Censys** continuously monitor the internet for your assets and report newly exposed services. **SecurityTrails** (which absorbed Spyse) and **BinaryEdge** cover attack surface and DNS history. **OWASP Amass** enumerates subdomains and maps external networks. **Recon-ng** is a modular web-recon framework automating gathering from DNS, social media, and breach data. **theHarvester** scrapes public sources for emails, subdomains, and IPs.

**Network scanning & mapping:** **Nmap** (scriptable via NSE) scans known networks on a schedule and flags new hosts/ports. In cloud, provider APIs (AWS/Azure/GCP) plus **CloudMapper** or **AzureHound** enumerate instances and services.

**Supply chain & secrets discovery:** **TruffleHog** and **Gitleaks** scan Git repos and commit history for hardcoded secrets and keys. **Syft** generates an SBOM from images and dependencies. Run these in every CI/CD pipeline and on a schedule against all repositories.

**OSINT & threat-intel feeds:** **HaveIBeenPwned** (company emails in breaches), **AlienVault OTX**, and **VirusTotal** alert on indicators tied to your domain/IPs. **Maltego** visualizes OSINT relationships for deeper investigation.

## Vulnerability scanning & analysis

**Network / infrastructure scanners:** **Nessus** (Tenable), **QualysGuard**, and **Rapid7 InsightVM (Nexpose)** for scheduled continuous scanning; **OpenVAS** (Greenbone) as an open-source alternative. Integrate with CISA KEV and EPSS feeds so newly exploited vulnerabilities auto-trigger priority scans.

**Web application scanners (DAST):** **OWASP ZAP** (automatable in daemon/API mode for CI), **Burp Suite** (automated scanner), and commercial options **Acunetix** and **NetSparker**.

**API security testing:** **Postman** and **Insomnia** for continuous API test collections; **Akto** (open-source) for API inventory discovery and OWASP API Top 10 checks; **InQL** and **Clairvoyance** for GraphQL schema extraction and query fuzzing. Embed in CI/CD to trigger on any API contract change.

**AI/LLM security testing:** **Garak** (LLM vulnerability scanner for prompt injection, jailbreaks, data leakage), **PyRIT** (Microsoft's Python Risk Identification Toolkit for GenAI red teaming), and **Promptmap** (prompt-injection testing across endpoints). **MITRE ATLAS** and the **OWASP Top 10 for LLM Applications** are the primary reference frameworks.

**Supply chain & dependency scanning:** **Grype** and **Trivy** (fast container/filesystem scanners with native CI/CD integration), **OWASP Dependency-Check** (broad language support), **Syft** (SBOMs), **StepSecurity Harden-Runner** (monitors/restricts GitHub Actions behavior), and **Semgrep** (static rules targeting supply-chain risk).

**Cloud & container security:** **ScoutSuite** (multi-cloud auditing), **Prowler** (AWS best practices), **Pacu** (AWS exploitation for privilege escalation and lateral movement), and **kube-hunter** (Kubernetes). These cover control-plane issues: IAM misconfigurations, exposed metadata endpoints, and serverless weaknesses.

**Vulnerability management platforms:** **Tenable.sc**, **Qualys VMDR**, or open-source **DefectDojo** aggregate results across scanners into one workflow. DefectDojo integrates with GitLab CI/CD and GitHub Actions, deduplicating and tracking DAST/SAST/SCA/manual findings in a single system.

## Exploitation & post-exploitation

**Exploitation frameworks:** **Metasploit Framework** (hundreds of exploit modules); commercial **Core Impact** and **Canvas**.

**Post-exploitation toolkits:** **Mimikatz** (Windows credential extraction), **Cobalt Strike** (commercial), and open-source **Sliver** for managing compromised machines, escalation, and lateral movement. **BloodHound** (with Neo4j and SharpHound) maps Active Directory trust paths to Domain Admin; **Pacu** is the AWS equivalent.

**Password cracking & brute force:** **Hashcat** and **John the Ripper** for hashes; **Hydra**, **Medusa**, or **Ncrack** for online brute-force against SSH/RDP/web forms, throttled to avoid lockouts.

**Social engineering:** **GoPhish** for automated phishing campaigns; **SET** (Social Engineer's Toolkit) for payload crafting and fake sites.

**Breach & Attack Simulation (BAS):** **AttackIQ**, **SafeBreach**, or **Cymulate** safely automate exploitation and attack paths continuously, complementing human-led testing by validating common ATT&CK technique coverage.

## Continuous monitoring & integration

**CI/CD integration:** **Jenkins**, **GitLab CI**, or **GitHub Actions** run security tools at defined pipeline stages, triggering tests on every code push or infra change.

**Alerting & communication:** **Slack** bots or **Microsoft Teams** webhooks for real-time alerts, linked to vulnerability management and ticketing (**JIRA**, **ServiceNow**) for automatic ticket creation.

**Attack Surface Management (ASM):** **Randori**, **Palo Alto Xpanse**, and similar continuously map assets and probe for exposures, feeding the CPTM team without manual effort.

**Logging & SIEM:** **Splunk**, **QRadar**, or **Elastic Security** show whether CPTM attack simulations are detected, directly informing purple-team outcomes and detection-engineering priorities.

## Summary

A successful CPTM program uses a **suite** of tools rather than one monolith, each addressing discovery, scanning, exploitation, or monitoring. Tools can be swapped in and out; what matters is that the capabilities are fully realized across all attack surfaces: traditional infrastructure, cloud-native environments, APIs, AI/LLM systems, and the software supply chain.