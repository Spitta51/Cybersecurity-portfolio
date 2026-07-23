# Cybersecurity-portfolio
Internal IT security audit and compliance assessment case study
Internal IT Security Audit: Botium Toys Case Study

## Executive Summary
* **Organization:** Botium Toys (US-based retailer expanding globally)
* **Goal:** Assess IT assets, compliance requirements, and security controls to mitigate operational risk.
* **Framework:** NIST Cybersecurity Framework (CSF), PCI DSS, GDPR

---

## Audit Objectives & Scope
* **Scope:** Internal network infrastructure, payment card processing systems, and data privacy controls.
* **Key Risk:** Rapid expansion into international e-commerce without adequate access control or encryption.

---

## Security Controls Assessment

| Control Area | Status | Gaps / Risk Identified |
| :--- | :---: | :--- |
| **Access Control (MFA)** | ❌ Missing | No Multi-Factor Authentication implemented. |
| **Data Encryption** | ❌ Missing | Customer payment data stored/transmitted in plaintext. |
| **Least Privilege Policy** | ❌ Missing | Employees have excessive permissions. |
| **Firewall / Asset Mgmt** | ✅ In Place | Basic firewall rules and asset inventory maintained. |

---

## Key Findings & Recommendations

### 1. Payment Security (PCI DSS)
* **Finding:** Credit card data isn't encrypted at rest or in transit.
* **Recommendation:** Implement end-to-end encryption (E2EE) and tokenization immediately to meet PCI DSS standards.

### 2. Access Management & Identity
* **Finding:** Single-factor authentication exposes systems to credential stuffing.
* **Recommendation:** Enforce MFA across all administrative and user accounts; apply Principle of Least Privilege (PoLP).

### 3. Data Privacy (GDPR)
* **Finding:** Missing formal privacy controls for European Union customers.
* **Recommendation:** Draft explicit privacy policies, consent management, and data retention rules.

---

## Supporting Artifacts
* [Controls & Compliance Checklist (PDF)](YOUR_LINK_HERE)
