# GRUNT – Cybersecurity Lab

 ** Overview **

Grunt is a hands-on Linux penetration testing lab focused on network enumeration, web application analysis, steganography, HTTP Basic Authentication testing, SSH key discovery, and Linux privilege escalation through misconfigured sudo permissions.

The objective was to identify exposed services, discover hidden information within an audio file, obtain access to a protected backup directory, extract SSH private keys, gain authorized SSH access, investigate sudo privileges, and obtain root access.

** Objectives **

- Identify open ports and running services.
- Enumerate web directories and hidden files.
- Analyze website source code for hidden information.
- Investigate audio files using StegSeek.
- Extract hidden data and identify password wordlists.
- Test HTTP Basic Authentication using Burp Suite Intruder.
- Crack a password-protected ZIP archive using John the Ripper.
- Extract and identify valid SSH private keys.
- Establish SSH access to the target machine.
- Enumerate sudo privileges.
- Identify Nmap misconfiguration.
- Perform privilege escalation using an Nmap NSE script.
- Obtain root access and retrieve the final flag.

** Lab Information **

| Detail | Information |
|---|---|
| Machine Name | Grunt |
| Hostname | Unfold (as recorded in the report) |
| Target IP | `10.0.0.56` |
| Operating System | Linux (Ubuntu) |
| Domain | N/A |
| Initial Credentials | `elliot:alderson` |
| SSH Credentials | SSH key authentication as `kevin` |
| Open Ports | 22, 80 |
| Main Services | SSH, HTTP |
| Web Server | Apache 2.4.7 |
| SSH Version | OpenSSH 6.6.1p1 |

** Tools Used **

- **Nmap** – Network and port scanning
- **DIRB** – Web directory enumeration
- **StegSeek** – Audio steganography analysis
- **Curl** – HTTP request testing
- **Burp Suite** – HTTP authentication testing
- **Burp Intruder** – Password auditing
- **Base64** – Authorization header encoding and decoding
- **Zip2John** – ZIP password hash extraction
- **John the Ripper** – Password cracking
- **SSH** – Remote system access
- **Nmap NSE** – Privilege escalation analysis
- **Linux Commands** – System and user enumeration

** Methodology **

1. Network Enumeration – Nmap

Performed a full TCP port scan to identify open ports and running services.


nmap 10.0.0.56 -p-


Performed service version detection:


nmap -sV -p22,80 10.0.0.56

<img width="900" height="634" alt="Screenshot 2026-11-24 183541" src="https://github.com/user-attachments/assets/321a99fe-1e42-42ba-80ee-b9ff69641565" />


**Open ports identified:**

| Port | Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |

The version scan identified OpenSSH 6.6.1p1 and Apache HTTP Server 2.4.7.

2. Web Application Enumeration

Accessed the web application through the browser:


http://10.0.0.56


The webpage displayed the text:

CSPExam01
<img width="1280" height="562" alt="Screenshot 2026-11-25 203845" src="https://github.com/user-attachments/assets/db7bb247-e6b5-4602-b2ed-d01c1f8c6e3c" />


Inspected the page source and identified an audio file named:

cat.wav
<img width="1130" height="592" alt="Screenshot 2026-11-25 200010" src="https://github.com/user-attachments/assets/b023e720-b403-4dcf-bb99-1730b1875cb4" />


The audio file was investigated for potentially hidden information.

3. Directory Enumeration – DIRB

Performed web directory enumeration to identify hidden directories and files.

dirb http://10.0.0.56

<img width="598" height="544" alt="Screenshot 2026-11-25 200836" src="https://github.com/user-attachments/assets/ffddad39-2070-419e-b64a-0dc476f2181c" />


**Important findings:**

- /backup – Protected directory (401 Unauthorized)
- /phpmyadmin – Directory discovered
- /javascript/ – Directory discovered
- /server-status – Access forbidden

The /backup directory was identified as an interesting target because it contained a protected backup resource.

4. Steganography Analysis – StegSeek

Downloaded the audio file:


wget http://10.0.0.56/cat.wav


Used StegSeek to investigate hidden data:


stegseek cat.wav

<img width="472" height="182" alt="Screenshot 2026-11-25 201409" src="https://github.com/user-attachments/assets/66f6f6b4-9f2c-4a77-a56b-ca48223bd201" />


StegSeek successfully extracted a hidden file named:

words.txt
<img width="526" height="550" alt="Screenshot 2026-11-25 203216" src="https://github.com/user-attachments/assets/7e97e988-238d-43a9-969d-f7ca27970c49" />


The extracted file contained a list of commonly used passwords, which was later used during authentication testing.

5. HTTP Basic Authentication Testing – Burp Suite

Accessed the protected directory:


http://10.0.0.56/backup

<img width="1070" height="412" alt="Screenshot 2026-11-25 201156" src="https://github.com/user-attachments/assets/1797bbcf-0bf1-403e-9675-61fc30a2be4b" />


The server requested HTTP Basic Authentication.

Used Curl with a local Burp Suite proxy to capture the authentication request.


curl -x http://127.0.0.1:8080 -u administrator:password http://10.0.0.56/backup

<img width="654" height="218" alt="Screenshot 2026-11-25 203333" src="https://github.com/user-attachments/assets/41531d25-a3f8-4cf5-a7ad-1949884fb7b5" />


Intercepted the request in Burp Suite and identified the Base64-encoded Authorization header.

6. Password Auditing – Burp Intruder

Sent the captured request to Burp Suite Intruder.
<img width="1280" height="692" alt="Screenshot 2026-11-25 203350" src="https://github.com/user-attachments/assets/cff9fef6-63e5-41b7-9505-01a921d5e829" />


Configured the payload processing rules to:

1. Add the username `administrator:` before each password.
2. Encode the resulting credentials using Base64.
3. Send the modified Authorization header to the target.

Loaded the extracted `words.txt` file as the payload list.
<img width="1278" height="648" alt="Screenshot 2026-11-25 204512" src="https://github.com/user-attachments/assets/5c4e5642-2ac3-41dd-adb1-732c9825a57f" />


**Finding:**

Most authentication attempts returned `401 Unauthorized`.

One request returned a `301` redirect, indicating a successful authentication attempt.
<img width="1278" height="620" alt="Screenshot 2026-11-25 180622" src="https://github.com/user-attachments/assets/5e0b71d6-e226-4756-9ebf-56fe3203b11c" />


The valid credentials were confirmed using Burp Repeater:

Username: administrator
Password: cheerleader
        
<img width="1270" height="670" alt="Screenshot 2026-11-25 180636" src="https://github.com/user-attachments/assets/777ff31f-eeaf-4ce8-8aa2-9ce2af6c90e4" />


7. Backup Directory Access

Authenticated to the protected `/backup` directory using the discovered credentials.

The directory contained a password-protected archive:

keys.zip
<img width="1040" height="404" alt="Screenshot 2026-11-25 195955" src="https://github.com/user-attachments/assets/0dfb0dd5-33d6-46df-b577-85805955cbe1" />


Downloaded the archive for further analysis.

8. ZIP Password Cracking – John the Ripper

Extracted the password hash from the ZIP archive using Zip2John.


zip2john keys.zip > hash.txt

<img width="776" height="536" alt="Screenshot 2026-11-25 202902" src="https://github.com/user-attachments/assets/17f91471-f710-447b-b736-9956aa59398f" />


Used John the Ripper to crack the ZIP password:


john hash.txt

<img width="722" height="258" alt="Screenshot 2026-11-25 202834" src="https://github.com/user-attachments/assets/16b93573-6703-4c02-81c8-087f1191ae4a" />


**Discovered ZIP password:**

kevin

Successfully extracted the archive.

9. SSH Private Key Enumeration

After extracting keys.zip, discovered approximately 60 numbered files:

key01 to key60
<img width="1270" height="310" alt="Screenshot 2026-11-25 204807" src="https://github.com/user-attachments/assets/e56e43ea-47d1-4b5c-8e3b-47de64f21012" />


These files appeared to contain SSH private keys mixed with unrelated files.

A file named flag.txt was also present but was identified as a decoy.

Created a loop to test the available SSH keys against the user `kevin`.
<img width="542" height="178" alt="Screenshot 2026-11-25 193231" src="https://github.com/user-attachments/assets/d5c47b66-ca67-4d4e-b0d5-66e52d75d2d5" />


The testing process identified:

**Valid SSH private key:** key38
<img width="668" height="362" alt="Screenshot 2026-11-25 193244" src="https://github.com/user-attachments/assets/08729256-bdd5-49b3-9cd3-ac5df0ac49f7" />


The successful authentication confirmed that key38 belonged to the `kevin` account.

10. SSH Authentication

Established an SSH connection using the discovered private key:


ssh -i key38 kevin@10.0.0.56

<img width="864" height="252" alt="Screenshot 2026-11-25 193301" src="https://github.com/user-attachments/assets/fa6c8871-d51c-4582-b182-42a6b89542e1" />


Successfully obtained shell access as the `kevin` user.

11. Linux Privilege Enumeration

Investigated the sudo privileges available to the `kevin` user.


sudo -l


**Finding:**

The `kevin` user was permitted to execute the following command with root privileges without requiring a password:


(root) NOPASSWD: /usr/bin/nmap


This indicated a potentially dangerous sudo misconfiguration because Nmap supports NSE scripts that can execute commands.

12. Privilege Escalation Using Nmap

Created a custom Nmap NSE script to demonstrate the security impact of unrestricted root-level Nmap execution.

The script used Lua's `os.execute()` functionality to execute a shell command.

Executed the script through the permitted sudo Nmap command in the authorized lab environment.

Successfully obtained a root shell.
<img width="1270" height="340" alt="Screenshot 2026-11-25 195529" src="https://github.com/user-attachments/assets/18cbdc77-cb22-4c22-90ea-58118f452cc5" />


13. Root Access Verification

Verified the effective user identity:

whoami

The output confirmed:


root


14. Final Flag Discovery

Navigated to the root user's directory:


cd /root
ls
cat flag.txt

<img width="464" height="96" alt="Screenshot 2026-11-25 195558" src="https://github.com/user-attachments/assets/fba94008-b583-43c7-90f2-a1f1c793a521" />


**Final Flag:**


e75245137f24df769fb3c1b6e1b938ab


The final flag was successfully retrieved.



** Key Skills Demonstrated **

- Network Enumeration
- Port Scanning and Service Detection
- Web Application Enumeration
- Website Source Code Analysis
- Audio Steganography
- Hidden Data Extraction
- HTTP Basic Authentication Testing
- Burp Suite Proxy Configuration
- Burp Intruder Payload Processing
- Base64 Encoding and Decoding
- ZIP Password Auditing
- John the Ripper
- SSH Private Key Enumeration
- Linux Authentication
- Sudo Permission Analysis
- Nmap NSE Script Analysis
- Linux Privilege Escalation
- Root Access Verification
