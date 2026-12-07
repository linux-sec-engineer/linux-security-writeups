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
- **Tools:** [Nmap, Gobuster, Wappalyzer, Nikto]
**Findings:**
- **Open ports/services:** 
  - Port 22: OpenSSH 9.6p1 Ubuntu (Unlikely initial vector, but noted).
  - Port 80: Apache/2.4.58 (Ubuntu) hosting "Support Operations Panel".
- **Technology Stack:** PHP-based application (evidenced by `PHPSESSID` cookie and standard cache headers).
- **Discovered vectors & Misconfigurations:**
  1. **Information Disclosure:** `/info.php` is publicly accessible, exposing full `phpinfo()` output (system paths, PHP version, environment variables).
  2. **Directory Listing:** `/includes/` directory has indexing enabled, exposing internal file structure.
  3. **Session Security:** `PHPSESSID` cookie is created without the `HttpOnly` flag, making it susceptible to client-side script access.
  4. **Authentication Boundaries:** `/dashboard.php` and `/api.php` return `302 Redirect` to `index.php`, indicating session-based access control is in place.

**nmap -sS -sC -sV --reason --version-all -p- 10.64.136.228**
```
nmap -sS -sC -sV --reason --version-all -p- 10.64.136.228

Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 18:07 UTC
Nmap scan report for ip-10-64-136-228.ec2.internal (10.64.136.228)
Host is up, received echo-reply ttl 64 (0.00036s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 64 OpenSSH 9.6p1 Ubuntu 3ubuntu13.11 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 df:26:c7:e0:7b:35:9d:d0:bd:95:92:f9:af:aa:d8:50 (ECDSA)
|_  256 32:6a:d1:8f:ee:ba:bb:90:3a:2e:5c:40:b0:00:bd:29 (ED25519)
80/tcp open  http    syn-ack ttl 64 Apache httpd 2.4.58 ((Ubuntu))
|_http-title: Support Operations Panel
| http-cookie-flags: 
|   /: 
|     PHPSESSID: 
|_      httponly flag not set
|_http-server-header: Apache/2.4.58 (Ubuntu)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 9.46 seconds
```

Find out fingerprints of the targeted web-server.
**curl -I 10.64.136.228**
```
HTTP/1.1 200 OK
Date: Mon, 07 Dec 2026 18:15:53 GMT
Server: Apache/2.4.58 (Ubuntu)
Set-Cookie: PHPSESSID=gen5n1331a41asisp2ks9gbup5; path=/
Expires: Thu, 19 Nov 1981 08:52:00 GMT
Cache-Control: no-store, no-cache, must-revalidate
Pragma: no-cache
Content-Type: text/html; charset=UTF-8
```



**nikto -h 10.64.136.228**

```

 nikto -h 10.64.136.228
- Nikto v2.1.5
---------------------------------------------------------------------------
+ Target IP:          10.64.136.228
+ Target Hostname:    ip-10-64-136-228.ec2.internal
+ Target Port:        80
+ Start Time:         2026-12-07 18:17:48 (GMT0)
---------------------------------------------------------------------------
+ Server: Apache/2.4.58 (Ubuntu)
+ Cookie PHPSESSID created without the httponly flag
+ The anti-clickjacking X-Frame-Options header is not present.
+ No CGI Directories found (use '-C all' to force check all possible dirs)
+ DEBUG HTTP verb may show server debugging information. See http://msdn.microsoft.com/en-us/library/e8z01xdh%28VS.80%29.aspx for details.
+ /config.php: PHP Config file may contain database IDs and passwords.
+ OSVDB-3268: /includes/: Directory indexing found.
+ OSVDB-3092: /includes/: This might be interesting...
+ OSVDB-3233: /info.php: PHP is installed, and a test script which runs phpinfo() was found. This gives a lot of system information.
+ OSVDB-5292: /info.php?file=http://cirt.net/rfiinc.txt?: RFI from RSnake's list (http://ha.ckers.org/weird/rfi-locations.dat) or from http://osvdb.org/
+ 6544 items checked: 0 error(s) and 8 item(s) reported on remote host
+ End Time:           2026-12-07 18:18:00 (GMT0) (12 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested
```


**gobuster dir -u http://10.64.136.228 -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -x php,html,js,bak**

```
root@ip-10-64-80-19:~# gobuster dir -u http://10.64.136.228 -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -x php,html,js,bak
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.64.136.228
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Extensions:              php,html,js,bak
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/.hta.php             (Status: 403) [Size: 278]
/.hta.js              (Status: 403) [Size: 278]
/.hta.html            (Status: 403) [Size: 278]
/.hta                 (Status: 403) [Size: 278]
/.htaccess            (Status: 403) [Size: 278]
/.hta.bak             (Status: 403) [Size: 278]
/.htaccess.html       (Status: 403) [Size: 278]
/.htaccess.js         (Status: 403) [Size: 278]
/.htaccess.bak        (Status: 403) [Size: 278]
/.htpasswd            (Status: 403) [Size: 278]
/.htaccess.php        (Status: 403) [Size: 278]
/.htpasswd.php        (Status: 403) [Size: 278]
/.htpasswd.js         (Status: 403) [Size: 278]
/.htpasswd.html       (Status: 403) [Size: 278]
/.htpasswd.bak        (Status: 403) [Size: 278]
/api.php              (Status: 302) [Size: 0] [--> index.php]
/config.php           (Status: 200) [Size: 0]
/dashboard.php        (Status: 302) [Size: 0] [--> index.php]
/footer.php           (Status: 200) [Size: 1253]
/includes             (Status: 301) [Size: 317] [--> http://10.64.136.228/includes/]
/index.php            (Status: 200) [Size: 2591]
/index.php            (Status: 200) [Size: 2591]
/info.php             (Status: 200) [Size: 73284]
/info.php             (Status: 200) [Size: 73284]
/js                   (Status: 301) [Size: 311] [--> http://10.64.136.228/js/]
/layout               (Status: 301) [Size: 315] [--> http://10.64.136.228/layout/]
/logout.php           (Status: 302) [Size: 0] [--> index.php]
/server-status        (Status: 403) [Size: 278]
/skins                (Status: 301) [Size: 314] [--> http://10.64.136.228/skins/]
Progress: 23275 / 23280 (99.98%)
```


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
