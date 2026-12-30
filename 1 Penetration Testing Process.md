![[Pasted image 20260701184600.png]]

## Pre-Engagement
The pre-engagement stage is where the main commitments, tasks, scope, limitations, and related agreements are documented in writing. During this stage, contractual documents are drawn up, and essential information is exchanged that is relevant for penetration testers and the client, depending on the type of assessment.

![[Pasted image 20260918222231.png]]

## Information Gathering
Information gathering is an essential part of any assessment. Because information, the knowledge gained from it, the conclusions we draw, and the steps we take are based on the information available. This information must be obtained from somewhere, so it is critical to know how to retrieve it and best leverage it based on our assessment goals.
![[Pasted image 20260918222303.png]]

The information we gather in advance will influence the results of the `Exploitation` stage. From this, we can see if we have collected enough or dived deep enough. Time, patience, and personal commitment all play a significant role in information gathering. This is when many penetration testers tend to jump straight into exploiting a potential vulnerability. This often fails and can lead, among other things, to a significant loss of time. Before attempting to exploit anything, we should have completed thorough information gathering, keeping detailed notes along the way, focusing on things to hone in on once we get to the exploitation stage. Most assessments are time-based, so we don't want to waste time bouncing around, which could lead to us missing something critical. Organization and patience are vital while being as thorough as possible.

## Vulnerability Assessment
The vulnerability assessment stage is divided into two areas. On the one hand, it is an approach to scan for known vulnerabilities using automated tools. On the other hand, it is analyzing for potential vulnerabilities through the information found. Many companies conduct regular vulnerability assessment audits to check their infrastructure for new known vulnerabilities and compare them with the latest entries in these tools' databases.

An analysis is more about `thinking outside the box`. We try to discover gaps and opportunities to trick the systems and applications to our advantage and gain unintended access or privileges. This requires creativity and a deep technical understanding. We must connect the various information points we obtain and understand its processes.

![[Pasted image 20260918222604.png|700]]

## Exploitation
Exploitation is the attack performed against a system or application based on the potential vulnerability discovered during our information gathering and enumeration. We use the information from the `Information Gathering` stage, analyze it in the `Vulnerability Assessment` stage, and prepare the potential attacks. Often many companies and systems use the same applications but make different decisions about their configuration. This is because the same application can often be used for various purposes, and each organization will have different objectives.

![[Pasted image 20260918222734.png]]


## Post-Exploitation
In most cases, when we exploit certain services for our purposes to gain access to the system, we usually do not obtain the highest possible privileges. Because services are typically configured in a certain way "isolated" to stop potential attackers, bypassing these restrictions is the next step we take in this stage. However, it is not always easy to escalate the privileges. After gaining in-depth knowledge about how these operating systems function, we must adapt our techniques to the particular operating system and carefully study how `Linux Privilege Escalation` and `Windows Privilege Escalation` work.
![[Pasted image 20260918222927.png]]

## Lateral Movement
Lateral movement is one of the essential components for moving through a corporate network. We can use it to overlap with other internal hosts and further escalate our privileges within the current subnet or another part of the network. However, just like `Pillaging`, the `Lateral Movement` stage requires access to at least one of the systems in the corporate network. In the Exploitation stage, the privileges gained do not play a critical role in the first instance since we can also move through the network without administrator rights.

![[Pasted image 20260918224611.png]]

## Proof-of-Concept
The `Proof-Of-Concept` (`POC`) is merely proof that a vulnerability found exists. As soon as the administrators receive our report, they will try to confirm the vulnerabilities found by reproducing them. After all, no administrator will change business-critical processes without confirming the existence of a given vulnerability. A large network may have many interoperating systems and dependencies that must be checked after making a change, which can take a considerable amount of time and money. Just because a pentester found a given flaw, it doesn't mean that the organization can easily remediate it by just changing one system, as this could negatively affect the business. Administrators must carefully test fixes to ensure no other system is negatively impacted when a change is introduced. PoCs are sent along with the documentation as part of a high-quality penetration test, allowing administrators to use them to confirm the issues themselves.

![[Pasted image 20260918224733.png]]

## Post-Engagement
The `Post-Engagement` stage also includes cleaning up the systems we exploit so that none of these systems can be exploited using our tools. For example, leaving a bind shell on a web server that does not require authentication and is easy to find will do the opposite of what we are trying to do. In this way, we endanger the network through our carelessness. Therefore, it is essential to remove all content that we have transferred to the systems during our penetration test so that the corporate network is left in the same state as before our penetration test. We also should note down any system changes, successful exploitation attempts, captured credentials, and uploaded files in the appendices of our report so our clients can cross-check this against any alerts they receive to prove that they were a result of our testing actions and not an actual attacker in the network.

In addition, we have to reconcile all our notes with the documentation we have written in the meantime to make sure we have not skipped any steps and can provide a comprehensive, well-formatted and neat report to our clients.

# Penetration Testing & Risk Management

A Penetration Test (Pentest) is an organized, authorized, and targeted attack on an IT infrastructure. Using the exact methods and techniques of real-world adversaries, penetration testers gauge the impact that specific vulnerabilities have on the confidentiality, integrity, and availability (CIA) of an organization's data.

Unlike Red Teaming—which is scenario-based and focuses on a specific end goal (e.g., accessing a CEO's inbox)—a standard penetration test aims to uncover and identify _all_ vulnerabilities within the agreed-upon scope.

Penetration testing is a critical component of corporate **Risk Management**. The goal is to identify, evaluate, and mitigate potential threats to an acceptable level. Because it is impossible to eliminate every threat, an **inherent risk** always remains even after deploying security controls. Organizations handle these risks through four primary strategies: accepting the risk, transferring it (e.g., cyber insurance), avoiding it, or mitigating it via preventative measures.

As a penetration tester, your role is that of a trusted advisor providing a momentary snapshot of the network's security posture. You provide detailed reproduction steps and remediation recommendations, but it is the client's responsibility to apply patches. During these assessments, you will likely encounter highly sensitive data (PII, credit cards). In some cases, sensitive administrative data, hardcoded credentials, and configuration paths are left exposed in plain text within local user emails stored in `/var/mail/`, making it a highly valuable target for enumeration. Maintaining the utmost privacy and strictly adhering to data protection laws when handling this information is paramount.

## Vulnerability Assessments vs. Penetration Testing

The terms are often used interchangeably, but they represent entirely different methodologies:

- **Vulnerability Assessments:** Conducted using purely automated scanning tools (e.g., Nessus, OpenVAS). These tools check systems against known issues but cannot adapt their attacks to complex or custom configurations.
    
- **Penetration Testing:** A highly tailored hybrid approach combining automated tools with extensive manual testing and validation. The execution and tool selection are adapted dynamically to the target system.
    

**Explicit Written Authorization** is the most critical prerequisite for a penetration test. Because the activities performed mirror criminal offenses, you must secure formal permission to attack the customer's assets. If the client utilizes third-party hosting (like AWS), you must confirm asset ownership during the scoping phase. While some providers like Amazon have relaxed their prior authorization policies for specific services, establishing explicit boundaries prevents legal liability.

## Testing Perspectives & Methodologies

The starting point of an engagement heavily dictates the required reconnaissance and the potential attack vectors.

**External Penetration Testing**

Testing is performed from an external perspective (as an anonymous user on the internet) to evaluate the network perimeter. The approach can range from aggressive to "stealthy/hybrid," where you actively attempt to evade IDS/IPS detection and firewall bans to test the target's defensive monitoring capabilities.

**Internal Penetration Testing** Testing is executed from within the corporate network, either after a successful external breach, as an assumed breach scenario, or by physically connecting to isolated networks. When operating within an internal Linux environment during an assumed breach, you may land in restricted shell environments where modern text editors are missing, forcing you to rely on ancient tools like `vi` to modify your exploits. Furthermore, if you discover an internal misconfiguration where a system administrator allows a low-privileged user to execute `vi` or `vim` via `sudo`, you can trivially exploit this to spawn a root shell.

**Knowledge Levels & Teaming**

The complexity and duration of a pentest depend entirely on the information provided upfront:

- **Blackbox:** Minimal information provided (only IPs/domains). Requires extensive and time-consuming reconnaissance.
    
- **Greybox:** Extended information provided (specific URLs, subnets, standard user credentials).
    
- **Whitebox:** Maximum information disclosed (source code, administrative credentials, architectural diagrams). Allows for deep, internal-view attack preparation.
    
- **Red-Teaming:** Highly adversarial. May incorporate physical security bypassing and employee social engineering.
    
- **Purple-Teaming:** A collaborative assessment where offensive testers work side-by-side with the defensive team to tune detection mechanisms in real-time.
    

### Target Environments & Scope

Penetration testing is modular. Depending on the client's needs, an assessment can cover a wide array of categories that are frequently mixed to form the final scope of engagement.

|**Infrastructure**|**Applications**|**Specialized Environments**|
|---|---|---|
|Networks|Web Applications|Cloud Architecture|
|Hosts & Servers|Mobile Applications|Internet of Things (IoT)|
|Firewalls|Application Programming Interfaces (API)|Physical Security|
|IDS / IPS|Thick Clients|Employee Social Engineering|
|Security Policies|Source Code|Third-Party Integrations|

# Legal Frameworks & Penetration Testing Compliance

As a penetration tester, your activities closely mirror those of malicious actors. The primary distinction between a lawful security assessment and a criminal offense is **explicit authorization** and strict adherence to regional laws.

Failure to comply with international and local regulations can result in severe civil penalties, criminal prosecution, and the confiscation of your hardware. Furthermore, adhering to these laws ensures the protection of individual privacy and prevents the mishandling of sensitive data you may uncover during an engagement.

## Essential Rules of Engagement (Precautionary Measures)

Before executing any commands on a target network, you must establish strict boundaries. We highly recommend adhering to this checklist for every engagement:

- **Written Consent:** Always obtain explicit, written authorization from the owner or authorized representative of the target infrastructure.
    
- **Strict Scoping:** Conduct testing _only_ within the agreed-upon scope and respect any specified limitations (e.g., restricted IP ranges, off-limits servers).
    
- **Damage Prevention:** Take proactive measures to ensure your exploits or scans do not cause denial-of-service conditions or damage the systems.
    
- **Data Privacy:** Do not access, exfiltrate, or disclose personal data obtained during testing without explicit permission. During the enumeration phase, you may discover sensitive internal communications, password reset tokens, or hardcoded credentials stored in local user files like `/var/mail/`. You must treat this information with extreme confidentiality to avoid violating privacy laws.
    
- **No Interception:** Do not intercept electronic communications (packet sniffing, MITM) without the explicit consent of at least one of the communicating parties.
    
- **Protected Health Information:** Never conduct testing on systems covered by HIPAA without specialized, explicit authorization.
    

### Global Cybersecurity Legislation Matrix

Different jurisdictions approach cybersecurity, data privacy, and copyright differently. Below is a cross-reference matrix of how various regions handle specific legal categories.

|**Legal Category**|**USA**|**Europe**|**UK**|**India**|**China**|
|---|---|---|---|---|---|
|**Data & Infrastructure Protection**|CISA|GDPR|Data Protection Act 2018|IT Act 2000|Cyber Security Law|
|**Criminalizing Unauthorized Access**|CFAA|NISD 2|Computer Misuse Act 1990|IT Act 2000|National Security Law|
|**Copyright & DRM Protection**|DMCA|Cybercrime Convention|Anti-Terrorism Law|_(Covered under IT Act)_|_(Covered under broader laws)_|
|**Interception of Communications**|ECPA|E-Privacy Directive|Human Rights Act 1998|Indian Evidence Act 1872|_(State surveillance laws)_|
|**Health Information Protection**|HIPAA|_(Covered under GDPR)_|Police and Justice Act 2006|Indian Penal Code 1860|_(Covered under Data Laws)_|
|**Children's Privacy Protection**|COPPA|_(Covered under GDPR)_|Investigatory Powers Act|DPDP Act (Proposed)|Cross-border Transfer Measures|

### Regional Law Breakdown

#### 1. United States (USA)

- **Computer Fraud and Abuse Act (CFAA):** The primary federal anti-hacking law. It criminalizes accessing a computer "without authorization" or "exceeding authorized access." Its broad language is heavily criticized, making explicit scoping critical for researchers.
    
- **Digital Millennium Copyright Act (DMCA):** Prohibits the circumvention of digital rights management (DRM), digital locks, and encryption protecting copyrighted works (software, firmware). Circumvention, even for educational research, carries penalties.
    
- **Electronic Communications Privacy Act (ECPA):** Regulates the interception of electronic communications. It is unlawful to intercept, monitor, or store communications without consent.
    
- **HIPAA & COPPA:** HIPAA heavily regulates the safeguarding and encryption of electronic healthcare records. COPPA strictly regulates the collection of data from children under 13.
    

#### 2. Europe (EU & Council of Europe)

- **General Data Protection Regulation (GDPR):** A globally impactful privacy law. It dictates how personal data of EU citizens is handled, regardless of where the processing company is located. Non-compliance penalties are massive (up to 4% of global annual revenue or €20 million).
    
- **Network and Information Systems Directive (NISD):** Requires essential digital service providers to implement stringent security measures and report incidents. This applies directly to organizations conducting penetration testing.
    
- **Cybercrime Convention (Budapest Convention):** The first international treaty aimed at fostering cooperation between nations to investigate and prosecute cybercrimes.
    
- **E-Privacy Directive:** Regulates the processing of personal data specifically within the electronic communications sector.
    

#### 3. United Kingdom (UK)

- **Computer Misuse Act 1990:** The cornerstone of UK cyber law. It criminalizes unauthorized access, unauthorized data modification, and using computers to commit fraud. It grants authorities the power to confiscate hardware used in these offenses.
    
- **Data Protection Act 2018:** The UK's implementation of GDPR principles, outlining an individual's right to access, rectify, or object to the processing of their data.
    
- **Investigatory Powers Act 2016 (IPA) & RIPA 2000:** These acts regulate the use of digital surveillance, covert investigatory techniques, and hacking by law enforcement and intelligence agencies.
    
- **Human Rights Act 1998 & Police and Justice Act 2006:** Protect fundamental freedoms (privacy, fair trial) while outlining modern criminal justice reforms, including offenses related to exploitation and organized crime.
    

#### 4. India

- **Information Technology Act 2000:** Provides legal recognition for electronic data and criminalizes hacking and unauthorized computer access.
    
- **Digital Personal Data Protection Act:** Proposed legislation focused on protecting personal data and imposing penalties for non-compliance.
    
- **Indian Evidence Act 1872 & Penal Code 1860:** Foundational legal codes that contain provisions frequently invoked in modern cybercrime and unauthorized access cases.
    

#### 5. China

- **Cyber Security Law & State Council Regulations:** Establishes the legal framework protecting critical infrastructure. It mandates specific security measures, incident reporting, and data localization.
    
- **National Security Law & Anti-Terrorism Law:** Criminalizes hacking, unauthorized access, or digital activities that threaten national security or support terrorism.
    
- **Cross-border Transfer Measures:** Strictly regulates the export of personal information and critical data. Organizations must conduct security assessments and obtain government approval before moving data out of the country.


# The Penetration Testing Process Framework

A penetration testing process represents a directed, deterministic sequence of events. Unlike stochastic processes (where outcomes are based purely on probability), a penetration test relies on deterministic actions—each state or discovery is causally dependent on the previous events and vulnerabilities you provoke or uncover.

Because every client environment has a unique infrastructure, set of expectations, and security posture, this process cannot be a rigid, step-by-step recipe. It must be a flexible playbook built on interconnected stages. These stages are iterative; discoveries deep in the network often force you to loop back to earlier information gathering phases.

## The 8 Stages of a Penetration Test

The lifecycle of an engagement is broken down into eight distinct modules. Gaps in any of these areas will disrupt the entire assessment.

### 1. Pre-Engagement

Before any technical work begins, you must educate the client, scope the assessment, and establish the legal and administrative foundation. Activities in this phase include defining:

- Non-Disclosure Agreements (NDAs).
    
- Assessment Goals and Scope (what is to be tested and what is strictly off-limits).
    
- Time Estimation and deadlines.
    
- Rules of Engagement (RoE).
    

### 2. Information Gathering (Reconnaissance)

This phase dictates the trajectory of the entire test. You systematically search for information about the target company, hardware, and software in use. The goal is to map the attack surface and uncover potential security gaps that could be leveraged for an initial foothold.

### 3. Vulnerability Assessment

Using the data acquired during reconnaissance, you evaluate the systems for potential vulnerabilities. This involves both automated scanning and manual validation to identify known software flaws, misconfigurations, and questionable application features. This stage determines the initial threat level and susceptibility of the network.

### 4. Exploitation

Armed with validated vulnerabilities, you prepare your exploit code, tools, and environment. You execute these attacks against the target vectors to compromise the systems and gain initial access (a foothold).

### 5. Post-Exploitation

Once you have successfully compromised a machine, the objective shifts to securing your access and escalating privileges.

- **Persistence:** Establishing backdoors to ensure you maintain access even if the system is modified or rebooted.
    
- **Privilege Escalation:** Hunting for misconfigurations to obtain root or SYSTEM level access. For example, both `vi` and `vim` are incredibly dangerous if a system administrator allows a low-privileged user to run them with `sudo`. Because both editors allow you to execute system commands from within the editor, you can easily spawn a root shell.
    
- **Pillaging:** Hunting for sensitive data and credentials. Reading local mail in `/var/mail/` is often one of the easiest ways to discover hidden scheduled tasks, internal paths, backup script executions, or execution errors that you can exploit for lateral movement or privilege escalation. You may also find hardcoded credentials from failing backup scripts or password reset tokens sent between users.
    
- **Living off the Land:** If you land on a legacy system, an embedded IoT device, or a highly restricted Docker container, modern tools like `vim` or `nano` will likely not be installed. You will be forced to use the original `vi` to edit configuration files or fix broken Python exploit scripts.
    

### 6. Lateral Movement

Lateral movement involves pivoting through the internal network from your initial foothold to access additional hosts at the same or higher privilege levels. This is a highly iterative stage. For instance, if you pillaged a database password from an internal web server, you use that password to access the database server, pillage more data, and push deeper into the network. When exfiltrating or moving sensitive files (like SSH keys) across these hosts, using commands like `cp -p` is vital to ensure the files retain their exact original permissions and timestamps.

### 7. Proof-of-Concept (PoC)

You must document your attack path step-by-step. The goal is to clearly illustrate how you chained multiple weaknesses together to compromise the network, allowing the client to prioritize their remediation efforts. Where feasible, you should create scripts to automate the exploitation steps so the client can easily reproduce and verify your findings.

### 8. Post-Engagement

The final stage focuses on communication, cleanup, and deliverables.

- **Cleanup:** Removing all uploaded scripts, exploit files, and backdoors to erase all traces of your actions on the client's servers.
    
- **Reporting:** Creating detailed documentation for both technical administrators and executive management to convey the severity and business impact of the vulnerabilities.
    
- **Debrief:** Holding a report walkthrough meeting or executive presentation to discuss the findings and remediation strategies.
    
- **Data Retention:** Archiving testing data according to contractual obligations and performing a retest later to verify the client's patches.
    

### Practical Example: Web Application Assessment

To internalize this methodology, here is how the 8-stage process maps directly to a standard web application penetration test:

|**Stage**|**Action Applied to Web Assessment**|
|---|---|
|**1. Pre-Engagement**|Create scoping documents, establish Rules of Engagement, and clarify objectives with the client.|
|**2. Information Gathering**|Investigate the assigned web application, identify the underlying technologies (frameworks, servers), and map out its core functionality.|
|**3. Vulnerability Assessment**|Search for known vulnerabilities in the discovered technologies and investigate custom features for logic flaws or unintended actions.|
|**4. Exploitation**|Prepare and launch exploit code against the web server based on the identified vulnerabilities to gain a reverse shell.|
|**5. Post-Exploitation**|Examine the compromised web server's internal files. Hunt for database passwords or `sudo` misconfigurations to escalate to root privileges.|
|**6. Lateral Movement**|Use the newly acquired credentials or network access to pivot from the DMZ web server to internal corporate hosts.|
|**7. Proof-of-Concept**|Write a detailed walkthrough (and potentially an automated script) proving exactly how the web vulnerability was triggered and chained.|
|**8. Post-Engagement**|Clean up any uploaded web shells, finalize the formal report, and present the findings to the client's stakeholders.|

# Penetration Testing: Pre-Engagement & Scoping

The Pre-Engagement stage is the critical preparatory phase that establishes the legal, contractual, and technical foundation of a penetration test. During this stage, the scope is strictly defined, legal boundaries are set to avoid violating laws like the Computer Misuse Act, and the client's specific objectives are aligned with the testing methodology.

The process is generally broken down into three primary interactions: the **Scoping Questionnaire**, the **Pre-Engagement Meeting**, and the **Kick-Off Meeting**.

## 1. Non-Disclosure Agreements (NDA) & Authorization

Before any technical specifics or internal network details are discussed, an NDA must be signed.

- **Unilateral NDA:** Only one party is obligated to maintain confidentiality.
    
- **Bilateral NDA:** Both parties are obligated to keep the shared information confidential. This is the standard for protecting both the client's infrastructure data and the penetration tester's proprietary methodologies.
    
- **Multilateral NDA:** Involves more than two parties (e.g., a cooperative network or an engagement involving third-party cloud hosting providers).
    

**Authorization:** You cannot accept a penetration testing contract from just anyone. To avoid severe legal consequences, you must verify that the signatory has the actual authority to authorize simulated attacks against the company. Authorized personnel typically include the CEO, CISO, CTO, CIO, VP of Internal Audit, or the Director of Information Security.

## 2. The Documentation Timeline

All documents should be reviewed by legal counsel before signing.

|**Document**|**Purpose**|**Creation Timeline**|
|---|---|---|
|**Non-Disclosure Agreement (NDA)**|Establishes legal confidentiality.|After Initial Contact|
|**Scoping Questionnaire**|Gathers preliminary target size and testing types.|Before Pre-Engagement Meeting|
|**Scoping Document**|Finalizes the exact target list (IPs, URLs, ranges).|During Pre-Engagement Meeting|
|**Penetration Testing Proposal (SoW)**|The formal contract outlining costs and scope of work.|During Pre-Engagement Meeting|
|**Rules of Engagement (RoE)**|The technical "rules" the testers must follow.|Before the Kick-Off Meeting|
|**Contractors Agreement**|Physical "get out of jail free" card.|Before the Kick-Off Meeting|

## 3. The Scoping Questionnaire

The scoping questionnaire is sent to the client to size the engagement. It defines exactly _what_ is being tested and _how_ the test will be conducted.

**Key Information Gathered:**

- **Assessment Type:** Internal vs. External, Web App, Wireless, Physical, Red Team, or Social Engineering.
    
- **Asset Count:** Number of live hosts, CIDR ranges, domains, wireless SSIDs, or web application roles.
    
- **Information Disclosure:** Black Box (no information), Grey Box (partial information like IP ranges), or White Box (full disclosure including admin credentials and architecture).
    
- **Evasiveness:** Non-evasive, fully evasive, or hybrid (starting quiet to test the client's IDS/IPS, then gradually becoming "louder").
    
- **Third-Party Hosting:** Identifying if assets are hosted on AWS, Azure, or external ISPs, which may require separate written consent.
    

## 4. Pre-Engagement Meeting & Contract (SoW) Checklist

This meeting is used to review the questionnaire, advise the client on the best testing types for their goals, and finalize the Scope of Work (SoW).

- **Scope & Limitations:** Explicitly define the target assets and identify critical production systems that must be avoided to prevent outages.
    
- **Methodologies:** Define the frameworks used (e.g., OSSTMM, OWASP).
    
- **Time Estimation:** Establish the start/end dates and daily testing windows (e.g., testing only after-hours vs. during business hours to test SOC response).
    
- **Information & Evidence Handling:** Penetration testers frequently uncover highly sensitive data, such as hardcoded credentials, password reset tokens, or confidential alerts stored in plain text within local user mail spools like `/var/mail/`. The contract must strictly define how this sensitive data is encrypted, handled, and reported.
    

## 5. Rules of Engagement (RoE)

The RoE serves as the operational manual for the penetration testers during the execution phase. It is appended to the contract and includes:

| **Section**                  | **Description**                                                                                                                     |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Personnel & Contact Info** | Full names, titles, and emergency phone numbers for both the testers and the client's escalation points.                            |
| **Scope Details**            | The exact, finalized list of IPs, CIDR ranges, and domains.                                                                         |
| **Objectives / Flags**       | Specific goals (e.g., "Attempt to access the HR database" or "Gain Domain Admin").                                                  |
| **Incident Handling**        | Protocols for halting the test if critical vulnerabilities (like unauthenticated RCE) or evidence of a prior breach are discovered. |
| **Disclaimers**              | Limitation of liability regarding accidental system damage or data loss.                                                            |

## 6. The Kick-Off Meeting

The Kick-Off meeting occurs shortly before the assessment begins. It includes the penetration testing team, client points of contact, and client technical staff (sysadmins, network engineers).

**Key Objectives:**

- Establish that standard Denial of Service (DoS) attacks are typically out of scope.
    
- Explain the emergency halt procedures. Testing is immediately paused, and a vulnerability notification is generated if a critical, actively exploitable flaw is found, or if illegal content is discovered on the network.
    
- Manage expectations regarding security alarms. The client must be informed that the test will generate logs, trigger security software, and may inadvertently lock out user accounts during password spraying or brute-forcing phases.
    

## 7. Contractors Agreement (Physical Assessments)

If the engagement includes physical security testing (e.g., lockpicking, tailgating, or dropping malicious USBs), a dedicated Contractors Agreement is mandatory.

Employees are generally not informed about physical penetration tests. If a security-aware employee catches the tester and calls law enforcement, the Contractors Agreement acts as authorization proof. It must include exact physical addresses, building names, targeted floors, room identifications, and formal notarization.

## 8. Setting Up

Once the administrative phase is complete, testers prepare their infrastructure (VMs, VPS, and toolsets) for the specific engagement parameters. When configuring attack infrastructure, it is crucial to prepare for restrictive target environments. If the engagement involves compromising legacy systems, embedded IoT devices, or highly restricted Docker containers, modern text editors like `vim` or `nano` will likely be unavailable. You must ensure proficiency with the original `vi` editor to modify exploit scripts or configuration files in these environments.

# Penetration Testing: Information Gathering & Enumeration

Information gathering is the cornerstone of any penetration test. It is a highly iterative phase that dictates the trajectory of the entire assessment. All subsequent exploitation steps rely on the accuracy and depth of the information collected here.

The enumeration process is divided into four primary categories, which must be systematically executed during every engagement.

## 1. Open-Source Intelligence (OSINT)

OSINT involves gathering publicly available information about a target company, its employees, and its digital footprint without directly interacting with the target's internal systems.

- **Target Data:** Testers scour social media, job postings, public code repositories (like GitHub), and forums (like StackOverflow). Developers frequently upload code snippets that accidentally contain hardcoded passwords, API tokens, or internal infrastructure details.
    
- **Critical Discoveries:** If highly sensitive data—such as public SSH keys or live database credentials—is discovered on the public internet at the onset of testing, it must be addressed immediately. The Incident Handling procedures defined in the Rules of Engagement (RoE) should dictate how to report these critical vulnerabilities to the client before proceeding.
    

## 2. Infrastructure Enumeration

Infrastructure enumeration maps the company’s macro-level positioning on both the internet and intranet.

- **Asset Mapping:** Utilizing active scans and DNS queries to identify name servers, mail servers, web servers, and cloud instances. This creates a master list of live IPs to compare against the contractual scope.
    
- **Defensive Profiling:** Identifying security appliances like Web Application Firewalls (WAFs) or IDS/IPS. Understanding the defensive perimeter is critical for tailoring an **Evasive Testing** strategy to bypass alarms.
    
- **Internal Positioning:** When performed from inside the network, infrastructure enumeration maps out target ranges for network-wide attacks, such as password spraying (attempting a single common password against many discovered usernames to avoid account lockouts).
    

## 3. Service Enumeration

Service enumeration interrogates the open ports discovered on the infrastructure to identify the specific applications running behind them.

- **Version Identification:** Testers grab banners and probe services to determine exact software versions.
    
- **Vulnerability Correlation:** Older service versions frequently harbor known CVEs. Administrators often leave vulnerable legacy services running because upgrading them might break critical business infrastructure, providing testers with highly reliable attack vectors.
    

## 4. Host Enumeration

Host enumeration focuses on the micro-level configurations of an individual server or workstation.

- **Configuration Analysis:** Identifying the underlying Operating System, local services, and specific misconfigurations (e.g., an internal FTP server allowing anonymous access).
    
- **Internal Security Assumptions:** Internal host enumeration often yields the highest number of vulnerabilities. Administrators frequently assume that services isolated from the internet are inherently safe, leading to lax internal security practices, unpatched software, and weak authentication requirements.
    

### 5. Pillaging (Post-Exploitation Information Gathering)

Pillaging is not a standalone stage of a penetration test; rather, it is an integral post-exploitation activity. Once a host is compromised, the tester immediately begins gathering sensitive local information to facilitate privilege escalation or lateral movement.

- **Targeting Local Mail:** A primary target for pillaging on Linux systems is the `/var/mail/` directory, which stores local user emails. Reading these files is one of the easiest ways to discover cron job execution errors, hardcoded credentials from failing backup scripts, hidden paths, or password reset tokens sent between users.
    
- **Tooling in Restricted Environments:** When pillaging legacy systems, embedded IoT devices, or highly restricted Docker containers, modern text editors like `vim` or `nano` are often unavailable. You must be proficient with the original, bare-bones `vi` editor to read sensitive files or modify exploit scripts in these environments.
    
- **Preserving Evidence:** When you find sensitive files (like SSH keys) during the pillaging phase and need to copy them to a temporary directory for exfiltration, using the `cp -p` command is vital, as it ensures the copied files retain their exact original permissions and timestamps.


# Vulnerability Assessment & Analysis

The vulnerability assessment phase takes the raw data collected during Information Gathering and subjects it to rigorous analysis. This is not merely running an automated scanner; it is a highly analytical process where you describe, diagnose, and predict security flaws based on your initial findings.

An analysis is a detailed examination of an event or process, its origin, and its impact. In penetration testing, we rely on four distinct types of analysis to make sense of our reconnaissance data:

|**Analysis Type**|**Purpose in Penetration Testing**|
|---|---|
|**Descriptive**|Defines what you are actually looking at. It describes the data set (e.g., active hosts, open ports, identified services) and helps detect anomalies or outliers in your collection phase.|
|**Diagnostic**|Clarifies the _causes_ and _effects_ of what you found. It is backward-looking—seeking to find the reasons for specific events, configurations, or system behaviors.|
|**Predictive**|Creates a model for future probabilities. By evaluating historical vulnerabilities (CVEs) against current data, you predict how a system will react to a specific attack vector.|
|**Prescriptive**|Narrows down the exact actions required to eliminate a future problem. For a penetration tester, this translates to the remediation advice provided to the client.|

## Vulnerability Research & Proof of Concepts (PoC)

Information Gathering and Vulnerability Research fall primarily under **Descriptive Analysis**. Once you identify a specific service or application version, you search for known vulnerabilities and exploits using public databases:

- CVE Details
    
- Exploit-DB
    
- Vulners
    
- Packet Storm Security
    
- NIST National Vulnerability Database
    

Once a published vulnerability is found, the process shifts to **Diagnostic and Predictive Analysis**. You must diagnose what exactly caused the vulnerability (e.g., buffer overflow, insecure deserialization) and understand how the Proof-of-Concept (PoC) code functions.

PoC exploits rarely work perfectly out of the box. You will almost always need to customize payloads, adjust offsets, or change IP addresses. If you are modifying these Python or C exploit scripts directly on a compromised legacy host or within a restricted container, modern conveniences like `vim` or `nano` will likely be unavailable, forcing you to utilize the ancient, bare-bones `vi` editor to make your adjustments.

## Deductive Reasoning: What You See vs. What You Have

You must ask precise questions about your findings, constantly reminding yourself that _what you see is not always what you have_.

**Example Scenario:**

1. **The Observation:** Nmap shows TCP port 2121 is open, but gives no banner.
    
2. **The Deduction:** TCP ports 0-1023 are standard system ports. Port 2121 is non-standard, but visually mimics TCP port 21 (FTP). Administrators often use "easy to remember" alternative ports to vaguely disguise services.
    
3. **The Validation:** You attempt a connection using Netcat or an FTP client. If the connection takes 15 seconds to respond, you diagnose the delay as a service-level configuration. You can then predictively adjust your Nmap scans using `--min-rtt-timeout 15` to successfully map the rest of the host without dropping packets.
    

## The Iterative Loop ("The Return")

If your analysis fails to uncover any exploitable vulnerabilities, you do not force an exploit—you return to the Information Gathering stage. These two stages overlap constantly. If external port scanning yields nothing, you dig deeper into OSINT. If you achieve a foothold, you might begin descriptive analysis of internal systems by reading local user emails in `/var/mail/` to discover hidden scheduled tasks, internal paths, or backup script execution errors that lead to your next vulnerability.

## Real Penetration Tests vs. Capture The Flag (CTF)

When observing CTF walkthroughs (like HTB machine write-ups), you will notice players moving rapidly between enumeration and exploitation.

- **The CTF Mindset:** Speed is prioritized over quality. The sole objective is to find the fastest path to a high-privilege flag, ignoring other weaknesses.
    
- **The Penetration Testing Mindset:** Quality and coverage have the highest priority. Your job is not just to get root; it is to expose _all_ potential weaknesses in the target environment. Overlooking a "simple" vulnerability because you were laser-focused on a complex exploit path is a fundamental failure, as a real threat actor will absolutely use that simple vector to compromise your client.

# Penetration Testing: The Exploitation Phase

The Exploitation stage bridges vulnerability discovery and access acquisition. The primary goal is to adapt identified weaknesses into actionable attack vectors to obtain a specific objective—typically an initial foothold, execution capabilities, or elevated privileges.

This phase focuses on taking Proof-of-Concept (PoC) code or known exploits and adapting them to the target environment. For example, modifying a public web exploit to execute payload code that connects back to your listener over an encrypted reverse shell.

## Attack Prioritization Framework

During the Vulnerability Assessment phase, you will often uncover multiple potential attack paths. Attempting all of them simultaneously is inefficient and increases the risk of detection or system outages. Attack vectors should be prioritized based on three core criteria:

1. **Probability of Success:** How likely the exploit is to succeed on the first attempt without triggering security defenses or failing. Tools like CVSS (https://nvd.nist.gov/vuln-metrics/cvss) scoring and the NVD (https://nvd.nist.gov/vuln-metrics/cvss) calculator assist in estimating execution reliability.
    
2. **Complexity:** The operational effort required. This measures research time, payload customization, and tool readiness. Complex attacks (like binary exploitation) require significantly more testing and environment-specific adaptation than basic configuration exploits.
    
3. **Probability of Damage:** The likelihood of crashing a service, corrupting data, or kernel panicking a host. Denial-of-Service (DoS) conditions must be avoided unless explicitly authorized in the Rules of Engagement (RoE).
    

### Personal Prioritization Scoring Matrix

You can evaluate competing vectors using a weighted scoring model to objectively choose your starting point:

|**Factor**|**Scoring Weight**|**Remote File Inclusion (RFI)**|**Buffer Overflow (BoF)**|
|---|---|---|---|
|**Probability of Success**|High = 10, Med = 5, Low = 1|10|8|
|**Complexity: Easy**|+4 to +5|4|0|
|**Complexity: Medium**|+2 to +3|0|3|
|**Complexity: Hard**|+1|0|0|
|**Probability of Damage**|High = -5, Low = 0|0|-5|
|**Total Priority Score**|_(Max 15)_|**14**|**6**|

_Verdict:_ In this scenario, the Remote File Inclusion vector is prioritized over the Buffer Overflow because it carries a near-zero risk of crashing the target daemon and requires significantly lower setup overhead.

## Exploit Preparation & Staging

Public PoC exploits found on repositories (such as Exploit-DB or GitHub) rarely function cleanly out of the box. They often contain hardcoded target offsets, specific memory addresses, or unoptimized shellcode.

- **Local Mirroring:** When dealing with high-complexity or unstable exploits, replicate the target's operating system, service versions, and configurations inside a local virtual machine. Test and fine-tune the exploit locally before firing it at the client's live infrastructure.
    
- **Payload Adaptation:** Update listener IP addresses, listening ports, and payload types (staged vs. unstaged). If editing or troubleshooting raw exploit scripts on a target system or within a resource-restricted jumpbox where modern text editors are absent, you must be comfortable using the original `vi` utility to adjust variables and syntax.
    
- **Safety vs. Communication:** If an exploit presents an unavoidable risk of service instability, pause execution and consult the client or project lead. Provide the technical context and let the stakeholder determine whether you should execute the exploit or simply document it as an unconfirmed finding. Clear communication prevents operational disruption.
    

## Transitioning to Post-Exploitation

Once initial access is confirmed via an active shell or remote execution session:

1. **Log the Execution:** Record the exact timestamp, source IP, payload used, and target port in your assessment activity log.
    
2. **Capture Proof:** Take clean terminal screenshots displaying initial context commands (`whoami`, `id`, `ip a`, `hostname`).
    
3. **Preserve File Attributes:** If copying files or dropping local enumeration scripts, use flags that preserve file attributes (such as `cp -p`) to maintain original timestamps and permission masks.
    
4. **Advance the Lifecycle:** With access established, proceed immediately to local host enumeration, pillaging (such as checking `/var/mail/` for local alerts and cron execution leaks), and internal privilege escalation.

# Post-Exploitation & Data Exfiltration

The Post-Exploitation stage begins immediately after securing a foothold on a target system. The objective shifts from external access to internal enumeration, seeking to acquire sensitive business information, maintain access, and escalate privileges.

Because you are now operating directly on the client's internal systems, every command you execute carries a higher risk of triggering endpoint defenses.

## 1. Evasive Testing & Threat Emulation

Once inside the network, avoiding detection becomes significantly more difficult. Active EDR (Endpoint Detection and Response) solutions and vigilant administrators monitor for anomalous commands (like `whoami` or `net user`).

- **Evasive:** Attempting to remain completely undetected to identify the client's monitoring blind spots.
    
- **Non-Evasive:** An intrusive, "loud" approach used when the client wants maximum vulnerability discovery regardless of alarms.
    
- **Hybrid Evasive:** Starting quietly and gradually becoming louder to test exactly when and how the client's security team (Blue Team) detects and responds to the intrusion.
    

If you are detected and your access is quarantined, the assessment is not a failure. You provide immense value by mapping out the exact attack chain, allowing the client to see what their defenses successfully stopped and where their monitoring gaps lie.

## 2. Local Information Gathering & Pillaging

Your perspective is now local. You must re-evaluate the environment from the inside out, mapping out local services, internal network routes, and employee file shares.

**Pillaging** is the targeted extraction of sensitive configuration data, scripts, password vaults, and documents stored on the compromised host.

- **Network & Configuration Analysis:** Reviewing routing tables, ARP caches, and DNS configurations to understand what other internal hosts this machine communicates with.
    
- **Policy Extrapolation:** Discovering a weak local password policy (e.g., 8 characters, no specials) allows you to accurately predict the success rate of network-wide password spraying.
    
- **Targeting Local Mail:** A high-value pillaging target on Linux systems is the `/var/mail/` directory. Reading local user emails is one of the easiest ways to discover hidden scheduled tasks, internal paths, hardcoded credentials from failing backup scripts, or password reset tokens sent between users.
    
- **Restricted Environments:** When pillaging embedded IoT devices or highly restricted Docker containers, you will likely find that modern text editors like `vim` or `nano` are missing. You must be comfortable using the original `vi` to read sensitive files or edit configurations.
    
- **Preserving Evidence:** When moving or copying sensitive files (like SSH keys) for exfiltration, use the `cp -p` command to preserve the exact original permissions and timestamps.
    

## 3. Persistence

Before digging too deeply into pillaging, you must secure your access. If your initial vector relied on an unstable exploit (such as a Buffer Overflow that risks crashing the service), establishing persistence immediately ensures you do not have to fire the dangerous exploit a second time if your connection drops. Persistence mechanisms must be flexible and tailored to the specific configurations and administrative habits of the target system.

## 4. Internal Vulnerability Assessment & Privilege Escalation

Armed with local information, you repeat the vulnerability assessment phase to find a path to `root` (Linux) or `SYSTEM` / Domain Admin (Windows).

- **Local Escalation:** Hunting for kernel vulnerabilities, weak file permissions, or binary misconfigurations. For example, if a system administrator allows a low-privileged user to run `vi` or `vim` via `sudo`, you can easily spawn a root shell by executing `:!/bin/sh` from within the editor.
    
- **Lateral Escalation:** Privilege escalation does not always happen vertically on the same machine. Pillaging the credentials of a higher-privileged user and utilizing them to log into a different internal system is also a form of escalation.
    

## 5. Data Exfiltration & Compliance

If authorized, testing data exfiltration verifies whether a company's Data Loss Prevention (DLP) or EDR systems can detect sensitive data leaving the network.

**Execution Strategy:**

Always consult the client before exfiltrating live, sensitive data. It is highly recommended to generate and exfiltrate _bogus data_ (fake credit card numbers, dummy PII) that matches the regex patterns the DLP is looking for. This proves the vulnerability exists without accepting the massive liability of housing real corporate data on your testing infrastructure.

**Evidence Collection:**

Take screenshots or screen recordings displaying your terminal with the `hostname`, `IP address`, `whoami`, and the exact path of the exfiltrated file to prove the data's origin.

**Regulatory Frameworks:**

Companies restrict exfiltration based on stringent data security regulations. Understanding what framework the client falls under dictates the severity of your findings.

|**Framework / Regulation**|**Scope & Protected Data**|
|---|---|
|**PCI-DSS**|Payment Card Industry: Protects credit card and payment account information.|
|**HIPAA**|Health Insurance Portability and Accountability Act: Protects electronic Patient Health Information (ePHI).|
|**GLBA**|Gramm-Leach-Bliley Act: Protects consumer private banking and financial information.|
|**FISMA / FedRAMP**|Federal Information Security Management Act: Protects US Government information and cloud integrations.|
|**GDPR**|General Data Protection Regulation: Protects the personal data of EU citizens.|
|**ISO / NIST / CIS**|Standardized operational cybersecurity frameworks and baseline controls.|
# Lateral Movement & Network Pivoting

Lateral movement evaluates an attacker's ability to navigate and compromise an entire corporate network following an initial breach. This stage demonstrates the true business impact of a vulnerability, illustrating how a single compromised web server could lead to network-wide ransomware deployment and severe executive liability.

- **Pivoting (Tunneling):** The initially compromised machine is weaponized as a proxy to route your attack traffic into non-routable, internal network segments that cannot be reached from the public internet.
    
- **Evasive Testing:** Internal lateral movement requires strict operational security. Attack traffic must be deliberately disguised to bypass internal network micro-segmentation, intrusion detection systems (IDS/IPS), and endpoint detection (EDR).
    

## Internal Enumeration & Vulnerability Assessment

Once you establish a pivot, the penetration testing lifecycle (Information Gathering and Vulnerability Assessment) restarts from this new internal vantage point.

- **Internal Discovery:** You must map the internal topology to identify previously hidden databases, active directory domain controllers, and employee file shares.
    
- **Vulnerability Assessment:** Internal networks typically harbor far more misconfigurations than external perimeters due to implicit trust models. Compromising a developer's account, for example, often grants broad access to internal resources.
    
- **Targeting Communications:** During this internal phase, pillaging local user emails in `/var/mail/` on newly discovered Linux hosts remains one of the fastest ways to uncover hardcoded credentials, backup script execution errors, or hidden administrative paths.
    

## Exploitation & Post-Exploitation Loop

Lateral movement systematically applies your gathered internal intelligence to compromise adjacent systems, often relying on identity theft rather than traditional software exploits.

- **Privilege Exploitation:** This phase heavily utilizes credential reuse and hash manipulation. Tools like Responder intercept NTLMv2 hashes, allowing you to perform Pass-the-Hash attacks to authenticate as an administrator across multiple machines without ever cracking the plaintext password.
    
- **Post-Exploitation Evidence:** After breaching a new internal host, you must secure access, collect local evidence, and handle all sensitive data strictly according to the Rules of Engagement.
    
- **Operational Security:** When maneuvering through internal systems or staging discovered SSH keys for exfiltration, use the `cp -p` command to preserve the exact file permissions and original timestamps, helping evade forensic detection.
    
- **Tooling Limitations:** As you pivot deeper into legacy internal servers or stripped-down containers, modern text editors like `vim` or `nano` are often unavailable; you must rely on the original, bare-bones `vi` to modify internal configurations or payloads.

# Proof-of-Concept (PoC) & Remediation Strategy

In project management, a Proof of Concept (PoC) demonstrates that a project is feasible. In the context of penetration testing, a PoC serves as undeniable proof that a vulnerability exists and can be successfully exploited. This provides developers and administrators with the evidence required to validate the issue, understand its business impact, and test their remediation efforts.

A PoC is the foundation for decision-making regarding risk mitigation. By demonstrating exactly what an attacker can achieve—such as executing the calculator application (`calc.exe`) on a Windows target—the PoC transitions a theoretical vulnerability into a proven, actionable threat.

## 1. Representations of a PoC

A PoC can take multiple forms depending on the complexity of the vulnerability and the client's needs:

- **Detailed Documentation:** A step-by-step written walkthrough detailing the exact sequence of commands and network requests required to trigger the vulnerability.
    
- **Executable Scripts:** A practical, automated script (often Python, Bash, or Ruby) that exploits the vulnerability flawlessly. This allows the client's developers to run the script and immediately see the exploit in action, making it easier to verify when the flaw has been patched.
    

## 2. The "Fighting the Script" Pitfall

Providing an automated PoC script carries a significant risk: **Target Fixation**.

When administrators or developers receive an exploit script, they often attempt to "fight the script" by modifying their systems just enough to break that specific script. However, an exploit script represents only _one_ method of triggering a vulnerability. Securing a system against a specific script does not mean the underlying vulnerability has been resolved; an attacker could simply modify their payload to bypass the narrow fix.

During the report review meeting, you must explicitly emphasize to the client that the PoC is an _example_ of the flaw, not the entirety of it. Remediation must focus on the root cause, not just the symptom.

## 3. Root Cause vs. Symptom Remediation

The ultimate goal of your PoC and documentation is to help the client see the entire picture and focus on broader, systemic issues.

- **The Password Policy Example:** If you discover a Domain Admin using the password `Password123`, the root vulnerability is not the password itself; it is the weak password policy that allowed it. If the client merely forces that single administrator to change their password, the systemic flaw remains. A proper remediation strategy enforces a high-standard password policy across the entire domain, physically preventing users from choosing weak passwords.
    
- **The Attack Chain:** During an internal assessment, demonstrating an attack chain shows how multiple low-severity flaws combine into a critical compromise. If a client only patches the final step of the chain, the preceding vulnerabilities remain open for attackers to leverage down a different path.
    

## 4. Developing and Documenting PoCs in the Field

When you are developing or documenting a PoC, your environment and tooling will heavily dictate your approach:

- **Restricted Environments:** If you are actively developing or modifying a PoC script directly on a compromised legacy host or an embedded IoT device, modern text editors will likely be missing. You must rely on the original, ubiquitous `vi` editor to write your PoC code.
    
- **Documenting Privilege Escalation:** If your PoC relies on a `sudo` misconfiguration—such as an administrator allowing a user to run `vi` or `vim` via `sudo`—your documentation must clearly outline how the editor is abused to execute system commands (like `:!/bin/sh`) to spawn a root shell.
    
- **Demonstrating Impact:** If your PoC involves demonstrating unauthorized access to sensitive files (such as SSH keys) to prove impact, you should document the use of commands like `cp -p`. This demonstrates to the client how an attacker can copy sensitive files while preserving their exact original permissions and timestamps to evade forensic detection.

# Post-Engagement & Project Closeout

The Post-Engagement stage is where the technical execution concludes and the administrative wrap-up begins. The deliverables produced here are often the only tangible evidence the client receives of your work. While the technical exploit chain might be the most exciting part for you, the client will ultimately judge the engagement's value based on the clarity of your reporting, your professionalism, and how well you handle their sensitive data.

## 1. Cleanup & Artifact Removal

Before you disconnect from the client's network, you must sanitize the environment.

- **Remove Artifacts:** Delete all uploaded tools, scripts, payloads, and backdoors. If you copied sensitive files (like SSH keys) for temporary staging or evidence collection using commands like `cp -p` to preserve their original permissions, ensure those staging directories are completely wiped.
    
- **Revert Configurations:** Remove any local admin accounts or firewall exceptions you created during testing.
    
- **Document Exceptions:** If you lose access to a host and cannot remove an artifact, or if a configuration change cannot be safely reverted, explicitly document this in the report's appendices. The client's blue team needs this context to differentiate your sanctioned artifacts from actual threat actor activity.
    

## 2. Documentation & The Final Report

Your report must cater to two entirely different audiences simultaneously: executive leadership (who care about business risk) and technical administrators (who need to fix the flaws).

A comprehensive penetration testing report generally includes:

|**Report Section**|**Purpose & Target Audience**|
|---|---|
|**Executive Summary**|A non-technical overview of the assessment, overarching risk posture, and systemic issues. Written for C-level executives and management.|
|**Attack Chain Narrative**|A high-level walkthrough detailing exactly how a full internal compromise was achieved by chaining multiple vulnerabilities together.|
|**Detailed Findings**|The core technical data. Includes risk ratings, business impact, clear remediation advice, and external references (CVEs).|
|**Steps to Reproduce**|Precise, step-by-step instructions allowing the client's IT team to manually recreate and verify the exploit.|
|**Strategic Recommendations**|Near, medium, and long-term security strategies specific to the client's environment.|
|**Appendices**|Technical dumps: target scope, OSINT data, cracked passwords, compromised accounts, and raw scan outputs.|

_Draft vs. Final:_ Deliverables are typically issued first as a **DRAFT**. This allows the client to review the content, ask for clarifications, and append management responses before the report is officially signed off and re-issued as **FINAL**.

## 3. The Report Review Meeting

Once the draft is distributed, you will hold a review meeting with the client's stakeholders and subject matter experts.

Do not read the report word-for-word. Instead, guide the conversation through the most critical findings and the overarching attack chain. Use this time to explain the broader context—for example, if you discovered a critical vulnerability because an administrator allowed a user to run `vi` with `sudo`, explain how the editor was trivially escaped to spawn a root shell, rather than just saying "update sudoers". Answer questions, provide context, and note any requested revisions.

## 4. Post-Remediation Testing & Tester Boundaries

Many engagements include a retesting phase to verify that the client has successfully applied patches.

**The Retest Report:**

You will issue an updated matrix showing the status of each finding (e.g., _Remediated_, _Partially Remediated_, or _Not Remediated_), backed by new scan data or failed exploitation attempts.

**The Auditor Boundary:** As a penetration tester, you are an impartial auditor and a trusted advisor. You must **never** perform the remediation yourself to avoid a conflict of interest. If a client asks you to fix their `sudoers` file to prevent the `sudo vi` exploit, you must decline. You provide the advice; they implement the fix.

## 5. Data Retention & Final Closeout

By the end of an engagement, your testing machines will house highly sensitive client data.

- **Secure Storage:** Industry standards (like PCI DSS) recommend retaining evidence for a specified period to assist with retesting or answer post-engagement inquiries. This data must be stored on highly secure, encrypted company drives.
    
- **Wiping Tester Systems:** Any sensitive data lingering on your active testing machine—such as hardcoded credentials or password reset tokens pulled from local user emails in `/var/mail/`—must be permanently wiped. If you need to retest the client later, spin up a fresh, dedicated virtual machine.
    
- **Project Close:** The final administrative steps involve invoicing the client and sending a post-assessment satisfaction survey.

# Penetration Testing: Practical Application & Skill Development

Theoretical knowledge is only half the battle; transitioning Tactics, Techniques, and Procedures (TTPs) into practical muscle memory is what separates a student from a professional penetration tester. Continuous hands-on practice ensures that when you interact with a live customer environment, you understand the operational impact of your actions and can execute them flawlessly.

Alongside keyboard skills, professional penetration testers must develop exceptional soft skills. The ability to write a clear email, lead a kickoff call, and defend your findings during a report walkthrough are just as critical as domain compromise. A 50-page, well-documented report with clear remediation advice will always outshine a highly technical but poorly communicated 2-page summary.

## The Practice Blueprint

To build both your offensive capabilities and your reporting skills simultaneously, you should follow a structured practice methodology. Using Hack The Box (HTB) Academy and the main platform, you can simulate realistic engagements across different difficulty tiers.

A standard practice cycle should include:

- **2x Modules** (Theory & Guided Application)
    
- **3x Retired Machines** (Guided Practice & Comparison)
    
- **5x Active Machines** (Blackbox Testing)
    
- **1x Pro Lab / Endgame** (Enterprise Network Simulation)
    

## Phase 1: Modules (Theory & Muscle Memory)

Modules familiarize you with specific technologies and attack vectors. The goal here is not just to get the flag, but to practice creating "client-ready" documentation.

**Execution Steps:**

1. Read the module and complete the guided exercises.
    
2. Restart the exercises from scratch.
    
3. Take exhaustive notes during the second playthrough.
    
4. Draft **Technical Documentation** (reproduction steps, payload specifics).
    
5. Draft **Non-Technical Documentation** (Executive summary, business impact).
    

_Training Tip:_ Use this phase to cement your understanding of foundational Linux mechanics. For example, explicitly document the difference between `vi` and `vim` in your notes, recognizing that `vim` is a modern, feature-rich editor while `vi` is ubiquitous but bare-bones.

## Phase 2: Retired Machines (Guided Practice)

Select three retired machines (e.g., two Easy, one Medium) that align with the modules you just completed. Retired machines are invaluable because you can compare your methodology against published write-ups and video walkthroughs (like Ippsec's).

**Execution Steps:**

1. Obtain the `user` and `root` flags independently.
    
2. Write your technical and non-technical documentation.
    
3. Compare your notes against official HTB write-ups or community guides.
    
4. Identify gaps in your enumeration or methodology.
    
5. Update your documentation with the missed information.
    

_Training Tip:_ This is where you refine your documentation for common privilege escalation vectors. If you compromise a box using a `sudo` misconfiguration, ensure your report clearly explains that allowing a low-privileged user to run `vi` or `vim` via `sudo` is dangerous because the user can trivially spawn a root shell by typing `:!/bin/sh` from within the editor.

## Phase 3: Active Machines (Blackbox Simulation)

Tackle five active machines (e.g., two Easy, two Medium, one Hard). Active machines have no published write-ups, forcing you to rely entirely on your own methodology, simulating a true blackbox penetration test.

**Execution Steps:**

1. Compromise the machine entirely on your own.
    
2. Draft complete technical and non-technical reports.
    
3. Have peers (both technical and non-technical) proofread your documentation to ensure clarity and lack of unnecessary jargon.
    

_Training Tip:_ Active machines simulate realistic, sometimes heavily restricted environments. You must practice surviving in limited shells where modern conveniences like `vim` or `nano` are missing, forcing you to rely entirely on the original `vi`. Additionally, build your pillaging habits here: always check `/var/mail/` for local user emails to hunt for hidden scheduled tasks or backup script execution errors. When you find sensitive files to exfiltrate as proof, practice using `cp -p` to copy them so you preserve the exact original permissions and timestamps.

## Phase 4: Pro Labs & Endgames (Enterprise Attack Chains)

Once you are comfortable compromising single hosts, transition to Pro Labs and Endgames. These environments simulate large, multi-host corporate networks (often centered around Active Directory).

- **Network Interaction:** You are no longer attacking in a vacuum. You must consider how hosts interact, capturing traffic using tools like Responder to intercept NTLMv2 hashes.
    
- **Attack Chain Reporting:** Your documentation shifts from single-host exploitation to narrative attack chains. You must document how a foothold on a web server led to lateral movement, how credentials were reused across subnets, and how the entire domain was ultimately compromised.
    
- **Team Dynamics:** If you are studying with peers, use these environments to roleplay. Have one person act as the client asking probing questions about the attack chain, while you practice defending your remediation recommendations on the spot.