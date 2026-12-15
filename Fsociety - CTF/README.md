# FSOCIETY – Cybersecurity Lab

## Overview

Fsociety is a hands-on Linux penetration testing lab focused on network enumeration, FTP service analysis, web directory discovery, password-protected archive analysis, image steganography, SSH password auditing, and Linux privilege escalation through misconfigured cron jobs.

The objective was to identify exposed services, discover hidden web directories, retrieve a password-protected ZIP archive, extract hidden information from JPEG images, identify valid SSH credentials using Hydra, gain SSH access as the elliot user, investigate scheduled cron jobs, exploit a writable root-executed script, and obtain root access.

## Objectives

- Identify open ports and running services.
- Enumerate FTP, SSH, and HTTP services.
- Identify anonymous FTP access.
- Discover hidden web directories using directory enumeration.
- Analyze clues and hidden files inside the web application.
- Discover a password-protected ZIP archive.
- Extract ZIP password hashes using Zip2John.
- Crack the archive password using John the Ripper.
- Extract JPEG images from the ZIP archive.
- Analyze images using Steghide and StegSeek.
- Extract hidden files from JPEG images.
- Decode hexadecimal information using CyberChef.
- Identify usernames and passwords through image analysis.
- Create a custom password wordlist.
- Perform SSH password auditing using Hydra.
- Establish SSH access as the elliot user.
- Enumerate system-wide cron jobs.
- Identify a writable script executed with root privileges.
- Exploit the cron job misconfiguration.
- Obtain root access and retrieve the final flag.

## Lab Information

| Detail | Information |
|---|---|
| Machine Name | Fsociety |
| Hostname | Unfold |
| Target IP | 10.10.2.13 |
| Operating System | Linux (Ubuntu) |
| Domain | N/A |
| Initial Credentials | elliot:alderson |
| FTP Service | vsftpd 3.0.5 |
| FTP Anonymous Login | Allowed |
| SSH Service | OpenSSH 8.9p1 |
| Web Server | Apache 2.4.52 |
| HTTP Port | 8247 |
| SSH Port | 22 |
| Initial Access | SSH Authentication |
| Initial User | elliot |
| Privilege Escalation | Writable Root Cron Script |
| Vulnerable Script | /etc/superuser |
| Final Access | Root |

## Tools Used

- Nmap – Network and port scanning
- FTP – File transfer service enumeration
- Browser – Web application analysis
- DIRB – Web directory enumeration
- Zip2John – ZIP password hash extraction
- John the Ripper – ZIP password cracking
- Steghide – Image steganography analysis
- StegSeek – Hidden data extraction
- CyberChef – Hexadecimal decoding
- Hydra – SSH password auditing
- Custom Wordlist – Username and password variations
- SSH – Remote system access
- Linux Commands – File and permission enumeration
- Cron – Scheduled task analysis
- Bash – Privilege escalation analysis

## Methodology

### 1. Network Enumeration – Nmap

Started with an Nmap scan against the target to identify open ports and running services.

nmap 10.10.2.13

<img width="724" height="418" alt="Screenshot 2026-11-25 112345" src="https://github.com/user-attachments/assets/934aab8d-6d3d-4fc1-b8a4-d1ba38ea0483" />

The scan identified three open TCP ports:

| Port | Service | Version |
|---|---|---|
| 21 | FTP | vsftpd 3.0.5 |
| 22 | SSH | OpenSSH 8.9p1 |
| 8247 | HTTP | Apache 2.4.52 |

Important findings:

- FTP anonymous login was allowed.
- SSH was running on port 22.
- Apache HTTP Server was running on the non-standard port 8247.

Port 8247 was identified as the primary web application entry point.

### 2. Web Application Enumeration

Accessed the web server through the browser:

http://10.10.2.13:8247
<img width="1280" height="668" alt="Screenshot 2026-11-26 103630" src="https://github.com/user-attachments/assets/2a2a40b1-1a5d-41db-9890-ff1ab67d7ded" />

The webpage displayed the default Apache2 Ubuntu placeholder page.

This confirmed that the HTTP service was accessible, but the main application was not directly displayed.

### 3. Directory Enumeration – DIRB

Performed web directory enumeration to identify hidden directories and files.

dirb http://10.10.2.13:8247
<img width="804" height="426" alt="Screenshot 2026-11-25 112322" src="https://github.com/user-attachments/assets/dc931e2a-94e6-4295-aba4-d75c2afe37c1" />

Important findings:

- `/admin/` – Directory discovered.
- `/cgi-bin/` – Directory discovered.
- `/tracks/` – Interesting directory containing files and subdirectories.

The `/tracks/` directory was identified as an important location for further investigation.

### 4. Tracks Directory Enumeration

Accessed the discovered directory:

http://10.10.2.13:8247/tracks/
<img width="1280" height="652" alt="Screenshot 2026-11-26 103731" src="https://github.com/user-attachments/assets/673c4012-96eb-4cbf-9418-13478938edde" />

The directory listing revealed three entries:

- `clue1`
- `mr.robot/`
- `robbots.txt`

Opened the clue1 file and discovered the following message:
<img width="1280" height="602" alt="Screenshot 2026-11-26 103819" src="https://github.com/user-attachments/assets/abfa364a-71e2-418f-b907-7cba2995694e" />

Directory names reveal something

This suggested that the directory names contained useful information.

The `mr.robot/` directory became the next target for investigation.

### 5. Password-Protected ZIP Archive Discovery

Accessed the directory:

http://10.10.2.13:8247/tracks/mr.robot/
<img width="1280" height="644" alt="Screenshot 2026-11-26 103758" src="https://github.com/user-attachments/assets/be267152-8a95-4571-983b-cd11569cf8c4" />

Discovered a password-protected archive:

characters.zip

The archive contained multiple JPEG images but required a password before extraction.

The archive was downloaded for offline password analysis.

### 6. ZIP Password Hash Extraction – Zip2John

Used Zip2John to extract the password hash from the ZIP archive.

zip2john characters.zip > charactershash
<img width="956" height="158" alt="Screenshot 2026-11-25 112257" src="https://github.com/user-attachments/assets/73fe3ddb-ff56-453f-aec5-128425686362" />

The extracted hash was saved in:

charactershash

This hash was used for password auditing with John the Ripper.

### 7. ZIP Password Cracking – John the Ripper

Used John the Ripper with the RockYou wordlist:

john --wordlist=/usr/share/wordlists/rockyou.txt charactershash
<img width="724" height="292" alt="Screenshot 2026-11-25 112229" src="https://github.com/user-attachments/assets/f50b0853-3eb2-479a-8fcb-f2da06232ab4" />

Finding:

Successfully recovered the ZIP archive password:

eternitea

Extracted the archive:

unzip characters.zip

The extraction revealed five JPEG images:

char1.jpeg
char2.jpeg
char3.jpeg
char4.jpeg
char5.jpeg

These images were investigated for hidden information.

### 8. Image Steganography Analysis – Steghide

Inspected the extracted JPEG images using Steghide.

steghide info char3.jpeg

<img width="486" height="192" alt="Screenshot 2026-11-25 112156" src="https://github.com/user-attachments/assets/41bcc0ff-1f6d-4c4a-a5f9-0896b2afec1a" />

<img width="534" height="170" alt="Screenshot 2026-11-25 112134" src="https://github.com/user-attachments/assets/aa90fcfe-6399-4f03-bfe5-895f7fd5ddc6" />

The investigation identified hidden embedded files in two images:

| Image | Embedded File |
|---|---|
| char3.jpeg | clue |
| char5.jpeg | data |

Both images contained hidden information that required further extraction.

### 9. Hidden Data Extraction – StegSeek

Used StegSeek to recover the embedded files.

For the third image:

stegseek char3.jpeg /usr/share/wordlists/rockyou.txt

For the fifth image:

stegseek char5.jpeg /usr/share/wordlists/rockyou.txt
<img width="490" height="410" alt="Screenshot 2026-11-25 112113" src="https://github.com/user-attachments/assets/53ce07e5-3d26-4412-a58e-7be1c600c78c" />

Finding:

- Successfully identified the steganography passphrase as blank for both images.
- Extracted the hidden file named `clue`.
- Extracted the hidden file named `data`.

The extracted files contained information useful for credential discovery.

### 10. Hidden Message Analysis – CyberChef

Read the extracted clue file:

cat clue
<img width="1280" height="212" alt="Screenshot 2026-11-25 112038" src="https://github.com/user-attachments/assets/0935891b-64a1-4713-b779-640eb99e6150" />

The message displayed:

Viewing of images could be helpful.

Next, inspected the extracted data file:

cat data

The file contained hexadecimal-encoded information.

Copied the hexadecimal content into CyberChef and decoded it.
<img width="1280" height="426" alt="Screenshot 2026-11-29 094843" src="https://github.com/user-attachments/assets/137a82c1-3bd8-4723-94d5-334d40623c5c" />

Decoded message:

I am the user and the last name of my character is the password.

This indicated that the JPEG images contained information about the username and password.

### 11. Username and Password Discovery

Investigated all five JPEG images.

The images were identified as characters from the television series Mr. Robot.

The most important image was:

char5.jpeg
<img width="963" height="422" alt="Screenshot 2026-12-15 155501" src="https://github.com/user-attachments/assets/c0ca0889-49d1-44f1-a98e-c1b20cc1479d" />

It displayed Elliot Alderson, played by Rami Malek.

Combined the image information with the decoded message:

- Username: elliot
- Password: alderson

This provided a possible credential pair for SSH authentication.

### 12. Custom Wordlist Creation

Created a custom wordlist containing possible password variations based on the discovered character information.
<img width="310" height="606" alt="Screenshot 2026-11-25 114630" src="https://github.com/user-attachments/assets/17a62bfc-07b1-46a5-a034-084dbdadc15b" />

The wordlist included:

Alderson
alderson
ALDERSON
malek
Malek
rami malek
Rami Malek
elliot alderson
Elliot Alderson
robot
Robot

This wordlist was prepared to test different capitalization and formatting variations.

### 13. SSH Password Auditing – Hydra

Used Hydra to test the username and password combinations against the SSH service.

The target SSH service was running on port 22.

The recovered username was:

elliot

Hydra was used with the custom wordlist to identify valid SSH credentials in the authorized lab environment.
<img width="1138" height="560" alt="Screenshot 2026-11-25 114511" src="https://github.com/user-attachments/assets/dd64ef4b-a118-4722-85e2-163d6f15330c" />

Finding:

Successfully identified the valid credentials:

Username: elliot
Password: alderson

### 14. SSH Authentication

Established an SSH connection to the target machine:

ssh elliot@10.10.2.13
<img width="1270" height="522" alt="Screenshot 2026-11-25 114716" src="https://github.com/user-attachments/assets/67c42d84-3993-4153-977d-571c5d804f07" />

Provided the recovered password when prompted.

Successfully obtained SSH access as:

elliot

This provided initial access to the target system with low-level user privileges.

## PRIVILEGE ESCALATION

### 15. Cron Job Enumeration

After obtaining SSH access, investigated the system-wide cron configuration.

Read the system crontab:

cat /etc/crontab
<img width="856" height="356" alt="Screenshot 2026-11-25 124052" src="https://github.com/user-attachments/assets/7948cf37-4cd3-45bf-988a-51439e2ed2ef" />

Finding:

Discovered a scheduled job that executed the following script with root privileges:

/etc/superuser

The script was executed through the system-wide cron configuration.

Further investigation revealed that the script was writable by the low-privileged elliot user.

This represented a serious privilege escalation vulnerability.

### 16. Script Permission Analysis

Investigated the permissions of the identified script:

ls -l /etc/superuser
<img width="1148" height="342" alt="Screenshot 2026-11-25 123920" src="https://github.com/user-attachments/assets/413e3a93-c21f-4d26-8476-c6fe9054eeb4" />

Finding:

- The script was executed with root privileges through a scheduled cron job.
- The low-privileged user had permission to modify the script.
- Any commands added to the script could potentially execute with root privileges when the scheduled task ran.

This misconfiguration provided a possible path to root access.

### 17. Privilege Escalation Through Writable Cron Script

Modified the writable `/etc/superuser` script to copy the Bash executable into a temporary location and assign the SUID permission.

The following command demonstrates the operation documented in the lab:

echo 'cp /bin/bash /tmp/rootbash && chmod 4755 /tmp/rootbash' >> /etc/superuser


Once the scheduled cron job executed the modified script with root privileges, the copied Bash binary received the SUID permission.

Executed the copied Bash binary:

/tmp/rootbash -p
<img width="692" height="72" alt="Screenshot 2026-11-25 125106" src="https://github.com/user-attachments/assets/bdb57a7f-f909-4008-a7d3-964e9b76757b" />

The `-p` option preserves the elevated effective privileges.

Finding:

- The scheduled cron job executed the modified script.
- A SUID-enabled Bash binary was created.
- Successfully obtained a root shell.

### 18. Root Access Verification

Verified the effective user identity:

whoami

Output:

root

Successfully obtained root-level access to the Fsociety lab machine.

## POST-EXPLOITATION

### 19. Final Flag Discovery

Navigated to the root user's directory:

cd /root

Listed the available files:

ls

Retrieved the final flag:

cat flag
<img width="408" height="114" alt="Screenshot 2026-11-25 125127" src="https://github.com/user-attachments/assets/c89fccf0-71cb-4a2b-a3fa-e385f9463ee6" />

**Final Flag:**

b1b968b37519ad1daa6408188649263d

The final flag was successfully retrieved.

## Key Skills Demonstrated

- Network Enumeration
- Nmap Port Scanning
- FTP Service Enumeration
- Anonymous FTP Analysis
- Web Application Enumeration
- Directory Discovery
- ZIP Password Hash Extraction
- John the Ripper
- Password Auditing
- Image Steganography
- Steghide
- StegSeek
- Hidden Data Extraction
- Hexadecimal Decoding
- CyberChef
- Custom Wordlist Creation
- Hydra SSH Password Auditing
- SSH Authentication
- Linux User Enumeration
- Cron Job Enumeration
- System-wide Crontab Analysis
- Linux File Permission Analysis
- Writable Script Identification
- SUID Binary Analysis
- Linux Privilege Escalation
- Root Access Verification
- Security Documentation

##  Security Findings

| Finding | Security Impact |
|---|---|
| Anonymous FTP access | May allow unauthorized access to exposed FTP resources. |
| Exposed web directories | May reveal sensitive files and information. |
| Publicly accessible password-protected archive | May expose sensitive information if its password is weak. |
| Weak ZIP archive password | Allows unauthorized extraction of protected files. |
| Hidden information in JPEG images | May disclose sensitive information through steganography. |
| Weak SSH password | May allow unauthorized SSH authentication through password guessing. |
| Writable root-executed cron script | May allow low-privileged users to execute commands as root. |
| Improper script permissions | Can lead to complete system compromise. |
