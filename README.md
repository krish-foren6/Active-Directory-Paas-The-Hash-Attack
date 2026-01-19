# Active Directory Attack Chaining: Kerberoasting ➝ Pass-the-Hash

## Overview
This repository documents a hands-on **Active Directory pentesting lab** focused on understanding how credential abuse techniques can be chained in real-world internal attack scenarios.

The goal of this lab was not exploitation, but to analyze **attack impact**, understand **post-compromise risks**, and identify **effective defensive mitigations**.

---

## Lab Scope
- Active Directory domain (lab environment)
- Multiple domain users and service accounts
- Domain-joined workstation and domain controller

> ⚠️ No real-world systems were targeted. All activities were performed in a controlled lab setup.

---

## Attack Chain Summary
The following high-level attack chain was explored:

- **Kerberoasting** to identify exposure of service account credentials
- **Credential dumping** leading to NTLM hash access
- **Pass-the-Hash** authentication without password cracking
- Post-authentication validation to assess privileges and group memberships

This demonstrated how attackers can move laterally using **hashes alone**, without ever knowing the plaintext password.

---

## Key Observations
- Password cracking is **not always required** for authentication
- NTLM hash exposure alone can enable access and lateral movement
- Privilege and group enumeration defines the **true security impact**
- Over-privileged or misconfigured accounts significantly increase risk

---

## Impact Assessment
After successful authentication, validation was performed to understand:
- User identity context
- Assigned privileges
- Group memberships and access scope

This step was critical to evaluate **real-world impact**, not just initial access.

---

## Defensive Mitigations & Best Practices
The lab highlighted the importance of the following controls:

- Restrict or disable **NTLM authentication** where possible
- Prefer **Kerberos-only** authentication
- Protect **LSASS memory** using RunAsPPL
- Rotate service account credentials regularly
- Use **Group Managed Service Accounts (gMSA)**
- Enforce **least privilege** across users and services
- Monitor lateral movement and credential abuse via **SIEM / EDR**

Security should focus on **breaking attack chains**, not just blocking individual techniques.

---

## Learning Outcomes
This exercise reinforced:
- The importance of understanding attacker behavior to design better defenses
- Credential protection is as critical as password protection
- Detection and monitoring are essential after initial compromise
- Strong security posture requires both **offensive awareness** and **defensive controls**

---

## Disclaimer
This repository is intended **strictly for educational purposes**.
All techniques were tested in a controlled lab environment.  
No production or unauthorized systems were involved.
