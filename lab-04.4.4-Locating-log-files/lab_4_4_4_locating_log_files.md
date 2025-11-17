# **Lab 4.4.4 – Locating Log Files**
### **SOC-Style Hands-On Documentation (Cisco CyberOps Associate)**

---

## **1. Project Title**
**Linux Log File Discovery, Analysis & Real-Time Monitoring**

---

## **2. Executive Summary**
This lab focuses on identifying, locating, reading, and monitoring Linux log files—core skills for SOC analysts. Tasks include analyzing web server logs, system logs, locating application logs (nginx), interpreting log rotation behavior, and monitoring active logs in real time using `tail` and `journalctl`. The lab also reinforces how logs reveal system behavior, performance issues, and security-relevant events.

---

## **3. Objectives**
- Understand Linux log file structure and conventions.
- Analyze Apache/Logstash-style web logs.
- Identify and interpret system-level events in `/var/log/messages`.
- Locate unknown log files within `/etc` and `/var/log`.
- Use `tail -f` for real-time monitoring.
- Use `journalctl` to query systemd journal logs.

---

## **4. SOC Framework Mapping**
- **NIST CSF:** Detect → Logging & Monitoring
- **MITRE ATT&CK:**
  - *T1005 – Data from Local System*
  - *T1083 – File & Directory Discovery*
  - *T1057 – Process Discovery*
  - *T1217 – Browser Information Discovery*
  - *T1049 – System Network Connections Discovery*
- **SOC Tier:** Tier 1–2 Log Analysis & Event Triage

---

## **5. Environment Setup**
- **Platform:** CyberOps Workstation VM (Arch Linux)
- **Tools Used:**
  - `cat`, `more`, `less`
  - `tail`, `tail -f`
  - `journalctl`
  - Web browser (Firefox)
- **Directories of Interest:**
  - `/etc/nginx/`
  - `/var/log/`
  - `/var/log/nginx/`
  - `/var/log/messages`

---

## **6. Step-by-Step Procedure**
### **Part 1 – Log File Overview**
- Reviewed Apache-style log entry and identified timestamp, client IP, PID, and error description.
- Used:
```bash
cat /var/log/logstash-tutorial.log
```
- Observed multiple HTTP transactions in combined log format.

---

### **Part 2 – Operating System Log Example**
- Viewed system log entries:
```bash
sudo more /var/log/messages
```
- Observed kernel events (NIC up/down, boot details, hardware messages).

---

### **Part 3 – Locating nginx Log Files**
- Verified nginx is running:
```bash
ps ax | grep nginx
```
- Identified configuration directory via:
```bash
ls /etc
ls -l /etc/nginx
```
- Located log directory:
```bash
sudo ls -l /var/log/nginx
```

---

### **Part 4 – Monitoring Log Files**
- Viewed last lines of active web log:
```bash
sudo tail /var/log/nginx/access.log
```
- Viewed last N entries:
```bash
sudo tail -n 5 /var/log/nginx/access.log
```
- Real-time monitoring:
```bash
sudo tail -f /var/log/nginx/access.log
```
- Generated new entries by refreshing `127.0.0.1` in Firefox.

---

### **Part 5 – journalctl (systemd journal)**
- Displayed all logs:
```bash
journalctl
```
- Boot logs:
```bash
sudo journalctl -b
sudo journalctl -b -1
```
- List boot sessions:
```bash
sudo journalctl --list-boots
```
- Filter by time:
```bash
sudo journalctl --since "2 hours ago"
```
- Filter by service:
```bash
sudo journalctl -u nginx.service
```
- Real-time monitoring:
```bash
sudo journalctl -f
sudo journalctl -u nginx.service -f
```

---

## **7. Analysis & Findings**
- Web server logs reveal detailed HTTP request info: timestamps, URLs, user agents, status codes.
- System log `/var/log/messages` shows OS-level events useful for diagnosing performance/network issues.
- nginx logs in `/var/log/nginx` confirmed by tail monitoring.
- Log rotation present (`*.gz` archives).
- journalctl provides deeper, structured system event data including per-service filtering.

---

## **8. Screenshots / Evidence**
*(Upload screenshots and I will insert them cleanly with captions.)*

---

## **9. MITRE ATT&CK Mapping**
- **T1005 – Data from Local System** (Collecting log data)
- **T1083 – File & Directory Discovery** (Finding log directories)
- **T1049 – Network Connections** (Web log analysis)
- **T1057 – Process Discovery** (Verifying nginx)

---

## **10. Conclusion**
This lab reinforces the critical role Linux logs play in investigations. Analysts must know where to locate log files, how to interpret them, and how to monitor them in real time. These skills directly support threat detection, triage, and incident response.

---

## **11. Recommendations**
- Ensure log rotation is configured to prevent oversized log files.
- Centralize logs using SIEM tools (e.g., ELK, Splunk).
- Regularly verify service-specific log paths.
- Use journalctl for deeper system log visibility.
- Always ensure system clocks are synchronized for reliable event correlation.

---

## **12. Appendix – Commands Used**
```
cat /var/log/logstash-tutorial.log
sudo more /var/log/messages
ps ax | grep nginx
ls -l /etc/nginx
sudo ls -l /var/log/nginx
sudo tail /var/log/nginx/access.log
sudo tail -n 5 /var/log/nginx/access.log
sudo tail -f /var/log/nginx/access.log
journalctl
sudo journalctl -b
sudo journalctl --list-boots
sudo journalctl --since "2 hours ago"
sudo journalctl -u nginx.service
sudo journalctl -f
sudo journalctl -u nginx.service -f
```

---

## **Challenge Questions / Answers**
### **What happened in the Apache log entry?**
A client at IP **209.165.200.230** attempted to request `favicon.ico`. The file did not exist, so Apache logged an error with timestamp, PID, and description.

### **Is the multi-line log output still a web transaction? Why the different format?**
Yes. It’s the **combined log format**, which is richer and includes HTTP method, version, user agent, and referrer.

### **Was there evidence of slow network activity at 4:20 AM on May 19?**
Yes—NIC link up/down events in `/var/log/messages` correspond to network instability. These would likely match user-reported slowness.

### **How to run journalctl and see all log entries?**
Run it as root or as a member of groups: `adm`, `systemd-journal`, or `wheel`.
Example:
```bash
sudo journalctl
```

---
