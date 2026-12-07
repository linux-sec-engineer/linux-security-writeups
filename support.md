# TryHackMe: Support - (medium) challenge.

<img width="1200" height="816" alt="image" src="https://github.com/user-attachments/assets/e180e8c9-ec72-4729-8bbb-66f29d0233f2" />


**Machine Name:** Support  
**Difficulty:** Medium  
**Target OS:** Linux  
**Tags:** Enumeration, Web Exploitation, Privilege Escalation, Kill Chain Analysis  
**Date:** 2026/12/07

---

## 1. Executive Summary
*Briefly describe the attack chain (2-3 sentences). What was the initial entry point, how was privilege escalation achieved, and what is the primary business risk?*
> **Example:** "Initial access was achieved by exploiting a [vulnerability] in [service], followed by privilege escalation via [method]. This demonstrates a critical failure in [security principle, e.g., input validation / least privilege], allowing a full system compromise."

---

## 2. Cyber Kill Chain Analysis

### Phase 1: Reconnaissance
*Goal: Identify the target and map the attack surface.*
- **Tools:** [e.g., Nmap, Gobuster, Wappalyzer]
- **Findings:** 
  - Open ports/services: `[List key findings, e.g., Port 80 (Apache), Port 22 (SSH)]`
  - Discovered vectors: `[e.g., Hidden directory, specific software version]`

### Phase 2: Weaponization
*Goal: Create or adapt an exploit payload for the identified vulnerability.*
- **Vulnerability:** [e.g., CVE-XXXX-XXXX, or specific misconfiguration]
- **Payload/Method:** *[Describe what you prepared. e.g., "Crafted a reverse shell payload in Python" or "Prepared a malicious SQL injection string"]*

### Phase 3: Delivery
*Goal: Transmit the weaponized payload to the target.*
- **Vector:** *[How did you send it? e.g., "Submitted via web form", "Uploaded via unauthenticated file upload endpoint", "Sent via crafted HTTP request in Burp Suite"]*

### Phase 4: Exploitation (Gaining Access)
*Goal: Trigger the vulnerability to execute code on the target.*
- **Action:** *[Describe the execution. e.g., "The server executed the payload, returning a reverse shell"]*
- **Result:** Initial foothold achieved as `[username]`.

### Phase 5: Installation
*Goal: Maintain persistence on the target system.*
- **Action:** *[In a CTF, this is often getting a stable shell or finding a way to return. e.g., "Upgraded to a fully interactive TTY shell using Python pty" or "Added an SSH key to authorized_keys"]*

### Phase 6: Command and Control (C2)
*Goal: Establish a channel to remotely control the compromised asset.*
- **Action:** *[e.g., "Established a stable netcat reverse shell connection back to the attack machine on port 4444"]*

### Phase 7: Actions on Objectives
*Goal: Achieve the attacker's ultimate goal (in CTF: flags; in real life: data exfiltration, ransomware, etc.).*
- **User Objective:** Retrieved `user.txt` from `[path]`.
- **Privilege Escalation:** Identified `[vulnerability, e.g., SUID binary / misconfigured cron job]`, exploited it to gain `root` access, and retrieved `root.txt`.

---

## 3. Remediation & Breaking the Kill Chain (Consultant's Perspective)
*How do we defend against this specific attack path?*

1. **Break Reconnaissance:** *[e.g., "Implement strict firewall rules (UFW) to limit exposed ports. Hide server version banners."] *
2. **Break Exploitation/Delivery:** *[e.g., "Patch [Software] to the latest version. Implement strict input validation and sanitize all user-supplied data."] *
3. **Break Installation/C2:** *[e.g., "Deploy egress filtering to prevent unauthorized outbound connections. Use AppArmor/SELinux to restrict shell execution."] *
4. **Break Actions on Objectives:** *[e.g., "Enforce Principle of Least Privilege. Remove unnecessary SUID bits. Implement robust file integrity monitoring (e.g., AIDE)."] *

---

## 4. Tools & References
- **Tools:** Nmap, Gobuster, Burp Suite, [Others]
- **References:** [Link to relevant CVE, GTFOBins entry, or official documentation]
