

# Wireless and Mobile Security

**File:** `S2Day10Wireless.md`

# 1. Introduction to Wireless Networks

## What is a Wireless Network?

A **wireless network** is a group of two or more devices that communicate using radio waves or other wireless signals instead of physical cables.

Examples:
- Smartphones connected to Wi-Fi.
- Laptops connected to wireless routers.
- Bluetooth headphones connected to phones.
- Smart home devices communicating through Zigbee.

### Advantages of Wireless Networks

- **Mobility:** Devices can move while remaining connected.
- **Easy installation:** Less physical cabling is required.
- **Flexibility:** Devices can connect from different locations within coverage.
- **Scalability:** New devices can often be added easily.

### Disadvantages

- Wireless signals can extend beyond the intended building.
- Interference can reduce performance.
- Weak security configurations can expose networks.
- Signal strength and performance may vary with distance and obstacles.

## Frequency Spectrum

The **frequency spectrum** is the range of electromagnetic frequencies used for wireless communication.

Frequency is measured in Hertz (Hz).

Common units:

| Unit | Meaning |
|---|---|
| Hz | Hertz |
| kHz | Kilohertz = 1,000 Hz |
| MHz | Megahertz = 1,000,000 Hz |
| GHz | Gigahertz = 1,000,000,000 Hz |

Different wireless technologies use different frequency ranges.

## Types of Wireless Technologies

1. Wi-Fi
2. Bluetooth
3. Zigbee
4. NFC
5. Cellular Networks
6. LoRa
7. Infrared

### 1.1 Wi-Fi (Wireless Fidelity)

Wi-Fi is a wireless networking technology that uses radio waves to connect devices to local networks and the internet.

**Frequency bands:**
- 2.4 GHz
- 5 GHz
- 6 GHz (supported by newer Wi-Fi standards)

**Common IEEE standards:**

| Standard | Common name |
|---|---|
| 802.11a | Wi-Fi 2 |
| 802.11b | Wi-Fi 1 |
| 802.11g | Wi-Fi 3 |
| 802.11n | Wi-Fi 4 |
| 802.11ac | Wi-Fi 5 |
| 802.11ax | Wi-Fi 6 / Wi-Fi 6E |

**Applications:**
- Home and office networks.
- Public Wi-Fi hotspots.
- Internet access.
- Wireless printing and file sharing.

### 1.2 Bluetooth

Bluetooth is a short-range wireless communication technology used to exchange data between nearby devices.

**Frequency:** 2.4 GHz ISM band.

**Typical applications:**
- Wireless headphones.
- Keyboards and mice.
- Smartwatches.
- File transfers.
- In-car communication.

Bluetooth range depends on the device class, antenna, environment, and Bluetooth version. Ten meters is a common basic reference, not a universal maximum.

### 1.3 Zigbee

Zigbee is a low-power, low-data-rate wireless communication technology designed mainly for Internet of Things (IoT) devices.

**Frequency bands:**
- 2.4 GHz.
- 915 MHz (commonly used in the United States).
- 868 MHz (commonly used in Europe).

**Applications:**
- Smart lighting.
- Home automation.
- Security sensors.
- Energy management systems.

### 1.4 NFC (Near Field Communication)

NFC is a short-range wireless technology that allows devices to exchange information when brought very close together.

**Frequency:** 13.56 MHz.

**Typical operating distance:** A few centimeters, commonly around 4 cm.

**Applications:**
- Contactless payments.
- Access cards.
- Identity verification.
- Device pairing.
- Data sharing.

**Potential security risks:**
- Relay attacks.
- Unauthorized reading of poorly protected data.
- Card or tag cloning in systems with weak protections.
- Data modification in vulnerable implementations.

NFC payments use security mechanisms such as cryptographic authentication; cloning a payment card is not simply copying its visible information.

### 1.5 Cellular Networks (3G, 4G and 5G)

Cellular networks provide wireless voice and data communication over large geographical areas through interconnected cell towers.

| Generation | Main characteristics |
|---|---|
| 3G | Mobile internet and improved data services |
| 4G LTE | Higher-speed mobile broadband |
| 5G | Higher capacity, lower latency potential, and improved connectivity |

**Applications:**
- Voice calls.
- Mobile internet.
- Video streaming.
- Mobile applications.
- Internet of Things.

**Potential security risks:**
- Signaling-system weaknesses.
- Fake base stations and IMSI catchers.
- Attacks against poorly secured devices.
- Vulnerabilities in older network technologies.

### 1.6 LoRa

LoRa (Long Range) is a low-power wireless communication technology designed for long-range, low-data-rate communication.

**Applications:**
- Agricultural sensors.
- Smart meters.
- Environmental monitoring.
- Remote IoT devices.

### 1.7 Infrared

Infrared communication uses infrared light to transmit information over relatively short distances.

**Applications:**
- Television remote controls.
- Some sensor systems.
- Short-range device communication.

---

# 2. Introduction to Wireless Hacking

**Wireless hacking** refers to examining or exploiting weaknesses in wireless communication systems.

In authorized penetration testing, the goal is to identify security weaknesses and recommend improvements.

### Common Objectives of Wireless Security Testing

- Identify wireless access points.
- Examine encryption configurations.
- Detect unauthorized access points.
- Evaluate authentication security.
- Identify weak network configurations.
- Assess exposure to wireless attacks.

## Radio Signal Encoders and Decoders

Wireless devices communicate by transmitting and receiving signals.

**Encoder:**
- Converts digital data into a signal suitable for transmission.

**Decoder:**
- Converts received signals back into usable data.

A wireless network adapter performs radio transmission and reception using its radio hardware and communication protocols.

## Wireless Access Point (WAP)

An **Access Point (AP)** is a device that allows wireless devices to connect to a network.

A home wireless router commonly combines:
- Wireless access point.
- Router.
- Ethernet switch.
- Firewall.
- DHCP server.

### Wireless Network Adapter Modes

**1. Managed Mode**

- Normal Wi-Fi operating mode.
- Connects to an access point.
- Communicates through the associated wireless network.

**2. Monitor Mode**

- Allows a compatible wireless adapter to capture and observe wireless frames within radio range.
- Used for wireless traffic analysis and authorized security assessments.
- Does not automatically provide access to a network.

**3. Access Point Mode**

- Allows a compatible wireless adapter to operate as an access point.
- Other wireless devices can connect to it.

**Important:** Not every wireless adapter supports monitor mode or packet injection.

### Wireless Adapter Requirements

For advanced wireless security testing, an adapter may need:
- Compatible chipset.
- Monitor-mode support.
- Packet-injection support when required by the authorized test.
- Driver support.
- Compatibility with the operating system.

A built-in laptop adapter may or may not support these features.

### Connecting a Wireless Adapter to a Virtual Machine

When using Kali Linux inside VirtualBox or another virtual machine:

1. Connect a compatible USB wireless adapter.
2. Open the virtual machine's USB device menu.
3. Attach the adapter to the virtual machine.
4. Check whether Kali recognizes the adapter.
5. Verify driver and wireless capabilities.

The host operating system may stop using the adapter while it is attached to the virtual machine.

---

# 3. Important Wi-Fi Terminologies

| Term | Full form | Meaning |
|---|---|---|
| SSID | Service Set Identifier | Name of a Wi-Fi network |
| BSSID | Basic Service Set Identifier | Identifier of a particular wireless access point, commonly its MAC address |
| WLAN | Wireless Local Area Network | A local network using wireless communication |
| AP | Access Point | Device that provides wireless network connectivity |
| WAP | Wireless Access Point | Wireless access point |
| MAC | Media Access Control | Link-layer hardware/interface address |
| Channel | — | A subdivision of a wireless frequency band |
| WPA | Wi-Fi Protected Access | Wireless security protocol |
| WPS | Wi-Fi Protected Setup | Feature designed to simplify Wi-Fi connection |
| ESSID | Extended Service Set Identifier | Network name identifying an extended wireless network |

## Wi-Fi Channels

A Wi-Fi channel is a portion of a frequency band used for wireless communication.

Common frequency bands:

- 2.4 GHz
- 5 GHz
- 6 GHz

The number and availability of channels depend on the regulatory region and Wi-Fi configuration.

**Why are channels important?**

- Help organize wireless communication.
- Reduce interference when properly selected.
- Allow nearby networks to operate on different frequencies.

---

# 4. Wireless Encryption Protocols

Wireless encryption protects information transmitted between wireless devices and access points.

The main generations discussed in this lecture are:

1. WEP
2. WPA
3. WPA2
4. WPA3

## 4.1 WEP – Wired Equivalent Privacy

WEP was an early wireless security protocol designed to protect wireless communications.

**Characteristics:**
- Uses the RC4 stream cipher.
- Common configurations use 64-bit or 128-bit WEP keys, including the IV.
- Uses a static shared secret key.
- Has serious cryptographic weaknesses.

**Why is WEP insecure?**

- Weak initialization-vector design.
- Reuse of cryptographic material.
- Weak integrity protection.
- Practical attacks can recover the WEP key.

<badge color="danger">Obsolete and insecure</badge>

WEP should never be used to secure a modern wireless network.

## 4.2 WPA – Wi-Fi Protected Access

WPA was introduced as an improvement over WEP.

**Characteristics:**
- Introduced Temporal Key Integrity Protocol (TKIP).
- Improved key management.
- Provided a transitional improvement over WEP.
- Supported pre-shared-key authentication in personal networks.

**Limitations:**
- TKIP has known security weaknesses.
- WPA is outdated and should not be used for modern networks.

## 4.3 WPA2 – Wi-Fi Protected Access 2

WPA2 significantly improved wireless security.

**Characteristics:**
- Uses AES-based CCMP encryption in its standard configuration.
- Supports stronger authentication and encryption.
- Commonly uses a 128-bit cryptographic key.
- Supports Personal (PSK) and Enterprise authentication.

### WPA2 Security Modes

**WPA2-Personal (PSK):**
- Uses a shared Wi-Fi passphrase.
- Commonly used in homes and small offices.

**WPA2-Enterprise:**
- Uses an authentication server, commonly RADIUS.
- Each user can have individual credentials.
- Common in organizations.

### KRACK Attack

KRACK means **Key Reinstallation Attack**.

It exploits weaknesses in the WPA2 four-way handshake implementation.

The attack can cause a device to reinstall an already-used cryptographic key, potentially weakening encryption protections.

**Important:**
- KRACK does not mean every WPA2 password can automatically be recovered.
- Software and firmware patches mitigate the known vulnerabilities.
- Updated devices should be used.

## 4.4 WPA3 – Wi-Fi Protected Access 3

WPA3 is a newer generation of Wi-Fi security.

**Main improvements:**
- Uses Simultaneous Authentication of Equals (SAE) for WPA3-Personal.
- Provides stronger protection against offline password-guessing attacks.
- Supports stronger cryptographic options.
- Improves protection on public/open Wi-Fi through Enhanced Open when supported.
- Provides stronger security requirements for Enterprise configurations.

### SAE – Simultaneous Authentication of Equals

SAE is an authentication method used by WPA3-Personal.

It improves password-based authentication and makes captured authentication exchanges less useful for offline password guessing.

### WPA3 Encryption

WPA3-Personal commonly uses AES-CCMP-128, while WPA3-Enterprise can support stronger configurations, including 192-bit security.

GCMP-256 is associated with certain stronger WPA3 configurations; it is not accurate to describe all WPA3 networks as simply using GCMP-256.

### WPS and DPP Clarification

WPS and DPP are different technologies.

- **WPS:** Wi-Fi Protected Setup, designed to simplify connecting devices.
- **DPP:** Device Provisioning Protocol, also known as Wi-Fi Easy Connect, designed for secure device onboarding.

DPP can use methods such as QR codes or NFC.

### Wireless Security Comparison

| Protocol | Main technology | Security status |
|---|---|---|
| WEP | RC4 | Insecure |
| WPA | TKIP | Outdated |
| WPA2 | AES-CCMP | Secure when properly configured and updated |
| WPA3 | SAE and modern encryption | Recommended for new networks |

**Recommendation:** Use WPA3 where supported. Otherwise, use properly configured WPA2-AES and disable outdated protocols.

---

# 5. Wireless Network Footprinting (WLAN Reconnaissance)

**Wireless reconnaissance** is the process of collecting information about wireless networks.

In an authorized assessment, the objective is to understand the wireless environment before evaluating its security.

### Information Collected

1. SSID – Wi-Fi network name.
2. BSSID – Access point identifier.
3. Channel – Frequency channel.
4. Security algorithm – WEP, WPA, WPA2 or WPA3.
5. Encryption configuration.
6. Manufacturer information.
7. Signal strength.

## Wireless Reconnaissance Tools

### 1. iwconfig

A Linux command used on systems with wireless extensions to display or configure wireless interface information.

```bash
iwconfig
```

### 2. airmon-ng

A tool included in the Aircrack-ng suite.

It helps manage wireless interfaces for authorized wireless security testing.

### 3. airodump-ng

A wireless packet-capture and monitoring utility used to observe wireless networks and frames.

```bash
airodump-ng --help
```

The commands and features available depend on the wireless adapter and driver.

### Important Note

- Monitor mode allows observation of wireless frames.
- It does not automatically reveal encrypted network passwords.
- Captured information should only be collected from networks you own or have explicit permission to test.

---

# 6. Wireless Network Attacks

Wireless networks can be targeted through weaknesses in authentication, encryption, configuration, and user behavior.

The following are important attack concepts for understanding wireless security.

## 6.1 WPS PIN Attacks

**WPS (Wi-Fi Protected Setup)** was designed to make connecting devices to a wireless network easier.

Some older WPS implementations use an eight-digit PIN.

### Security Weakness

Certain implementations had weaknesses that made PIN guessing more practical than intended.

### Prevention

- Disable WPS PIN authentication when it is not required.
- Update router firmware.
- Use WPA2-AES or WPA3.
- Review router security settings regularly.

## 6.2 WPA/WPA2 Four-Way Handshake

The four-way handshake is a process used by WPA/WPA2 to establish session keys between a client and an access point.

It allows both devices to confirm that they possess the required credentials without transmitting the actual Wi-Fi password in plaintext.

### Four-Way Handshake Overview

1. The access point sends a nonce.
2. The client generates its own nonce and derives key material.
3. The access point confirms the key installation process.
4. The client confirms completion.

**Important terms:**

- **Nonce:** A value used once in a cryptographic operation.
- **PTK:** Pairwise Transient Key.
- **GTK:** Group Temporal Key.
- **MIC:** Message Integrity Code.

### Password Guessing Risk

An attacker who obtains suitable authentication material may attempt offline password guesses against a weak passphrase.

Success depends on:
- Password strength.
- Available guessing resources.
- The captured authentication material.
- The protocol and implementation.

A long, random passphrase makes guessing significantly harder.

## 6.3 Deauthentication Attack

A deauthentication attack abuses wireless management frames to disconnect devices from an access point.

### Possible Impact

- Temporary loss of connectivity.
- Network disruption.
- Interruption of active sessions.
- Attempts to make users reconnect to a malicious network.

### Prevention

- Use access points supporting Protected Management Frames (PMF / 802.11w).
- Enable WPA3 where possible.
- Keep router firmware updated.
- Monitor repeated unexpected disconnections.

## 6.4 WEP Attack

WEP contains serious weaknesses in its cryptographic design.

Attackers can analyze captured wireless traffic and exploit weaknesses in WEP's initialization-vector and key-management mechanisms.

**Why is WEP vulnerable?**
- Weak IV design.
- Repeated IV values.
- Weak integrity protection.
- Insecure key-management approach.

### Prevention

Do not use WEP. Replace it with WPA3 or properly configured WPA2-AES.

## 6.5 Evil Twin Attack

An **Evil Twin** attack occurs when an attacker creates a fraudulent wireless access point that imitates a legitimate Wi-Fi network.

### How It Works Conceptually

1. A legitimate wireless network exists.
2. A malicious access point imitates its network name.
3. A user mistakenly connects to the fraudulent network.
4. The attacker may attempt to capture information through deceptive login pages or insecure traffic.

### Possible Risks

- Credential theft.
- Phishing.
- Traffic interception.
- Session compromise.
- Malware delivery.

### Prevention

- Verify the correct network name with the network owner.
- Avoid unexpected login pages.
- Do not ignore certificate warnings.
- Disable automatic connection to unknown networks.
- Prefer your own trusted hotspot when using public Wi-Fi.
- Use HTTPS and a trustworthy VPN when appropriate.
- Organizations should deploy wireless intrusion detection and prevention systems.

**Remember:** A matching SSID does not prove that an access point is legitimate.

---

# 7. Bluetooth Security

Bluetooth is a short-range wireless technology operating in the 2.4 GHz ISM band.

It enables communication between devices such as:
- Smartphones.
- Headphones.
- Smartwatches.
- Keyboards.
- Computers.
- IoT devices.

## Bluetooth Pairing

**Pairing** is the process through which two Bluetooth devices establish a trusted relationship.

Depending on the Bluetooth version and pairing method, authentication and encryption can protect their communication.

Discoverable devices may expose information such as:
- Device name.
- Device class.
- Supported services.
- Bluetooth address.
- Technical capabilities.

## Bluetooth Security Attacks

### 7.1 BlueJacking

BlueJacking refers to sending unsolicited messages or contact information to nearby discoverable Bluetooth devices.

It is generally associated with unwanted messages rather than direct access to private data.

### 7.2 BlueSnarfing

BlueSnarfing is unauthorized access to information on a vulnerable Bluetooth-enabled device.

Potentially exposed information may include:
- Contacts.
- Messages.
- Other stored information.

### 7.3 BlueBugging

BlueBugging refers to exploiting vulnerabilities in Bluetooth devices to gain unauthorized control or access to certain device functions.

Older and poorly secured devices are especially concerning.

### 7.4 BlueDucky

BlueDucky is associated with Bluetooth HID-related security testing and attacks against vulnerable devices.

A Bluetooth HID device can act like a keyboard or other input device.

**Security lesson:** Only trust known Bluetooth devices and protect devices against unauthorized pairing.

## Bluetooth Security Prevention

- Turn Bluetooth off when it is not needed.
- Avoid accepting unexpected pairing requests.
- Remove unknown paired devices.
- Keep device firmware and operating systems updated.
- Use secure pairing methods.
- Avoid leaving devices discoverable unnecessarily.

## Bluetooth Tools

### BlueZ

BlueZ is the official Linux Bluetooth protocol stack.

Related packages and utilities include:

- `bluetooth`
- `bluez`
- `bluez-tools`
- `rfkill`
- `blueman`

### hciconfig

Historically used to display and configure Bluetooth interfaces.

```bash
hciconfig
```

**Note:** `hciconfig` is deprecated on many modern Linux systems. Prefer newer BlueZ tools such as `bluetoothctl`.

### bluetoothctl

A command-line tool for managing Bluetooth devices.

```bash
bluetoothctl
```

Common commands inside its interactive shell:

```text
list
show
devices
paired-devices
help
exit
```

### hcitool

An older Bluetooth utility that includes scanning functions.

```bash
hcitool
```

It is deprecated in modern BlueZ versions. Use `bluetoothctl` for current device-management workflows.

---

# 8. Cellular Network Security – SS7 Attacks

## What is SS7?

**SS7 (Signaling System No. 7)** is a collection of signaling protocols used by telecommunications networks to coordinate services such as:

- Establishing and ending phone calls.
- SMS delivery.
- Call forwarding.
- Roaming.
- Number translation.
- Other network services.

## What is an SS7 Attack?

An SS7 attack exploits weaknesses in telecommunications signaling systems or their trust relationships.

### Potential Consequences

- Unauthorized location tracking.
- SMS interception.
- Call redirection.
- Communication surveillance.
- Abuse of account verification processes.

### Why Can SS7 Be Vulnerable?

Historically, SS7 was designed around trust between telecommunications operators. Weak access controls and inadequate signaling security can allow unauthorized signaling activity.

### Prevention and Mitigation

- Mobile operators should deploy signaling firewalls.
- Operators should monitor suspicious signaling activity.
- Sensitive accounts should use stronger authentication than SMS alone.
- Users should enable app-based authentication or hardware security keys where available.
- Keep accounts protected with strong passwords.

**Important:** SS7 security is primarily a telecommunications infrastructure issue. A normal Wi-Fi adapter cannot simply intercept cellular signaling traffic.

---

# 9. Other Wireless Attacks

## 9.1 RFID Attacks

**RFID (Radio Frequency Identification)** uses radio waves to identify and communicate with tags.

Applications:
- Access cards.
- Inventory tracking.
- Identification systems.
- Transport cards.
- Electronic labels.

### Potential Risks

- Unauthorized reading.
- Tag cloning.
- Replay attacks.
- Unauthorized access when authentication is weak.

## 9.2 NFC Attacks

NFC security weaknesses can include:
- Relay attacks.
- Data manipulation.
- Unauthorized tag reading.
- Abuse of weakly protected NFC applications.

### Prevention

- Use secure payment applications.
- Protect sensitive NFC operations with authentication.
- Avoid scanning unknown NFC tags.
- Keep mobile devices updated.

## 9.3 Flipper Zero

Flipper Zero is a portable multi-tool designed for interacting with certain wireless and electronic interfaces.

It supports different technologies depending on hardware and firmware capabilities.

It can be used for:
- Learning about radio protocols.
- RFID and NFC experimentation.
- Infrared remote control testing.
- Authorized hardware research.

**Important:** It cannot universally clone every NFC card, RFID credential, or access-control system. Many systems use encryption and authentication that prevent simple copying.

---

# 10. Introduction to Mobile Security

## What is Mobile Security?

Mobile security focuses on protecting smartphones, tablets, mobile applications, operating systems, and the information they store or transmit.

It includes:
- Application security.
- Operating system security.
- Network security.
- Data protection.
- Authentication.
- Device security.

## Mobile Application Penetration Testing

Mobile application penetration testing is an authorized security assessment that evaluates mobile applications for vulnerabilities.

The main objectives are to:
- Identify security weaknesses.
- Examine application permissions.
- Evaluate authentication.
- Test data storage.
- Assess API communication.
- Verify encryption and privacy controls.
- Recommend security improvements.

Mobile application security testing applies to Android and iOS.

This lecture focuses mainly on Android.

---

# 11. Android Architecture

Android is an open-source, Linux-kernel-based operating system.

Its architecture is divided into several layers that work together to run applications and manage hardware.

## Main Components of Android Architecture

1. Applications.
2. Application Framework.
3. Android Runtime.
4. Platform Libraries.
5. Linux Kernel.

## 11.1 Applications Layer

This is the top layer of Android architecture.

It contains system applications and third-party applications.

Examples:
- Phone.
- Contacts.
- Camera.
- Gallery.
- Browser.
- Messaging applications.
- Games.

Applications interact with lower layers through Android APIs and framework services.

## 11.2 Application Framework

The Application Framework provides APIs and system services used by Android applications.

Important components include:

| Component | Function |
|---|---|
| Activity Manager | Manages application activities and their lifecycle |
| Package Manager | Manages installed application packages |
| Notification Manager | Manages notifications |
| Window Manager | Manages application windows |
| View System | Provides UI components |
| Resource Manager | Manages application resources |
| Content Providers | Enable controlled data sharing between applications |

### Example

When an application displays a notification, it uses Android framework services rather than directly controlling the hardware.

## 11.3 Android Runtime (ART)

Android Runtime is responsible for executing Android applications.

Historically, Android used the **Dalvik Virtual Machine (DVM)**.

Modern Android uses **ART (Android Runtime)**.

### Dalvik Virtual Machine (DVM)

- Designed specifically for Android.
- Register-based virtual machine.
- Executed Dalvik bytecode (`.dex`).
- Each application generally ran in its own process and virtual machine instance.

### Android Runtime (ART)

ART replaced Dalvik beginning with Android 5.0.

Main functions:
- Executes application code.
- Uses compilation techniques such as AOT and JIT.
- Provides memory management.
- Supports application execution and optimization.

**Important exam point:** Dalvik is historical. Modern Android uses ART.

## 11.4 Platform Libraries

Platform libraries provide functions used by the Android framework and applications.

Examples include:
- Media libraries.
- Graphics libraries.
- SQLite database engine.
- OpenGL ES.
- Web-related libraries.
- Native C/C++ libraries.

These libraries support graphics, media, databases, and other system capabilities.

## 11.5 Linux Kernel

The Linux Kernel is the foundation of Android architecture.

It manages:
- Process scheduling.
- Memory management.
- Device drivers.
- Power management.
- Networking.
- Security mechanisms.
- Hardware communication.

Examples of device drivers:
- Camera.
- Display.
- Audio.
- Bluetooth.
- Wi-Fi.
- USB.

### Simplified Android Architecture Diagram

```text
+----------------------------------+
|           Applications           |
| Phone, Camera, Browser, Games     |
+----------------------------------+
|       Application Framework      |
| Activity, Package, View, etc.     |
+----------------------------------+
|         Android Runtime          |
|             ART                  |
+----------------------------------+
|         Platform Libraries       |
| Graphics, Media, SQLite, etc.    |
+----------------------------------+
|            Linux Kernel          |
| Drivers, Memory, Processes       |
+----------------------------------+
|             Hardware             |
+----------------------------------+
```

---

# 12. Android Package (APK) File Structure

## What is an APK?

**APK (Android Package Kit)** is the package file format used to distribute and install Android applications.

An APK is an archive containing application code, resources, metadata, and other required files.

APK files commonly have the `.apk` extension.

## Common APK Components

| Component | Description |
|---|---|
| `AndroidManifest.xml` | Application metadata, components, and permissions |
| `classes.dex` | Compiled application bytecode |
| `resources.arsc` | Compiled resource information |
| `res/` | Application resources |
| `assets/` | Additional application assets |
| `lib/` | Native libraries |
| `META-INF/` | Package signing and metadata information in applicable APK formats |

### 12.1 AndroidManifest.xml

Contains important application information, such as:
- Application package information.
- Declared permissions.
- Activities.
- Services.
- Broadcast receivers.
- Content providers.
- Application configuration.

**Security importance:** Reviewing the manifest can reveal sensitive permissions and exported application components.

### 12.2 classes.dex

Contains compiled Dalvik bytecode used by Android Runtime.

It represents the application's compiled code.

### 12.3 res/

Contains application resources, such as:
- Images.
- Layouts.
- Strings.
- Icons.
- XML resource files.

### 12.4 assets/

Contains additional application files that the developer wants to package with the application.

Examples:
- JSON files.
- HTML files.
- Fonts.
- Configuration data.
- Other static resources.

### 12.5 lib/

Contains native libraries, often organized by CPU architecture.

Examples:
- `arm64-v8a`
- `armeabi-v7a`
- `x86`
- `x86_64`

### 12.6 META-INF/

May contain package-related metadata and signing information.

Modern APK signing also uses signing schemes that store signature information outside the traditional `META-INF` structure.

## Extracting an APK

An APK is an archive, so Linux tools can inspect its contents.

```bash
unzip app_name.apk -d extracted_app
```

List the archive contents without extracting:

```bash
unzip -l app_name.apk
```

**Important:** Only analyze APKs you own or are authorized to examine.

---

# 13. Android Application Analysis

Android application analysis is the process of examining an application to understand its code, behavior, security, and possible vulnerabilities.

There are two major approaches:

1. Static Analysis.
2. Dynamic Analysis.

## 13.1 Static Analysis

Static analysis examines an application without executing it.

It can reveal:
- Source-code logic.
- Application permissions.
- API endpoints.
- Hardcoded secrets.
- Insecure configurations.
- Cryptographic weaknesses.
- Sensitive information stored in the package.

### Static Analysis Tools

| Tool | Purpose |
|---|---|
| JADX | Converts DEX bytecode into readable Java-like code |
| Apktool | Decodes and rebuilds Android APK resources |
| Android Studio | Android development and code inspection |
| Ghidra | Reverse engineering and binary analysis |
| MobSF | Automated mobile application security analysis |

### JADX

JADX is used to inspect Android application code.

It can help analysts understand:
- Application classes.
- Methods.
- API calls.
- Authentication logic.
- Data handling.

### Apktool

Apktool can decode application resources and disassemble DEX files into Smali representation.

It is useful for examining:
- Manifest information.
- XML resources.
- Smali code.
- Application structure.

### MobSF

MobSF stands for **Mobile Security Framework**.

It supports automated mobile application security analysis.

It can help identify:
- Insecure permissions.
- Potential hardcoded secrets.
- Insecure configurations.
- Code-level security issues.
- Other application risks.

## 13.2 Dynamic Analysis

Dynamic analysis examines an application while it is running.

It helps security testers understand actual application behavior.

It can reveal:
- Network communication.
- Runtime behavior.
- Data storage.
- Authentication flows.
- Permission usage.
- Runtime security weaknesses.

### Dynamic Analysis Tools

| Tool | Purpose |
|---|---|
| Android Studio | Development, debugging, and emulator testing |
| Android Emulator | Runs virtual Android devices |
| Genymotion | Android device emulation |
| Frida | Dynamic instrumentation |
| Objection | Runtime mobile application security exploration |
| Burp Suite | Intercepts and analyzes HTTP/S traffic in authorized tests |

### Frida

Frida is a dynamic instrumentation toolkit.

It allows security researchers to inspect and interact with application behavior at runtime.

### Objection

Objection is a mobile runtime exploration toolkit built on Frida.

It helps researchers examine application behavior and security controls.

### Burp Suite

Burp Suite is a web security testing platform.

In mobile testing, it can help analyze application API communication when the test device and application are configured appropriately.

## Static vs Dynamic Analysis

| Static Analysis | Dynamic Analysis |
|---|---|
| Examines code without running the app | Examines the app while running |
| Finds code-level weaknesses | Finds runtime weaknesses |
| Inspects manifest and permissions | Observes application behavior |
| Can identify hardcoded secrets | Can observe runtime data handling |
| Uses JADX and Apktool | Uses Frida and Burp Suite |

**Best practice:** Combine static and dynamic analysis because each reveals different types of security issues.

---

# 14. Common Android and Mobile Application Vulnerabilities

Mobile applications can contain security weaknesses similar to web applications, but they also face mobile-specific risks.

Important areas include:

## 14.1 Improper Credential Usage

Weak or insecure credential handling can expose accounts.

Examples:
- Hardcoded passwords.
- Weak authentication.
- Insecure session management.
- Poor password storage.

**Prevention:** Use secure authentication systems and proper credential storage.

## 14.2 Inadequate Supply Chain Security

Applications may depend on third-party libraries, SDKs, and services.

A vulnerable dependency can introduce security weaknesses.

**Prevention:**
- Keep dependencies updated.
- Verify third-party packages.
- Review software components.
- Use trusted libraries.

## 14.3 Insecure Authentication and Authorization

An application may fail to properly verify the identity or permissions of a user.

Examples:
- Weak login controls.
- Missing authorization checks.
- Insecure password reset.
- Accessing another user's information.

**Prevention:** Enforce authentication and authorization on the server side.

## 14.4 Insufficient Input and Output Validation

Applications that fail to validate input may be exposed to injection and other attacks.

**Prevention:**
- Validate inputs.
- Use parameterized queries.
- Encode output correctly.
- Avoid trusting client-side validation alone.

## 14.5 Insecure Communication

Sensitive information may be exposed if network communication is not properly protected.

Examples:
- Unencrypted HTTP.
- Incorrect TLS configuration.
- Improper certificate validation.

**Prevention:**
- Use HTTPS.
- Configure TLS correctly.
- Validate certificates.
- Avoid transmitting sensitive information over insecure connections.

## 14.6 Inadequate Privacy Controls

Applications may collect or expose more personal information than necessary.

**Prevention:**
- Request only necessary permissions.
- Minimize data collection.
- Protect sensitive data.
- Provide transparent privacy controls.

## 14.7 Insufficient Binary Protections

Applications may be vulnerable to reverse engineering, tampering, or unauthorized modification.

**Prevention:**
- Use appropriate code protection.
- Validate application integrity where needed.
- Protect sensitive server-side operations.
- Never rely on obfuscation as the only security control.

## 14.8 Security Misconfiguration

Incorrect application or server configurations can expose sensitive functionality.

Examples:
- Debugging enabled in production.
- Unnecessary exported components.
- Weak network security configuration.
- Excessive application permissions.

**Prevention:** Use secure defaults and review application configuration before release.

## 14.9 Insecure Data Storage

Sensitive data may be stored in insecure locations.

Examples:
- Plaintext passwords.
- Sensitive data in logs.
- Unprotected local databases.
- Exposed backups.
- Insecure shared preferences.

**Prevention:**
- Use Android Keystore for cryptographic key protection.
- Encrypt sensitive local data where appropriate.
- Avoid logging secrets.
- Restrict application data access.

## 14.10 Insufficient Cryptography

Weak or incorrectly implemented cryptography can expose sensitive information.

Examples:
- Weak algorithms.
- Hardcoded encryption keys.
- Improper random-number generation.
- Reused initialization values.

**Prevention:** Use modern, reviewed cryptographic libraries and secure key management.

---

# 15. Android Hacking and Security Learning Roadmap

To become an Android penetration tester, build your knowledge gradually.

## Step 1: Learn Java or Kotlin

Understand:
- Variables.
- Data types.
- Conditions.
- Loops.
- Functions.
- Classes and objects.
- Inheritance.
- Exception handling.

Java is useful for understanding many Android applications, while Kotlin is the modern preferred language for Android development.

## Step 2: Learn Android Development

Understand:
- Android Studio.
- Activities.
- Intents.
- Services.
- Application lifecycle.
- XML layouts.
- Permissions.
- Android Manifest.
- Local data storage.

## Step 3: Learn Android Application Security

Study:
- APK structure.
- Static analysis.
- Dynamic analysis.
- Authentication.
- Authorization.
- API security.
- Secure storage.
- Network security.
- Reverse engineering fundamentals.

## Step 4: Learn Security Testing Tools

Practice with:

- JADX.
- Apktool.
- MobSF.
- Frida.
- Objection.
- Burp Suite.
- Ghidra.

## Step 5: Practice in Legal Labs

Use intentionally vulnerable applications and authorized testing environments.

Examples:
- DIVA (Damn Insecure and Vulnerable App).
- OWASP mobile security learning resources.
- Android Studio Emulator.
- Hack The Box mobile security learning resources.

## Step 6: Learn API Security

Mobile applications frequently communicate with backend APIs.

Learn:
- HTTP and HTTPS.
- REST APIs.
- JSON.
- Authentication tokens.
- Session management.
- Access control.
- API authorization.
- Common API vulnerabilities.

## Step 7: Perform Authorized Assessments

Apply your knowledge to applications you own or have explicit permission to test.

Document:
- Vulnerability description.
- Evidence.
- Potential impact.
- Risk level.
- Reproduction conditions.
- Recommended remediation.

---

# 16. Important Security Concepts to Remember

| Concept | Short explanation |
|---|---|
| Wireless Network | Devices communicate without physical network cables |
| Access Point | Provides wireless network connectivity |
| SSID | Wi-Fi network name |
| BSSID | Identifier of a wireless access point |
| Monitor Mode | Allows wireless frame observation |
| Managed Mode | Normal Wi-Fi client mode |
| WEP | Obsolete wireless encryption |
| WPA | Older replacement for WEP |
| WPA2 | Wireless security using AES-based CCMP |
| WPA3 | Newer wireless security standard |
| WPS | Simplifies wireless device connection |
| SAE | WPA3-Personal authentication method |
| Handshake | Process establishing secure session keys |
| Deauthentication | Management-frame-based disconnection |
| Evil Twin | Fraudulent access point imitating a legitimate one |
| BlueJacking | Sending unsolicited Bluetooth messages |
| BlueSnarfing | Unauthorized access to Bluetooth device data |
| BlueBugging | Exploiting Bluetooth weaknesses for unauthorized access |
| SS7 | Telecommunications signaling system |
| APK | Android application package |
| DEX | Dalvik executable bytecode |
| ART | Modern Android Runtime |
| DVM | Historical Dalvik Virtual Machine |
| Static Analysis | Examining an application without running it |
| Dynamic Analysis | Examining an application while it runs |
| JADX | Android code decompiler |
| Apktool | APK resource and Smali analysis tool |
| Frida | Dynamic instrumentation toolkit |
| MobSF | Mobile application security framework |

---

# 17. Quick Summary

- **Wireless Network:** Connects devices using radio waves.
- **Wi-Fi:** Provides wireless local network connectivity.
- **Bluetooth:** Enables short-range device communication.
- **Zigbee:** Supports low-power IoT communication.
- **NFC:** Enables very short-range communication.
- **Cellular Networks:** Provide mobile voice and data services.
- **Wireless Hacking:** Examines weaknesses in wireless systems.
- **Monitor Mode:** Allows compatible adapters to observe wireless frames.
- **SSID:** Identifies the Wi-Fi network name.
- **BSSID:** Identifies a particular wireless access point.
- **WEP:** Old and insecure wireless protocol.
- **WPA:** Transitional security protocol using TKIP.
- **WPA2:** Uses AES-based CCMP in standard configurations.
- **WPA3:** Provides stronger modern Wi-Fi security.
- **WPS Attack:** Targets weaknesses in Wi-Fi Protected Setup.
- **Handshake:** Establishes session keys between a client and access point.
- **Deauthentication:** Attempts to disconnect wireless clients.
- **Evil Twin:** Fake access point imitating a legitimate network.
- **BlueJacking:** Unwanted Bluetooth messages.
- **BlueSnarfing:** Unauthorized access to Bluetooth information.
- **BlueBugging:** Exploiting Bluetooth device weaknesses.
- **SS7 Attack:** Exploits weaknesses in telecommunications signaling.
- **Android Architecture:** Consists of applications, framework, runtime, libraries, and Linux kernel.
- **APK:** Android application package.
- **DEX:** Compiled Android application bytecode.
- **ART:** Modern Android application runtime.
- **Static Analysis:** Examines application code without execution.
- **Dynamic Analysis:** Examines application behavior during execution.
- **JADX:** Decompiles Android application code.
- **Apktool:** Analyzes APK resources and Smali.
- **Frida:** Performs dynamic instrumentation.
- **MobSF:** Automates mobile application security analysis.

---

# 18. Recommended Learning Resources

1. OWASP Mobile Application Security – https://mas.owasp.org/
2. Android Developers – https://developer.android.com/
3. Aircrack-ng Documentation – https://www.aircrack-ng.org/
4. BlueZ Project – https://www.bluez.org/
5. JADX – https://github.com/skylot/jadx
6. Apktool – https://apktool.org/
7. Frida – https://frida.re/
8. MobSF – https://github.com/MobSF/Mobile-Security-Framework-MobSF
9. Hack The Box Mobile Pentesting – https://www.hackthebox.com/blog/intro-to-mobile-pentesting

---

@innovatorsemir