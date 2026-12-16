# KILLER – Cybersecurity Lab

##  Overview

Killer is a hands-on Windows penetration testing lab focused on network enumeration, Jenkins authentication testing, web application exploitation, remote code execution, and Windows privilege escalation through the SeImpersonatePrivilege permission.

The objective was to identify exposed network services, discover a Jenkins CI server, obtain valid login credentials through password auditing, exploit the Jenkins Script Console to achieve remote code execution, establish a Meterpreter session, investigate Windows privileges, escalate access to NT AUTHORITY\SYSTEM, and retrieve the final flag.

##  Objectives

- Identify open ports and running services.
- Perform network enumeration using Nmap.
- Identify the target operating system and hostname.
- Discover the Jenkins web application running on port 8080.
- Enumerate and investigate the Jenkins login page.
- Perform password auditing using FFUF.
- Identify valid Jenkins administrator credentials.
- Search for relevant Jenkins exploitation modules in Metasploit.
- Exploit the Jenkins Script Console for remote code execution.
- Establish a Meterpreter session.
- Enumerate Windows users and system information.
- Identify enabled Windows privileges.
- Investigate SeImpersonatePrivilege.
- Perform privilege escalation using Meterpreter's getsystem command.
- Obtain NT AUTHORITY\SYSTEM access.
- Navigate the Windows filesystem and retrieve the final flag.

##  Lab Information

| Detail | Information |
| ------------------- | -------------------------------- |
| Machine Name | Killer |
| Hostname | KILLER (Nmap identification) |
| Target IP | `10.0.0.187` |
| Operating System | Windows Server 2019 |
| Architecture | x64 |
| Domain | WORKGROUP |
| Initial Credentials | `admin:PassW0rd` |
| Compromised User | `KILLER\goblin` |
| Privilege Escalation | `SeImpersonatePrivilege` |
| Final Access | `NT AUTHORITY\SYSTEM` |
| Web Application | Jenkins |
| Web Server | Jetty 10.0.13 |
| Web Port | 8080 |
| Main Services | SMB, MSRPC, HTTP |

**Note:** The system information section of the original report lists the hostname as Unfold and the operating system as Linux. However, the Nmap enumeration and exploitation sections identify the target as KILLER running Windows Server 2019. The README follows the findings from the actual enumeration and exploitation stages.

##  Tools Used

- **Nmap** – Network scanning and service enumeration
- **FFUF** – Web application authentication testing
- **Metasploit Framework** – Exploitation framework
- **Jenkins Script Console** – Remote code execution
- **Meterpreter** – Remote system access and post-exploitation
- **Metasploit getsystem** – Windows privilege escalation
- **Windows Command Prompt** – Filesystem enumeration
- **Linux Commands** – Attacker-side operations and enumeration

##  Methodology

### 1. Network Enumeration – Nmap

Performed a network scan against the target machine to identify open ports and running services.

nmap 10.0.0.187

<img width="948" height="570" alt="Screenshot 2026-11-23 174226" src="https://github.com/user-attachments/assets/d59893b5-75be-4adc-86e2-396cce6652be" />

The scan identified a Windows host with the hostname KILLER.

**Important ports identified:**

| Port | Service |
| ---- | ---------------- |
| 135 | MSRPC |
| 139 | NetBIOS-SSN |
| 445 | Microsoft-DS / SMB |
| 8080 | HTTP (Jenkins) |

The scan also identified a Jetty web server running on port 8080.

The presence of Windows networking services and a web application provided potential attack surfaces for further enumeration.

### 2. Jenkins Web Application Enumeration

Accessed the web application through the browser:

http://10.0.0.187:8080

<img width="1280" height="708" alt="Screenshot 2026-11-23 173639" src="https://github.com/user-attachments/assets/7690370a-56ba-4e2d-a6e0-6810fb1f3c17" />

The webpage displayed a Jenkins login interface.

This confirmed that the web service running on port 8080 was a Jenkins Continuous Integration (CI) server.

Jenkins was identified as the primary target for further authentication testing and exploitation.

### 3. Jenkins Authentication Testing – FFUF

Used FFUF to perform password auditing against the Jenkins login form.

The authentication endpoint was:

/j_spring_security_check

<img width="1274" height="568" alt="Screenshot 2026-11-23 175409" src="https://github.com/user-attachments/assets/b7ae0fca-c1ca-4ac9-a85d-59b3bd204737" />

The testing process used:

- Fixed username: `admin`
- Password wordlist: A collection of candidate passwords
- Response filtering: `loginError`

The authentication attempts were analyzed based on their HTTP responses.

**Finding:**

One password returned an HTTP `302` redirect instead of the filtered login error response.

This indicated successful authentication.

**Discovered Jenkins Credentials:**

```yaml
Username: admin
Password: PassW0rd
```

Successfully identified valid Jenkins administrator credentials.

### 4. Jenkins Exploitation – Metasploit

With valid credentials available, searched the Metasploit Framework for Jenkins-related exploitation modules.

Identified the following module:

exploit/multi/http/jenkins_script_console

<img width="1256" height="622" alt="Screenshot 2026-11-23 173401" src="https://github.com/user-attachments/assets/7ba88173-fb60-4f7b-88a4-f25870343afc" />

This module targets the Jenkins Script Console functionality and enables Java code execution when authenticated access and the required conditions are available.

The module was selected to demonstrate the security impact of the exposed Jenkins administration interface.

### 5. Metasploit Module Configuration

Configured the Jenkins Script Console module with the target information and discovered credentials.

**Target configuration:**

<img width="1038" height="540" alt="Screenshot 2026-11-23 173547" src="https://github.com/user-attachments/assets/a3f2eab7-9ad1-49ef-9467-53d51f503b30" />

Target IP: 10.0.0.187
Target Port: 8080
Username: admin
Password: PassW0rd
Module: exploit/multi/http/jenkins_script_console

During the initial attempt, the module did not connect successfully because the default port configuration was incorrect.

After correcting the `RPORT` setting to `8080`, the exploitation process proceeded successfully.

The module:

- Authenticated to the Jenkins server.
- Obtained the required Jenkins CSRF crumb.
- Accessed the Script Console.
- Executed the configured payload.
- Established a Meterpreter session.

**Finding:**

Successfully obtained remote code execution through the Jenkins Script Console and established a Meterpreter session on the target.

### 6. Meterpreter Session – Initial Access

After successful exploitation, investigated the compromised system using Meterpreter.

Checked the current user identity:

getuid

<img width="862" height="376" alt="Screenshot 2026-11-23 173220" src="https://github.com/user-attachments/assets/e7f750f4-1b67-4ded-a138-ee0dc466e09d" />

**Output:**

KILLER\goblin

The Meterpreter session was running under the `goblin` account.

This confirmed successful initial access to the target Windows machine.

### 7. Windows System Enumeration

Used Meterpreter to collect information about the compromised system.

Executed:

sysinfo

**System Information:**

| Detail | Information |
| ---------------- | -------------------------- |
| Computer Name | KILLER |
| Operating System | Windows Server 2019 |
| Architecture | x64 |
| System Language | en_US |
| Domain | WORKGROUP |
| Meterpreter Architecture | x86/windows |

The system information confirmed that the compromised machine was running Windows Server 2019.

### 8. Windows Privilege Enumeration

Investigated the privileges associated with the compromised `goblin` account.

Executed:

getprivs

The output revealed several enabled process privileges.

**Important privileges identified:**

SeChangeNotifyPrivilege
SeCreateGlobalPrivilege
SeImpersonatePrivilege
SeIncreaseWorkingSetPrivilege

**Important Finding:**

The `goblin` account possessed:

SeImpersonatePrivilege

This privilege can create opportunities for Windows privilege escalation through impersonation-based techniques.

It was identified as the primary privilege escalation opportunity in this lab.

### 9. Privilege Escalation – Meterpreter getsystem

Used Meterpreter's built-in `getsystem` command to attempt privilege escalation.

getsystem

<img width="620" height="274" alt="Screenshot 2026-11-23 172726" src="https://github.com/user-attachments/assets/9f071842-e79c-40c6-a4c6-b743ddfebb79" />

The command successfully escalated privileges using:

```text
Named Pipe Impersonation (PrintSpooler variant)
```

The successful execution demonstrated the security impact of the SeImpersonatePrivilege permission assigned to the compromised account.

### 10. SYSTEM Access Verification

After privilege escalation, verified the current user identity.

getuid

**Output:**

NT AUTHORITY\SYSTEM

The output confirmed successful privilege escalation.

The Meterpreter session now had the highest local Windows security context.

<badge color="success">Privilege escalation successful</badge>

### 11. Post-Exploitation – Windows Filesystem Enumeration

After obtaining SYSTEM access, opened a Windows shell to investigate the filesystem.

Navigated to the Users directory:

cd C:\Users
dir

<img width="1280" height="682" alt="Screenshot 2026-11-23 173121" src="https://github.com/user-attachments/assets/fb0e7b3f-eaed-4e49-a711-6492ec875348" />

Identified the following user profiles:

- Administrator
- goblin
- Public

Further investigation revealed a flag file in the Administrator user's Desktop directory.

Navigated to:

cd C:\Users\Administrator\Desktop
dir

The directory contained:

```text
flag.txt
```

### 12. Final Flag Retrieval

Read the contents of the flag file using the Windows `type` command.

type flag.txt

<img width="318" height="62" alt="Screenshot 2026-11-23 173054" src="https://github.com/user-attachments/assets/accdaad7-afa2-4463-835d-d9a6328b7107" />

**Final Flag:**

d24a95e23d8f707140620cb86645e311

Successfully retrieved the final flag from the Administrator user's Desktop directory.

The lab was completed after obtaining NT AUTHORITY\SYSTEM access and retrieving the final flag.

** Key Skills Demonstrated **

- Network Enumeration
- Nmap Port Scanning
- Windows Service Enumeration
- SMB and MSRPC Identification
- Web Application Enumeration
- Jenkins CI/CD Security
- HTTP Authentication Testing
- FFUF Password Auditing
- Metasploit Framework
- Jenkins Script Console Exploitation
- Remote Code Execution
- Meterpreter Session Management
- Windows System Enumeration
- Windows User Enumeration
- Windows Privilege Enumeration
- SeImpersonatePrivilege Analysis
- Named Pipe Impersonation
- Windows Privilege Escalation
- SYSTEM Access Verification
- Post-Exploitation
- Windows Filesystem Enumeration
- Security Documentation
