# **Lab 4.3.4 – (Linux Server)**
### **SOC-Style Hands-On Documentation (Cisco CyberOps Associate)**

---

## 1. Project Title
Linux Servers – Identifying and Testing Network Services

---

## 2. Executive Summary
This lab focuses on identifying running services on a Linux system, analyzing server processes, inspecting network listeners using `netstat`, confirming server behavior with Telnet, and understanding how processes interact through PIDs and parent-child relationships. These tasks map directly to SOC analyst responsibilities, such as service enumeration, network traffic validation, and verifying suspicious processes.

---

## 3. Objectives
- Objective 1
- Objective 2

---

## 4. SOC Framework Mapping
- NIST CSF:
- MITRE ATT&CK Techniques:
- SOC Tier Level:

---

## 5. Environment Setup
- VM/OS:
- Tools used:
- Relevant file paths:

---

## 6. Step-by-Step Procedure

### **Part 1 – Identifying Running Servers**
- Accessed the terminal and executed:
```bash
sudo ps -elf
```
- Observed all running processes, including kernel tasks and user-level services.
- Learned that root privileges are required to see all system processes.

### **Process Tree Analysis**
- Started nginx manually:
```bash
sudo /usr/sbin/nginx
```
- Viewed hierarchical process tree:
```bash
sudo ps -ejH
```
- Observed master and worker nginx processes under root.

### **Network Service Enumeration**
- Executed:
```bash
netstat
```
- Then ran the detailed version:
```bash
sudo netstat -tunap
```
- Identified open TCP/UDP ports, process owners, states, and PIDs.

### **Process Correlation Using grep**
```bash
sudo ps -elf | grep <PID>
```
- Mapped nginx master/workers and verified parent-child relationship.

### **Part 2 – Testing TCP Services with Telnet**
- Connected to nginx via Telnet:
```bash
telnet 127.0.0.1 80
```
- Sent random characters and received HTTP 400 server response confirming it's an actual web server.
- Connected to SSH service on port 22:
```bash
telnet 127.0.0.1 22
```
- Verified SSH banner output.
- Attempted Telnet connection to port 68 (DHCP client port).
*Numbered steps — fill in as you perform the lab. Include commands, screenshots, outputs.*

---

## 7. Analysis & Findings
*IOCs, observations, severity, interpretation.*

---

## 8. Screenshots / Evidence
*Place images here using GitHub-style markdown. Add captions.*

---

## 9. MITRE ATT&CK Mapping
*List techniques observed in the lab.*

---

## 10. Conclusion
*What you learned and how it maps to SOC tasks.*

---

## 11. Recommendations
*Controls and practical advice.*

---

## 12. Appendix (Commands, Filters, Queries)
```
# Paste commands used in the lab here
```

---

## Challenge Questions / Answers
*Add answers to any lab challenge questions here.*



*Instructions: Upload the lab PDF and screenshots to the chat. I will parse the PDF, extract the lab steps and challenge questions, fill this document with a polished SOC-style writeup, and place screenshots in the Evidence section.*

