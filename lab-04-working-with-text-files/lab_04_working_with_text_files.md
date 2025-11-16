# **Lab 04 – Working with Text Files in the CLI**
### **SOC-Style Hands-On Documentation (Cisco CyberOps Associate)**

---

## **1. Project Title**
**Linux Text File Manipulation & Configuration File Editing – SOC Analyst Practical Lab**

---

## **2. Executive Summary**
This hands-on project simulates real-world SOC analyst tasks involving file inspection, text editing, permission management, and configuration changes within a Linux environment. The lab focuses on understanding how analysts interact with both graphical and command-line text editors, view hidden files, edit system-wide configuration files, and adjust service parameters safely using root privileges.

---

## **3. Objectives**
- Understand how to create, open, and manage text files using SciTE (GUI editor).
- Use nano as a command-line editor for remote/system administration tasks.
- Identify the structure and location of user-level vs system-wide configuration files.
- Edit `/etc/nginx` configuration files using elevated privileges.
- Apply Linux permission concepts in the context of SOC operations.

---

## **4. SOC Framework Mapping**
- **NIST CSF:** Protect → Configuration Management
- **MITRE ATT&CK:**
  - *T1069 – Permission Groups Discovery*
  - *T1083 – File and Directory Discovery*
  - *T1059.004 – Shell Commands and Scripting*
- **SOC Tier Level:** Tier 1 → Tier 2 support

---

## **5. Environment Setup**
- **Platform:** Cisco CyberOps Workstation VM
- **OS:** Linux (Analyst User Account: `analyst`)
- **Tools Used:**
  - SciTE (GUI Text Editor)
  - nano (CLI Text Editor)
  - Firefox (Validation of nginx configuration)
- **System Paths of Interest:**
  - `/home/analyst/`
  - `/etc/`
  - `/etc/nginx/`

---

## **6. Step-by-Step Procedure**
### **Part 1 – Working With SciTE (GUI Editor)**
1. Logged into the VM as `analyst`.
2. Opened SciTE via **Applications → CyberOPS → SciTE**.
3. Created a new file `space.txt` and saved it in `/home/analyst/`.
4. Attempted reopening the file → SciTE did not show it until **All Files (\*)** was selected.
5. Opened `space.txt` successfully.

**Observation:** SciTE filters file extensions by default, even though Linux does not rely on extensions.

---

### **Part 2 – Opening SciTE via Terminal**
1. Launched terminal and ran:
   ```bash
   scite space.txt
   ```
2. Terminal remained occupied because SciTE runs as a foreground process.
3. Closed SciTE using **CTRL+C** from the terminal.

---

### **Part 3 – Using nano (CLI Editor)**
1. Opened the previously created file:
   ```bash
   nano space.txt
   ```
2. Observed nano’s line continuation indicator.
3. Navigated using keyboard shortcuts.
4. Exited with **CTRL+X**, saved changes.

---

### **Part 4 – Exploring Configuration Files**
1. Listed visible home directory files via:
   ```bash
   ls -l
   ```
2. Listed hidden configuration files:
   ```bash
   ls -la
   ```
3. Viewed `.bashrc` using:
   ```bash
   cat .bashrc
   ```
4. Edited `.bashrc` in SciTE to change shell prompt color.
5. Applied changes in a new terminal session.
6. Repeated the color change using nano.

---

### **Part 5 – Editing nginx Configuration Files**
1. Opened nginx config using root privileges:
   ```bash
   sudo nano -l /etc/nginx/custom_server.conf
   ```
2. Modified:
   - **Line 39:** changed port from `81` → `8080`
   - **Line 47:** updated web directory path
3. Saved changes and ran nginx with the modified config:
   ```bash
   sudo nginx -c custom_server.conf
   ```
4. Validated web service at: `127.0.0.1:8080`
5. Shutdown nginx using:
   ```bash
   sudo pkill nginx
   ```

---

## **7. Analysis & Findings**
### **Key Concepts Demonstrated**
| Topic | Findings |
|-------|----------|
| Hidden files | Linux uses `.` prefix for configuration files (e.g. `.bashrc`). |
| Permissions | `/etc` is restricted to root → prevents unauthorized system-wide changes. |
| Editors | GUI editors are user-friendly; nano is essential for remote/SOC operations. |
| Service configuration | nginx behaviors (port, directory, logging) are controlled in `.conf` files. |

---

## **8. Screenshots / Evidence**
![Figure 1: Editing `space.txt` in SciTE](/mnt/data/Screenshot 2025-11-16 at 00.40.44.png)

![Figure 2: Launching SciTE from Terminal](/mnt/data/Screenshot 2025-11-16 at 00.41.09.png)

![Figure 3: Running SciTE with Root Permissions to Edit nginx Config](/mnt/data/Screenshot 2025-11-16 at 00.46.26.png)

---

## **9. MITRE ATT&CK Mapping**
- **T1083 – File & Directory Discovery**
- **T1069 – Permission Groups Discovery**
- **T1059.004 – Command Shell**

---

## **10. Conclusion**
This lab mimics the real responsibilities of SOC and Linux system analysts by emphasizing file editing, configuration management, and use of least-privilege principles. Understanding how to inspect, modify, and secure configuration files is critical for maintaining secure systems and responding to incidents.

---

## **11. Recommendations**
- Enforce strict file permissions on `/etc/` and monitor unauthorized access attempts.
- Maintain version control for configuration files.
- Implement change management procedures for all service configurations.
- Train analysts to use both GUI-based and CLI-based text editors.

---

## **12. Appendix (Commands Used)**
```bash
ls -l
ls -la
scite space.txt
nano space.txt
cat .bashrc
sudo nano -l /etc/nginx/custom_server.conf
sudo nginx -c custom_server.conf
sudo pkill nginx
```

---

## **Challenge Question Response**
### **Can you edit the /etc/nginx/custom_configuration.conf file with SciTE? Describe the process.**

Yes — it is possible to edit `/etc/nginx/custom_configuration.conf` using SciTE, but it requires root permissions because the file is stored in `/etc`, which is protected.

### **Process:**
1. Open a terminal window.
2. Run SciTE as root by using `sudo`:
   ```bash
   sudo scite /etc/nginx/custom_configuration.conf
   ```
3. Enter the root password when prompted.
4. SciTE will launch with the file loaded.
5. Make necessary edits using the GUI interface.
6. Save changes via **File → Save**.
7. Close SciTE.
8. Reload or restart nginx to apply changes:
   ```bash
   sudo pkill nginx
   sudo nginx -c /etc/nginx/custom_configuration.conf
   ```

### **Why root is required:**
- `/etc` contains system-wide configuration files.
- Only the root user can modify these files to prevent accidental or malicious changes.

---

