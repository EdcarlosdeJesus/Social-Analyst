# JetBrains — Network Forensics Investigation

## Overview

This project documents my investigation of the **JetBrains TeamCity** incident from CyberDefenders.

The investigation was performed using a provided **PCAP file** to reconstruct the attack chain, identify the attacker, determine the exploited vulnerability, analyze webshell activity, and identify post-exploitation actions.

The main objective was to understand the incident from the network traffic and reconstruct the attacker's activity step by step.

---

## Scenario

During a security incident, an attacker successfully exploited a vulnerability in a web server and gained unauthorized access to the environment.

The attacker subsequently:

- Exploited a vulnerability in JetBrains TeamCity
- Created a user account
- Uploaded a malicious webshell
- Executed commands through the webshell
- Modified a file containing administrative credentials
- Attempted to escape the container environment

The investigation was conducted by analyzing HTTP traffic and reconstructing the attack timeline from the PCAP.

---

## Investigation

### 1. Attacker Identification

I started the investigation by analyzing HTTP traffic and looking for suspicious POST requests and file-upload activity.

The following Wireshark filter was useful during the investigation:

```text
http.request.method == "POST"
```

After narrowing the traffic to suspicious HTTP activity, the attacker IP address was identified as:

```text
23.158.56.196
```

### Attacker IP

**23.158.56.196**

---

## 2. Web Server Identification

After identifying the attacker, I filtered the traffic associated with the attacker IP and inspected the HTTP responses to identify the web server version.

Example filter:

```text
ip.addr == 23.158.56.196 && http
```

The traffic revealed that the affected server was running:

```text
JetBrains TeamCity 2023.11.3
```

### Server Version

**2023.11.3**

---

## 3. Vulnerability Identification

The identified TeamCity version was vulnerable to a critical authentication bypass vulnerability.

The vulnerability exploited during the attack was:

```text
CVE-2024-27198
```

This vulnerability allowed the attacker to bypass authentication and perform unauthorized actions against the TeamCity server.

---

## 4. Account Creation

After exploiting the vulnerability, the attacker created an account that was subsequently used to authenticate against the TeamCity server.

The credentials observed in the HTTP traffic were:

```text
c91oyemw:CL5vzdwLuK
```

### Credentials

**Username:** `c91oyemw`

**Password:** `CL5vzdwLuK`

---

## 5. Webshell Upload

The attacker then uploaded a malicious archive containing the webshell.

The uploaded file was:

```text
NSt8bHTg.zip
```

The upload activity was identified by analyzing HTTP POST requests and following the corresponding TCP/HTTP streams.

### Uploaded File

**NSt8bHTg.zip**

This represented an important transition in the attack:

```text
Initial Access
      ↓
Account Creation
      ↓
Malicious Upload
      ↓
Webshell Access
      ↓
Command Execution
```

---

## 6. First Webshell Command

After obtaining webshell access, the attacker began executing commands on the compromised server.

The first identified webshell command occurred at:

```text
2024-06-30 08:03
```

This timestamp was used as an important point in the incident timeline.

---

## 7. Credential File Manipulation

During post-exploitation, the attacker modified a text file containing administrative credentials.

The attacker wrote the following credentials:

```text
a1l4m:youarecompromised
```

This activity demonstrates that the attacker was not only maintaining access but was also modifying sensitive information on the compromised system.

### Modified Credentials

**Username:** `a1l4m`

**Password:** `youarecompromised`

---

## 8. Container Escape Attempt

The attacker also attempted to escape from the compromised container.

The command observed in the network traffic was:

```text
docker run --rm -it -v /:/host ubuntu chroot /host
```

The attempt was unsuccessful.

This activity is particularly important because it demonstrates an attempt to move from the compromised container toward the underlying host environment.

---

## Attack Timeline

| Stage | Activity |
|---|---|
| 1 | Attacker identified |
| 2 | TeamCity version identified |
| 3 | CVE-2024-27198 identified |
| 4 | Unauthorized account created |
| 5 | Webshell archive uploaded |
| 6 | First command executed |
| 7 | Credential file modified |
| 8 | Container escape attempted |

---

## Indicators of Compromise

### IP Address

```text
23.158.56.196
```

### Server

```text
JetBrains TeamCity 2023.11.3
```

### CVE

```text
CVE-2024-27198
```

### Uploaded File

```text
NSt8bHTg.zip
```

### Created Account

```text
c91oyemw
```

### Modified Credentials

```text
a1l4m:youarecompromised
```

### Container Escape Command

```text
docker run --rm -it -v /:/host ubuntu chroot /host
```

---

## Tools Used

- **Wireshark** — PCAP analysis and HTTP traffic inspection
- **CyberDefenders** — Blue Team investigation lab
- **MITRE ATT&CK** — Technique identification and attack mapping

---

## Key Investigation Techniques

During this investigation, I practiced:

- PCAP analysis
- HTTP traffic analysis
- Attacker IP identification
- Network-based threat hunting
- HTTP POST request analysis
- TCP stream reconstruction
- Web server fingerprinting
- Vulnerability identification
- Webshell detection
- Command execution analysis
- Credential exposure analysis
- Container escape investigation
- Incident timeline reconstruction
- IOC extraction

---

## MITRE ATT&CK Mapping

The investigation involved several attacker behaviors that can be mapped to the MITRE ATT&CK framework.

| Activity | MITRE ATT&CK |
|---|---|
| Exploitation of public-facing application | T1190 |
| Command execution | T1059 |
| Webshell activity | T1505.003 |
| Credential manipulation | T1565.001 |


---

## Investigation Lessons

This investigation helped me practice an important SOC workflow:

```text
PCAP
 ↓
Suspicious Traffic
 ↓
Attacker Identification
 ↓
Initial Access
 ↓
Exploitation
 ↓
Account Creation
 ↓
Webshell Upload
 ↓
Command Execution
 ↓
Post-Exploitation
 ↓
IOC Extraction
 ↓
Timeline Reconstruction
```

The most important lesson from this investigation was the importance of **pivoting from one piece of evidence to another**.

For example:

```text
Attacker IP
     ↓
HTTP Requests
     ↓
Server Version
     ↓
CVE
     ↓
Authentication
     ↓
File Upload
     ↓
Webshell
     ↓
Commands
     ↓
Post-Exploitation
```

This approach allowed the individual packets to be transformed into a coherent incident narrative.

---

## Evidence

Evidence and screenshots from the investigation will be added after completing the laboratory.

Planned evidence:

- TeamCity version
<img width="2119" height="915" alt="Version" src="https://github.com/user-attachments/assets/110ae838-1a81-4ac2-a8f7-d2ef76d7edb2" />

- Credential manipulation
  <img width="2526" height="898" alt="username" src="https://github.com/user-attachments/assets/8a060f04-806e-4447-856f-6907c7b1be1a" />
  
- Docker command
  <img width="2398" height="897" alt="Docker" src="https://github.com/user-attachments/assets/056c0408-7cf8-48f3-9f1a-88e572f681a3" />

---

## Conclusion

The investigation reconstructed a complete attack chain against a vulnerable TeamCity server.

The attacker exploited **CVE-2024-27198**, created an account, uploaded a malicious webshell, executed commands on the compromised system, modified sensitive credentials, and attempted to escape the container.

This lab strengthened my practical skills in **Network Forensics, Incident Response, PCAP Analysis, HTTP investigation, IOC identification, and attack-chain reconstruction**.

---

## Lab

**Platform:** CyberDefenders  
**Lab:** JetBrains  
**Category:** Network Forensics  
**Difficulty:** Easy  
**Primary Tool:** Wireshark

https://cyberdefenders.org/blueteam-ctf-challenges/achievements/edcarlosdejesus1/jetbrains/ 
