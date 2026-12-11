# My Cybersecurity Journey
Started: April 2026
Goal: Entry-level cybersecurity role

## Study Log

## Day 1:
- Completed: OSI Model
- Lab: Drew the OSI model from memory
- What clicked: how data travels from one computer to another across a network
- What confused me: Layer 5, 6, 7,  encapsulation

## Day 2:
- Completed: IP Address and Subnetting basics
- Lab task: ran ip addr and ip route on my Linux machine. Identified my IP, subnet mask, default gateway, and confirmed I'm in a private range. Figured out why my broadcast address ends in .191 instead of .191 (the /20 boundary cuts through the third octet)
- What clicked: how an IP is structured across 4 octets, private vs public IP, a brief intro to IPv6, and why it exists
- What confused me: subnet mask, CIDR notation, subnetting calculations

## Day 3:
- Completed: DNS - How names become addresses
- Lab: nslookup google.com, nslookup google.com 8.8.8.8, also looked up other websites.
-  What clicked: how domain names get translated into IP addresses, recursive resolvers, authoritative nameservers, DNS Records (A, AAAA, CNAME, MX) 

## Day 4:
- Completed: TCP/IP - how data travels
- Lab Task: ss -tuln (Ubuntu) and netstat -an (Windows PowerShell), local IP, remote IP, port, and state (LISTEN, ESTABLISHED, etc)
- What clicked: the difference between TCP and UDP, TCP 3-way handshake, well-known ports, TCP teardown
- What confused me: open Gmail expecting to see ESTABLISHED connection in WSL2, but got nothing. Turns out Chrome runs on Windows, not inside WSL2, so its connections are invisible to the Linux ss command. had to run netstat -an on the Windows Powershell side instead, where I finally saw real ESTABLISHED connections all on port 443.

## Day 5: 
- Completed: HTTP, HTTPS & Application Protocols
- Lab Task: I used Browser DevTools to watch HTTP requests on Wikipedia, where I encountered a 304 Not Modified response, gzip compression, a no-cache directive, and a DNT privacy header.
- What clicked: GET, PUT, POST, DELETE, status code, the difference between HTTP and HTTPS, how TLS encryption secures connections, and how SSL certificates verify a website's identity. Application Protocols: SMTP for email, FTP for file transfer, SSH for encrypted remote access, and DHCP for automatic IP address assignment, including the full DORA process.
- What confused me: memorizing the different types of acronyms for the application protocol

  ## Day 6:
  - Completed: Switches, Routers and Network Devices
  - Lab Task: ran arp -a on Ubuntu, saw my actual ARP cache pointing to my Hyper-V virtual gateway, then ran traceroute google.com and watched my packets travel through my home router and deep into ISP's backbone network before hitting Google's infrastructure at around 34ms.
  - What Clicked: Hubs, Switches,a nd routers and how each one handles traffic differently. how switches use MAC address tables to deliver frames only to the right device (Layer 2), while routers use IP addresses and routing tables to forward packets between different networks (Layer 3). how the default gateway acts as the exit door out of a local network.
  - What confused me: ARP, VLANs and Spanning Tree Protocol
## DAY 7:
- Completed: Wireshark
- Lab Task: ran my first live packet capture on my Wi-Fi Interface. Filtered by dns and watched real-time DNS queries flying off my machine to Google and other background services, also tcp.port==443 and found the TLS handshake in the wild: spotted Client Hello packets with SNI, Change Cipher Spec, and Application Data rows
What clicked: once encryption switches on, Wireshark can see the packet but cannot read inside them. The biggest insight today was realising my computer is constantly chattering on the network without me doing anything

## Day 8:
- Completed: Firewalls and Networking Security Devices
- Lab Task: ran sudo iptables -L on Linux to read live firewall rules, manually wrote and applied a rule to accept TCP traffic on port 22, then flushed the table clean. Also explored Windows Defender Firewall's Advanced Settings, reading real inbound and outbound rules and identifying entries from installed apps
- What clicked: stateful vs stateless firewalls, packet filtering, ACLs, next-generation firewalls with deep packet inspection, IDS vs IPS, UTMs.
- What confused me: DMZs, network segmentation, and proxy servers

## Day 9:
- Completed: VPNs & Encryption
- Lab Tasks: used Wireshark to capture a live TLS 1.3 handshake with Spotify servers. Observed the Client Hello with 20 cipher suites and SNI extension, the Server Hello selecting TLS_AES_256_GCM_SHA384, the x25519 Diffie-Hellman key exchange, Change Cipher Spec, and finally fully encrypted application data that Wireshark could not decode. Watched PKI and TLS do their job in real time — every field from theory appeared live in the capture.
- What clicked: symmetric (one shared key, fast but vulnerable to interception during sharing) and asymmetric (public/private key pair, solves the key distribution problem). Learned how VPNs work — tunneling, encapsulation, IPSec vs SSL/TLS VPN, split tunneling, and the difference between site-to-site and remote access VPNs. Studied digital certificates, Certificate Authorities, and PKI — understanding how the entire HTTPS trust system depends on CAs verifying that public keys genuinely belong to who they claim to. Walked through the TLS handshake step by step (Client Hello → Server 
Hello → certificate verification → key exchange → encrypted session).

## Day 10:
- Completed: Common Network Attacks
- Lab Task: TryHackMe Pre-Security Path (in progress)
- What Clicked: ARP spoofing/poisoning, DNS spoofing, Man-in-the-Middle, DoS vs DDoS, SYN flood, VLAN hopping, packet sniffing, rogue access points, evil twin, and MAC flooding. 


## Day 11:
**Completed**: Wireless Networks & Security
- Lab Task: Performed a passive wireless scan of the local RF environment.
- What Clicked: 802.11 Standards, 2.4GHz vs 5GHz, WEP/WPA/WPA2/WPA3, SSID, BSSID, Authentication Modes, WPS Vulnerabilities, Evil Twin Attack, Captive Portals, RADIUS

## Day 12:
- Completed: Network Monitoring & Log Analysis
- Lab Task:
    - Windows — Event Viewer: Opened Event Viewer and navigated to Windows Logs → Security. Filtered for Event IDs 4624 and 4625. Found 37,009 total security events on the machine; all visible events after filtering were Audit Success (4624). Clicked into an individual event and read the full details: Security ID SYSTEM, Logon Type 5 (Service), Computer SHM. Learned that SYSTEM and Logon Type 5 are normal Windows background activity — services authenticating automatically.
    - Linux — Auth Log: Ran sudo cat /var/log/auth.log | tail -50 on an Ubuntu virtual machine. Read the output line by line: saw a successful session opened for user salma (uid=1000), systemd session creation, and, most interestingly, the sudo command itself being recorded in real time. The log captured the exact command we ran, the terminal session (TTY=pts/0), the working directory, and the fact that we temporarily acted as root. This demonstrated how sudo logging creates accountability and how attackers get caught: rm -rf /var/log in a sudo log entry means an attacker deleted evidence and the log caught it just before being wiped.
- Topics: Syslog, SNMP, NetFlow, Log Formats, SIEM Basics, Alert Triage, Baseline vs Anomaly, Event IDs, Windows Security Logs, Linux Auth Logs


## Day 13:
- Completed: Network Troubleshooting Tools
- Lab Task: run ping -c 4 8.8.8.8, traceroute 8.8.8.8, nslookup cloudflare.com, netstat -an, ip a
- Topics:  ping, traceroute, nslookup, dig, netstat, nmap, ipconfig/ifconfig/ip a, curl, and telnet. each designed to answer a specific diagnostic question about a network or connection. 

## Day 14:
- Completed: Wireshark Deep Dive
- Lab Task: Analysed three real .pcap files from Wireshark's official sample capture library.
  1. In telnet-cooked.pcap, credentials (username: fake, password: user) were recovered directly from a TCP stream with no decryption required. The entire post-login session including commands run and files listed was readable in plain text, demonstrating exactly why Telnet is banned in any security-conscious environment.
  2. In http.cap, an unencrypted 2004 browser session to www.ethereal.com was analysed. The full HTML source of the visited page was recoverable, and request headers revealed the user's OS (Windows XP), browser, and browsing history.
  3. In arp-storm.pcap, 622 ARP packets all identical in size (60 bytes) were observed rapidly targeting dozens of different IP addresses without waiting for responses. A pattern consistent with either a denial-of-service flood or automated network reconnaissance.
- Covered: four main interface panels (filter bar, packet list, packet details, and packet bytes), how to write display filters to narrow down traffic, and how to use Follow TCP Stream to reassemble entire conversations between two computers into a readable window. Protocol identification was covered in depth — understanding that protocols like Telnet, FTP, and HTTP send data in plaintext while HTTPS and SSH encrypt it, and knowing what attack patterns look like in captured traffic (ARP floods, port scans, credential exposure).


## ISC2 CC -  DOMAIN 1: SECURITY PRINCIPLES
Date: May 19, 2026

- Completed: ISC2 CC Domain 1 in full
- Topics covered:
   - CIA Triad (Confidentiality, Integrity, Availability)
   - Privacy & GDPR
   - PII and the Aggregation Problem
   - Introduction to Risk Management
   - Threats, Vulnerabilities & Likelihood
   - Risk in Our Lives
   - Protecting Information
   - Making Connections (CIA + real-world scenarios)
   - Privacy in the Working Environment (HIPAA, GDPR)
   - Risk Management Terminology (Asset, Vulnerability, Threat)
   - Decision Making Based on Risk Priorities
   - Importance of Risk Management
   - Importance of Governance Elements
   - Risk Identification
   - What are Security Controls (Physical, Technical, Administrative)
   - Code of Ethics — Theoretical Examples
   - Professional Code of Conduct & Canons
   - Authentication (3 Factors, MFA)
   - Governance Elements (Regulations, Standards, Policies, Procedures)
- Weak Areas: Physical Controls (tangible hardware (walls/fences) vs processes), Risk transfer scenarios, CIA Triad confidence.

## ISC2 CC - DOMAIN 2: INCIDENT RESPONSE, BC & DR
Date: May 21, 2026

- Key Topics covered:
    - Incident Terminology (Event, Incident, Breach, Exploit, Intrusion, Threat, Vulnerability and Zero Day)
    - IR / BC / DR Relationship
    - Business Continuity
    - Disaster Recovery
- Weak Area: Red Book question: the defining feature is location (outside the facility), not the content (procedures). The exam tests why, not what.

## ISC2 CC - DOMAIN 3: ACCESS CONTROL CONCEPTS
Date: May 26, 2026

- Key Topics Covered
    - Security Controls & Access Elements
    - Defense in Depth
    - Physical vs Logical Controls
    - Least Privilege
    - Controls and Risks
    - RBAC
    - PAM & Just-in-Time Access
    - Privileged Accounts
    - Monitoring
 - Weak Area: Static admin = always on = maximum blast radius if compromised and JIT = privileges activate only for the specific task being performed

## ISC2 CC - DOMAIN 4 - NETWORK SECURITY
Date: June 1, 2026

- Key Topics Covered:
  - Networking basics
  - LAN/WAN
  - Network devices
  - Ethernet/MAC/IP
  - Network topology
  - WiFi security
  - Microsegmentation
  - IDS/IPS/SIEM
  - Preventing threats
  - DMZ
  - VPN
  - TCP/IP attacks
  - Three-way handshake
  - Redundancy
  - Cloud models (SaaS/PaaS/IaaS)
  - MSP/MDR
- Weak Area: APT vs polymorphic toolsets: Polymorphic toolsets are the weapon; microsegmentation protects against Advanced Persistent Threats (APT) — the question asks what is protected against, not what enables the attack

## ISC2 CC - DOMAIN 5 - SECURITY OPERATION
Date: June 3, 2026

Key Topics Covered:
  - Data Handling & Lifecycle
  - Data Handling Best Practices
  - Security Awareness Training
  - Password Security & Hashing
  - Data Security Event Logging
  - Encryption Overview & Deep Dive
  - Hashing Deep Dive
  - Common Security Policies
  - Phishing Attacks
  - Change Management
Areas to watch: distinguish symmetric vs asymmetric in scenario questions;  phishing type definitions (especially whaling vs spear phishing)


## ISC2 CC EXAM - PASSED (10 Nov 2026)
- Exam: 10 Nov 2026, Pearson Professional Centre, Westlands. Provisional pass at the desk, confirmed by ISC2 on the 11th.
- Certified: 16 Nov 2026. Credly link.


## COMPTIA SECURITY+
_DOMAIN 1 - GENERAL SECURITY CONCEPTS_
Date: 18th July 2026
1. Security Controls: _Technical Controls, Managerial Controls, Operational Controls, Physical Controls_
2. Control Type: _Preventive, Deterrent, Detective, Corrective, Compensating, Directive_

Date: 19th July 2026
1. The CIA Triad
2. Non-Repudiation

Date: 20th July 2026
1. Authentication, Authorization and Accounting
2. Gap Analysis
3. Zero Trust
4. Physical Security
5. Detection and Disruption
6. Change Management

Date: 05th August 2026
- Public Key Infrastructure
- Encrypting Data
- Key Exchange

Date: 06th August 2026
- Encryption Technologies
- Obfuscation
- Hashing

Date: 12th August 2026
- Digital Signature
- Blockchain Technology

_DOMAIN 2 - THREATS, VULNERABILITIES AND MITIGATION_
Date: 12th August 2026
- Threat Actors

## GOOGLE CYBERSECURITY CERTIFICATION
_COURSE 1 - FOUNDATIONS OF CYBERSECURITY_
Date: 19th July  2026
MODULE 1: Introduction to Cybersecurity

Date: 20th July 2026
MODULE 2: THE EVOLUTION OF CYBERSECURITY

Date: 21th July 2026
Continuing Module 2: The Evolution of Cybersecurity: 
- THE EIGHT CISSP SECURITY DOMAINS
- ATTACK TYPES
- UNDERSTANDING ATTACKERS

Date: 11th August 2026
_MODULE 3: PROTECT AGAINST THREATS, RISKS, AND VULNERABILITIES_
1. Frameworks and controls

Date: 12th August 2026
Continuing Module 
- Ethics in Cybersecurity

Date: 13th August 2026
_MODULE 4: CYBERSECURITY TOOLS AND PROGRAMMING TOOLS_
- Important Cybersecurity Tools

Date: 14th August 2026
Continuing Module 4
- Core Cybersecurity Knowledge and Skills

**TRYHACKME: LINUX FUNDAMENTAL PART 1**
Date: 19th July 2026
- Echo
- whoami
- ls
- cd
- cat
- pwd
- find

Date: 20th July 2026
- grep
- &
- &&
- >
- >>

## CATCH-UP — 14 Aug to 16 Nov 2026
- Finished Google Course 1 (certified). Started Course 2, at Module 2.
- Security+: Domains 1 and 2 complete, Domain 1 quizzed, Domain 3 started.
- LabEx: Quick Start with Linux (10 labs), 5 of 10 Junior Sysadmin labs.
- Two weeks lost to illness in August.
- CC exam outline changed 1 Sept — re-mapped revision to the new domains.
- Sat ISC2 CC on 10 Nov. Passed. Certified 16 Nov.

## 17–24 Nov 2026
- 17 Nov: Domain 1 cold recall 17/25. Crypto 3/7 — the gap. Change management 1/3.
- 18–19 Nov: Google Course 2 Modules 2–4.
- Attempted Domain 1 lab (build a CA) — didn't land; brain wasn't working. Re-scoped to GPG signing first, lab moved to a morning slot.
- 24 Nov: Messer Domain 3 — secure infrastructure, intrusion prevention, network appliances (3.2). Google Course 2 complete, Course 3 aid applied. Timetable and calendar updated — Friday labs scheduled through 22 Jan.
- Next: GPG signing lab tomorrow 9am. Friday: Wireshark / SOC session.

## 25 Nov: 
- Messer 3.2 finished (secure comms, VPN, SD-WAN, SASE).
- GPG signing lab done:
  - first projects/ write-up.
  - Signature stays 119 bytes whether the file is 26 bytes or 270 KB: you sign the hash, not the file.
  - One-character edit → BAD signature.
  - Private key signs, public key verifies — finally physical, not memorised.

## 26 Nov: 
- Quizzed 3.1 and 3.2 cold.
- Domain 2 cold recall 14/20:
    - all six misses were boundaries drilled to 100% in October, decay not confusion
    - every one had the deciding phrase in the stem and I read past it.
    - Re-drilled the six: 10/10.
    - Fix going forward: name the deciding phrase before looking at the options.
    - Spaced re-check next Wednesday.

## 27 Nov: 
- First Wireshark lab: triaged a short office capture as a Kilele Pay ticket.
- Identified a host doing network reconnaissance and three services sending credentials in plain text.
- Lesson: a scan and a flood look nothing alike once you know what each is trying to do.

## 1 Dec: 
- Finished Messer 3.3, data protection: data types and classifications, states of data, encryption, hashing, masking, tokenization and segmentation in practice.
- Cold quiz on 3.3 [17/18]. Only 3.4 left in Domain 3.

## 2 Dec:
- Messer 3.4 mostly done, with two videos left
- Domain 2 spaced recheck: 9/10 a week later, cold so the fix held
- Started a daily Linux practice: a simulated IT intern role with small tasks in my own terminal, inside a practice environment I set up.

## 3 Dec:
- Messer 3.4 finished and quizzed, so Domain 3 is complete.
- LinuX practice day 2

## 7 Dec:
-  Domain 4 started. Messer 4.1 done (secure baselines, hardening targets, wireless security, application security).
-  Linux practice day 3.

## 8 Dec: 
- Messer 4.2 done (asset management). 4.1 quizzed cold. 
- Workstation baseline lab started: mapped my IP, default route and connectivity with ip a, ip route and ping.

## 9 Dec: 
- Lab 02, workstation network baseline: finished with nslookup and ss, documented my IP, gateway, DNS server and listening services, and confirmed nothing is exposed to the network.
- Messer 4.2 quizzed. Started 4.3.

## 10 Dec: 
- Messer 4.3 finished (vulnerability management) and quizzed cold.
- Domain 3 spaced recall [18/20].
- Google Course 3, Module 1 done.

## 11 Dec: 
- Lab 03, Wireshark basics: captured my own browsing and learned to find DNS and HTTP traffic with five core display filters.
