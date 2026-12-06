# Day 7 – System Hacking

## 1. Introduction to System Hacking

### 1.1 What Is System Hacking?

System hacking is the process of identifying and exploiting weaknesses in computer systems, operating systems, applications, or services to gain access or control.

In cybersecurity, system hacking is studied to understand how attackers compromise systems and how security professionals can identify and prevent those weaknesses.

To understand system security, it is important to know:

- How operating systems work.
- How network protocols communicate.
- How applications and services operate.
- How authentication and authorization work.
- How vulnerabilities are discovered and addressed.
- How network, web, and endpoint security are connected.

**Example:** To assess the security of an FTP server, a penetration tester needs to understand FTP, its authentication mechanisms, its configuration, and its possible vulnerabilities.

System security combines several areas:

- Network security
- Operating-system security
- Web application security
- OSINT
- Vulnerability research
- Social engineering awareness

### 1.2 System Reconnaissance

System reconnaissance is the process of collecting information about a target environment before conducting a security assessment.

Information collected during reconnaissance can be grouped into three categories.

| Category | Information collected | Example tools or methods |
|---|---|---|
| Network information | IP addresses, physical and logical network details, topology | Nmap |
| System information | Running services, open ports, operating systems | Nmap |
| User information | Usernames, hostnames, publicly exposed information | OSINT and authorized information gathering |

Reconnaissance helps security professionals understand the environment and identify areas that require further investigation.

### 1.3 Exploitation Phase

The exploitation phase involves testing whether an identified vulnerability can be used to affect a system.

Depending on the vulnerability, its impact may include:

- Unauthorized access.
- Unauthorized command execution.
- Access to sensitive information.
- Privilege escalation.
- Service disruption.

The purpose of an authorized penetration test is to demonstrate and document security weaknesses within an agreed scope.

---

## 2. Exploitation Techniques

There are two broad approaches to vulnerability exploitation research.

### 2.1 Finding New Vulnerabilities

A previously unknown vulnerability may be called a **zero-day vulnerability**.

A zero-day vulnerability is a security weakness that is not yet known to the vendor or for which no effective fix is available at the time it is discovered.

Security researchers may discover new vulnerabilities while:

- Testing software.
- Reviewing source code.
- Analyzing system behavior.
- Performing security research.
- Testing applications in controlled environments.

Responsible vulnerability disclosure involves reporting the issue to the affected vendor or appropriate coordinating organization so that it can be investigated and fixed.

A newly discovered vulnerability may later receive a CVE identifier if it meets the relevant requirements.

### 2.2 Exploiting Existing Vulnerabilities

Existing vulnerabilities are weaknesses that have already been discovered and documented.

They may remain present in systems because administrators:

- Do not install security updates.
- Continue using outdated software.
- Use insecure configurations.
- Fail to remove unnecessary services.
- Do not apply vendor security recommendations.

Security professionals research known vulnerabilities to determine whether their systems are affected.

Examples of research areas include:

- Windows security vulnerabilities.
- Linux kernel vulnerabilities.
- Android security vulnerabilities.
- Web application vulnerabilities such as SQL injection and cross-site scripting.

**Important:** A vulnerability affecting one software version does not automatically affect every version or installation. Always verify the exact product, version, configuration, and security update status.

### 2.3 Common Exploitation Categories

The lecture introduces four broad categories.

**1. Protocol exploitation**

Investigating weaknesses in network protocols, exposed ports, and misconfigured services.

Example: An FTP service configured with insecure anonymous access.

**2. Web security exploitation**

Investigating weaknesses in web applications and their input-handling mechanisms.

Examples:

- Command injection.
- Insecure file uploads.
- SQL injection.
- Cross-site scripting.

**3. System exploitation**

Investigating weaknesses in operating systems, authentication, permissions, and installed software.

Examples:

- Weak passwords.
- Outdated software.
- Misconfigured permissions.
- Known software vulnerabilities.

**4. Social engineering**

Manipulating people into performing actions that compromise security.

Examples include phishing messages and deceptive attachments.

---

## 3. Common Vulnerabilities and Exposures (CVE)

### 3.1 What Is CVE?

CVE stands for **Common Vulnerabilities and Exposures**.

It is a publicly accessible system for identifying and referencing known cybersecurity vulnerabilities.

CVE records provide standardized identifiers that allow security professionals, vendors, researchers, and organizations to discuss the same vulnerability.

A CVE identifier follows this format:

`CVE-YEAR-ID`

Example:

`CVE-2019-22321`

The identifier contains:

- `CVE`: Indicates the vulnerability identification system.
- `YEAR`: The year associated with the identifier.
- `ID`: The unique numerical identifier.

### 3.2 Why Is CVE Important?

CVE helps security professionals:

- Identify known vulnerabilities.
- Search for vulnerability information.
- Communicate security issues consistently.
- Connect vulnerability records with affected products.
- Research available patches and mitigations.
- Support vulnerability management.

**Important distinction:** CVE identifies a vulnerability; it does not itself determine how dangerous that vulnerability is.

### 3.3 CVE and CVSS

CVSS stands for **Common Vulnerability Scoring System**.

It is used to communicate the severity of security vulnerabilities through a standardized scoring method.

| Concept | Purpose |
|---|---|
| CVE | Identifies a known vulnerability |
| CVSS | Measures and communicates vulnerability severity |
| SCAP | A collection of standards supporting automated security configuration and vulnerability management |

CVSS considers factors such as:

- Attack Vector
- Attack Complexity
- Privileges Required
- User Interaction
- Scope
- Confidentiality Impact
- Integrity Impact
- Availability Impact

A higher CVSS score generally indicates a more severe vulnerability, but organizations should also consider business context and actual exposure when prioritizing remediation.

Reference: https://www.first.org/cvss/calculator/3-0

---

## 4. MITRE and Vulnerability Research Resources

### 4.1 MITRE

MITRE is a not-for-profit organization that operates federally funded research and development centers in the United States.

It contributes to cybersecurity research and provides several important security resources.

Major contributions include:

- Common Vulnerabilities and Exposures (CVE).
- MITRE ATT&CK Framework.
- Cybersecurity research and knowledge resources.

### 4.2 MITRE ATT&CK Framework

ATT&CK stands for **Adversarial Tactics, Techniques, and Common Knowledge**.

It is a knowledge base that documents techniques used by adversaries during cyberattacks.

It organizes adversary behavior into tactics and techniques, including:

- Initial Access
- Execution
- Persistence
- Privilege Escalation
- Defense Evasion
- Credential Access
- Discovery
- Lateral Movement
- Collection
- Command and Control
- Exfiltration
- Impact

Security professionals use ATT&CK to:

- Understand attacker behavior.
- Develop detection strategies.
- Evaluate security controls.
- Perform threat hunting.
- Improve incident response.

Reference: https://attack.mitre.org/

### 4.3 Exploit Database

The Exploit Database is maintained by OffSec.

It is an archive of publicly documented exploits and related vulnerability information.

It is useful for vulnerability research and understanding how known software weaknesses have been studied.

Reference: https://www.exploit-db.com/

### 4.4 MITRE CVE Search

MITRE's CVE resources allow researchers to look up vulnerability identifiers and associated information.

Reference: https://cve.mitre.org/

### 4.5 SearchSploit

SearchSploit is a command-line search utility associated with the Exploit Database.

It allows researchers to search a local copy of exploit information.

It is useful for identifying whether publicly documented research exists for a particular product or vulnerability.

### 4.6 Search Engines

Search engines can also help locate vulnerability information.

Useful research queries include:

- `SoftwareName CVE`
- `SoftwareName Version security vulnerability`
- `SoftwareName security advisory`

When researching a vulnerability, verify information against reliable sources such as vendor advisories, CVE records, and security research publications.

---

## 5. Vulnerability Assessment

### 5.1 What Is Vulnerability Assessment?

Vulnerability assessment is a systematic process of identifying, analyzing, and prioritizing security weaknesses in systems, networks, applications, and devices.

Its purpose is to help organizations understand their security risks before those weaknesses are exploited.

A vulnerability assessment generally involves:

1. Defining the assessment scope.
2. Identifying systems and assets.
3. Scanning for known vulnerabilities.
4. Reviewing scan results.
5. Validating findings.
6. Prioritizing risks.
7. Recommending remediation.
8. Preparing a report.

### 5.2 Vulnerability Assessment vs. Penetration Testing

| Vulnerability Assessment | Penetration Testing |
|---|---|
| Identifies possible weaknesses | Tests security weaknesses within an agreed scope |
| Usually uses scanners and checklists | Uses controlled testing techniques |
| Focuses on identifying and prioritizing risks | Focuses on demonstrating security impact |
| Produces vulnerability findings and recommendations | Produces evidence of validated security weaknesses |

Both activities are important parts of a security program.

### 5.3 Common Vulnerability Assessment Tools

**Nessus**

Nessus is a vulnerability scanner developed by Tenable.

It can identify:

- Known software vulnerabilities.
- Misconfigurations.
- Missing security updates.
- Compliance-related issues.

It provides reports and remediation recommendations.

Reference: https://www.tenable.com/products/nessus

**Acunetix**

Acunetix is a web application security scanner.

It focuses on identifying security weaknesses in:

- Websites.
- Web applications.
- APIs.

**OpenVAS**

OpenVAS stands for Open Vulnerability Assessment System.

It is an open-source vulnerability scanning solution associated with the Greenbone Vulnerability Management (GVM) framework.

It helps identify known vulnerabilities and security configuration problems.

**Nuclei**

Nuclei is a vulnerability scanner developed by ProjectDiscovery.

It uses YAML-based templates to describe detection checks.

Important characteristics:

- Template-based scanning.
- Customizable detection checks.
- Support for different vulnerability categories.
- Useful for automated security assessments.

Reference: https://github.com/projectdiscovery/nuclei

Example installation commands from the lecture:

```bash
sudo apt install golang
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```

Example syntax shown in the lecture:

```bash
nuclei -u https://example.com
```

Only scan systems for which you have explicit authorization. Scanner findings can include false positives, so results must be reviewed and validated before reporting.

### 5.4 False Positives

A false positive occurs when a security tool reports a possible vulnerability that is not actually present.

For example, a scanner might identify a vulnerable software version based on an exposed version banner even though the system has already received a security patch.

Therefore, security professionals should:

- Verify the affected software version.
- Check vendor advisories.
- Review configuration details.
- Confirm whether the reported weakness is applicable.
- Document uncertainty when a finding cannot be validated.

---

## 6. Remote Shell Access

### 6.1 What Is a Shell?

A shell is an interface that allows a user to interact with an operating system by entering commands.

Examples include:

- Bash on Linux.
- Zsh on Linux and macOS.
- PowerShell on Windows.
- Command Prompt on Windows.

A remote shell provides command-line access to a system over a network.

Remote shell access can be legitimate, such as system administration through SSH, or malicious when obtained without authorization.

### 6.2 Bind Shell

A bind shell is a remote-access arrangement in which a service listens on the target system and waits for an incoming connection.

Conceptually:

1. A listening service exists on the remote system.
2. A remote client connects to that service.
3. If access is permitted, a command-line session may be established.

Security concerns include:

- Unexpected listening services.
- Exposed network ports.
- Weak authentication.
- Inadequate firewall rules.

### 6.3 Reverse Shell

A reverse shell is a remote-access arrangement in which the target system initiates an outgoing connection to another system.

Conceptually:

1. A system initiates an outbound network connection.
2. A remote endpoint receives the connection.
3. A command session may be established if the connection is configured to provide one.

Reverse shells are a security concern because outbound connections may be less restricted than incoming connections.

They can also appear in authorized penetration tests and controlled security labs.

### 6.4 Bind Shell vs. Reverse Shell

| Feature | Bind Shell | Reverse Shell |
|---|---|---|
| Connection direction | Remote client connects to the target | Target initiates a connection outward |
| Listening service | Runs on the target | Runs on the receiving system |
| Main network concern | Exposed incoming port | Unexpected outgoing connection |
| Defensive focus | Restrict and monitor listening services | Monitor unusual outbound connections |

### 6.5 Netcat (nc)

Netcat is a command-line networking utility that can read and write data over TCP or UDP connections.

It is commonly used for:

- Testing network connectivity.
- Checking whether a port is reachable.
- Transferring data in controlled environments.
- Troubleshooting network services.
- Testing TCP and UDP communication.

The lecture introduces these options:

| Option | Meaning |
|---|---|
| `-l` | Listen mode |
| `-v` | Verbose output |
| `-p` | Specify a port |
| `-n` | Do not perform DNS resolution |

Netcat is a dual-use tool. It can support legitimate troubleshooting, but it can also be misused to create unauthorized remote-access channels. Use it only in systems and environments you control or are authorized to test.

### 6.6 Payloads

A payload is the part of an exploit or security test that performs a particular action after a vulnerability is triggered.

Depending on its purpose, a payload may:

- Execute a command.
- Display a test message.
- Open a controlled communication channel.
- Collect diagnostic information.
- Transfer data.
- Modify system behavior.

A payload is not the same as a vulnerability or exploit.

**Simple analogy:**

Imagine a door with a weak lock:

- Vulnerability: The weakness in the lock.
- Exploit: The method used to take advantage of that weakness.
- Payload: The action performed after access is obtained.

Payloads can be used for legitimate security testing, but malicious payloads can damage systems or expose sensitive information.

---

## 7. Metasploit Framework

### 7.1 What Is Metasploit?

Metasploit is a widely used penetration-testing framework.

It helps security professionals research and test known vulnerabilities in authorized environments.

The framework is primarily written in Ruby and contains modules for different security-testing activities.

### 7.2 Main Metasploit Components

**1. Exploits**

Modules designed to test or take advantage of specific vulnerabilities.

**2. Payloads**

Components that define the action performed during a controlled exploitation test.

**3. Auxiliary Modules**

Modules used for supporting tasks such as scanning, service identification, and information gathering.

**4. Encoders**

Components that transform payload representations. Encoding should not be confused with encryption or guaranteed antivirus evasion.

**5. Listeners and Handlers**

Components that manage communication sessions in authorized testing environments.

**6. Post-Exploitation Modules**

Modules used to assess the security impact after access has been established in a controlled test.

### 7.3 Important Metasploit Utilities

| Utility | Purpose |
|---|---|
| `msfconsole` | Main interactive Metasploit interface |
| `msfvenom` | Payload-generation utility |
| `msfdb` | Metasploit database management utility |

The lecture identifies these module locations:

```text
/usr/share/metasploit-framework/modules/payloads
```

```text
/usr/share/metasploit-framework/modules/exploits/
```

### 7.4 Metasploit Exploit Naming

Metasploit organizes modules into categories and platform-specific directories.

An example module path from the lecture is:

```text
exploit/windows/smb/ms17_010_eternalblue
```

The lecture associates EternalBlue with CVE-2017-0144.

Another example category is:

```text
exploit/linux/ftp/anonymous
```

Module names help identify the general platform, service, and vulnerability area.

### 7.5 Payload Structure

The lecture explains payload naming using three main ideas:

- Operating system.
- Shell type.
- Connection type.

Examples shown in the source include:

```text
windows/meterpreter/reverse_tcp
linux/x86/meterpreter/reverse_tcp
osx/x86/shell_reverse_tcp
android/meterpreter/reverse_tcp
freebsd/x86/shell_reverse_tcp
```

These names indicate the platform and the type of session or communication behavior.

### 7.6 Meterpreter and Shell

**Meterpreter**

Meterpreter is an advanced Metasploit payload environment that supports additional post-exploitation functionality.

**Shell**

A basic shell provides command execution through the operating system's command interpreter.

Examples of operating-system shells include:

- `/bin/sh`
- `/bin/bash`
- `cmd.exe`
- PowerShell

### 7.7 Connection Types

**Reverse TCP**

The system being tested initiates a TCP connection toward the configured receiving endpoint.

**Bind TCP**

A service listens on a port, and the remote client connects to it.

**Reverse HTTPS**

The system initiates an outbound connection using HTTPS-based communication.

**Bind HTTPS**

The service waits for incoming HTTPS-based connections.

These connection types have different network and firewall implications.

### 7.8 Staged vs. Non-Staged Payloads

The lecture introduces two payload delivery models.

**Staged payload**

A staged payload is delivered in multiple parts.

- An initial component is delivered first.
- That component obtains or starts the remaining functionality.
- The complete session is established through multiple stages.

**Non-staged payload**

A non-staged payload contains the required functionality in one complete package.

- It is delivered as one component.
- It does not depend on a separate stage to retrieve the main payload.

| Feature | Staged | Non-Staged |
|---|---|---|
| Delivery | Multiple stages | One complete package |
| Initial component | Smaller initial component | Complete payload |
| Additional communication | Usually required to obtain the next stage | Not required for a separate payload stage |
| Main consideration | Staged delivery process | Complete payload size and delivery |

The lecture uses the difference between `/` and `_` in example payload names to illustrate staged and non-staged naming conventions.

### 7.9 Important Metasploit Security Considerations

The lecture notes that older payload-generation and encoding techniques may be detected by modern endpoint security products.

Important lessons:

- Encoding does not guarantee protection from antivirus detection.
- A payload that works in one environment may fail in another.
- Security products change over time.
- A successful test in a lab does not prove that a system is generally vulnerable.
- Payload testing must be authorized and isolated.

---

## 8. Payload Delivery and Antivirus Evasion

The lecture introduces tools and methods associated with payload generation and remote access, including Villain, Veil, Shellter, Unicorn, MSFPC, Venom, Phantom-Evasion, and Empire.

These tools are associated with different areas of security research, such as payload generation, command-and-control testing, and security-control evaluation.

### 8.1 Villain

Villain is a framework discussed in the lecture for managing remote sessions and payload-related testing.

The lecture highlights features such as:

- Payload generation.
- Session management.
- Listener management.
- Session sharing.

### 8.2 Other Frameworks Mentioned

| Tool | Lecture context |
|---|---|
| Veil | Payload-related security research |
| Shellter | Executable and security-control research |
| Unicorn | PowerShell-related security research |
| MSFPC | Metasploit payload creation |
| Venom | Payload-related framework |
| Phantom-Evasion | Payload and security-evasion research |
| Empire | Post-exploitation and command-and-control framework |

### 8.3 Antivirus and Endpoint Detection

Modern endpoint security products use multiple techniques to detect suspicious activity.

These may include:

- Signature-based detection.
- Behavioral monitoring.
- Heuristic analysis.
- Reputation-based detection.
- Application control.
- Endpoint Detection and Response (EDR).

A security assessment should evaluate whether endpoint controls detect suspicious behavior and whether alerts are generated correctly.

**Defensive lesson:** Do not assume that a program is safe simply because one antivirus product does not detect it.

---

## 9. Port Forwarding and WAN Access

### 9.1 What Is Port Forwarding?

Port forwarding is a networking technique that directs incoming traffic arriving at a particular router port to a designated device and port inside a private network.

It is commonly used to make services hosted inside a private network accessible from outside that network.

Examples include:

- Hosting a web server.
- Providing access to a development service.
- Allowing remote access to an authorized application.

### 9.2 LAN vs. WAN

**LAN – Local Area Network**

A LAN connects devices within a limited local environment, such as a home, office, or laboratory.

**WAN – Wide Area Network**

A WAN connects networks across larger geographical areas.

| LAN | WAN |
|---|---|
| Local network | Wider geographical network |
| Usually privately managed | May involve multiple network providers |
| Commonly used for internal services | Used to connect distant networks and systems |

### 9.3 Security Risks of Port Forwarding

Port forwarding can expose internal services to external networks.

Potential risks include:

- Unauthorized access.
- Password attacks.
- Exploitation of vulnerable services.
- Exposure of administrative interfaces.
- Unintended access to internal devices.

Before exposing a service, verify that it is necessary and properly secured.

### 9.4 Ngrok

Ngrok is a tunneling service that can expose local services through externally accessible endpoints.

The lecture identifies two modes:

**HTTP mode**

Used to expose a local HTTP service.

**TCP mode**

Used to expose a local TCP service.

Reference: https://ngrok.com/

Ngrok can be useful for legitimate development and testing, but publicly exposing an internal service can create security risks.

### 9.5 Other Tunneling Tools Mentioned

**Serveo**

A service discussed in the lecture for forwarding connections through SSH-based tunneling.

**LocalTunnel**

A tool that exposes a local HTTP service through a public URL.

The lecture provides this installation example:

```bash
sudo apt install npm
sudo npm install -g localtunnel
```

Example syntax:

```bash
npx localtunnel --port 8000
```

Use tunneling tools only to expose services you own or are authorized to make publicly accessible.

---

## 10. File Transfer

### 10.1 What Is File Transfer?

File transfer is the process of moving files from one computer to another over a network.

In system administration and security testing, file transfer may be used to:

- Share diagnostic files.
- Transfer software updates.
- Move logs.
- Exchange test data.
- Download authorized resources.

In malicious activity, file transfer can also be used to deliver harmful files or steal information.

### 10.2 Python HTTP Server

Python includes a simple HTTP server module that can serve files from a directory.

The lecture gives this example:

```bash
python3 -m http.server 9090
```

This starts a basic HTTP server using port `9090` in the current directory.

**Security note:** This server is intended for simple development and testing. It should not be treated as a secure production file-sharing service. Be careful about the directory from which it is started.

### 10.3 File Transfer Utilities

The lecture mentions the following tools:

| Tool | Platform | Purpose |
|---|---|---|
| Invoke-WebRequest | Windows PowerShell | Makes web requests and retrieves web content |
| CertUtil | Windows | Certificate and file-related administrative utility |
| cURL | Linux, Windows, macOS | Transfers data using supported network protocols |
| Wget | Linux and other platforms | Retrieves files from network locations |

Example of retrieving an authorized public file with cURL:

```bash
curl https://example.com/sample.txt --output sample.txt
```

Example using Wget:

```bash
wget https://example.com/sample.txt
```

Only transfer files from trusted sources and verify downloaded files before executing them.

---

## 11. Default Passwords

### 11.1 What Are Default Passwords?

Default passwords are credentials supplied by a manufacturer or software developer when a device or application is first installed.

They are often intended to be changed during initial configuration.

If administrators leave default credentials unchanged, unauthorized users may be able to access the system.

### 11.2 Why Are Default Passwords Dangerous?

Default passwords may be:

- Publicly documented.
- Shared across multiple devices.
- Easy to guess.
- Unchanged after installation.
- Forgotten during system deployment.

### 11.3 Prevention

Organizations should:

- Change default passwords during installation.
- Use unique passwords for each system.
- Enable multi-factor authentication.
- Disable unused accounts.
- Apply access-control policies.
- Audit device and application configurations.

---

## 12. Leaked Credentials

### 12.1 What Are Leaked Credentials?

Leaked credentials are usernames, email addresses, passwords, or other authentication information exposed through data breaches or accidental disclosure.

They may be exposed through:

- Data breaches.
- Phishing.
- Malware.
- Insecure storage.
- Public repositories.
- Misconfigured databases.

### 12.2 Resources Mentioned in the Lecture

**Have I Been Pwned**

A service that helps users check whether their email addresses or other supported information appear in known data breaches.

Reference: https://haveibeenpwned.com/

**DeHashed**

A service associated with searching exposed data and breach-related information.

Reference: https://dehashed.com/

**LeakBase**

A site mentioned in the lecture in the context of leaked data.

Treat exposed credential databases as highly sensitive and do not download, distribute, or use stolen credentials.

### 12.3 Credential Security

Recommended practices include:

- Use unique passwords.
- Use a password manager.
- Enable multi-factor authentication.
- Change passwords exposed in a breach.
- Avoid password reuse.
- Monitor important accounts for suspicious activity.

A security professional must never use leaked credentials to access accounts without explicit authorization.

---

## 13. Advanced Persistent Threats (APTs)

### 13.1 What Is an APT?

APT stands for **Advanced Persistent Threat**.

An APT is a sophisticated, targeted cyber threat in which an attacker or group attempts to gain and maintain unauthorized access to a system or network over an extended period.

APTs are often associated with well-resourced groups and carefully planned operations.

### 13.2 Understanding the Three Words

**Advanced**

The attackers may use sophisticated techniques, customized tools, and previously unknown vulnerabilities.

**Persistent**

The attackers attempt to maintain access over an extended period while avoiding detection.

**Threat**

The activity is carried out by a capable adversary with objectives that may involve financial gain, espionage, or disruption.

### 13.3 Common APT Objectives

- Stealing sensitive information.
- Obtaining intellectual property.
- Gathering intelligence.
- Stealing financial information.
- Disrupting critical infrastructure.
- Sabotaging organizational operations.

### 13.4 Techniques Associated with APTs

The lecture identifies:

**1. Social Engineering**

Manipulating users into revealing information or performing unsafe actions.

**2. Zero-Day Vulnerabilities**

Taking advantage of previously unknown security weaknesses.

**3. Living off the Land (LotL)**

Using legitimate tools already available in an environment for malicious purposes.

**4. Custom Malware**

Using specially developed malicious software.

**5. Data Exfiltration**

Transferring sensitive information out of an affected environment without authorization.

### 13.5 APT Mitigation

Organizations can reduce APT risks through:

- Proactive security monitoring.
- Incident response planning.
- Zero Trust Architecture.
- Endpoint security.
- Threat hunting.
- Regular patching.
- Network segmentation.
- Strong identity and access management.
- Security awareness training.

### 13.6 Examples Mentioned in the Lecture

**SolarWinds Supply Chain Attack**

The lecture associates this incident with APT29 and highlights how a compromised software supply chain can affect multiple organizations.

Security lesson: Organizations should assess the security of third-party software and suppliers.

**WannaCry Ransomware**

The lecture associates WannaCry with the Lazarus Group and discusses its use of an SMB-related vulnerability.

Security lesson: Timely security updates and network protections are essential.

**Stuxnet**

The lecture discusses Stuxnet as malware associated with attacks on industrial control environments.

Security lesson: Industrial systems require specialized security controls because cyber incidents can affect physical processes.

---

## 14. Advanced System Hacking Concepts

### 14.1 Lateral Movement

Lateral movement refers to techniques used by an attacker who has already gained an initial foothold to move between other systems in the same network or environment.

The objective may be to reach:

- Important servers.
- Sensitive databases.
- Administrative systems.
- Critical organizational resources.

Lateral movement is commonly associated with advanced attacks and APT activity.

**Example:**

An organization has several interconnected computers. If one computer is compromised, an attacker may attempt to access other systems using credentials, trust relationships, or weaknesses in network configuration.

### 14.2 Pivoting

Pivoting is a technique used during authorized penetration testing to access or assess another network through an already accessible system.

A system that provides a path to another network may act as a pivot point.

**Example:**

A penetration tester has authorized access to a laboratory computer that can communicate with a separate internal test network. The tester may use that approved access point to assess the internal network within the agreed scope.

### 14.3 Lateral Movement vs. Pivoting

| Lateral Movement | Pivoting |
|---|---|
| Moving between systems in an environment | Using an accessible system as a path to another network or system |
| Often associated with attacker progression | Often discussed in penetration-testing network access |
| Focuses on reaching additional resources | Focuses on using an intermediate access point |

### 14.4 Privilege Escalation

Privilege escalation occurs when a user or process gains permissions beyond those originally assigned.

There are two major categories.

**Vertical Privilege Escalation**

A user gains a higher level of privilege.

Example: A standard user obtains administrator or root-level permissions.

**Horizontal Privilege Escalation**

A user gains access to another account or resource with similar privilege levels.

Example: One standard user accesses another standard user's private information.

### 14.5 Why Privilege Escalation Is Dangerous

It can allow unauthorized users to:

- Access restricted files.
- Change system settings.
- Install unauthorized software.
- Modify user accounts.
- Disable security controls.
- Access sensitive information.

### 14.6 Prevention

- Apply security updates.
- Follow the principle of least privilege.
- Restrict administrator accounts.
- Review file and directory permissions.
- Monitor privileged activity.
- Use endpoint security tools.
- Audit service accounts and scheduled tasks.

---

## 15. Exploiting Network Protocols and Services

The lecture identifies several network services that may become security risks when outdated or misconfigured.

Examples include:

| Protocol or Service | General Purpose |
|---|---|
| FTP | File transfer |
| SSH | Secure remote administration |
| SMB | File and printer sharing |
| NFS | Network file sharing |
| DNS | Domain name resolution |
| SMTP | Sending email |
| IMAP | Accessing and managing email |
| POP3 | Retrieving email |
| MySQL | Relational database management |
| MSSQL | Microsoft SQL Server database service |
| SNMP | Network device monitoring and management |

### 15.1 Common Sources of Service Vulnerabilities

**Outdated software**

Older software may contain known security weaknesses that have already been fixed in later versions.

**Misconfiguration**

A service may be configured in a way that exposes unnecessary functionality or grants excessive access.

### 15.2 Service Security Assessment

When assessing a service, security professionals should understand:

- Its purpose.
- Its default port.
- Its configuration files.
- Its authentication methods.
- Its access permissions.
- Its encryption support.
- Its version and patch status.
- Its logging and monitoring capabilities.
- Its known security advisories.

---

## 16. Linux System Security

### 16.1 Introduction to Linux

Linux is an open-source operating-system kernel created by Linus Torvalds.

GNU/Linux distributions combine the Linux kernel with system utilities, libraries, and applications to provide a complete operating-system environment.

Examples include:

- Ubuntu.
- Debian.
- Kali Linux.
- Fedora.
- Linux Mint.
- Arch Linux.

Linux is widely used in:

- Servers.
- Cloud infrastructure.
- Embedded systems.
- Development environments.
- Cybersecurity laboratories.

No operating system is completely secure. Security depends on configuration, updates, access controls, and system administration.

### 16.2 Linux Security Areas Mentioned in the Lecture

**1. Shadow File**

The Linux `/etc/shadow` file stores password-hash information and password-aging data for local accounts.

It is protected because it contains sensitive authentication information.

**2. SSH Key Security**

SSH keys provide a method of authentication for remote access.

If private keys are exposed, an unauthorized person may be able to impersonate the key owner.

Security practices include:

- Protect private keys with appropriate permissions.
- Use passphrases where appropriate.
- Remove compromised keys.
- Restrict which accounts can use SSH.
- Monitor authentication logs.

**3. Remote Code Execution (RCE)**

Remote Code Execution is a vulnerability that allows an attacker to execute commands or code on a remote system.

RCE vulnerabilities can have severe consequences depending on the permissions of the affected process.

**4. Privilege Escalation**

A weakness in permissions, configuration, software, or the kernel may allow a user to obtain privileges beyond their assigned level.

**5. Kernel Vulnerabilities**

The Linux kernel manages core operating-system functions, including:

- Processes.
- Memory.
- Hardware interaction.
- Device drivers.
- System calls.
- Network operations.

Kernel vulnerabilities may affect the security and stability of the entire operating system.

### 16.3 Linux Security Best Practices

- Keep the operating system updated.
- Use strong authentication.
- Apply least privilege.
- Protect sensitive files.
- Restrict SSH access.
- Monitor system logs.
- Remove unnecessary services.
- Use a firewall.
- Review user accounts and permissions.

---

## 17. Windows System Security

Windows security is a broad topic involving operating-system administration, authentication, services, and enterprise infrastructure.

The lecture identifies several important learning areas.

### 17.1 Windows Fundamentals

Understand:

- Windows users and groups.
- File and folder permissions.
- Windows services.
- Registry fundamentals.
- Windows security settings.
- Event logs.
- Authentication mechanisms.

### 17.2 DLL Hijacking

DLL stands for **Dynamic Link Library**.

DLL files contain reusable code and functions that Windows applications can use.

DLL hijacking is a security issue that can occur when an application loads an unintended or malicious DLL because of insecure library-search behavior.

Defensive measures include:

- Secure application configuration.
- Safe DLL search practices.
- Restricting writable application directories.
- Monitoring unexpected DLL loading.
- Keeping applications updated.

### 17.3 PowerShell

PowerShell is a command-line shell and scripting language developed by Microsoft.

It is used for:

- System administration.
- Automation.
- User management.
- Service management.
- Configuration.
- Security monitoring.

Because PowerShell can perform powerful system operations, it is also monitored by security products for suspicious activity.

### 17.4 Windows Services and Users

A Windows service is a background process that performs a system or application function.

Administrators should understand how to:

- Manage services.
- Review service permissions.
- Identify unnecessary services.
- Manage user accounts.
- Apply appropriate access permissions.

### 17.5 Active Directory

Active Directory is Microsoft's directory service used in many Windows enterprise environments.

It supports centralized management of:

- Users.
- Computers.
- Groups.
- Authentication.
- Policies.
- Network resources.

Understanding Active Directory is important for both Windows administration and enterprise cybersecurity.

---

## 18. Steganography

### 18.1 What Is Steganography?

Steganography is the practice of hiding information inside another file or medium so that the presence of the information is not immediately obvious.

The hidden information may be placed inside:

- Images.
- Audio files.
- Video files.
- Documents.
- Other digital files.

The lecture mainly discusses hiding text inside images.

### 18.2 Steganography vs. Cryptography

| Steganography | Cryptography |
|---|---|
| Hides the existence of a message | Protects the meaning of a message |
| Embeds information in another medium | Transforms information into an unreadable form |
| The goal is concealment | The goal is confidentiality |

These techniques can also be combined: a message can first be encrypted and then hidden inside an image.

### 18.3 Steghide

Steghide is a tool mentioned in the lecture for embedding information into supported image and audio formats.

Its general purpose is to:

- Hide data inside supported media files.
- Extract previously embedded data.

Reference and project information should be checked before installation or use.

### 18.4 Security Considerations

Steganography can be used for legitimate purposes, but it may also be misused to conceal harmful information.

Defensive monitoring may include:

- File-type validation.
- File-integrity checking.
- Metadata inspection.
- Monitoring unusual file transfers.
- Analyzing suspicious media files.

---

## 19. Keylogging

### 19.1 What Is a Keylogger?

A keylogger is a software program or hardware device that records keyboard input.

Keyloggers may capture sensitive information such as:

- Usernames.
- Passwords.
- Messages.
- Search queries.
- Other typed information.

Keylogging is a serious privacy and security risk when performed without the user's knowledge and permission.

### 19.2 Types of Keyloggers

**Software Keylogger**

A program that records keyboard input through software mechanisms.

**Hardware Keylogger**

A physical device designed to capture keyboard input.

### 19.3 Why Keyloggers Are Dangerous

A malicious keylogger may expose:

- Email credentials.
- Banking information.
- Personal messages.
- Authentication codes.
- Confidential organizational information.

### 19.4 Keylogger Detection and Prevention

- Use reputable endpoint security software.
- Keep operating systems updated.
- Avoid installing unknown applications.
- Review startup applications.
- Monitor suspicious background processes.
- Use multi-factor authentication.
- Avoid using untrusted computers for sensitive accounts.
- Investigate unexpected system behavior.

The lecture mentions Python keylogging as a demonstration topic. A working keylogger that records another person's input is not necessary to understand the security concept, so this note does not provide code for building one.

---

## 20. Important Security Terminology

| Term | Meaning |
|---|---|
| System Hacking | Compromising or testing the security of computer systems |
| Reconnaissance | Collecting information about a target environment |
| Exploitation | Taking advantage of a security weakness |
| Zero-Day | A previously unknown or unpatched vulnerability |
| CVE | Common Vulnerabilities and Exposures |
| CVSS | Common Vulnerability Scoring System |
| MITRE ATT&CK | Knowledge base of adversary tactics and techniques |
| Vulnerability Assessment | Identifying and prioritizing security weaknesses |
| False Positive | A tool reports a weakness that is not actually present |
| Shell | Interface for interacting with an operating system |
| Bind Shell | A remote-access arrangement where the target listens for a connection |
| Reverse Shell | A remote-access arrangement where the target initiates a connection |
| Netcat | Command-line networking utility |
| Payload | Code or data that performs an action during a security test or exploit |
| Metasploit | Penetration-testing framework |
| Meterpreter | Advanced Metasploit payload environment |
| Staged Payload | Payload delivered in multiple stages |
| Non-Staged Payload | Complete payload delivered in one piece |
| Port Forwarding | Directing traffic from one network port to another destination |
| LAN | Local Area Network |
| WAN | Wide Area Network |
| APT | Advanced Persistent Threat |
| Lateral Movement | Moving between systems after initial access |
| Pivoting | Using an accessible system to reach another network or system |
| Privilege Escalation | Obtaining permissions beyond those originally assigned |
| RCE | Remote Code Execution |
| DLL | Dynamic Link Library |
| Active Directory | Microsoft's directory service for managing enterprise resources |
| Steganography | Hiding information inside another medium |
| Keylogger | Software or hardware that records keyboard input |
| Data Exfiltration | Unauthorized transfer of information out of an environment |
| EDR | Endpoint Detection and Response |
| LotL | Living off the Land |

---

## 21. Important Tools and Resources

| Tool or Resource | Main Purpose |
|---|---|
| Nmap | Network discovery and service identification |
| Nessus | Vulnerability assessment |
| Acunetix | Web application security scanning |
| OpenVAS | Vulnerability scanning |
| Nuclei | Template-based vulnerability scanning |
| CVE | Vulnerability identification records |
| CVSS Calculator | Vulnerability severity scoring |
| MITRE ATT&CK | Adversary behavior knowledge base |
| Exploit Database | Public exploit and vulnerability research archive |
| SearchSploit | Local searching of Exploit Database information |
| Netcat | Network connectivity and data-transfer testing |
| Metasploit | Penetration-testing framework |
| Ngrok | Secure tunneling and local service exposure |
| LocalTunnel | Local HTTP service tunneling |
| cURL | Network data transfer |
| Wget | File retrieval |
| Steghide | Steganography |
| Have I Been Pwned | Checking known data-breach exposure |

---

## 22. General System Security Best Practices

System security requires multiple layers of protection.

### 22.1 Authentication

- Use strong, unique passwords.
- Enable multi-factor authentication.
- Change default credentials.
- Disable unused accounts.

### 22.2 Software and Patch Management

- Keep operating systems updated.
- Install security patches.
- Remove unsupported software.
- Monitor vendor security advisories.

### 22.3 Access Control

- Follow the principle of least privilege.
- Restrict administrator access.
- Review permissions regularly.
- Secure service accounts.

### 22.4 Network Security

- Use firewalls.
- Restrict unnecessary open ports.
- Segment internal networks.
- Monitor unusual inbound and outbound connections.
- Avoid exposing internal services unnecessarily.

### 22.5 Endpoint Security

- Use reputable endpoint protection.
- Monitor suspicious processes.
- Review application behavior.
- Maintain endpoint logs.
- Investigate unexpected system changes.

### 22.6 Monitoring and Incident Response

- Collect and review system logs.
- Monitor authentication activity.
- Maintain incident response procedures.
- Back up important information.
- Test recovery procedures.
- Document security findings.

---

## 23. Quick Summary

1. **System Hacking:** Understanding and assessing weaknesses in computer systems.
2. **Reconnaissance:** Collecting network, system, and user information.
3. **Exploitation:** Testing identified vulnerabilities within an authorized scope.
4. **CVE:** Standardized identifiers for known vulnerabilities.
5. **CVSS:** A system for communicating vulnerability severity.
6. **MITRE ATT&CK:** A knowledge base of adversary tactics and techniques.
7. **Vulnerability Assessment:** Identifying, validating, and prioritizing security weaknesses.
8. **Remote Shells:** Bind and reverse connection models for remote command access.
9. **Netcat:** A command-line tool for network communication and troubleshooting.
10. **Payloads:** Components that perform actions during a security test or exploit.
11. **Metasploit:** A framework for authorized penetration testing.
12. **Staged and Non-Staged Payloads:** Two different payload delivery models.
13. **Port Forwarding:** Making a service reachable through a network forwarding rule.
14. **File Transfer:** Moving files between systems over a network.
15. **Default and Leaked Credentials:** Common sources of unauthorized access risk.
16. **APTs:** Sophisticated, targeted, persistent cyber threats.
17. **Lateral Movement and Pivoting:** Concepts involving movement between systems and networks.
18. **Privilege Escalation:** Obtaining higher or different permissions.
19. **Linux and Windows Security:** Understanding operating-system security and administration.
20. **Steganography:** Hiding information inside another medium.
21. **Keylogging:** Recording keyboard input and protecting against unauthorized monitoring.

---

@innovatorsemir