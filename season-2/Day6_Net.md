# Day 6 – Network Hacking

## 1. Introduction to Network Hacking

### What is Network Hacking?

Network hacking involves gathering information about computer networks and identifying or exploiting weaknesses in network devices, services, and communication protocols.

It is a branch of computer security concerned with networks and the penetration of targets through networking services or equipment.

### Main Areas of Network Hacking

1. **Network Information Gathering:** Collecting information about network devices, addresses, services, and connections.
2. **Network Sniffing:** Monitoring and capturing packets transmitted across a network.
3. **Network Attacks:** Exploiting weaknesses in network devices, protocols, and services.

## 2. Network Footprinting

### What is Network Footprinting?

Network footprinting is the process of collecting information about a target network to understand its structure, devices, services, and communication paths.

It helps security professionals understand how a network is organized before conducting further security assessments.

### Network Footprinting Tools

The lecture introduces the following tools:

| Tool | Main Purpose |
|---|---|
| Nmap | Network discovery and port scanning |
| Ping | Testing connectivity between devices |
| Traceroute | Identifying the route packets take |
| ARP | Resolving IP addresses to MAC addresses on a local network |
| Netstat | Displaying network connections and statistics |
| ss | Investigating sockets and network connections |

### 2.1 Ping

**Ping** is one of the most fundamental network utilities.

It tests connectivity between two network devices by sending ICMP Echo Request packets and waiting for ICMP Echo Reply packets.

It can help determine:
- Whether a host is reachable.
- How long packets take to travel to the destination and back.
- Whether packets are being lost.

#### Common Ping Options

| Option | Description |
|---|---|
| `-c` | Specifies the number of packets to send |
| `-s` | Specifies the packet data size |

Example:

```bash
ping -c 4 google.com
```

This sends four ping requests.

Example with a specified packet size:

```bash
ping -s 100 google.com
```

#### Variants of Ping

**1. fping**

A tool that can ping multiple hosts simultaneously.

**2. nping**

A network packet-generation and analysis utility that supports advanced packet testing.

**3. hping**

An advanced packet-generation tool that supports custom TCP, UDP, and ICMP packets. It can be used for authorized network testing.

### 2.2 Traceroute

Traceroute is a network diagnostic tool used to identify the path packets take from a source device to a destination.

It helps determine:
- The route taken by packets.
- The intermediate routers, known as hops.
- The time taken to reach each hop.

Traceroute commonly uses TTL-based probing to discover intermediate network devices. The exact probing protocol can vary by implementation and options.

#### Understanding Traceroute Output

A traceroute displays the intermediate hops between the source and destination.

Sometimes the output contains:

```text
* * *
```

This usually means that a hop did not respond to the probe within the expected time. It does not necessarily mean that the router is unavailable.

#### MTR (My Traceroute)

MTR combines traceroute functionality with repeated network measurements.

It can help investigate:
- Packet loss.
- Latency.
- Network path changes.
- Connectivity problems.

Example:

```bash
mtr google.com
```

### 2.3 Netstat

**Netstat** stands for Network Statistics.

It is a command-line utility used to display information about network connections and network configuration.

#### Functions of Netstat

1. Display active network connections.
2. Show listening ports.
3. View network interface statistics.
4. Display routing tables.
5. Show network-related information.

Netstat is useful when investigating which services and applications are communicating over a network.

### 2.4 ss (Socket Statistics)

`ss` is a command-line utility used to investigate network sockets.

It provides information about:
- Network connections.
- Listening ports.
- TCP and UDP sockets.
- Processes associated with network sockets.

It is often preferred over Netstat because it is faster and provides detailed output.

#### Common ss Options

| Option | Meaning |
|---|---|
| `-t` | Display TCP sockets |
| `-u` | Display UDP sockets |
| `-l` | Display listening sockets |
| `-p` | Display associated processes |
| `-n` | Display numerical addresses and ports |

Example:

```bash
ss -tulnp
```

This displays TCP and UDP listening sockets, numerical addresses and ports, and associated process information where permissions allow.

Example:

```bash
ss -tuna
```

This displays TCP and UDP sockets, including non-listening sockets, using numerical addresses.

## 3. Network Sniffing

### What is Network Sniffing?

Network sniffing is the process of monitoring and capturing packets transmitted through a network using packet-analysis tools.

It allows an analyst to examine network communication, similar to listening to a conversation.

Captured packets can reveal:
- Source and destination IP addresses.
- Source and destination ports.
- Protocols being used.
- Packet sizes.
- Communication patterns.
- Application data when it is not encrypted.

Sniffing is useful for troubleshooting, network monitoring, and authorized security assessments.

### Types of Network Sniffing

There are two main types.

### 3.1 Passive Sniffing

Passive sniffing involves monitoring network traffic without modifying it.

Characteristics:
- Traffic is observed rather than altered.
- It traditionally works well in hub-based networks.
- A hub forwards incoming traffic to all connected ports.
- Devices connected to the hub can therefore observe traffic that is not specifically addressed to them.

**Why is passive sniffing less effective in modern networks?**

Most modern networks use switches instead of hubs.

Switches forward traffic to the appropriate destination port based on their MAC address tables. Therefore, ordinary passive sniffing on one switch port generally cannot see all traffic on the network.

### 3.2 Active Sniffing

Active sniffing involves techniques that influence or manipulate network traffic so that an observer can capture communications that would not normally be visible.

It is associated with switched networks and may involve attacks such as:
- ARP poisoning.
- MAC flooding.
- Other traffic-redirection techniques.

Active sniffing can interfere with network communication and must only be studied in an authorized lab environment.

## 4. Network Sniffing Tools

The lecture introduces several network-analysis tools:

| Tool | Main Purpose |
|---|---|
| Wireshark | Graphical network protocol analyzer |
| TCPdump | Command-line packet capture and analysis |
| TShark | Command-line version of Wireshark's analysis engine |
| Microsoft Message Analyzer | Historical network and message analysis tool |
| NetworkMiner | Network forensic analysis |

The main tool studied in the lecture is Wireshark.

## 5. Wireshark

### What is Wireshark?

Wireshark is a popular network protocol analyzer used to capture and analyze network traffic.

It supports:
- Live network capture.
- Offline analysis of saved packet captures.
- Multiple network protocols.
- Graphical packet inspection.
- Filtering network traffic.
- Exporting selected data.

Wireshark is available for Windows, Linux, and other supported operating systems.

### 5.1 Opening Wireshark

Wireshark can be opened:
- Through the applications menu.
- From the terminal.
- By opening an existing `.pcap` or `.cap` capture file.

### 5.2 Capturing Network Traffic

General workflow:

1. Open Wireshark.
2. Select the network interface to monitor.
3. Start capturing packets.
4. Observe the captured traffic.
5. Stop the capture when finished.
6. Save the capture file.

Wireshark uses a shark-fin icon to start capturing and a red stop button to stop the capture.

### 5.3 Saving Captures

After capturing network traffic:

1. Stop the capture.
2. Open the File menu.
3. Select Save.
4. Choose a filename and location.

Common capture formats include:
- `.pcap`
- `.pcapng`
- `.cap`

These files allow captured network traffic to be analyzed later.

### 5.4 Wireshark Interface

The Wireshark interface contains several important sections.

**1. Toolbar**

Provides controls for starting, stopping, opening, and saving captures.

**2. Filter Toolbar**

Allows users to filter packets based on protocols, addresses, ports, and other packet properties.

**3. Packet List Pane**

Displays captured packets in rows.

Common information includes:
- Packet number.
- Time.
- Source address.
- Destination address.
- Protocol.
- Packet length.
- Information about the packet.

**4. Packet Detail Pane**

Displays the selected packet's protocol information in a structured format.

**5. Packet Bytes Pane**

Displays the selected packet's raw data in hexadecimal and ASCII representations where possible.

### 5.5 Observing Network Activity

Wireshark can help identify what a computer is accessing or requesting.

For example, it can show:
- DNS requests.
- ICMP packets.
- TCP connections.
- HTTP requests.
- Communication with remote servers.

It can also display the time of packet capture. Users can change the time display format according to their preferences.

### 5.6 Understanding Networking Through Wireshark

Wireshark organizes packet information in a way that helps analysts understand the networking layers.

The Packet Details Pane displays protocol information associated with the packet.

Wireshark can also display protocol hierarchy information.

The OSI model contains seven layers:

| Layer | Name |
|---|---|
| 7 | Application |
| 6 | Presentation |
| 5 | Session |
| 4 | Transport |
| 3 | Network |
| 2 | Data Link |
| 1 | Physical |

Wireshark commonly displays protocols and packet information associated with the lower layers through the application layer. However, it does not necessarily represent the Session and Presentation layers as separate protocol sections.

### 5.7 Network Conversations

Wireshark can display network conversations between devices.

A network conversation represents communication between endpoints.

It can provide information such as:
- Source IP address.
- Destination IP address.
- Source port.
- Destination port.
- Protocol.
- Number of packets.
- Total bytes transferred.

This is useful for understanding which devices communicated and which ports were involved.

## 6. Wireshark Display Filters

### What are Display Filters?

Display filters allow analysts to show only the packets that match particular conditions.

They make it easier to analyze large packet captures.

Examples of protocol filters:

```text
icmp
arp
http
dns
tcp
udp
```

Example of filtering by IP address:

```text
ip.addr == 192.168.1.10
```

### 6.1 Comparison Operators

Wireshark supports comparison operators.

| Operator | Meaning |
|---|---|
| `>` | Greater than |
| `<` | Less than |
| `!=` | Not equal |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `==` | Equal |

Example:

```text
frame.len < 1090
```

This displays packets whose frame length is less than 1090 bytes.

### 6.2 Logical Operators

| Operator | Meaning |
|---|---|
| `&&` | AND |
| `||` | OR |
| `!` | NOT |

Examples:

```text
http && dns
```

```text
icmp || arp
```

```text
!http
```

### 6.3 Combining Filters

Filters can be combined using parentheses.

Example:

```text
(A || B) && C
```

Another example:

```text
(A || B) && !C
```

These expressions allow more specific packet selection.

### 6.4 Filter Suggestions

When typing a protocol name followed by a dot (`.`), Wireshark suggests available fields and filter options.

For example:

```text
tcp.
```

Wireshark displays possible TCP fields.

Users can also select fields directly from the Packet Details Pane and apply them as filters.

## 7. Following Network Streams

### What is Following a Stream?

Following a stream allows an analyst to reconstruct the communication between two endpoints.

Instead of examining individual packets separately, Wireshark combines related packet data into a readable conversation where possible.

This is useful for understanding:
- Requests and responses.
- Application communication.
- Data transferred between endpoints.
- The sequence of a network conversation.

### Following TCP Streams

Wireshark provides a feature called **Follow TCP Stream**.

It reconstructs the TCP communication between endpoints.

Other available stream-following options depend on the selected protocol.

### Important Security Consideration

If application data is transmitted without encryption, following a stream may reveal readable information.

For example, older protocols such as FTP and Telnet can transmit sensitive information without encryption.

Encrypted protocols such as HTTPS generally do not expose application plaintext through ordinary packet inspection.

### FTP Packet Capture

The lecture provides an example FTP capture file:

https://github.com/markofu/pcaps/blob/master/PracticalPacketAnalysis/ppa-capture-files/ftp.pcap

This capture can be used for offline analysis in Wireshark.

### 7.1 Exporting Data

Wireshark supports exporting selected data from packet captures.

For example, if a capture contains HTTP communication, an analyst may be able to export transferred objects such as files or web content.

The availability of readable or exportable data depends on the protocol, encryption, and capture contents.

### 7.2 Saving Network Captures

After monitoring network activity, the capture can be saved as a `.pcap`, `.pcapng`, or `.cap` file for future investigation.

## 8. TShark

### What is TShark?

TShark is a command-line network protocol analyzer that uses the same underlying analysis engine as Wireshark.

It can perform many of the same packet-analysis tasks through the terminal.

### Main Functions

TShark can:
- Capture network traffic.
- Read packet capture files.
- Filter packets.
- Display packet information.
- Save captured packets.
- Follow network streams.

TShark is particularly useful when working with large capture files because command-line tools can filter and process selected information without requiring the full graphical interface.

It can also be combined with Linux utilities such as:
- `grep`
- `sed`
- `awk`

### 8.1 Capturing Network Traffic

General syntax:

```bash
tshark -i <interface>
```

Example:

```bash
tshark -i eth0
```

This captures traffic from the selected interface.

### 8.2 Filtering Traffic

TShark uses `-Y` to apply a display filter.

Example:

```bash
tshark -i eth0 -Y "icmp"
```

This displays ICMP packets.

### 8.3 Reading PCAP Files

The `-r` option reads an existing capture file.

General syntax:

```bash
tshark -r <file.pcap>
```

Example:

```bash
tshark -r capture.pcap
```

### 8.4 Writing and Saving Captures

The `-w` option saves captured packets to a file.

Example:

```bash
tshark -i eth0 -w capture.pcap
```

### 8.5 Limiting Captures

TShark supports options for limiting the number of packets captured or displayed.

This can be useful when working with large network captures.

### 8.6 Following Streams

TShark can reconstruct network streams from saved captures.

Example from the lecture:

```bash
tshark -r rexder.pcap -q -z follow,tcp,ascii,<stream_number>
```

This follows a selected TCP stream and displays its contents in ASCII where possible.

The stream number identifies the conversation to inspect.

## 9. TCPdump

### What is TCPdump?

TCPdump is a powerful command-line packet analyzer used to capture and display network packets transmitted and received through a network interface.

It is commonly used for:
- Network troubleshooting.
- Packet inspection.
- Protocol analysis.
- Network monitoring.
- Saving traffic for offline analysis.

### 9.1 Basic Syntax

```bash
sudo tcpdump -i <interface>
```

The `-i` option specifies the network interface.

### 9.2 Saving a Capture

The `-w` option saves packets into a capture file.

Example:

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

### 9.3 Capturing Specific Traffic

TCPdump supports filtering by protocol and port.

Example: capture traffic involving port 443.

```bash
sudo tcpdump -i eth0 port 443
```

Example: capture ICMP packets.

```bash
sudo tcpdump -i eth0 icmp
```

These filters help reduce the amount of traffic displayed.

## 10. Address Resolution Protocol (ARP)

### What is ARP?

ARP stands for **Address Resolution Protocol**.

It is used to map an IPv4 address to a MAC address within a local network.

A MAC address is a physical network interface address used for communication at the Data Link layer.

### Why is ARP Needed?

When a computer communicates with another device on the same local network, it needs the destination device's MAC address to construct an Ethernet frame.

For example, a computer may know the destination IP address but not its corresponding MAC address.

ARP helps discover that MAC address.

### 10.1 How ARP Works

ARP communication generally follows these steps:

**1. Initial Communication**

A computer needs to communicate with another device on the local network.

**2. ARP Cache Check**

The computer checks its ARP cache to see whether it already has the IP-to-MAC address mapping.

**3. ARP Request**

If the mapping is unavailable, the computer broadcasts an ARP request.

The request asks:

"Who has this IP address? Tell me your MAC address."

**4. ARP Reply**

The device with the matching IP address responds with its MAC address.

**5. Caching**

The requesting computer stores the IP-to-MAC mapping in its ARP cache for future communication.

### 10.2 ARP Command

The ARP command can display and manage the ARP cache maintained by a computer.

Example:

```bash
arp -g
```

This displays the current ARP cache on systems that support this syntax.

The ARP cache contains mappings between IP addresses and MAC addresses.

## 11. MAC Flooding Attack

### What is MAC Flooding?

MAC flooding is a network attack that targets the MAC address table of a network switch.

Unlike attacks that directly target a particular host, MAC flooding attempts to affect the switch's ability to maintain and use its MAC address table.

### 11.1 Understanding the MAC Address Table

A network switch maintains a table containing information about MAC addresses and the ports through which those addresses can be reached.

The MAC address table allows the switch to forward Ethernet frames to the correct destination port.

### Difference Between Hubs and Switches

**Hub:**
- Sends incoming traffic to all connected ports.
- Does not intelligently forward frames based on destination MAC addresses.

**Switch:**
- Learns MAC addresses.
- Maintains a MAC address table.
- Forwards traffic to the appropriate port when the destination is known.

### 11.2 How MAC Flooding Affects a Switch

At a high level, a MAC flooding attack attempts to overwhelm a switch with a large number of frames containing different source MAC addresses.

This can consume the switch's MAC table capacity.

Possible consequences include:
- Legitimate MAC address entries being displaced.
- The switch being unable to maintain normal forwarding information.
- Increased traffic flooding to multiple ports.
- Reduced network performance.
- Potential exposure of traffic to devices that would not normally receive it.

The actual behavior depends on the switch model and its security configuration.

### 11.3 Prevention of MAC Flooding

**1. Port Security**

Port security limits the number of MAC addresses that can be learned on a particular switch port.

**2. MAC Filtering**

MAC filtering can restrict which devices are permitted to connect through particular ports or network controls.

**3. Switch Monitoring**

Monitor switch logs and alerts for unusual MAC address learning activity.

**4. Network Segmentation**

Use appropriate network segmentation to reduce the impact of network attacks.

**5. Switch Security Features**

Enable supported protections against MAC flooding and abnormal Layer 2 traffic.

**Safety Note:** MAC flooding can disrupt network connectivity. It should only be studied in an isolated lab using equipment you own or have explicit permission to test.

## 12. ARP Spoofing / ARP Poisoning

### What is ARP Spoofing?

ARP spoofing, also known as ARP poisoning, is a Man-in-the-Middle (MitM) attack that exploits the way ARP associates IP addresses with MAC addresses.

An attacker sends false ARP information to devices on a local network.

This can cause devices to associate an IP address with the attacker's MAC address instead of the legitimate MAC address.

### 12.1 Understanding Man-in-the-Middle (MitM)

A Man-in-the-Middle attack occurs when an attacker positions themselves between two communicating parties.

Instead of communicating directly, the two parties' traffic passes through the attacker.

The attacker may then be able to:
- Observe communication.
- Intercept information.
- Modify unprotected traffic.
- Disrupt communication.

### 12.2 How ARP Spoofing Works

At a conceptual level:

1. The attacker has access to the local network.
2. The attacker identifies devices such as a workstation and a router.
3. False ARP responses are sent to the devices.
4. The false responses associate the router's or workstation's IP address with the attacker's MAC address.
5. The devices may update their ARP caches.
6. Traffic may then be redirected through the attacker's device.

This creates an opportunity for interception.

### 12.3 ARP Cache Poisoning

ARP cache poisoning occurs when incorrect IP-to-MAC address mappings are stored in a device's ARP cache.

It can cause:
- Traffic redirection.
- Communication interception.
- Network disruption.
- Man-in-the-Middle attacks.

### 12.4 Tools Mentioned in the Lecture

The lecture introduces:

- `arpspoof`
- Bettercap
- Wireshark

Bettercap is a network security tool used for network discovery, monitoring, and authorized security testing.

The lecture demonstrates how network information can be observed through tools such as Bettercap and Wireshark.

These tools can be used for defensive learning in a controlled lab. ARP poisoning and interception procedures should not be performed on networks or devices without explicit authorization.

### 12.5 ARP Spoofing Prevention

**1. Static ARP Entries**

Static ARP entries can be used for selected critical systems to reduce the risk of unauthorized ARP mapping changes.

**2. Switch Security**

Some switches provide Dynamic ARP Inspection (DAI) and other security features that validate ARP traffic.

**3. Network Monitoring**

Monitor ARP traffic for unexpected changes in IP-to-MAC mappings.

**4. Network Segmentation**

Separate sensitive systems into appropriate network segments.

**5. Encryption**

Use secure communication protocols so that intercepted network traffic does not expose sensitive information.

## 13. HTTP vs HTTPS

### HTTP

HTTP stands for Hypertext Transfer Protocol.

It is used for communication between web browsers and web servers.

However, ordinary HTTP does not encrypt the application data being transmitted.

### HTTPS

HTTPS stands for Hypertext Transfer Protocol Secure.

It uses TLS to protect communication between a browser and a web server.

HTTPS provides:
- Encryption.
- Authentication of the server through certificates.
- Protection against unauthorized modification of transmitted data.

### HTTP vs HTTPS Comparison

| Feature | HTTP | HTTPS |
|---|---|---|
| Encryption | No built-in transport encryption | Uses TLS encryption |
| Security | Less secure | More secure |
| Data protection | Data can be exposed during transmission | Protects data in transit |
| Default port | 80 | 443 |
| Certificates | Not required for HTTP itself | Uses TLS certificates |

HTTPS is essential for protecting sensitive information during web communication.

### Important Note About Packet Sniffing

When HTTP is used, application data may be readable in a packet capture.

When HTTPS is used, application data is encrypted. Ordinary packet capture generally reveals connection metadata and encrypted records rather than readable application content.

## 14. DNS Spoofing

### What is DNS?

DNS stands for **Domain Name System**.

It is often described as the phonebook of the Internet because it connects domain names with IP addresses.

For example, when a user enters a domain name into a browser, DNS helps determine the IP address associated with that domain.

### What is DNS Spoofing?

DNS spoofing is an attack that manipulates DNS information to redirect users to an incorrect or fraudulent destination.

DNS cache poisoning is one form of DNS spoofing in which false DNS information is inserted into a resolver's cache.

The user may believe they are visiting the intended website while being redirected elsewhere.

### 14.1 How DNS Spoofing Works

The lecture describes several possible methods.

**1. ARP-Based Traffic Manipulation**

An attacker may use weaknesses in local network communication to intercept DNS traffic and attempt to manipulate DNS responses.

**2. Authoritative DNS Record Manipulation**

An attacker who compromises an authoritative DNS server may alter DNS records and redirect users.

**3. Intermediate DNS Server Attacks**

An attacker may target an intermediate DNS resolver and exploit weaknesses in its caching or response-validation mechanisms.

### 14.2 DNS Spoofing and Local Network Attacks

DNS spoofing may be associated with other network attacks, such as ARP poisoning.

At a high level, an attacker may attempt to manipulate DNS resolution so that a user is directed to an unauthorized destination.

### 14.3 DNS Cache Behavior

Devices may obtain DNS server addresses through DHCP or use manually configured DNS servers.

A DNS resolver can also cache previously obtained DNS records.

Caching helps improve performance by avoiding repeated DNS lookups.

However, incorrect or maliciously inserted records can cause users to receive an incorrect destination address.

### 14.4 DNS Spoofing Prevention

- Use trusted DNS resolvers.
- Keep DNS servers and network devices updated.
- Enable DNS security features such as DNSSEC validation where supported.
- Monitor unexpected DNS responses.
- Secure local networks against ARP poisoning.
- Use HTTPS and verify website certificates.
- Apply access controls to DNS infrastructure.

## 15. Protocol Downgrade Attacks

### What is a Protocol Downgrade Attack?

A protocol downgrade attack attempts to force a communication connection to use a weaker or less secure protocol or configuration.

The lecture focuses on downgrading HTTPS communication to HTTP.

### Why is Downgrading Dangerous?

HTTPS protects communication using TLS encryption.

If a connection is forced to use unencrypted HTTP, information may become visible to someone monitoring the network.

Possible consequences include:
- Exposure of sensitive information.
- Interception of unencrypted communication.
- Increased risk of Man-in-the-Middle attacks.

### Prevention

- Enforce HTTPS.
- Use HTTP Strict Transport Security (HSTS).
- Configure modern TLS versions.
- Avoid allowing insecure fallback connections.
- Use secure cookies and appropriate web security headers.

## 16. DoS and DDoS Attacks

### What is a DoS Attack?

DoS stands for **Denial of Service**.

A DoS attack attempts to make a service, website, or network resource unavailable to legitimate users.

It does this by overwhelming or exhausting the target's resources.

### What is a DDoS Attack?

DDoS stands for **Distributed Denial of Service**.

It has the same general goal as DoS, but the attack traffic comes from multiple computers or hosts.

Because the traffic originates from different sources, it can be more difficult to identify and filter.

### DoS vs DDoS

| Feature | DoS | DDoS |
|---|---|---|
| Full Form | Denial of Service | Distributed Denial of Service |
| Traffic Sources | Usually one source | Multiple sources |
| Attack Scale | Often more limited | Can be much larger |
| Detection | May be easier to trace | More difficult to distinguish from legitimate distributed traffic |
| Main Goal | Disrupt service availability | Disrupt service availability |

### 16.1 Common DoS/DDoS Techniques

The lecture introduces the following categories.

**1. SYN Flood**

A type of attack that abuses the TCP connection-establishment process by creating large numbers of incomplete connection attempts.

**2. Service Request Flood**

An attack that overwhelms a service with excessive requests or connection attempts.

**3. Application-Layer DoS**

An attack that targets an application's resources or functionality.

The lecture mentions vulnerabilities such as:
- Buffer overflow.
- SQL injection.

These vulnerabilities are different security issues, but weaknesses in applications may contribute to service disruption.

### 16.2 DoS/DDoS Prevention

- Use firewalls and network filtering.
- Deploy DDoS protection services.
- Monitor inbound traffic.
- Apply rate limiting.
- Configure load balancing.
- Patch known vulnerabilities.
- Use intrusion detection and prevention systems.
- Work with hosting providers and network service providers when necessary.

### 16.3 Tools Mentioned in the Lecture

The lecture lists several tools associated with DoS/DDoS demonstrations and testing:

1. SolarWinds Security Event Manager (SEM)
2. ManageEngine Log360
3. HULK
4. Tor's Hammer
5. Slowloris
6. LOIC
7. XOIC
8. DDOSIM
9. RUDY
10. PyLoris
11. MegaMedusa

**MegaMedusa**

The lecture describes MegaMedusa as a Node.js-based Layer 7 DDoS tool associated with the RipperSec team.

Repository:

https://github.com/TrashDono/MegaMedusa

These tools are mentioned for awareness and defensive understanding. Generating denial-of-service traffic against public websites or systems without authorization is illegal and can disrupt services for legitimate users.

## 17. General Network Attack Prevention Techniques

Preventing network attacks is essential for maintaining the security, availability, and integrity of computer networks.

The lecture highlights the following security measures.

### 17.1 Deploy a Robust Firewall

A firewall monitors and controls network traffic according to predefined security rules.

It can help:
- Block unauthorized connections.
- Restrict unnecessary services.
- Control inbound and outbound traffic.
- Reduce exposure to network attacks.

### 17.2 Implement Strong Data Encryption

Encryption protects sensitive information from unauthorized access.

Use secure protocols such as HTTPS and appropriate encrypted network communication methods.

### 17.3 Deploy IDS/IPS

**IDS – Intrusion Detection System**

An IDS monitors network or system activity to identify suspicious behavior and possible security incidents.

**IPS – Intrusion Prevention System**

An IPS monitors activity and can automatically block or prevent detected malicious traffic.

### 17.4 Implement Strong Access Controls

Access controls ensure that users and systems only have the permissions required for their responsibilities.

Good practices include:
- Strong authentication.
- Multi-factor authentication.
- Least-privilege access.
- Regular permission reviews.

### 17.5 Conduct Regular Vulnerability Assessments

Vulnerability assessments help identify weaknesses in network devices, applications, and configurations.

Regular assessments allow organizations to address security problems before they are exploited.

### 17.6 Conduct Authorized Penetration Testing

Penetration testing evaluates security by simulating attacks against systems within an agreed scope.

It helps identify weaknesses and evaluate existing security controls.

### 17.7 Implement Comprehensive Network Monitoring

Network monitoring helps identify:
- Unusual traffic patterns.
- Suspicious connections.
- Unexpected changes in network behavior.
- Possible intrusion attempts.
- Service availability problems.

### 17.8 Regular Updates and Patching

Software and network devices should be updated regularly.

Security patches help fix known vulnerabilities that attackers may exploit.

## 18. Important Network Security Concepts

| Concept | Description |
|---|---|
| IP Address | Logical address used to identify a device on an IP network |
| MAC Address | Network interface address used at the Data Link layer |
| ARP | Maps IPv4 addresses to MAC addresses on a local network |
| ICMP | Protocol used for network diagnostic and error messages |
| DNS | Resolves domain names into IP addresses |
| TCP | Connection-oriented transport protocol |
| UDP | Connectionless transport protocol |
| Packet Sniffing | Capturing and analyzing network packets |
| PCAP | File format used to store packet captures |
| MitM | An attack in which an attacker positions themselves between communicating parties |
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| DoS | Denial-of-Service attack |
| DDoS | Distributed Denial-of-Service attack |
| HTTPS | HTTP secured using TLS |
| HSTS | Mechanism that instructs browsers to use HTTPS for a website |

## 19. Important Tools and Commands

| Tool | Purpose |
|---|---|
| Nmap | Network discovery and port scanning |
| Ping | Connectivity testing |
| fping | Testing multiple hosts |
| nping | Advanced packet testing |
| hping | Custom packet generation |
| Traceroute | Tracing network paths |
| MTR | Continuous network path analysis |
| Netstat | Displaying network connections |
| ss | Investigating network sockets |
| ARP | Viewing and managing ARP information |
| Wireshark | Graphical packet analysis |
| TShark | Command-line packet analysis |
| TCPdump | Command-line packet capture |
| NetworkMiner | Network forensic analysis |
| Bettercap | Network discovery and security testing |
| arpspoof | Tool associated with ARP spoofing demonstrations |
| macof | Tool associated with MAC flooding demonstrations |

### Useful Commands from the Lecture

**Ping**

```bash
ping -c 4 google.com
```

**MTR**

```bash
mtr google.com
```

**Netstat**

```bash
netstat -an
```

**ss**

```bash
ss -tulnp
```

**ARP Cache**

```bash
arp -g
```

**TShark Capture**

```bash
tshark -i <interface>
```

**TShark Read Capture**

```bash
tshark -r capture.pcap
```

**TShark Save Capture**

```bash
tshark -i <interface> -w capture.pcap
```

**TCPdump Capture**

```bash
sudo tcpdump -i <interface>
```

**TCPdump Save Capture**

```bash
sudo tcpdump -i <interface> -w capture.pcap
```

**TCPdump ICMP Filter**

```bash
sudo tcpdump -i <interface> icmp
```

## 20. Quick Summary

- **Network Hacking:** Gathering information about and exploiting network weaknesses.
- **Network Footprinting:** Collecting information about network devices, services, and routes.
- **Ping:** Testing connectivity using ICMP.
- **Traceroute:** Identifying the path packets take to a destination.
- **Netstat:** Displaying network connections and statistics.
- **ss:** Investigating network sockets and listening ports.
- **Network Sniffing:** Capturing and monitoring network packets.
- **Passive Sniffing:** Observing traffic without modifying it.
- **Active Sniffing:** Monitoring traffic using techniques that may manipulate network communication.
- **Wireshark:** Graphical tool for capturing and analyzing packets.
- **Display Filters:** Selecting specific packets for analysis.
- **Following Streams:** Reconstructing network conversations.
- **TShark:** Command-line packet analyzer.
- **TCPdump:** Command-line packet capture tool.
- **ARP:** Resolving IPv4 addresses into MAC addresses.
- **MAC Flooding:** Overwhelming a switch's MAC address table.
- **ARP Spoofing:** Sending false ARP information to redirect network traffic.
- **HTTP vs HTTPS:** Understanding unencrypted and TLS-protected web communication.
- **DNS Spoofing:** Manipulating DNS information to redirect users.
- **Protocol Downgrade:** Forcing communication to use weaker security.
- **DoS:** Disrupting service availability from a source.
- **DDoS:** Disrupting service availability using multiple sources.
- **Network Prevention:** Using firewalls, encryption, IDS/IPS, access controls, monitoring, and regular updates.

---

@innovatorsemir