# Vortex Tech Cyber Security Internship — Week 4 (Final Task)

## Mini Incident Response Plan — TechMart Online Store

**Name:** Muhammad Hammad Rauf
**Track:** Cyber Security Internship
**Week:** 4 of 4 (Final Task)

---

## 📌 Overview

This repository contains my final submission for the Vortex Tech Cyber Security
Internship. The task was to step into the mindset of a security team responding
to a real breach — researching incident response best practices and writing a
structured, realistic Incident Response Plan for a hypothetical company breach
scenario, based on the **NIST Incident Response Lifecycle**.

---

## 📂 Repository Structure

```
vortextech-cybersec-week4/
│
├── Mini_Incident_Response_Plan_TechMart.docx   # Full incident response plan
└── README.md                                    # This file
```

---

## 🏢 Scenario Summary

**Company:** TechMart Online Store (fictional medium-sized e-commerce business)
**Incident:** Customer data breach caused by an unsecured API endpoint
**Data Exposed:** Customer names, email addresses, phone numbers, shipping addresses
**Data NOT Exposed:** Passwords, payment card details, admin credentials
**Detection:** SIEM alert on abnormal API traffic + customer phishing complaints
**Severity:** Critical (Severity Level 1)
**Status:** Contained and resolved within the same business day

---

## 🧭 Framework Used — NIST Incident Response Lifecycle

The report applies all six phases of the NIST Incident Response Lifecycle
(NIST SP 800-61 Rev. 2) to the scenario above:

| Phase | Summary |
|-------|---------|
| **1. Preparation** | Policies, Incident Response Team, security tools, backups, and training already in place before the breach |
| **2. Detection & Analysis** | SIEM alerts, log correlation, and customer complaints used to confirm and scope the incident |
| **3. Containment** | Vulnerable API disabled, suspicious IPs blocked, compromised keys revoked |
| **4. Eradication** | Root cause (missing API authentication) patched; authorization checks added; keys rotated |
| **5. Recovery** | Systems verified, restored, and monitored; customers notified transparently |
| **6. Lessons Learned** | Post-incident review; mandatory API security testing and continuous improvement plan adopted |

---

## 📢 Communication Plan

The report includes a full internal and external communication plan covering:
- Escalation timeline (Incident Response Team → SOC Manager → CISO → Executive
  Management → Legal/Compliance, within defined time windows)
- Customer notification approach (what was exposed, password reset guidance,
  phishing awareness)
- Regulatory/business partner notification considerations
- Approved communication channels and documentation requirements

---

## 🛡️ Preventive Measures (Root-Cause Focused)

Since the breach originated from an unsecured API, the report's top
recommendations focus on:

1. **Mandatory API authentication & authorization** (OAuth 2.0 / JWT, RBAC, least privilege)
2. **API rate limiting, logging, and continuous monitoring**
3. **Secure Software Development Lifecycle (Secure SDLC)** — security testing before every deployment

Additional recommendations cover MFA, employee awareness training, data
encryption, and a long-term security roadmap (0–3 years).

---

## 📄 Full Report

See [`Mini_Incident_Response_Plan_TechMart.docx`](./Mini_Incident_Response_Plan_TechMart.docx)
for the complete report, including:

- Company background & IT infrastructure
- Cyber threat landscape and risk analysis
- Full incident timeline and business impact analysis
- Risk matrix and business impact analysis
- References (APA format) and appendices (IoCs, IRT roster, sample incident form, post-incident checklist)

---

## 📚 Key References

- NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide
- OWASP API Security Top 10
- OWASP Top 10 Web Application Security Risks
- CISA Cybersecurity Best Practices
- ISO/IEC 27001:2022

---

*Vortex Tech Internship Program · 2026 — Final Task, Cyber Security Internship Track*
