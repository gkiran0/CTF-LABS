# FERRY – Internal Network Pivoting | Cybersecurity Lab

** Overview **

Ferry is a hands-on Linux penetration testing lab focused on local file inclusion (LFI), log poisoning, network pivoting, internal network enumeration, Shellshock exploitation, and Linux privilege escalation through PATH hijacking.

The objective was to gain initial access to the Kwibi machine, establish it as a pivot host, discover the internal Ferry machine, exploit a vulnerable CGI script, and escalate privileges to obtain root access.

** Objectives **

- Identify vulnerable web application functionality.
- Exploit Local File Inclusion (LFI) and log poisoning.
- Obtain initial access to the Kwibi machine.
- Enumerate network interfaces and internal hosts.
- Crack the Kwibi root password using John the Ripper.
- Configure IP forwarding and NAT for network pivoting.
- Discover internal services on the Ferry machine.
- Enumerate virtual hosts and hidden directories.
- Identify the Shellshock vulnerability.
- Exploit Apache CGI using Metasploit.
- Enumerate SUID binaries.
- Identify PATH hijacking opportunities.
- Escalate privileges to root.
- Retrieve the final flag.

** Lab Information **

| Detail | Information |
|---|---|
| Machine Name  |Ferry | 
| Pivot Host | Kwibi |
| Operating System | Linux (Ubuntu) |
| Pivot Host IP | `10.0.0.240` |
| Internal Network IP | `10.10.10.5` |
| Target IP | `10.10.10.9` |
| Hostname | Ferry |
| Virtual Host | `amigos.local` |
| Domain | N/A |
| Open Ports | 22, 80 |
| Main Services | SSH, Apache HTTP |
| Web Server | Apache 2.2.22 |
| Initial Access | Shellshock RCE |
| Privilege Escalation | PATH Hijacking |
| Final Access | Root |

** Tools Used **

- **Nmap** – Network and port scanning
- **John the Ripper** – Password hash cracking
- **Netcat** – Reverse shell listener
- **Hydra** – Password auditing
- **SSH** – Remote system access
- **DIRB** – Directory and file enumeration
- **Metasploit Framework** – Shellshock exploitation
- **Linux Find** – SUID enumeration
- **IPtables** – Network forwarding and NAT configuration
- **Linux Commands** – System and user enumeration

** Methodology **

1. Initial Access – Kwibi

Identified a vulnerable webpage named `secrets.php` that accepted a file parameter.

The vulnerability allowed Local File Inclusion (LFI). By accessing `/var/log/auth.log` and using log poisoning, command execution was achieved.
<img width="2560" height="1360" alt="Screenshot 2026-12-10 182501" src="https://github.com/user-attachments/assets/c348b03a-d100-4181-84a4-694826be15ea" />


A reverse shell connection was established to obtain initial access to the Kwibi machine.


2. Network Enumeration – Kwibi

After obtaining shell access, enumerated the network interfaces.

Identified two network interfaces:

- External network: `10.0.0.240`
- Internal network: `10.10.10.5/24`
  <img width="1712" height="570" alt="Screenshot 2026-12-10 182118" src="https://github.com/user-attachments/assets/ecb3026a-8450-4f88-b661-be268f5d6709" />


This confirmed that Kwibi was connected to two different networks and could be used as a pivot host.

3. Internal Network Scanning

Performed internal network enumeration from Kwibi to identify accessible machines.

The internal network range was:

`10.10.10.0/24`

The scan identified eight active hosts, including the Ferry target:

`10.10.10.9`
<img width="2058" height="1136" alt="Screenshot 2026-12-10 183638" src="https://github.com/user-attachments/assets/e9d97125-c3d7-4236-abd4-bf20eefe2716" />
<img width="1066" height="1136" alt="Screenshot 2026-12-10 183715" src="https://github.com/user-attachments/assets/98080f45-b0d7-4f9e-9207-55ae38686c9d" />



4. Password Hash Cracking – Kwibi

Recovered the root password hash from the Kwibi machine.

Used John the Ripper to perform offline password cracking.

**Discovered credentials:**

- Username: `root`
- Password: `max`
<img width="2536" height="736" alt="Screenshot 2026-12-10 182924" src="https://github.com/user-attachments/assets/2b79f67c-a184-4c28-8b7a-6fb7923eff9f" />

Successfully authenticated as root on Kwibi.

5. Network Pivoting Configuration

Enabled IP forwarding on Kwibi to allow traffic between the external and internal networks.

Configured IPtables FORWARD and NAT MASQUERADE rules.

On the Kali machine, added a route to the internal network through Kwibi.

```bash
sudo ip route add 10.10.10.0/24 via 10.0.0.240
```
<img width="1030" height="348" alt="Screenshot 2026-12-10 182534" src="https://github.com/user-attachments/assets/56170fdc-3a30-4f42-adb7-f290b15a72a4" />
<img width="2318" height="1126" alt="Screenshot 2026-12-10 175849" src="https://github.com/user-attachments/assets/6746fdfb-9bdd-4b61-904c-795519da6d74" />


Verified connectivity to Ferry using:

```bash
ping 10.10.10.9
```
<img width="1246" height="596" alt="Screenshot 2026-12-10 180134" src="https://github.com/user-attachments/assets/98f0e798-f689-499c-8ad0-eb1b26d97b79" />


Successfully established communication with the internal target through the pivot host.

6. Network Enumeration – Ferry

Performed an Nmap scan against the Ferry machine through the configured pivot route.

```bash
nmap -sV -sC -p- 10.10.10.9
```
<img width="1782" height="616" alt="Screenshot 2026-12-10 180025" src="https://github.com/user-attachments/assets/e4a6d144-7a63-4c55-bee1-bcdea460b066" />


**Open ports identified:**

| Port | Service | Version |
|---|---|---|
| 22 | SSH | OpenSSH 7.9p1 |
| 80 | HTTP | Apache 2.2.22 |

The web application displayed the title:

`The Three Amigos`
<img width="2560" height="1202" alt="Screenshot 2026-12-10 180843" src="https://github.com/user-attachments/assets/0fdd526c-0387-4b36-b5c2-0a7a7474b24d" />


7. Virtual Host Enumeration

Inspected the HTML, CSS, and JavaScript source code of the website.

Identified the virtual hostname:

`amigos.local`

Added the hostname to the Kali machine's `/etc/hosts` file.

```bash
sudo nano /etc/hosts
```
<img width="2186" height="802" alt="Screenshot 2026-12-10 182237" src="https://github.com/user-attachments/assets/8dcce5c0-4ea4-480a-933e-63e431efc3cd" />


Added:

```text
10.10.10.9 amigos.local
```

Accessed the application using:

```text
http://amigos.local
```
<img width="2560" height="1206" alt="Screenshot 2026-12-10 180820" src="https://github.com/user-attachments/assets/0ce6fccf-3b0a-45e7-89c1-826db827689a" />


8. Directory Enumeration – DIRB

Performed directory enumeration against the virtual host.

```bash
dirb http://amigos.local/
```

Identified the `/cgi-bin/` directory.

Further enumerated the directory for shell scripts:

```bash
dirb http://amigos.local/cgi-bin/ -X .sh
```
<img width="1346" height="1138" alt="Screenshot 2026-12-10 182325" src="https://github.com/user-attachments/assets/071dac9f-2cec-43ae-9c21-2b60fcad44fa" />


**Discovered file:**

`/cgi-bin/time.sh`

The CGI script provided an opportunity to investigate the Shellshock vulnerability.

9. Shellshock Exploitation – Metasploit

Used the Metasploit Shellshock module:

```text
exploit/multi/http/apache_mod_cgi_bash_env_exec
```
<img width="2560" height="1128" alt="Screenshot 2026-12-10 175231" src="https://github.com/user-attachments/assets/ffe11b3c-e49e-4544-8ee0-cadb1f0ecba2" />


Configured the target information:

- Target host: `10.10.10.9`
- Virtual host: `amigos.local`
- Target URI: `/cgi-bin/time.sh`

Executed the exploit against the vulnerable CGI script.

Successfully obtained a Meterpreter session as:

`www-data`
<img width="1794" height="1130" alt="Screenshot 2026-12-10 175251" src="https://github.com/user-attachments/assets/82fa8f61-30ac-4e65-a978-4e3098ae49c6" />


This provided initial access to the Ferry machine.

10. Linux Privilege Enumeration

Enumerated SUID binaries to identify possible privilege-escalation opportunities.

```bash
find / -perm -u=s 2>/dev/null
```
<img width="1338" height="794" alt="Screenshot 2026-12-10 175205" src="https://github.com/user-attachments/assets/e1bd59fa-fede-43ad-bddc-451a13858715" />


**Finding:**

An unusual SUID binary was discovered:

`/opt/help`
<img width="954" height="292" alt="Screenshot 2026-12-10 175357" src="https://github.com/user-attachments/assets/f9ac713c-cf48-4e98-a8f5-f0d4155bdfbc" />


Investigated the binary and identified that it executed the `ps` command without specifying its absolute path.

This introduced a potential PATH hijacking vulnerability.

11. Privilege Escalation – PATH Hijacking

Created a malicious script named `ps` and placed it in a directory under our control.

Modified the PATH environment variable so that the custom script was executed before the legitimate `ps` binary.

The script used:

```bash
#!/bin/bash
/bin/bash -p
```
<img width="1448" height="1072" alt="Screenshot 2026-12-10 175541" src="https://github.com/user-attachments/assets/21960ef4-4bac-4e56-94f6-e3dded53349c" />


Executed the vulnerable `/opt/help` binary again.

Successfully obtained a root shell on the Ferry machine.

12. Root Access Verification

Verified the current user:

```bash
whoami
```

**Output:**

```text
root
```

This confirmed successful privilege escalation on the Ferry machine.

13. Final Flag Discovery

Navigated to the root user's directory.

```bash
cd /root
ls
cat flag.txt
```
<img width="1280" height="422" alt="Screenshot 2026-12-10 175115" src="https://github.com/user-attachments/assets/7cede33b-698a-469a-8efa-b3fc2ceec8dc" />


**Final Flag:**

```text
c07f0dd2ec9180a69b4e87712f073f64
```

Successfully retrieved the final flag.


** Key Skills Demonstrated **

- Local File Inclusion (LFI)
- Log Poisoning
- Reverse Shell Establishment
- Linux Network Enumeration
- Password Hash Cracking
- Network Pivoting
- IP Forwarding
- NAT and IPtables Configuration
- Internal Network Scanning
- Virtual Host Enumeration
- Directory Enumeration
- Shellshock Vulnerability Analysis
- Metasploit Exploitation
- SUID Permission Analysis
- PATH Hijacking
- Linux Privilege Escalation
- Post-Exploitation
- Security Documentation
