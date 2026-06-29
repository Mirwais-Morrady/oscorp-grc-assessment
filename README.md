# Oscorp Industries - NIST CSF Cyber Security Assessment

*A GRC portfolio project demonstrating end-to-end cyber security program design using the NIST Cybersecurity Framework*

![Framework: NIST CSF](https://img.shields.io/badge/Framework-NIST%20CSF-blue) ![Status: Portfolio Project](https://img.shields.io/badge/Status-Portfolio%20Project-green)

---

## About This Project

Oscorp Industries is a fictional bioengineering company used as the case study in the GRC Mastery course by UnixGuy. This repository represents the capstone of that course, packaged as a professional portfolio piece.

The project is not a real consulting engagement. Oscorp does not exist. The goal is to demonstrate practical GRC skills using a realistic scenario, and everything here should be read in that context.

The work covers the full lifecycle of a NIST CSF assessment: scoping the engagement, evaluating controls across all five functions, identifying gaps, and designing a prioritised remediation roadmap. Specific skill areas include NIST CSF assessment, risk identification, TPRM, vulnerability management, IAM, DLP, incident response planning, and executive stakeholder communication.

If you are a GRC practitioner, feel free to download the blank template from the `templates/` folder and use it for your own organisation.

---

## The Scenario

Oscorp is a fictional mid-sized bioengineering company specialising in medication research. Their environment is cloud-first, built on Microsoft Azure, Office 365, and SharePoint. Their most critical asset is a proprietary medication formula stored in a SQL Server database. Their primary third-party supplier is Horizon Labs, a SaaS provider used for scientific data analysis.

At the start of the engagement, Oscorp had no CISO, no Information Security policy, no SIEM, no MFA, no TPRM process, and was using Qualys for vulnerability scanning on an ad-hoc basis only.

The consultant was engaged to assess Oscorp's current security posture and design a 3-year cyber security program to bring them to a mature baseline.

---

## Assessment Methodology

The evaluation standard used was the NIST Cybersecurity Framework, covering all five functions: Identify, Protect, Detect, Respond, and Recover.

Each control was assessed using interview-style questions (captured in the 'Interview questions asked' column in the spreadsheet). Controls were rated Pass, Fail, or N/A, with written commentary explaining the rating. The findings across all five functions were then used to produce a prioritised remediation roadmap with short, medium, and long-term workstreams.

---

## Key Findings Summary

| NIST Function | Result | Summary |
|---|---|---|
| Identify | FAIL | No InfoSec policy, no cyber risk process, no TPRM, incomplete asset management |
| Protect | PARTIAL | Physical security and BCP strong; IAM, DLP, and data classification deficient |
| Detect | FAIL | No SIEM, no monitoring; only Microsoft Defender alerts reviewed ad-hoc |
| Respond | FAIL | No incident response plans, no defined roles, no detection-to-response process |
| Recover | PASS | DR plans tested, backups in place; strongest function assessed |

---

## Top Recommendations

1. Establish cyber security governance: hire a CISO, create an Information Security policy, and define roles and responsibilities across the organisation.
2. Deploy two-factor authentication across all users and systems.
3. Implement a SIEM to build a detection capability from the ground up.
4. Develop an incident response capability, including documented plans and regular tabletop exercises.
5. Establish a Third-Party Risk Management program, starting with Horizon Labs as the first vendor to assess.

---

## Repository Contents

| File/Folder | Description |
|---|---|
| `docs/oscorp-current-state.pdf` | Oscorp's current cyber security controls at the start of the engagement |
| `docs/capstone-solution.pdf` | Recommended remediation actions from the course capstone |
| `assessment/NIST-CSF-Assessment-Oscorp-SOLUTION.xlsx` | Completed NIST CSF assessment with all ratings and commentary |
| `templates/NIST-CSF-Assessment-TEMPLATE.xlsx` | Blank NIST CSF template, free to use for your own organisation |

---

## Using the Template

The blank NIST CSF assessment template is in the `templates/` folder. Download it and use it to run your own assessment.

It covers all five NIST CSF functions, includes interview questions for each control to guide your evidence gathering, has a Pass/Fail/N/A rating column with a comments field, and requires no attribution. Use it freely.

---

## Skills Demonstrated

NIST CSF | GRC | Risk Assessment | Cyber Security Program Design | TPRM | Vulnerability Management | IAM | Data Loss Prevention | Incident Response Planning | Security Awareness | Audit Program Design | Executive Communication

