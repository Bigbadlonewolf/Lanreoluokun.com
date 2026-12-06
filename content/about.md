---
title: "About"
recordID: "REC-000"
status: "Accepted"
date: 2026-12-06
summary: "Cloud security and vulnerability engineer, GCP. Vulnerability management at LOG(N) Pacific, GCP security reference architectures at ATBOD, public builds since, and nine years in regulated retail banking before that."
---

**Cloud Security & Vulnerability Engineer (GCP) · Regulated Financial Services · CISSP, CCSP, CISM, ISSMP**

New York, NY · Open to Remote

Targeting Cloud Security Engineer and Vulnerability Management roles at banks, fintechs, and regulated financial institutions.

[LinkedIn](https://linkedin.com/in/lanre-oluokun) · [GitHub](https://github.com/Bigbadlonewolf) · [Email](mailto:lanreolu88@gmail.com)

I find cloud vulnerabilities, rank them by real risk, and get them fixed. CVSS, CISA KEV, EPSS and asset criticality set the order, not the scanner's color. I also build the controls that stop the same finding coming back: just-in-time access with no standing admin, auto-remediation on GCP, and policy checks on Terraform plans before anything deploys.

Then I write down the reasoning: the options I rejected, the trade-offs I accepted, and the assumptions I have not verified. Every project carries that record, reversals included.

## How I decide

Security work is judged on decisions, not deliverables. Three habits:

**I name the condition that would kill my own decision.** For BankVault I chose a custom just-in-time access broker over Google's Privileged Access Manager, then in Preview, and wrote down one exit condition: re-evaluate at general availability. PAM reached GA, the re-evaluation told me to delete code I had just written, and the managed service replaced the grant-issuance mechanism. The original decision carries a supersession note and a table of which sections stand and which fell.

**I put designs under adversarial review and publish what it finds.** The compliance-as-code audit log records three external review rounds and 37 documented findings. One round found an encryption check that passed when the field was `null`. Another found a bug I introduced myself while fixing a different one, written up rather than quietly reverted.

**I write down what a control cannot do.** A policy engine reading Terraform plan output can enforce "you must declare a value." It cannot enforce "that value is truthful," because verifying that needs runtime knowledge the plan JSON does not contain. That gap belongs in the limitations section, not behind a weaker workaround.

## What I do

- Vulnerability management: scan, rank by CVSS, KEV, EPSS and asset criticality, drive the fix, re-scan
- Cloud security on GCP: IAM, just-in-time access, network segmentation, auto-remediation
- Policy-as-code with OPA/Rego, enforced in CI
- Control mapping to PCI DSS, SOC 2 and NIST 800-53, with dated evidence
- Risk documentation: POA&M, risk register, written risk acceptance

## Career

**Independent Security Research · Self-employed**  
Sep 2024 – Present (New York)

- Built and published the projects below: a vulnerability management lab, GCP auto-remediation, a just-in-time access broker, and compliance-as-code.
- Each repo states its verification status rather than implying it. Implementation is AI-assisted; I make the design calls and review every output.

**Cloud Vulnerability Engineer · LOG(N) Pacific**  
Sep 2023 – Aug 2024 (Contract, Remote)

- Ran vulnerability management across 80–200 Windows and Linux assets with Tenable/Nessus, Qualys and OpenVAS.
- Ranked findings by CVSS, CISA KEV, EPSS and Tenable VPR, and raised ServiceNow tickets for system owners to fix them.
- Sent weekly remediation reports to my supervisor and the IT director.
- Wrote KQL queries in Microsoft Sentinel and managed Microsoft Defender for Endpoint posture and device compliance.
- Assessed Azure workloads against CIS Benchmarks and wrote incident response runbooks.

**Cloud Security Architect · ATBOD**  
Sep 2022 – Aug 2023 (Full-time, New Jersey)

- Implemented GCP-focused security reference architectures adopted as deployment baselines.
- Removed standing admin access with just-in-time elevation on Google Cloud Identity.
- Implemented project- and subnet-level segmentation with deny-all defaults and explicit allow rules.
- Replaced shared credentials with SSO and MFA aligned to NIST SP 800-63.
- Administered joiner, mover and leaver access, with regular access reviews.
- Managed customer-managed encryption keys in AWS KMS and Azure Key Vault for hybrid workloads.

**Founder & Managing Director · Bloominglo Limited**  
Jun 2017 – Jan 2021 (Lagos, Nigeria)

- Founded and ran a logistics business supplying promotional items to Nestlé Nigeria as a third-party supplier.
- Built a team of 15 and led new-client acquisition and retention.

**Senior Relationship Manager · First Bank of Nigeria**  
Feb 2008 – Jun 2017 (Full-time, Lagos, Nigeria)

- Managed 200+ client relationships and supervised 20+ operations and retail staff.
- Ran KYC and customer due diligence and reviewed AML alerts.
- Answered internal audit and Central Bank examination requests and tracked each to closure within its deadline.

**IT Help Desk Officer · British American Tobacco**  
Apr 2006 – Feb 2008 (Contract, Ibadan, Nigeria)

- Part of the IT help desk team for a 700+ user factory site.
- Administered user accounts and password resets in Active Directory.

## Internship

**Go Cloud Careers · Executive Cloud Architect Program, including internship**  
Jun 2025 – Present (training program; internship since Jul 2025)

- Assigned research, written reports and cloud design projects.
- Cloud reference architectures for a healthcare organization and a law firm, each with a written risk assessment.

## Projects

Independent portfolio work, not client engagements. The scenarios are set in financial services because that is the industry I know best and the one I am targeting.

### vuln-mgmt-lab: vulnerability management, end to end

**What it is:** Metasploitable 2 behind pfSense, scanned with OpenVAS, Nessus and Qualys. Findings ranked by CVSS, CISA KEV, EPSS and asset criticality.

**Result:** 10 of 10 P1 findings fixed in 0–3 days (MTTR 1.6 days), one risk formally accepted, and a Qualys rescan took Urgent findings from 4 to 0. Includes a policy, risk assessments, a POA&M, an SSP-lite and a risk register, plus a Python triage tool with 10 tests passing in GitHub Actions.

**Limit:** The target is built to be vulnerable, so this shows the process, not real-world findings.

[View on GitHub](https://github.com/Bigbadlonewolf/vuln-mgmt-lab)

### SecureVault: GCP auto-remediation

**What it is:** Security Command Center findings publish to Pub/Sub. A Cloud Function classifies them, applies a fix, writes an audit record to Firestore and BigQuery, and sends an alert. Built with Terraform, CMEK throughout, and a least-privilege custom role for the remediator.

**Result:** The open-firewall path is proven end to end in a live GCP project with a simulated finding: detected, disabled, logged and alerted.

**Limit:** Over-privileged service accounts are alert-only by design; an ADR records why automated IAM stripping was rejected. Deployment is manual: CI validates, it does not promote.

[View on GitHub](https://github.com/Bigbadlonewolf/SecureVault)

### BankVault: just-in-time access broker

**What it is:** Time-bound access to credit-report data with no standing privileged access. Grants run through Google's Privileged Access Manager, with an MFA-freshness check and an append-only audit ledger.

**Result:** 43 Terraform-managed resources applied to GCP, both PAM entitlements live, separation of duties configured. Six ADRs, two of them reversed in the open.

**Limit:** No identity provider is wired yet, so the broker denies every request by design. The end-to-end demonstration is pending.

[View on GitHub](https://github.com/Bigbadlonewolf/bankvault)

### COMPLIANCE_AS_CODE: OPA/Rego policy pipeline

**What it is:** OPA/Rego policies evaluated against Terraform plans. Each control is written once, and PCI DSS v4.0, SOC 2 and NIST 800-53 citations reference the same rule.

**Result:** 163 passing policy tests in CI. Three external adversarial review rounds produced 37 documented findings, each recorded with its fix or its reason for staying open.

**Limit:** Coverage is partial, and CONTROL_COVERAGE.md says which controls are only partly automated.

[View on GitHub](https://github.com/Bigbadlonewolf/COMPLIANCE_AS_CODE)

## Certifications

- CISSP: Certified Information Systems Security Professional (ISC²)
- CCSP: Certified Cloud Security Professional (ISC²)
- CISM: Certified Information Security Manager (ISACA)
- ISSMP: Information Systems Security Management Professional (ISC²)
- GCP Professional Cloud Architect (Google Cloud)
- CC: Certified in Cybersecurity (ISC²)
- CHCSS 310: Certified Hands-On Cybersecurity Specialist (KERNELiOS, 2024)

## Technical skills

- Vulnerability management: Tenable/Nessus, Qualys, OpenVAS, CVSS, CISA KEV, EPSS, POA&M
- Cloud: GCP (primary), Microsoft Azure; AWS for key management only
- Identity and access: IAM, PAM, RBAC, MFA, SSO, just-in-time access, NIST SP 800-63
- Policy-as-code: OPA/Rego, Conftest, Terraform, GitHub Actions
- Monitoring: Microsoft Sentinel and KQL, Microsoft Defender for Endpoint
- Compliance: PCI DSS v4.0, SOC 2, NIST SP 800-53, CIS Benchmarks, KYC/CDD

## Education

**BTech, Computer Science and Engineering** · Ladoke Akintola University of Technology (LAUTECH), 1998–2004

*Last updated: December 2026*
