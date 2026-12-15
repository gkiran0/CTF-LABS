ATOM – Cybersecurity Lab

** Overview **

Atom is a hands-on Windows penetration testing lab focused on network enumeration, SMB vulnerability assessment, remote code execution, Metasploit exploitation, and Windows post-exploitation.

The objective was to identify exposed SMB services, investigate an outdated SMBv2 implementation, identify the associated vulnerability (CVE-2009-3103), exploit the vulnerable service using the Metasploit Framework, establish a Meterpreter session, obtain NT AUTHORITY\SYSTEM privileges, dump local password hashes, and retrieve the final flag from the target machine.

** Objectives **

- Identify open ports and running services.
- Perform full TCP port scanning using Nmap.
- Enumerate exposed Windows networking services.
- Identify SMB running on port 445.
- Perform SMB vulnerability assessment using Nmap NSE scripts.
- Identify the SMB vulnerability CVE-2009-3103.
- Search for suitable SMB exploitation modules in Metasploit.
- Identify the `ms17_010_psexec` exploitation module.
- Configure and execute the Metasploit module.
- Exploit the vulnerable SMB service.
- Establish a Meterpreter session.
- Obtain NT AUTHORITY\SYSTEM access.
- Enumerate Windows user accounts.
- Dump local password hashes using Hashdump.
- Search the Windows filesystem for the final flag.
- Retrieve the final flag from the Ninja user's Desktop.

** Lab Information **

| Detail | Information |
| ------------------- | -------------------------------- |
| Machine Name | Atom |
| Hostname | Atom |
| Target IP | `10.0.0.75` |
| Operating System | Windows XP (NT 5.1) |
| Domain | N/A |
| Initial Credentials | Not provided in the report |
| Final Access | `NT AUTHORITY\SYSTEM` |
| Main Services | MSRPC, NetBIOS-SSN, SMB |
| Open Ports | 135, 139, 445 |
| Vulnerability | CVE-2009-3103 |
| Exploitation Framework | Metasploit |
| Exploitation Module | `exploit/windows/smb/ms17_010_psexec` |
| Access Method | Meterpreter |
| Final Flag Location | `C:\Documents and Settings\Ninja\Desktop\flag.txt` |

** Tools Used **

Nmap – Network and port scanning
Nmap NSE Scripts – SMB vulnerability detection
Metasploit Framework – Vulnerability exploitation
MS17-010 PSEXEC – SMB exploitation module
Meterpreter – Remote access and post-exploitation
Hashdump – Windows password hash extraction
Windows Command Prompt – Filesystem enumeration
Windows Commands – User and system investigation

** Methodology **

1. Network Enumeration – Nmap

Performed a full TCP port scan against the target machine to identify open ports and running services.


nmap -p- 10.0.0.75
<img width="1036" height="876" alt="Screenshot 2026-11-18 174649" src="https://github.com/user-attachments/assets/469eb29d-5337-4bf7-98ef-945f4f32d160" />


The scan identified three open ports associated with Windows networking services.

**Open ports identified:**

| Port | Service |
| ---- | ---------------- |
| 135 | MSRPC |
| 139 | NetBIOS-SSN |
| 445 | Microsoft-DS / SMB |

The presence of SMB on port 445 indicated a potential attack surface that required further security assessment.

2. SMB Vulnerability Enumeration – Nmap NSE

Since SMB was exposed on port 445, performed vulnerability detection using Nmap's SMB vulnerability scripts.

nmap -p445 --script "smb-vuln-*" 10.0.0.75
<img width="2560" height="1600" alt="Screenshot 2026-11-18 174618" src="https://github.com/user-attachments/assets/fd3a7b36-d790-4218-9746-3c6bfd94307d" />


The Nmap script scan identified an outdated SMBv2 implementation associated with:

```text
CVE-2009-3103
```

This vulnerability can allow remote code execution on affected Windows systems.

**Finding:**

The target's SMB service was identified as vulnerable, making it a potential candidate for remote exploitation.

3. Metasploit Module Enumeration

After identifying the SMB vulnerability, searched the Metasploit Framework for suitable exploitation modules.

Started Metasploit:

msfconsole

Searched for EternalBlue-related modules:
       
msf > search Eternalblue

The search results included the following module:

exploit/windows/smb/ms17_010_psexec
<img width="2560" height="1600" alt="Screenshot 2026-11-18 174254" src="https://github.com/user-attachments/assets/85b299ea-2d6d-42df-8a56-67c3d22bc74e" />

The module was identified as a suitable option for exploiting the vulnerable SMB service.

It belongs to the MS17-010 family of SMB remote code execution exploits.

4. Metasploit Module Selection

Selected the identified exploitation module.

msf > use 10

The module selected from the search results was:

exploit/windows/smb/ms17_010_psexec

The module was used to target the vulnerable Windows SMB service.

5. Exploitation Configuration

Configured the target IP address using the RHOSTS option.

set rhosts 10.0.0.75
<img width="2560" height="803" alt="image" src="https://github.com/user-attachments/assets/dc33be72-465e-4292-8a3b-94fac222315b" />


**Target configuration:**

| Parameter | Value |
| --------- | ------------------------------ |
| Module | `exploit/windows/smb/ms17_010_psexec` |
| RHOSTS | `10.0.0.75` |
| Target Service | SMB |
| Target Port | 445 |

After configuring the target, executed the exploit.

run

6. SMB Exploitation – Remote Code Execution

Executed the configured Metasploit module against the target.

The exploitation process successfully abused the vulnerable SMB service.

According to the report, the exploit overwrote a kernel structure to obtain a SYSTEM-level session directly.

The exploitation was successful, and Metasploit opened a Meterpreter session.

**Finding:**

Successfully achieved remote code execution on the target Windows machine through the vulnerable SMB service.

7. Meterpreter Session Establishment

After successful exploitation, obtained a Meterpreter session on the target.

Verified the current user identity using:

getuid


**Output:**

NT AUTHORITY\SYSTEM
<img width="2560" height="311" alt="image" src="https://github.com/user-attachments/assets/9828339b-407c-4edf-8b82-a0981fe9b129" />

The output confirmed that the Meterpreter session was running with SYSTEM privileges.

Unlike some penetration testing scenarios that require a separate privilege escalation stage, this exploitation provided SYSTEM-level access directly.

8. Windows Privilege Verification

Verified the security context of the established Meterpreter session.

The successful `getuid` result confirmed:

NT AUTHORITY\SYSTEM

This indicated that the exploitation had provided the highest local Windows security context.

Successfully obtained complete administrative-level control over the target machine.

9. Post-Exploitation – Password Hash Enumeration

After obtaining SYSTEM access, performed post-exploitation activities to investigate local Windows accounts.

Used Meterpreter's built-in Hashdump functionality:

hashdump
<img width="2560" height="427" alt="image" src="https://github.com/user-attachments/assets/cac83039-87b9-4c6f-b163-539ffadf0749" />


The command extracted password hashes belonging to local Windows user accounts.

**Accounts identified in the report:**

- Administrator
- Atom
- Guest
- HelpAssistant
- Ninja

The extracted hashes provided additional information about the local authentication environment.

10. Windows Filesystem Enumeration

Opened a Windows command shell from the Meterpreter session.

Used the Windows `dir` command to search the filesystem for the flag file.

dir "flag.txt" /s
<img width="914" height="426" alt="Screenshot 2026-11-18 174151" src="https://github.com/user-attachments/assets/304770c8-a442-4e5c-917d-3341a94430f7" />


The recursive search identified the flag file inside the Ninja user's Desktop directory.

**Discovered location:**

C:\Documents and Settings\Ninja\Desktop\flag.txt

This location was identified as the final flag destination.

11. Final Flag Retrieval

Navigated to the discovered directory:

cd "C:\Documents and Settings\Ninja\Desktop"


Listed the directory contents:

dir
<img width="2560" height="936" alt="image" src="https://github.com/user-attachments/assets/23e0b8b4-6c14-45e4-9be4-e6e212f0e46a" />


Identified the following file:

flag.txt

Read the contents using the Windows `type` command:

type flag.txt
<img width="2560" height="526" alt="image" src="https://github.com/user-attachments/assets/2b36b4a7-41b2-4b60-b76f-cf8b37c26b79" />



**Final Flag:**

```text
55f6e3a2b3bb12b83432bf090e53fedc
```

Successfully retrieved the final flag and completed the Atom penetration testing lab.

** Key Skills Demonstrated **

- Network Enumeration
- Full TCP Port Scanning
- Nmap Service Detection
- SMB Enumeration
- Windows Service Enumeration
- Nmap NSE Vulnerability Scanning
- SMB Vulnerability Assessment
- CVE Research
- CVE-2009-3103 Analysis
- Metasploit Framework
- MS17-010 Exploitation
- EternalBlue/EternalRomance Module Research
- Remote Code Execution
- Meterpreter Session Management
- Windows System Access
- SYSTEM Privilege Verification
- Windows Post-Exploitation
- Password Hash Extraction
- Hashdump
- Windows User Enumeration
- Windows Filesystem Enumeration
- Security Documentation
