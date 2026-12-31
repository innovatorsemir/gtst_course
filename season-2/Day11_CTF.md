# Day 11 Capture The Flag (CTF)

# 1. Introduction to Capture The Flag (CTF)

## What is CTF?

**Capture The Flag (CTF)** is a cybersecurity competition designed to help participants develop practical cybersecurity skills by solving security-related challenges in controlled environments.

It provides a safe and practical environment to apply cybersecurity knowledge.

The main objective is to find a hidden piece of information called a **flag**.

### What is a Flag?

A flag is a specific text, code, string, or number that participants must discover and submit to prove that they solved a challenge.

Examples:

```text
GEEZ{24erjawsfiasjf}
flag{dsadad}
H4ck3r
```

Flags can have different formats depending on the competition.

### Why is CTF Important?

- Provides hands-on cybersecurity experience.
- Helps apply theoretical knowledge practically.
- Develops problem-solving skills.
- Improves logical and analytical thinking.
- Builds technical confidence.
- Encourages teamwork and collaboration.
- Helps prepare for cybersecurity careers.
- Provides experience with real-world security concepts.

---

# 2. Types of CTF

There are three major types of CTF competitions.

## 2.1 Attack-Defense CTF

In Attack-Defense CTF, teams must defend their own systems while attacking the systems of competing teams.

Each team is given a vulnerable system or host.

### How It Works

1. Teams receive their systems.
2. Teams identify vulnerabilities.
3. Teams secure and patch their systems.
4. Teams attempt to exploit vulnerabilities in opposing teams' systems.
5. Points are awarded based on successful attacks and defense.

### Main Characteristics

- Requires both offensive and defensive skills.
- Encourages teamwork.
- Requires quick decision-making.
- Tests system administration and security knowledge.

**Example:** A team protects its web server from attacks while attempting to identify vulnerabilities in other teams' servers.

## 2.2 Jeopardy CTF

Jeopardy-style CTF is a competition where participants solve independent cybersecurity challenges in different categories.

Each challenge has a flag that participants must find and submit.

### How It Works

1. Participants select a challenge.
2. They read the challenge description.
3. They investigate the provided files or systems.
4. They solve the problem.
5. They submit the flag.
6. They receive points for successful solutions.

### Main Characteristics

- Challenges are usually independent.
- Can be played individually or in teams.
- Difficulty levels vary.
- More difficult challenges generally award more points.
- Commonly used in online competitions.

**Example:** A challenge provides an encoded message, and participants must identify the encoding method and recover the flag.

## 2.3 King of the Hill (KOTH)

King of the Hill is a team-based competition where participants attempt to gain control of a target system and maintain that control.

The objective is not only to obtain access but also to maintain a secure and functioning position.

### How It Works

1. Participants investigate a target system.
2. They identify weaknesses.
3. They obtain authorized access within the competition.
4. They secure or patch the system.
5. They attempt to prevent other competitors from taking control.
6. Points are awarded for maintaining control.

### Main Characteristics

- Combines offensive and defensive security.
- Requires persistence.
- Tests system hardening.
- Requires monitoring and maintenance.

### Comparison of CTF Types

| Type | Main objective | Skills tested |
|---|---|---|
| Attack-Defense | Attack opponents and defend your system | Red Team and Blue Team |
| Jeopardy | Solve independent challenges and find flags | Multiple cybersecurity fields |
| King of the Hill | Gain and maintain control of a system | Exploitation and system defense |

---

# 3. Categories of CTF Challenges

CTF competitions contain different categories based on cybersecurity fields.

## 3.1 Web Exploitation

Web challenges focus on identifying and exploiting vulnerabilities in web applications.

Participants examine websites, source code, requests, responses, and application behavior.

### Common Topics

- SQL Injection (SQLi).
- Cross-Site Scripting (XSS).
- Authentication weaknesses.
- Broken access control.
- Command injection.
- Directory traversal.
- File upload vulnerabilities.
- Server-side vulnerabilities.

### Common Tools

- Burp Suite.
- OWASP ZAP.
- Browser Developer Tools.
- Gobuster.
- FFUF.
- Nikto.

**Example:** A challenge contains a vulnerable login page, and the objective is to identify the security weakness and retrieve the flag.

## 3.2 Forensics

Digital forensics challenges involve investigating digital evidence to discover hidden information or understand what happened.

Participants may receive:
- PCAP files.
- System logs.
- Disk images.
- Memory dumps.
- Images.
- Documents.
- Compressed archives.

### Common Topics

- Packet analysis.
- Log analysis.
- File recovery.
- Metadata examination.
- Memory forensics.
- Steganography.
- Digital evidence investigation.

### Common Tools

| Tool | Purpose |
|---|---|
| Wireshark | Network packet analysis |
| Autopsy | Digital forensic investigation |
| Volatility | Memory forensics |
| ExifTool | Metadata analysis |
| Binwalk | Firmware and file analysis |
| CyberChef | Data decoding and transformation |

**Example:** A PCAP file is provided, and participants investigate network traffic to find a hidden flag.

## 3.3 Cryptography

Cryptography challenges focus on understanding encryption, decryption, encoding, and mathematical techniques used to protect information.

Participants may receive encrypted or encoded messages and need to recover the original information.

### Common Topics

- Caesar Cipher.
- Substitution Cipher.
- Vigenère Cipher.
- RSA.
- AES.
- Base64 encoding.
- Hashing.
- XOR operations.

### Common Tools

- CyberChef.
- OpenSSL.
- Python.
- Hashcat.
- John the Ripper.

**Important distinction:**

- Encoding changes the representation of data.
- Encryption protects information using a cryptographic key.
- Hashing produces a fixed-length digest and is generally designed to be one-way.

## 3.4 Binary Exploitation and Reverse Engineering

These categories involve examining compiled programs and understanding how they work.

### Reverse Engineering

Reverse engineering is the process of analyzing an existing program or software system to understand its internal structure and behavior.

Participants may examine:
- PE files.
- ELF files.
- APK files.
- Executable programs.
- Libraries.

### Common Techniques

- Static analysis.
- Dynamic analysis.
- Disassembly.
- Decompilation.
- Debugging.
- Code analysis.

### Common Tools

| Tool | Purpose |
|---|---|
| Ghidra | Reverse engineering and code analysis |
| IDA | Disassembly and reverse engineering |
| JADX | Android application decompilation |
| GDB | Debugging |
| Radare2 | Binary analysis |
| x64dbg | Windows debugging |

### Binary Exploitation

Binary exploitation focuses on identifying and understanding vulnerabilities in compiled software.

Common concepts include:
- Buffer overflow.
- Stack-based vulnerabilities.
- Integer overflow.
- Format string vulnerabilities.
- Memory corruption.
- Use-after-free.

**Difference:**

- Reverse engineering focuses on understanding how a program works.
- Binary exploitation focuses on identifying and exploiting weaknesses in a program.

## 3.5 OSINT (Open-Source Intelligence)

OSINT is the process of collecting and analyzing information from publicly available sources.

In CTF competitions, OSINT challenges require participants to discover information using clues and public information.

### Common Sources

- Search engines.
- Social media.
- Public websites.
- Public records.
- Domain information.
- Publicly available documents.
- Images and metadata.

### Common Tools

- Google Search.
- WHOIS.
- Maltego.
- theHarvester.
- ExifTool.
- Sherlock.

**Example:** A challenge provides a username or photograph, and participants use publicly available information to identify a hidden clue.

## 3.6 Secure Code

Secure coding challenges focus on finding weaknesses in source code.

Participants examine code to identify vulnerabilities and understand how to correct them.

### Common Topics

- Input validation.
- Authentication.
- Authorization.
- SQL injection.
- Insecure file handling.
- Hardcoded credentials.
- Improper error handling.
- Insecure cryptography.

**Example:** A vulnerable source-code file is provided. Participants identify the weak section and determine how it can expose a flag.

## 3.7 Web3

Web3 challenges focus on blockchain technologies and decentralized applications.

### Common Topics

- Blockchain fundamentals.
- Smart contracts.
- Solidity.
- Ethereum.
- Transaction analysis.
- Smart contract vulnerabilities.

### Common Tools

- Remix IDE.
- Foundry.
- Hardhat.
- Slither.
- Web3 libraries.

**Example:** A smart contract contains a security weakness, and the participant must identify the problem to solve the challenge.

## 3.8 Boot2Root / Machine / Pwn

These challenges provide a target machine or server that participants must investigate in an authorized lab environment.

The objective is to identify vulnerabilities, obtain the required flags, and understand the system's security weaknesses.

### Common Activities

1. Information gathering.
2. Scanning.
3. Enumeration.
4. Vulnerability identification.
5. Exploitation.
6. Privilege escalation.
7. Flag discovery.

### Common Tools

- Nmap.
- Gobuster.
- FFUF.
- Netcat.
- Burp Suite.
- Metasploit.
- LinPEAS.
- WinPEAS.

---

# 4. Reverse Engineering

## What is Reverse Engineering?

Reverse engineering is the process of analyzing an existing software program to understand its structure, functionality, and internal implementation.

Instead of building software from source code, the analyst examines the compiled program to understand how it works.

### Why is Reverse Engineering Important?

- Malware analysis.
- Software security research.
- Vulnerability discovery.
- Understanding unknown software.
- Analyzing suspicious applications.
- Identifying insecure implementation.
- Security research and debugging.

### Programming Languages to Learn

The lecture highlights:

- C.
- C++.
- C#.
- Java.
- Assembly Language.

### Reverse Engineering Tools

**1. Ghidra**

An open-source reverse engineering framework developed by the NSA.

It supports:
- Disassembly.
- Decompilation.
- Code analysis.
- Debugging-related workflows.

**2. IDA**

IDA is a disassembler and software analysis tool used to examine executable programs.

It helps analysts understand machine instructions and program structure.

### Static vs Dynamic Reverse Engineering

| Static Analysis | Dynamic Analysis |
|---|---|
| Examines a program without executing it | Examines a program while executing it |
| Uses disassemblers and decompilers | Uses debuggers and runtime tools |
| Identifies code structure | Observes actual behavior |
| Helps find suspicious functions | Helps understand execution flow |

### Who Uses Reverse Engineering?

- Malware analysts.
- Security researchers.
- Vulnerability researchers.
- Digital forensic investigators.
- Software developers.
- Ethical hackers.

---

# 5. Binary Exploitation

## What is Binary Exploitation?

Binary exploitation is a cybersecurity field focused on identifying and exploiting vulnerabilities in compiled programs.

A binary is a compiled executable file that a computer can execute.

Examples include:
- Windows PE files.
- Linux ELF files.
- macOS Mach-O files.

### Common Binary Vulnerabilities

**1. Buffer Overflow**

Occurs when a program writes more data into a memory buffer than the buffer can hold.

Possible consequences:
- Program crashes.
- Memory corruption.
- Unexpected program behavior.
- Potential unauthorized code execution.

**2. Integer Overflow**

Occurs when an arithmetic result exceeds the range supported by an integer data type.

**3. Format String Vulnerability**

Occurs when user-controlled input is improperly used as a formatting string.

**4. Use-After-Free**

Occurs when a program continues using memory after it has been released.

## Learning Path for Binary Exploitation

The lecture recommends the following learning sequence.

### Step 1: Learn C and C++

C and C++ help learners understand:
- Memory management.
- Pointers.
- Arrays.
- Structures.
- Functions.
- Stack and heap.
- Compilation.

### Step 2: Learn Computer Architecture

Understand:
- CPU.
- RAM.
- Registers.
- Memory addresses.
- Instruction execution.
- Stack.
- Heap.
- Operating system interaction.

### Step 3: Learn Assembly Language

Assembly language helps you understand how compiled programs interact with the processor.

Important concepts:
- Registers.
- Instructions.
- Memory addressing.
- Stack operations.
- Function calls.
- Conditional jumps.

### Step 4: Learn Reverse Engineering Tools

The lecture recommends:

- Ghidra.
- IDA.

Learn how to:
- Disassemble binaries.
- Read assembly instructions.
- Understand functions.
- Analyze program flow.
- Identify suspicious behavior.

### Step 5: Practice CTF Challenges

Practice with beginner-friendly binary challenges.

Recommended platform:

- PicoCTF.

### Learning Resources from the Lecture

**C Programming:**

https://youtu.be/KJgsSFOSQv0?list=PLWKjhJtqVAbmUE5IqyfGYEYjrZBYzaT4m

**C++ Programming:**

https://youtu.be/vLnPwxZdW4Y

**Computer Architecture:**

https://youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo&si=TdBZK9OBYf7TWXxf

**Reverse Engineering:**

https://youtu.be/vWlAg-pwMsM?list=PLan2CeTAw3pFOq5qc9urw8w7R-kvAT8Yb

https://youtu.be/Y2qd0m4_4ZM?list=PLHJns8WZXCdu6kPwPpBhA0mfdB4ZuWy6M

---

# 6. Why Do We Play CTF?

CTF competitions provide practical opportunities to improve cybersecurity skills.

## 6.1 Practical Experience

CTFs provide controlled, vulnerable environments where participants can apply their theoretical knowledge.

## 6.2 Develops Hacker Mindset

CTFs encourage participants to:
- Think critically.
- Investigate unusual behavior.
- Identify weaknesses.
- Solve complex problems.
- Develop creative solutions.

## 6.3 Improves Patience

Some challenges require significant time and investigation.

CTFs teach participants to remain patient and systematically approach difficult problems.

## 6.4 Develops Technical Skills

Participants improve their understanding of:
- Networking.
- Linux.
- Programming.
- Web security.
- Cryptography.
- Digital forensics.
- Reverse engineering.

## 6.5 Career Opportunities

CTF experience can help prepare participants for cybersecurity job interviews and practical assessments.

It can also provide opportunities to:
- Demonstrate technical ability.
- Build a cybersecurity portfolio.
- Meet other security professionals.
- Gain recognition.
- Prepare for professional certifications.

## 6.6 Teamwork

Team-based competitions improve:
- Communication.
- Collaboration.
- Task distribution.
- Time management.
- Technical knowledge sharing.

---

# 7. CTF Point Scoring

CTF competitions commonly use two scoring methods.

## 7.1 Static Points

In static scoring, each challenge has a fixed number of points.

The points do not change based on how many participants solve the challenge.

**Example:**

| Challenge | Points |
|---|---:|
| Easy | 100 |
| Medium | 200 |
| Hard | 500 |

If a participant solves the 100-point challenge, they receive 100 points.

## 7.2 Dynamic Points

In dynamic scoring, challenge points can change based on competition rules, often depending on how many teams solve the challenge.

Some systems reduce the point value as more participants solve a challenge.

### First Blood

**First Blood** is the name commonly given to the first successful solve of a challenge.

The first participant or team to submit the correct flag may receive special recognition or a scoring bonus, depending on the competition rules.

### Comparison

| Static Scoring | Dynamic Scoring |
|---|---|
| Fixed challenge points | Points can change |
| Independent of solve count | Often affected by solve count |
| Easier to predict | May change during competition |

---

# 8. How to Play CTF

CTF competitions can take place in:

- Universities.
- Online platforms.
- Cybersecurity conferences.
- In-person competitions.
- Professional security events.
- Military and government training environments.

Although the platforms differ, the basic objective is the same: solve challenges and find flags.

## General CTF Workflow

1. Select a challenge.
2. Read the title.
3. Read the description.
4. Identify the provided files or target.
5. Collect relevant information.
6. Analyze the evidence.
7. Identify possible weaknesses.
8. Solve the challenge.
9. Locate the flag.
10. Submit the flag.

### Combining Knowledge

Some CTF challenges require knowledge from several cybersecurity fields.

**Example:**

A web challenge contains a command-injection vulnerability.

Solving it may require:
- Web security knowledge to understand the vulnerability.
- Linux knowledge to understand command execution.
- File-system knowledge to locate the relevant file.
- Cryptography or encoding knowledge to interpret the flag.

This shows why cybersecurity fields are interconnected.

---

# 9. CTF Platforms and Websites

The lecture introduces several platforms for practicing cybersecurity.

## 9.1 PicoCTF

<https://picoctf.org/>

PicoCTF is a beginner-friendly cybersecurity learning and competition platform developed by Carnegie Mellon University.

### Features

- Beginner-friendly challenges.
- Web exploitation.
- Cryptography.
- Forensics.
- General skills.
- Binary exploitation.
- Reverse engineering.

It is a good platform for learning cybersecurity fundamentals.

## 9.2 TryHackMe

<https://tryhackme.com/>

TryHackMe is an online cybersecurity training platform with guided rooms and practical labs.

### Features

- Guided learning paths.
- Linux environments.
- Network security labs.
- Web security challenges.
- Machine-based challenges.
- Cybersecurity training rooms.

### AttackBox

An AttackBox is a browser-accessible Linux environment provided by TryHackMe.

It contains tools used for cybersecurity learning and authorized lab exercises.

### VPN Connection

TryHackMe can provide a VPN configuration file for connecting your local machine to its lab network.

The VPN allows the participant's machine to communicate with authorized lab targets.

### Important IP Addresses

During a machine-based challenge, you may encounter two IP addresses:

**1. Attacker IP**

The IP address assigned to your attacking machine within the lab network.

**2. Target IP**

The IP address assigned to the challenge machine.

These addresses allow the participant to identify their own lab environment and the target system.

## 9.3 Hack The Box (HTB)

<https://www.hackthebox.com/>

Hack The Box is a cybersecurity training platform offering practical penetration-testing challenges.

### Main Sections

**Machines**
- Target systems for penetration-testing practice.

**Challenges**
- Independent cybersecurity problems.

**Sherlocks**
- Investigation-based challenges, often involving digital forensics and incident response.

**Academy**
- Structured cybersecurity learning modules.

### Starting Point

<https://app.hackthebox.com/starting-point>

Starting Point provides beginner-friendly machines and guided learning.

The lecture lists the following examples:

**Tier 0**
- Meow.
- Fawn.
- Dancing.
- Redeemer.

**Tier 1**
- Appointment.
- Sequel.
- Crocodile.
- Responder.

## 9.4 CyberTalents

<https://cybertalents.com/>

CyberTalents provides cybersecurity challenges, competitions, and training opportunities.

## 9.5 Root Me

<https://www.root-me.org/>

Root Me provides practical cybersecurity challenges across multiple categories.

## 9.6 VulnHub

<https://www.vulnhub.com/>

VulnHub provides vulnerable virtual machines for authorized penetration-testing practice.

---

# 10. Playing Jeopardy CTF

The lecture recommends a systematic method for approaching Jeopardy challenges.

## Step 1: Read the Title

The challenge title may contain clues about the expected solution.

## Step 2: Read the Description

Understand:
- What the challenge asks.
- What information is provided.
- What the objective is.
- Whether any hints are included.

## Step 3: Examine File Names

If files are provided, inspect their names and formats.

Examples:
- `.txt`
- `.zip`
- `.pcap`
- `.png`
- `.jpg`
- `.exe`
- `.elf`
- `.apk`

The file extension can provide an initial clue about the challenge category.

## Step 4: Identify Suspicious Information

Look for unusual:
- Strings.
- Hashes.
- Encoded messages.
- Network packets.
- Log entries.
- HTTP requests.
- File metadata.
- Source-code sections.

## Step 5: Research Unknown Terms

If a challenge contains an unfamiliar technical term, research it to understand the underlying concept.

## Step 6: Apply the Relevant Knowledge

Choose the appropriate tool and technique based on the evidence.

Chatbots and AI assistants can also help explain technical concepts, interpret errors, and provide hints. However, verify important findings instead of blindly trusting generated answers.

---

# 11. Playing Machine-Based CTF

Machine-based CTF challenges involve investigating a target machine in an authorized lab.

The general process follows penetration-testing methodology.

## Step 1: Information Gathering

Collect basic information about the target environment.

Objectives:
- Identify available hosts.
- Understand the target.
- Collect relevant network information.
- Identify possible entry points.

## Step 2: Scanning and Enumeration

Scanning helps identify active hosts, ports, and services.

Common tool:

**Nmap**

Nmap is used for network discovery and security auditing.

Enumeration provides additional information about discovered services and applications.

## Step 3: Vulnerability Identification and Exploitation

Once weaknesses are identified, participants investigate whether they can be demonstrated safely within the authorized lab.

Common tools mentioned in the lecture:

| Tool | Purpose |
|---|---|
| Gobuster | Directory and resource discovery |
| DirBuster | Web directory discovery |
| FFUF | Web fuzzing |
| Feroxbuster | Content discovery |
| Nikto | Web server security scanning |
| Netcat | Network communication and troubleshooting |
| Metasploit | Penetration-testing framework |
| Burp Suite | Web application security testing |

## Step 4: Privilege Escalation

Privilege escalation involves obtaining higher permissions than the user initially has.

Examples:
- Moving from a standard user account to administrator privileges.
- Moving from a low-privileged account to root on Linux.

### Linux Privilege Levels

- Standard user.
- Root user.

### Windows Privilege Levels

- Standard user.
- Administrator.
- SYSTEM.

Privilege escalation is an important topic in machine-based CTF challenges.

## Step 5: Flag Discovery

After solving the relevant challenge, participants locate the required flag and submit it.

**Important:** Always follow the scope and rules of the CTF environment. Do not use challenge techniques against systems without authorization.

---

# 12. CTF Write-Ups

## What is a Write-Up?

A **CTF write-up** is a document that describes how a challenge was solved.

It records the investigation process, techniques, tools, findings, and final result.

### Why Are Write-Ups Important?

- Help you remember the solution.
- Improve technical understanding.
- Document your learning.
- Help other participants learn.
- Build a cybersecurity portfolio.
- Demonstrate practical skills.

## Recommended Write-Up Structure

### 1. Challenge Information

Include:
- Challenge name.
- Platform.
- Category.
- Difficulty.
- Date completed.

### 2. Challenge Description

Briefly explain what the challenge requires.

### 3. Tools Used

List the tools and technologies used.

### 4. Methodology

Explain the investigation process in chronological order.

### 5. Findings

Describe important discoveries and vulnerabilities.

### 6. Flag

Include the flag if the platform permits public disclosure.

### 7. Lessons Learned

Explain:
- What you learned.
- What was difficult.
- What could be improved.
- What knowledge was required.

### 8. Screenshots

Add screenshots that demonstrate important steps.

## Tools for Writing Write-Ups

### Obsidian

<https://obsidian.md/>

Obsidian is a note-taking application that supports Markdown.

Features:
- Organizing notes.
- Linking notes.
- Creating knowledge bases.
- Adding screenshots.
- Exporting notes through supported plugins and workflows.

### Flameshot

<https://flameshot.org/>

A screenshot tool useful for documenting technical work.

### Shutter

A screenshot utility for Linux.

### Markdown

Markdown is a lightweight markup language useful for writing technical documentation.

Example:

```markdown
# CTF Write-Up

## Challenge
Name: Example Challenge

## Category
Web

## Tools Used
- Burp Suite
- Browser
- Linux Terminal

## Methodology
Explain the investigation.

## Findings
Document the vulnerability.

## Flag
flag{example}
```

---

# 13. Building a Cybersecurity Professional Profile

The lecture also emphasizes the importance of sharing achievements and building a professional online presence.

Cybersecurity professionals can use online platforms to demonstrate their knowledge, experience, and practical skills.

## Recommended Platforms

### LinkedIn

<https://www.linkedin.com/>

Useful for:
- Professional networking.
- Sharing achievements.
- Publishing technical articles.
- Finding cybersecurity opportunities.

### GitHub

<https://github.com/>

Useful for:
- Publishing CTF write-ups.
- Sharing scripts.
- Maintaining technical notes.
- Documenting cybersecurity projects.
- Building a public portfolio.

### X (Twitter)

<https://x.com/>

Useful for:
- Following cybersecurity researchers.
- Learning about security news.
- Sharing technical discoveries.
- Connecting with the cybersecurity community.

### Personal Portfolio

A personal website can contain:
- Biography.
- Technical skills.
- Certifications.
- CTF achievements.
- Projects.
- Write-ups.
- Contact information.

**Professional tip:** Never publish confidential information, private credentials, or restricted challenge solutions. Respect competition disclosure rules.

---

# 14. Recommended CTF Learning Roadmap

The following roadmap organizes the lecture topics into a practical learning sequence.

## Beginner Level

Learn the fundamentals:
- Linux commands.
- Networking basics.
- Basic programming.
- HTTP and HTTPS.
- Encoding and hashing.
- Basic cryptography.
- File analysis.

Start with:
- PicoCTF.
- TryHackMe beginner rooms.
- Hack The Box Starting Point.

## Intermediate Level

Develop practical skills:
- Web exploitation.
- Network scanning.
- Digital forensics.
- Cryptography challenges.
- OSINT.
- Linux and Windows enumeration.
- Basic reverse engineering.

Practice with:
- TryHackMe.
- Hack The Box.
- Root Me.
- CyberTalents.

## Advanced Level

Focus on specialized fields:
- Binary exploitation.
- Advanced reverse engineering.
- Malware analysis.
- Advanced cryptography.
- Web3 security.
- Advanced privilege escalation.
- Attack-Defense competitions.

Develop a deeper understanding of:
- C and C++.
- Assembly.
- Computer architecture.
- Operating systems.
- Memory management.
- Exploit mitigation.

---

# 15. Important Terms and Definitions

| Term | Meaning |
|---|---|
| CTF | Capture The Flag |
| Flag | A string or code submitted to prove a challenge was solved |
| Attack-Defense | Competition involving attacking opponents and defending systems |
| Jeopardy CTF | Competition based on solving independent challenges |
| King of the Hill | Competition involving gaining and maintaining control of a system |
| Web Exploitation | Finding and exploiting web application vulnerabilities |
| Forensics | Investigating digital evidence |
| Cryptography | Techniques for protecting information |
| Reverse Engineering | Analyzing software to understand its internal structure |
| Binary Exploitation | Identifying and exploiting compiled-program vulnerabilities |
| OSINT | Open-Source Intelligence |
| Secure Coding | Writing software with security in mind |
| Web3 | Decentralized applications and blockchain technologies |
| Boot2Root | Machine-based security challenge |
| Pwn | Security challenges involving exploiting program or system weaknesses |
| Static Analysis | Examining a program without executing it |
| Dynamic Analysis | Examining a program during execution |
| Disassembly | Translating machine code into assembly instructions |
| Decompilation | Translating compiled code into a higher-level representation |
| Privilege Escalation | Obtaining higher system permissions |
| Write-Up | Documentation explaining a challenge solution |
| First Blood | First successful solve of a challenge |
| AttackBox | Browser-based Linux environment for security practice |
| VPN | Virtual Private Network |
| Target IP | IP address of the lab machine |
| Attacker IP | IP address assigned to the participant's lab environment |

---

# 16. Quick Summary

- **CTF:** A cybersecurity competition where participants solve challenges to find flags.
- **Flag:** A specific string or code proving a challenge has been solved.
- **Attack-Defense:** Teams attack other systems while defending their own.
- **Jeopardy:** Participants solve independent challenges in different categories.
- **King of the Hill:** Participants gain and maintain control of a target system.
- **Web:** Focuses on web application vulnerabilities.
- **Forensics:** Investigates digital evidence.
- **Cryptography:** Focuses on encryption and decryption.
- **Reverse Engineering:** Examines compiled software to understand its behavior.
- **Binary Exploitation:** Identifies and exploits weaknesses in compiled programs.
- **OSINT:** Collects information from publicly available sources.
- **Secure Code:** Identifies vulnerabilities in source code.
- **Web3:** Focuses on blockchain and smart contract security.
- **Boot2Root:** A machine-based penetration-testing challenge.
- **Static Points:** Fixed challenge scores.
- **Dynamic Points:** Scores that can change during competition.
- **First Blood:** First successful challenge submission.
- **Write-Up:** Documentation of the challenge-solving process.
- **PicoCTF:** Beginner-friendly cybersecurity challenge platform.
- **TryHackMe:** Guided cybersecurity training platform.
- **Hack The Box:** Practical penetration-testing and cybersecurity platform.
- **AttackBox:** Browser-based Linux environment.
- **Privilege Escalation:** Obtaining higher permissions on a system.
- **Ghidra:** Reverse engineering framework.
- **IDA:** Disassembler and analysis tool.
- **Nmap:** Network discovery and scanning tool.
- **Burp Suite:** Web application security testing platform.
- **Obsidian:** Markdown-based note-taking application.

---

# 17. Learning Resources

| Resource | Website |
|---|---|
| PicoCTF | https://picoctf.org/ |
| TryHackMe | https://tryhackme.com/ |
| Hack The Box | https://www.hackthebox.com/ |
| HTB Starting Point | https://app.hackthebox.com/starting-point |
| CyberTalents | https://cybertalents.com/ |
| Root Me | https://www.root-me.org/ |
| VulnHub | https://www.vulnhub.com/ |
| Ghidra | https://ghidra-sre.org/ |
| Obsidian | https://obsidian.md/ |
| Flameshot | https://flameshot.org/ |

---

@innovatorsemir