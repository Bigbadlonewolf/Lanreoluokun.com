---
title: "About"
recordID: "REC-000"
status: "Accepted"
date: 2026-12-29
summary: "Vulnerability management and technology risk. Vulnerability management at LOG(N) Pacific, GCP security at ATBOD, public labs since, and nine years in regulated retail banking before that."
---

**Vulnerability Management & Technology Risk · Regulated Financial Services · CISSP, CCSP, CISM, ISSMP**

New York, NY · Open to Remote

Targeting vulnerability management and technology risk roles at banks, fintechs, and regulated financial institutions.

[LinkedIn](https://linkedin.com/in/lanre-oluokun) · [GitHub](https://github.com/Bigbadlonewolf) · [Email](mailto:lanreolu88@gmail.com)

I find vulnerabilities, rank them by real risk, and track them to closure. CVSS, CISA KEV, EPSS and asset criticality set the order, not the scanner's color. Before security I spent nine years at First Bank of Nigeria, ending as Head of Retail Banking across four branches, where audits and regulatory exams were part of the job.

## How I work

**I write the answer key before the first scan.** In cloud-vuln-lab I planted 10 known flaws and 13 weak settings, wrote them down, then measured what each scanner actually found. That is how I know Nessus missed the Samba flaw and OpenVAS did not name PrintNightmare.

**I prove fixes by re-scan, not by ticket status.** A finding closes when the next scan says it is gone. In cloud-vuln-lab, Nessus Critical and High went from 190 to 0 that way.

**I write down what a lab cannot prove.** Every lab says what it does not show. A server built to be vulnerable proves process, not real-world findings.

## What I do

- Vulnerability management: scan, rank by CVSS, KEV, EPSS and asset criticality, drive the fix, re-scan
- Technology risk: risk registers, control tests, written risk acceptance, board reporting
- Compliance mapping: NYDFS Part 500, NIST 800-53, PCI DSS, CIS Benchmarks
- Cloud security on GCP and Azure: IAM, just-in-time access, network segmentation

## Career

**Independent Security Researcher · Self-employed**  
Sep 2024 – Present (New York)

- Built and published the labs below. Each one states what it does not prove.
- Implementation is AI-assisted; I make the design calls and review every output.

**Cloud Vulnerability Engineer · LOG(N) Pacific**  
Sep 2023 – Aug 2024 (Contract, Remote)

- Ran vulnerability management across 80–200 Windows and Linux assets with Tenable/Nessus, Qualys and Wazuh.
- Ranked findings by CVSS, CISA KEV, EPSS and Tenable VPR, and raised ServiceNow tickets for system owners to fix them.
- Sent weekly remediation reports to my supervisor and the IT director.
- Wrote KQL queries in Microsoft Sentinel and worked in Microsoft Defender for Endpoint.
- Assessed Azure workloads against CIS Benchmarks and wrote incident response runbooks.

**Cloud Security Architect · ATBOD**  
Sep 2022 – Aug 2023 (Full-time, Remote)

- Implemented GCP-focused security reference architectures adopted as deployment baselines.
- Removed standing admin access with just-in-time elevation on Google Cloud Identity.
- Implemented project- and subnet-level segmentation with deny-all defaults and explicit allow rules.
- Administered joiner, mover and leaver access, with regular access reviews.
- Managed customer-managed encryption keys in AWS KMS for hybrid workloads.

**Founder & Managing Director · Bloominglo Limited**  
Jun 2017 – Jan 2021 (Lagos, Nigeria)

- Founded and ran a logistics business supplying promotional items to Nestlé Nigeria as a third-party supplier.
- Built a team of 15 and led new-client acquisition and retention.

**Head of Retail Banking · First Bank of Nigeria**  
Feb 2013 – Mar 2017 (Full-time, Lagos, Nigeria)

- Led retail banking across four branches and 60+ staff.
- Answered internal audit and Central Bank examination requests and tracked each to closure within its deadline.

**Senior Relationship Manager · First Bank of Nigeria**  
Feb 2008 – Jan 2013 (Full-time, Lagos, Nigeria)

- Managed client relationships and ran KYC and customer due diligence.

**IT Help Desk Officer · British American Tobacco**  
Apr 2006 – Feb 2008 (Contract, Ibadan, Nigeria)

- Part of the IT help desk team for a 700+ user factory site.
- Administered user accounts and password resets in Active Directory.

## Internship

**Go Cloud Careers · Executive Cloud Architect Program, including internship**  
Jun 2025 – Present (training program; internship since Jul 2025)

- Assigned research, written reports and cloud design projects.
- Cloud reference architectures for a healthcare organization and a law firm, each with a written risk assessment.

## Labs

Independent lab work, not client engagements. Set in financial services because that is the industry I know best and the one I am targeting.

### cloud-vuln-lab: two scanners, planted flaws

**What it is:** Five cloud servers with 8 known exploited CVEs (10 instances) and 13 weak settings planted, answer key written before the first scan. Scanned with Nessus and OpenVAS, with and without login.

**Result:** Each scanner found 9 of 10 flaws with login; together 10 of 10. Nessus Critical and High went from 190 to 0, every fix proved by re-scan, two risks formally accepted, and the lab torn down with evidence.

**Limit:** The servers were built to be vulnerable, so this shows scanner coverage and process, not real-world findings.

[View on GitHub](https://github.com/Bigbadlonewolf/cloud-vuln-lab)

### harbor-point-tech-risk-lab: technology risk for a fictional bank

**What it is:** A technology risk program for a fictional New York community bank, on synthetic data.

**Result:** Risk register, policies, control tests, an NYDFS Part 500 gap assessment and a board report.

**Limit:** Fictional bank and synthetic data.

[View on GitHub](https://github.com/Bigbadlonewolf/harbor-point-tech-risk-lab)

### vuln-mgmt-lab: vulnerability management, end to end

**What it is:** Metasploitable 2 behind pfSense, scanned with OpenVAS, Nessus and Qualys. Findings ranked by CVSS, CISA KEV, EPSS and asset criticality.

**Result:** 10 of 10 P1 findings fixed in 0–3 days (MTTR 1.6 days), one risk formally accepted, and a Qualys rescan took Urgent findings from 4 to 0. Includes a policy, risk assessments, a POA&M, an SSP-lite and a risk register, plus a Python triage tool with 10 tests passing in GitHub Actions.

**Limit:** The target is built to be vulnerable, so this shows the process, not real-world findings.

[View on GitHub](https://github.com/Bigbadlonewolf/vuln-mgmt-lab)

## Certifications

- CISSP: Certified Information Systems Security Professional (ISC²)
- CCSP: Certified Cloud Security Professional (ISC²)
- CISM: Certified Information Security Manager (ISACA)
- ISSMP: Information Systems Security Management Professional (ISC²)
- CC: Certified in Cybersecurity (ISC²)
- CHCSS 310: Certified Hands-On Cybersecurity Specialist (KERNELiOS, 2024)

## Technical skills

- Vulnerability management: Tenable/Nessus, Qualys, OpenVAS, Wazuh, CVSS, CISA KEV, EPSS, POA&M
- Risk and compliance: risk registers, control testing, NYDFS Part 500, NIST SP 800-53, PCI DSS v4.0, CIS Benchmarks, KYC/CDD
- Cloud: GCP, Microsoft Azure; AWS for key management only
- Identity and access: IAM, PAM, RBAC, just-in-time access
- Monitoring: Microsoft Sentinel and KQL, Microsoft Defender for Endpoint

## Education

**BTech, Computer Science and Engineering** · Ladoke Akintola University of Technology (LAUTECH), 1998–2004

*Last updated: December 2026*
