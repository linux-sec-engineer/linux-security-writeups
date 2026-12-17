# TryHackMe: Checkmate — Corporate Password Security & OSINT Assessment

<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/129cdd0a-5f62-4ff7-861f-9524b48b8694" />


**Room Name:** Checkmate  
**Difficulty:** Easy  
**Target OS:** Linux  
**Tags:** OSINT, Password Attacks, Brute-Force, Privilege Escalation, Corporate Audit  
**Date:** 2026/12/18  

---

## 1. Executive Summary

> [!IMPORTANT]
> **Business Impact:** This assessment demonstrates how easily an external attacker can compromise internal corporate infrastructure by leveraging publicly available information (OSINT) and weak password policies. 

This report details the findings of a targeted security assessment focusing on authentication mechanisms and OSINT exposure. The assessment successfully demonstrated that weak password policies and publicly available employee information allow an attacker to compromise internal systems. Immediate implementation of MFA and strict password policies is recommended to mitigate these critical risks.

---

## 2. Scope & Methodology

- **Target:** [Insert IP Address]
- **Objective:** Evaluate the resilience of internal web portals against credential stuffing, brute-force, and OSINT-based attacks.
- **Methodology:** 
  1. **OSINT Gathering:** Harvesting employee names and company terminology.
  2. **Weaponization:** Generating targeted wordlists using `CeWL` and `CUPP`.
  3. **Exploitation:** Brute-forcing internal portals and cracking password hashes.
  4. **Privilege Escalation:** Exploiting local misconfigurations to achieve root access.

---

## 3. Technical Findings & Attack Narrative

### Phase 1: OSINT Exposure & Targeted Wordlist Generation
* **Risk Level:** Medium
* **Description:** Employee names, roles, and company-specific terminology were easily harvestable from public-facing pages. 
* **Action Taken:** Used `CeWL` to scrape the company website and `CUPP` to generate a custom dictionary based on employee profiles.
* **Business Impact:** Proves that generic password policies fail when attackers use targeted social engineering data.

![OSINT / Wordlist Generation](INSERT_SCREENSHOT_URL_HERE)
*Figure 1: Custom targeted wordlist generation based on OSINT.*

### Phase 2: Weak Authentication on Internal Portals
* **Risk Level:** High
* **Description:** The internal helpdesk/employee portal lacked account lockout policies, allowing unlimited brute-force attempts.
* **Action Taken:** Executed a targeted brute-force attack using the custom OSINT-generated wordlist against the login form via Burp Suite / Hydra.
* **Business Impact:** Unauthorized access to internal portals, leading to potential data leakage.

![Portal Brute-Force](INSERT_SCREENSHOT_URL_HERE)
*Figure 2: Successful credential compromise of the internal portal.*

### Phase 3: Default/Weak Credentials on Admin Services
* **Risk Level:** Critical
* **Description:** Administrative services were accessible using default or easily guessable credentials.
* **Action Taken:** Identified default credentials and gained administrative access to the backend.
* **Business Impact:** Full compromise of the administrative panel, allowing configuration changes and data exfiltration.

### Phase 4: Privilege Escalation to Root
* **Risk Level:** Critical
* **Description:** The underlying Linux server contained misconfigured SUID binaries / weak file permissions / vulnerable scripts.
* **Action Taken:** Exploited the misconfiguration to escalate privileges from a standard web user to `root`.
* **Business Impact:** Full server compromise. The attacker now has complete control over the host and can pivot to the wider network.

![Privilege Escalation](INSERT_SCREENSHOT_URL_HERE)
*Figure 3: Successful privilege escalation to root and flag retrieval.*

---

## 4. Strategic Remediation Plan

> [!TIP]
> **Consultant's Recommendation:** Security is not just about fixing bugs; it's about building resilient processes.

| Vulnerability | Immediate Fix (0-30 Days) | Long-Term Strategy (30-90 Days) |
| :--- | :--- | :--- |
| **Weak Passwords** | Enforce minimum 12-character passphrases. Block common passwords. | Implement enterprise password manager and regular training. |
| **No Account Lockout** | Implement lockout after 5 failed attempts with CAPTCHA. | Deploy MFA (Multi-Factor Authentication) on all external portals. |
| **OSINT Exposure** | Remove employee directories and internal tech stack details from public sites. | Conduct regular OSINT audits on the company's digital footprint. |
| **Privilege Escalation** | Patch the specific vulnerable service/binary. | Implement CIS Benchmarks for Linux hardening and regular internal audits. |

---

## 5. Conclusion

The current security posture is insufficient to deter a motivated attacker. By implementing the recommended remediations, the organization can significantly reduce its attack surface and protect critical internal assets.

---

## 6. Tools & References

- **Tools:** Nmap, Burp Suite, Hydra, John the Ripper, CeWL, CUPP, LinPEAS.
- **References:** 
  - [OWASP Authentication Cheatsheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
  - [CIS Benchmarks for Linux](https://www.cisecurity.org/benchmark/distribution_independent_linux)
