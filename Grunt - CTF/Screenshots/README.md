Overview

HSBOX – Grunt is a hands-on Linux penetration testing lab focused on network enumeration, web application analysis, steganography, HTTP Basic Authentication testing, SSH key discovery, and Linux privilege escalation through misconfigured sudo permissions.

The objective was to identify exposed services, discover hidden information within an audio file, obtain access to a protected backup directory, recover SSH credentials, gain access to the target machine, and escalate privileges to root.

🎯 Objectives

Identify open ports and running services.

Enumerate the target web application.

Discover hidden directories and files.

Analyze audio files using steganography techniques.

Extract password wordlists from hidden data.

Perform HTTP Basic Authentication testing using Burp Suite.

Recover password-protected ZIP files.

Extract and identify valid SSH private keys.

Establish SSH access to the target.

Enumerate sudo privileges.

Identify misconfigured Nmap sudo permissions.

Perform privilege escalation using an Nmap NSE script.

Obtain root access and retrieve the final flag.

🖥️ Lab Information

Detail

Information

Machine Name

Grunt

Lab

HSBOX

Hostname

Unfold

Target IP

10.0.0.56

Operating System

Linux (Ubuntu)

Domain

N/A

Open Ports

22, 80

Main Services

SSH, HTTP

Initial SSH User

kevin

Final Access

Root

🛠️ Tools Used

Nmap – Network and port scanning

DIRB – Web directory enumeration

Stegseek – Steganography analysis

Curl – HTTP request testing

Burp Suite – HTTP authentication testing

Burp Intruder – Authentication auditing

zip2john – ZIP hash extraction

John the Ripper – Password recovery

SSH – Remote system access

Nmap NSE – Privilege escalation demonstration

Linux Commands – System and user enumeration

🔍 Methodology

1. Network Enumeration – Nmap

Performed a full TCP port scan to identify open ports and running services.

Open ports identified:

Port

Service

22

SSH

80

HTTP

A service version scan identified:

OpenSSH 6.6.1p1

Apache HTTP Server 2.4.7

Ubuntu Linux

The HTTP service displayed a webpage titled Grunt.

2. Web Application Enumeration

Accessed the web application through the browser:

http://10.0.0.56

The webpage displayed the text:

CSPExam01

Performed directory enumeration using DIRB.

Directories discovered:

/backup – Protected directory (401 Unauthorized)

/phpmyadmin – Web application directory

Other directories and files

3. Steganography Analysis

Inspected the webpage source code and discovered an audio file named:

cat.wav

Downloaded the audio file and analyzed it using Stegseek.

Stegseek successfully extracted hidden data using an empty passphrase.

Extracted file:

words.txt

The extracted file contained a list of potential passwords.

4. HTTP Basic Authentication Testing – Burp Suite

Accessed the /backup directory and identified HTTP Basic Authentication protection.

Configured Burp Suite as the local proxy and intercepted the HTTP request.

The Authorization header contained Base64-encoded credentials.

Used Burp Intruder to perform password auditing against the protected directory.

Attack configuration:

Target: /backup

Authentication: HTTP Basic Authentication

Username: administrator

Password list: words.txt

Payload processing: Prefix username and Base64 encoding

Identified a successful authentication response through a different HTTP status code and response length.

Discovered credentials:

Username

Password

administrator

cheerleader

5. Backup Directory Access

Authenticated to the /backup directory using the discovered credentials.

Found a password-protected ZIP archive:

keys.zip

Downloaded the archive for further analysis.

6. ZIP Password Recovery

Extracted the password hash from the protected ZIP archive using zip2john.

Used John the Ripper with a password wordlist to recover the ZIP password.

Recovered password:

kevin

Successfully extracted the contents of keys.zip.

The extracted archive contained:

60 numbered SSH private-key files (key01–key60)

Other unrelated files

A decoy flag.txt

7. SSH Key Identification

Since multiple private keys were available, tested the keys to identify which one provided valid authentication for the kevin account.

The successful key was:

key38

The authentication test confirmed the username:

kevin

8. SSH Authentication

Used the identified private key to establish an SSH connection to the target machine.

Successfully obtained shell access as the kevin user.

9. Linux Privilege Enumeration

Checked the available sudo privileges.

Finding:

The kevin user was permitted to execute the following command with root privileges without requiring a password:

/usr/bin/nmap

Nmap version: 6.40

This sudo misconfiguration provided a potential privilege-escalation path.

10. Privilege Escalation Using Nmap

Created a custom Nmap NSE script that executes a shell.

Executed the script through Nmap with root privileges.

This demonstrated how unrestricted sudo access to Nmap could be abused to obtain a root shell.

11. Root Access Verification

Successfully obtained root-level access.

Navigated to the root user's directory and inspected the final flag file.

12. Final Flag Discovery

Located and retrieved the actual flag.txt from the root directory.

Final flag:

e75245137f24df769fb3c1b6e1b938ab

**Key Skills Demonstrated**

Network Enumeration

Port Scanning

Web Application Enumeration

Directory Enumeration

Steganography Analysis

Hidden Data Extraction

HTTP Basic Authentication Testing

Burp Suite Intruder

Password Auditing

ZIP Password Recovery

SSH Private Key Analysis

SSH Authentication

Linux User Enumeration

Sudo Permission Analysis

Nmap NSE Script Analysis

Linux Privilege Escalation

Root Access Verification
