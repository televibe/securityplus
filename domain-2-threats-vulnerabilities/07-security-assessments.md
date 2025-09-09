# 🧪 Security Assessments & Testing

> **Domain 2.4 - Exam Weight: ~4%**  
> *Penetration testing, security assessments, and testing methodologies*

---

## 🎯 Learning Objectives

- Design **Penetration Testing** methodologies and approaches
- Implement **Security Assessment** frameworks and processes
- Analyze **Testing Types** and their appropriate applications
- Apply **Rules of Engagement** and ethical considerations
- Evaluate **Assessment Results** and remediation recommendations

---

## 🔍 Security Assessment Overview

**Definition:** Systematic evaluation of an organization's security posture through various testing methodologies to identify vulnerabilities, weaknesses, and areas for improvement.

### **📊 Assessment Types Comparison**

```
Security Assessment Methodology Matrix:

                    KNOWLEDGE LEVEL
                         │
                  ZERO │ PARTIAL │ FULL
                   ┌───┼────────┼───┐
    INTRUSIVE  HIGH├───┼────────┼───┤
                   │BLACK BOX │GRAY │WHITE
                   │PEN TEST  │BOX  │BOX  │
                   │          │TEST │TEST │
               MED ├───┼────────┼───┤
                   │VULN│  RED  │CODE│
                   │SCAN│ TEAM  │REV │
                   │    │       │    │
               LOW └───┼────────┼───┘
                       │        │
                  AUTOMATED  MANUAL
                       │        │
                   SPEED & COVERAGE

Assessment Types:
• BLACK BOX: No prior knowledge, external attacker simulation
• GRAY BOX: Limited knowledge, targeted assessment
• WHITE BOX: Full knowledge, comprehensive analysis
• RED TEAM: Adversarial simulation, full attack chains
• VULNERABILITY SCAN: Automated tool-based assessment
• CODE REVIEW: Source code security analysis
```

### **🎯 Assessment Objectives & Scope**

```
Security Assessment Objectives:

COMPLIANCE OBJECTIVES:
┌─────────────────────────────────────────────────────────────┐
│ Purpose: Meet regulatory and standard requirements          │
│                                                             │
│ Common Standards:                                           │
│ ├── PCI DSS (Payment Card Industry)                        │
│ │   ├── Quarterly external scans                           │
│ │   ├── Annual penetration testing                         │
│ │   └── Internal vulnerability scans                       │
│ │                                                          │
│ ├── HIPAA (Healthcare)                                     │
│ │   ├── Security risk assessments                          │
│ │   ├── Vulnerability management                           │
│ │   └── Access control evaluations                         │
│ │                                                          │
│ ├── SOX (Sarbanes-Oxley)                                   │
│ │   ├── IT general controls testing                        │
│ │   ├── Application security reviews                       │
│ │   └── Change management assessments                      │
│ │                                                          │
│ └── ISO 27001                                              │
│     ├── Information security management                    │
│     ├── Risk assessment processes                          │
│     └── Control effectiveness testing                      │
└─────────────────────────────────────────────────────────────┘

RISK-BASED OBJECTIVES:
┌─────────────────────────────────────────────────────────────┐
│ Purpose: Identify and quantify security risks               │
│                                                             │
│ Risk Assessment Areas:                                      │
│ ├── Asset-based Risk Analysis                              │
│ │   ├── Critical asset identification                      │
│ │   ├── Threat modeling and analysis                       │
│ │   └── Impact and likelihood assessment                   │
│ │                                                          │
│ ├── Threat-based Risk Analysis                             │
│ │   ├── Threat actor capability assessment                 │
│ │   ├── Attack vector probability                          │
│ │   └── Current threat landscape evaluation                │
│ │                                                          │
│ └── Control-based Risk Analysis                            │
│     ├── Existing control effectiveness                     │
│     ├── Control gap identification                         │
│     └── Residual risk calculation                          │
└─────────────────────────────────────────────────────────────┘

TECHNICAL OBJECTIVES:
┌─────────────────────────────────────────────────────────────┐
│ Purpose: Validate security control effectiveness            │
│                                                             │
│ Technical Testing Areas:                                    │
│ ├── Network Security Validation                            │
│ │   ├── Firewall rule effectiveness                        │
│ │   ├── Network segmentation verification                  │
│ │   ├── Intrusion detection/prevention testing             │
│ │   └── Wireless security assessment                       │
│ │                                                          │
│ ├── Application Security Testing                           │
│ │   ├── Web application vulnerability scanning             │
│ │   ├── API security testing                               │
│ │   ├── Mobile application assessment                      │
│ │   └── Custom application code review                     │
│ │                                                          │
│ └── Infrastructure Security Review                         │
│     ├── Server hardening validation                        │
│     ├── Database security assessment                       │
│     ├── Cloud configuration review                         │
│     └── Endpoint security evaluation                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎭 Penetration Testing

**Definition:** Authorized simulated attack against computer systems, networks, and applications to identify security vulnerabilities that an attacker could exploit.

### **📋 Penetration Testing Methodologies**

#### **🔍 OWASP Testing Guide**

```
OWASP Web Application Security Testing Guide:

INFORMATION GATHERING:
┌─────────────────────────────────────────────────────────────┐
│ 1. Search Engine Discovery and Reconnaissance              │
│    ├── Google dorking and advanced search operators        │
│    ├── Cached pages and archived content                   │
│    ├── Metadata extraction from documents                  │
│    └── Social media and public information gathering       │
│                                                             │
│ 2. Fingerprint Web Server                                  │
│    ├── HTTP header analysis                                │
│    ├── Error page examination                              │
│    ├── Banner grabbing techniques                          │
│    └── Technology stack identification                     │
│                                                             │
│ 3. Review Web Server Metafiles                             │
│    ├── robots.txt analysis                                 │
│    ├── sitemap.xml review                                  │
│    ├── .htaccess file discovery                            │
│    └── Configuration file exposure                         │
└─────────────────────────────────────────────────────────────┘

CONFIGURATION MANAGEMENT:
┌─────────────────────────────────────────────────────────────┐
│ 1. Test Network/Infrastructure Configuration               │
│    ├── SSL/TLS configuration assessment                    │
│    ├── HTTP security headers evaluation                    │
│    ├── Administrative interface identification             │
│    └── Network architecture review                         │
│                                                             │
│ 2. Test Application Platform Configuration                 │
│    ├── Default account and password testing                │
│    ├── Directory traversal vulnerability assessment        │
│    ├── File extension handling evaluation                  │
│    └── Backup and unreferenced file discovery              │
└─────────────────────────────────────────────────────────────┘

IDENTITY MANAGEMENT:
┌─────────────────────────────────────────────────────────────┐
│ 1. Test Role Definitions                                   │
│    ├── User registration process analysis                  │
│    ├── Account provisioning and de-provisioning           │
│    ├── Role-based access control validation                │
│    └── Privilege escalation testing                        │
│                                                             │
│ 2. Test User Registration Process                          │
│    ├── Identity verification requirements                  │
│    ├── Registration data validation                        │
│    ├── Account activation mechanisms                       │
│    └── Duplicate account prevention                        │
│                                                             │
│ 3. Test Account Provisioning Process                       │
│    ├── Account creation workflow                           │
│    ├── Default privilege assignment                        │
│    ├── Account lifecycle management                        │
│    └── Administrative override capabilities                │
└─────────────────────────────────────────────────────────────┘
```

#### **🗡️ PTES (Penetration Testing Execution Standard)**

```
PTES Methodology Framework:

1. PRE-ENGAGEMENT INTERACTIONS
┌─────────────────────────────────────────────────────────────┐
│ Scope Definition:                                           │
│ ├── Target systems and networks identification             │
│ ├── Testing timeframes and schedules                       │
│ ├── Authorized testing methods and tools                   │
│ ├── Emergency contact procedures                           │
│ └── Legal and liability considerations                     │
│                                                             │
│ Rules of Engagement:                                        │
│ ├── Authorized personnel and access levels                 │
│ ├── Prohibited activities and systems                      │
│ ├── Data handling and confidentiality requirements        │
│ ├── Reporting and communication protocols                  │
│ └── Project timeline and deliverable expectations          │
└─────────────────────────────────────────────────────────────┘

2. INTELLIGENCE GATHERING
┌─────────────────────────────────────────────────────────────┐
│ OSINT (Open Source Intelligence):                          │
│ ├── Domain and subdomain enumeration                       │
│ ├── DNS record analysis and zone transfers                 │
│ ├── WHOIS database information gathering                   │
│ ├── Social media and public record research                │
│ ├── Employee information and organizational structure      │
│ └── Technology stack and vendor identification             │
│                                                             │
│ Active Reconnaissance:                                      │
│ ├── Network scanning and host discovery                    │
│ ├── Port scanning and service enumeration                  │
│ ├── Operating system and application fingerprinting       │
│ ├── Banner grabbing and version identification             │
│ └── Network topology mapping                               │
└─────────────────────────────────────────────────────────────┘

3. THREAT MODELING
┌─────────────────────────────────────────────────────────────┐
│ Business Asset Analysis:                                    │
│ ├── Critical business processes identification             │
│ ├── Data classification and sensitivity levels             │
│ ├── System dependencies and interconnections               │
│ └── Business impact assessment                             │
│                                                             │
│ Threat Actor Profiling:                                    │
│ ├── Likely attack vectors and methodologies                │
│ ├── Threat actor capabilities and motivations              │
│ ├── Historical attack patterns and trends                  │
│ └── Industry-specific threat landscape                     │
│                                                             │
│ Attack Tree Development:                                    │
│ ├── Primary attack paths identification                    │
│ ├── Alternative attack scenarios                           │
│ ├── Attack complexity and likelihood assessment            │
│ └── Potential impact and business consequences             │
└─────────────────────────────────────────────────────────────┘

4. VULNERABILITY ANALYSIS
┌─────────────────────────────────────────────────────────────┐
│ Automated Vulnerability Scanning:                          │
│ ├── Network-based vulnerability assessment                 │
│ ├── Web application security scanning                      │
│ ├── Database security evaluation                           │
│ └── Configuration compliance checking                      │
│                                                             │
│ Manual Vulnerability Assessment:                            │
│ ├── Custom application logic flaw identification           │
│ ├── Business logic vulnerability analysis                  │
│ ├── Privilege escalation path discovery                    │
│ └── Social engineering vulnerability assessment            │
└─────────────────────────────────────────────────────────────┘

5. EXPLOITATION
┌─────────────────────────────────────────────────────────────┐
│ Initial Access:                                             │
│ ├── Exploit development and customization                  │
│ ├── Payload creation and delivery                          │
│ ├── Social engineering attack execution                    │
│ └── Physical security bypass techniques                    │
│                                                             │
│ Privilege Escalation:                                       │
│ ├── Local privilege escalation exploits                    │
│ ├── Kernel exploitation techniques                         │
│ ├── Service configuration abuse                            │
│ └── Credential harvesting and password cracking            │
│                                                             │
│ Lateral Movement:                                           │
│ ├── Network pivoting and tunneling                         │
│ ├── Pass-the-hash and pass-the-ticket attacks             │
│ ├── Remote service exploitation                            │
│ └── Trust relationship abuse                               │
└─────────────────────────────────────────────────────────────┘

6. POST-EXPLOITATION
┌─────────────────────────────────────────────────────────────┐
│ Persistence Establishment:                                  │
│ ├── Backdoor installation and configuration                │
│ ├── Registry modification and startup persistence          │
│ ├── Service creation and scheduled task deployment         │
│ └── Web shell and remote access tool installation          │
│                                                             │
│ Data Collection and Exfiltration:                          │
│ ├── Sensitive data identification and classification       │
│ ├── Database enumeration and data extraction               │
│ ├── File system analysis and document collection           │
│ ├── Network share enumeration and access                   │
│ └── Covert channel establishment for data transfer         │
│                                                             │
│ Impact Assessment:                                          │
│ ├── Business process disruption potential                  │
│ ├── Data confidentiality and integrity impact              │
│ ├── System availability and performance effects            │
│ └── Regulatory and compliance implications                 │
└─────────────────────────────────────────────────────────────┘

7. REPORTING
┌─────────────────────────────────────────────────────────────┐
│ Executive Summary:                                          │
│ ├── High-level findings and risk assessment                │
│ ├── Business impact and financial implications             │
│ ├── Strategic recommendations and roadmap                  │
│ └── Compliance status and regulatory considerations        │
│                                                             │
│ Technical Report:                                           │
│ ├── Detailed vulnerability descriptions and evidence       │
│ ├── Exploitation techniques and proof-of-concept           │
│ ├── Risk ratings and CVSS scoring                          │
│ ├── Remediation recommendations and timelines              │
│ └── Appendices with technical details and screenshots      │
└─────────────────────────────────────────────────────────────┘
```

### **🎯 Penetration Testing Types**

#### **📦 Black Box Testing**

```
Black Box Penetration Testing:

CHARACTERISTICS:
┌─────────────────────────────────────────────────────────────┐
│ Knowledge Level: Zero/Minimal                               │
│ Perspective: External attacker                              │
│ Approach: Discovery-driven reconnaissance                   │
│ Timeline: Longer due to reconnaissance phase                │
│ Cost: Higher due to extended discovery activities           │
└─────────────────────────────────────────────────────────────┘

ADVANTAGES:
├── Realistic external attacker simulation
├── Unbiased assessment without internal knowledge
├── Tests external security posture comprehensively
├── Identifies information disclosure vulnerabilities
└── Validates security controls from outside perspective

DISADVANTAGES:
├── Limited time for deep technical analysis
├── May miss internal network vulnerabilities
├── Higher cost due to extended reconnaissance
├── Less comprehensive coverage of internal systems
└── Limited ability to test privilege escalation paths

TYPICAL WORKFLOW:
1. OSINT gathering and reconnaissance
2. Network scanning and service enumeration  
3. Vulnerability identification and validation
4. Exploitation and initial access attempts
5. Limited post-exploitation due to time constraints
6. Documentation and reporting of findings

Best Use Cases:
├── Internet-facing application assessments
├── External network perimeter testing
├── Regulatory compliance requirements (PCI DSS)
├── Baseline security posture evaluation
└── Pre-deployment security validation
```

#### **⚪ White Box Testing**

```
White Box Penetration Testing:

CHARACTERISTICS:
┌─────────────────────────────────────────────────────────────┐
│ Knowledge Level: Complete/Full                              │
│ Perspective: Insider with administrative access            │
│ Approach: Architecture and code analysis driven            │
│ Timeline: Shorter due to provided information               │
│ Cost: Lower due to reduced discovery activities             │
└─────────────────────────────────────────────────────────────┘

PROVIDED INFORMATION:
├── Network diagrams and topology maps
├── System configurations and documentation
├── Source code and application architecture
├── Database schemas and data flow diagrams
├── Administrative credentials and access
├── Security policies and procedures documentation
└── Previous assessment reports and findings

ADVANTAGES:
├── Comprehensive coverage of all systems and applications
├── Deep technical analysis of code and configurations
├── Efficient use of testing time and resources
├── Detailed analysis of complex attack paths
├── Thorough validation of security control effectiveness
└── Better identification of subtle logic flaws

DISADVANTAGES:
├── May not reflect realistic attacker capabilities
├── Bias towards areas where information is provided
├── Less validation of reconnaissance and discovery controls
├── May overlook social engineering vulnerabilities
└── Doesn't test information disclosure vulnerabilities

TYPICAL WORKFLOW:
1. Documentation and architecture review
2. Source code security analysis (SAST)
3. Configuration security assessment
4. Privileged network and system testing
5. Comprehensive post-exploitation simulation
6. Detailed technical analysis and reporting

Best Use Cases:
├── Internal network security assessments
├── Application security code reviews
├── Complex system architecture evaluations
├── Detailed security control validation
└── Pre-production comprehensive testing
```

#### **🔘 Gray Box Testing**

```
Gray Box Penetration Testing:

CHARACTERISTICS:
┌─────────────────────────────────────────────────────────────┐
│ Knowledge Level: Partial/Limited                            │
│ Perspective: Insider or privileged external user           │
│ Approach: Targeted assessment with focused scope           │
│ Timeline: Moderate duration                                 │
│ Cost: Balanced between black box and white box             │
└─────────────────────────────────────────────────────────────┘

PROVIDED INFORMATION:
├── Basic network information and IP ranges
├── Standard user account credentials
├── High-level system architecture overview
├── Application URLs and access methods
├── Limited documentation (user guides, etc.)
└── Basic organizational structure information

SCENARIOS:
┌─────────────────────────────────────────────────────────────┐
│ Insider Threat Simulation:                                 │
│ ├── Standard employee account compromise                   │
│ ├── Lateral movement and privilege escalation testing      │
│ ├── Data access and exfiltration capabilities             │
│ └── Internal system and application assessment             │
│                                                             │
│ Privileged User Assessment:                                 │
│ ├── Business partner or vendor access simulation           │
│ ├── Customer portal and extranet security testing          │
│ ├── Application-specific privilege escalation              │
│ └── Data boundary and access control validation            │
│                                                             │
│ Hybrid External/Internal Testing:                           │
│ ├── External reconnaissance with internal validation       │
│ ├── Phishing attack followed by internal movement          │
│ ├── VPN or remote access security assessment               │
│ └── Cloud service integration security testing             │
└─────────────────────────────────────────────────────────────┘

ADVANTAGES:
├── Balanced approach between realism and comprehensiveness
├── Efficient testing with focused scope and objectives
├── Realistic simulation of common attack scenarios
├── Good coverage of both external and internal threats
├── Cost-effective compared to full black box testing
└── Allows deep dive into specific areas of concern

Best Use Cases:
├── Insider threat risk assessments
├── Targeted application security testing
├── Post-breach impact assessments
├── Specific compliance requirement validation
└── Follow-up testing after initial black box assessment
```

---

## 🚩 Red Team Exercises

**Definition:** Adversarial simulations that emulate real-world attack scenarios using the tactics, techniques, and procedures (TTPs) of actual threat actors.

### **⚔️ Red Team vs. Penetration Testing**

```
Red Team vs Penetration Testing Comparison:

┌─────────────────────────────────────────────────────────────┐
│                    PENETRATION TESTING                      │
├─────────────────────────────────────────────────────────────┤
│ Objective: Find vulnerabilities and security weaknesses     │
│ Scope: Specific systems or applications                     │
│ Duration: Days to weeks                                     │
│ Approach: Systematic vulnerability assessment               │
│ Methodology: Standardized frameworks (OWASP, PTES)         │
│ Reporting: Technical vulnerability report                   │
│ Remediation: Fix specific vulnerabilities                   │
│ Frequency: Regular (quarterly/annually)                     │
└─────────────────────────────────────────────────────────────┘
                              vs
┌─────────────────────────────────────────────────────────────┐
│                      RED TEAM EXERCISE                      │
├─────────────────────────────────────────────────────────────┤
│ Objective: Test detection and response capabilities         │
│ Scope: Entire organization (people, process, technology)    │
│ Duration: Weeks to months                                   │
│ Approach: Realistic adversary simulation                    │
│ Methodology: Threat actor TTPs (MITRE ATT&CK)             │
│ Reporting: Strategic assessment of security program         │
│ Remediation: Improve detection, response, and processes     │
│ Frequency: Periodic (annually or as needed)                │
└─────────────────────────────────────────────────────────────┘
```

### **🎯 Red Team Methodology**

#### **📋 Attack Chain Simulation**

```
Red Team Attack Chain (MITRE ATT&CK Framework):

INITIAL ACCESS:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Spear Phishing Attachments (T1566.001)                │
│ ├── Spear Phishing Links (T1566.002)                      │
│ ├── Drive-by Compromise (T1189)                           │
│ ├── External Remote Services (T1133)                       │
│ ├── Public-Facing Application (T1190)                      │
│ └── Supply Chain Compromise (T1195)                        │
│                                                             │
│ Example Attack:                                             │
│ 1. OSINT gathering on target employees                     │
│ 2. LinkedIn and social media reconnaissance                │
│ 3. Crafted spear phishing email to IT staff               │
│ 4. Malicious attachment with custom payload                │
│ 5. Initial foothold establishment                          │
└─────────────────────────────────────────────────────────────┘

EXECUTION:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Command and Scripting Interpreter (T1059)             │
│ ├── Native API (T1106)                                     │
│ ├── Scheduled Task/Job (T1053)                             │
│ ├── System Services (T1569)                                │
│ └── User Execution (T1204)                                 │
│                                                             │
│ Example Implementation:                                     │
│ 1. PowerShell script execution                             │
│ 2. WMI command execution                                   │
│ 3. Scheduled task persistence                              │
│ 4. Service creation for persistence                        │
│ 5. Living-off-the-land techniques                          │
└─────────────────────────────────────────────────────────────┘

PERSISTENCE:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Boot or Logon Autostart Execution (T1547)             │
│ ├── Create or Modify System Process (T1543)                │
│ ├── External Remote Services (T1133)                       │
│ ├── Hijack Execution Flow (T1574)                          │
│ ├── Server Software Component (T1505)                      │
│ └── Valid Accounts (T1078)                                 │
│                                                             │
│ Example Methods:                                            │
│ 1. Registry Run key modification                           │
│ 2. Windows service creation                                │
│ 3. WMI event subscription                                  │
│ 4. DLL hijacking                                           │
│ 5. Web shell deployment                                    │
│ 6. Account creation with admin privileges                  │
└─────────────────────────────────────────────────────────────┘

PRIVILEGE ESCALATION:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Abuse Elevation Control Mechanism (T1548)             │
│ ├── Access Token Manipulation (T1134)                      │
│ ├── Boot or Logon Initialization Scripts (T1037)           │
│ ├── Exploitation for Privilege Escalation (T1068)          │
│ └── Process Injection (T1055)                              │
│                                                             │
│ Example Exploits:                                           │
│ 1. UAC bypass techniques                                   │
│ 2. Unquoted service path exploitation                      │
│ 3. Kernel exploit utilization                              │
│ 4. Token impersonation attacks                             │
│ 5. DLL injection methods                                   │
└─────────────────────────────────────────────────────────────┘

DEFENSE EVASION:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Obfuscated Files or Information (T1027)               │
│ ├── Process Injection (T1055)                              │
│ ├── Rootkit (T1014)                                        │
│ ├── Trusted Developer Utilities Proxy Execution (T1127)    │
│ └── Virtualization/Sandbox Evasion (T1497)                │
│                                                             │
│ Example Evasion:                                            │
│ 1. Code obfuscation and packing                            │
│ 2. Process hollowing techniques                            │
│ 3. Anti-VM and sandbox detection                           │
│ 4. Living-off-the-land binaries (LOLBins)                 │
│ 5. Timestomp and log evasion                              │
└─────────────────────────────────────────────────────────────┘

CREDENTIAL ACCESS:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Brute Force (T1110)                                    │
│ ├── Credentials from Password Stores (T1555)               │
│ ├── Input Capture (T1056)                                  │
│ ├── Network Sniffing (T1040)                               │
│ └── OS Credential Dumping (T1003)                          │
│                                                             │
│ Example Methods:                                            │
│ 1. Mimikatz credential extraction                          │
│ 2. Browser password harvesting                             │
│ 3. Keylogger deployment                                    │
│ 4. Network traffic capture and analysis                    │
│ 5. SAM database extraction                                 │
└─────────────────────────────────────────────────────────────┘

DISCOVERY:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Account Discovery (T1087)                              │
│ ├── Network Service Scanning (T1046)                       │
│ ├── Remote System Discovery (T1018)                        │
│ ├── System Information Discovery (T1082)                   │
│ └── System Network Configuration Discovery (T1016)         │
│                                                             │
│ Example Reconnaissance:                                     │
│ 1. Active Directory enumeration                            │
│ 2. Network scanning and host discovery                     │
│ 3. Service and application identification                  │
│ 4. System configuration analysis                           │
│ 5. Network topology mapping                                │
└─────────────────────────────────────────────────────────────┘

LATERAL MOVEMENT:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Exploitation of Remote Services (T1210)                │
│ ├── Remote Services (T1021)                                │
│ ├── Taint Shared Content (T1080)                           │
│ └── Use Alternate Authentication Material (T1550)          │
│                                                             │
│ Example Movement:                                           │
│ 1. PSExec and remote command execution                     │
│ 2. WMI remote execution                                    │
│ 3. Pass-the-hash attacks                                   │
│ 4. Golden ticket attacks                                   │
│ 5. Network share enumeration and access                    │
└─────────────────────────────────────────────────────────────┘

COLLECTION:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Archive Collected Data (T1560)                         │
│ ├── Automated Collection (T1119)                           │
│ ├── Data from Information Repositories (T1213)             │
│ ├── Data from Network Shared Drive (T1039)                 │
│ └── Screen Capture (T1113)                                 │
│                                                             │
│ Example Collection:                                         │
│ 1. File and document enumeration                           │
│ 2. Database content extraction                             │
│ 3. Email and communication harvesting                      │
│ 4. Screenshot and screen recording                         │
│ 5. Browser history and bookmark analysis                   │
└─────────────────────────────────────────────────────────────┘

EXFILTRATION:
┌─────────────────────────────────────────────────────────────┐
│ Techniques:                                                 │
│ ├── Exfiltration Over Alternative Protocol (T1048)         │
│ ├── Exfiltration Over C2 Channel (T1041)                   │
│ ├── Exfiltration Over Physical Medium (T1052)              │
│ └── Exfiltration Over Web Service (T1567)                  │
│                                                             │
│ Example Exfiltration:                                       │
│ 1. DNS tunneling for data exfiltration                     │
│ 2. HTTPS encrypted channel data transfer                   │
│ 3. Cloud storage service abuse                             │
│ 4. Email attachment data smuggling                         │
│ 5. Steganography for covert channels                       │
└─────────────────────────────────────────────────────────────┘
```

### **🎭 Red Team vs. Blue Team Exercises**

```
Purple Team Collaborative Exercise:

PURPLE TEAM APPROACH:
┌─────────────────────────────────────────────────────────────┐
│ Definition: Collaborative security exercise combining       │
│ offensive (red) and defensive (blue) capabilities          │
│                                                             │
│ Objectives:                                                 │
│ ├── Improve detection and response capabilities            │
│ ├── Validate security control effectiveness                │
│ ├── Enhance threat hunting and analysis skills             │
│ ├── Test incident response procedures                      │
│ └── Share knowledge between offensive and defensive teams  │
└─────────────────────────────────────────────────────────────┘

EXERCISE STRUCTURE:
┌─────────────────────────────────────────────────────────────┐
│ Phase 1: Planning and Preparation                          │
│ ├── Scenario development and scope definition              │
│ ├── Rules of engagement establishment                      │
│ ├── Team role assignments and responsibilities             │
│ ├── Communication protocols and escalation procedures      │
│ └── Success criteria and measurement metrics               │
│                                                             │
│ Phase 2: Execution                                         │
│ ├── Red team attack simulation                             │
│ ├── Blue team detection and response                       │
│ ├── Real-time collaboration and knowledge sharing          │
│ ├── Iterative improvement and adjustment                   │
│ └── Continuous monitoring and documentation                │
│                                                             │
│ Phase 3: Analysis and Improvement                          │
│ ├── Joint after-action review (AAR)                       │
│ ├── Detection gap identification and remediation           │
│ ├── Process improvement recommendations                     │
│ ├── Tool configuration optimization                        │
│ └── Training and awareness enhancement                     │
└─────────────────────────────────────────────────────────────┘

BENEFITS:
├── Real-time feedback and improvement
├── Enhanced collaboration between security teams
├── Practical validation of security controls
├── Improved threat detection and response capabilities
├── Knowledge transfer and skill development
└── More effective security tool utilization
```

---

## 📋 Rules of Engagement (RoE)

**Definition:** A comprehensive agreement between the testing organization and the client that defines the scope, limitations, and procedures for security testing activities.

### **📜 RoE Components**

```
Rules of Engagement Document Structure:

EXECUTIVE SUMMARY:
┌─────────────────────────────────────────────────────────────┐
│ ├── Project objectives and business justification           │
│ ├── High-level scope and approach                          │
│ ├── Key stakeholders and contact information               │
│ ├── Timeline and important milestones                      │
│ └── Legal and liability considerations summary              │
└─────────────────────────────────────────────────────────────┘

SCOPE DEFINITION:
┌─────────────────────────────────────────────────────────────┐
│ In-Scope Items:                                             │
│ ├── IP address ranges and network segments                 │
│ ├── Domain names and web applications                      │
│ ├── Physical locations and facilities                      │
│ ├── Personnel and social engineering targets               │
│ ├── Systems, applications, and services                    │
│ └── Third-party connections and cloud services             │
│                                                             │
│ Out-of-Scope Items:                                         │
│ ├── Production databases with customer data                │
│ ├── Critical business systems during peak hours            │
│ ├── Third-party partner systems                            │
│ ├── Personal devices and BYOD systems                      │
│ ├── Legacy systems without backup/recovery                 │
│ └── Systems owned by external organizations                │
└─────────────────────────────────────────────────────────────┘

AUTHORIZED ACTIVITIES:
┌─────────────────────────────────────────────────────────────┐
│ Technical Testing:                                          │
│ ├── Network scanning and enumeration                       │
│ ├── Vulnerability scanning and assessment                  │
│ ├── Web application security testing                       │
│ ├── Wireless network security assessment                   │
│ ├── Social engineering simulation (email only)             │
│ └── Physical security testing (lobby areas only)           │
│                                                             │
│ Exploitation Activities:                                    │
│ ├── Non-destructive exploit validation                     │
│ ├── Privilege escalation testing                           │
│ ├── Lateral movement simulation                            │
│ ├── Data access demonstration (metadata only)              │
│ └── Persistence mechanism testing                          │
└─────────────────────────────────────────────────────────────┘

PROHIBITED ACTIVITIES:
┌─────────────────────────────────────────────────────────────┐
│ Strictly Forbidden:                                        │
│ ├── Denial of service attacks                              │
│ ├── Data modification, deletion, or corruption             │
│ ├── Installation of backdoors or persistent access         │
│ ├── Access to personal or confidential customer data       │
│ ├── Disclosure of findings to unauthorized parties         │
│ ├── Social engineering against specific individuals        │
│ ├── Physical breaking and entering                         │
│ ├── Dumpster diving or physical theft                      │
│ └── Any illegal activities or policy violations            │
└─────────────────────────────────────────────────────────────┘

COMMUNICATION PROTOCOLS:
┌─────────────────────────────────────────────────────────────┐
│ Emergency Contacts:                                         │
│ ├── Primary client contact (24/7 availability)             │
│ ├── Technical point of contact                             │
│ ├── Legal counsel contact information                      │
│ ├── Incident response team contacts                        │
│ └── Management escalation procedures                       │
│                                                             │
│ Reporting Requirements:                                     │
│ ├── Daily status updates during active testing             │
│ ├── Immediate notification of critical findings            │
│ ├── Weekly progress reports for long engagements           │
│ ├── Emergency stop procedures and protocols                │
│ └── Final report delivery timeline and format              │
└─────────────────────────────────────────────────────────────┘

TESTING SCHEDULE:
┌─────────────────────────────────────────────────────────────┐
│ Timeline and Windows:                                       │
│ ├── Testing start and end dates                            │
│ ├── Authorized testing hours (e.g., 9 AM - 5 PM)          │
│ ├── Blackout periods and exclusions                        │
│ ├── Maintenance windows and system downtime                │
│ ├── Holiday and weekend restrictions                       │
│ └── Emergency testing suspension procedures                │
│                                                             │
│ Coordination Requirements:                                  │
│ ├── Pre-testing notification requirements                  │
│ ├── Change freeze periods                                  │
│ ├── Stakeholder availability requirements                  │
│ └── Post-testing cleanup and restoration                   │
└─────────────────────────────────────────────────────────────┘

LEGAL AND LIABILITY:
┌─────────────────────────────────────────────────────────────┐
│ Legal Protections:                                          │
│ ├── Written authorization for all testing activities       │
│ ├── Indemnification clauses and liability limitations      │
│ ├── Non-disclosure agreements and confidentiality          │
│ ├── Data handling and protection requirements              │
│ └── Compliance with applicable laws and regulations        │
│                                                             │
│ Documentation Requirements:                                 │
│ ├── Signed authorization letters                           │
│ ├── Evidence handling and chain of custody                 │
│ ├── Data retention and destruction policies                │
│ ├── Report confidentiality and distribution                │
│ └── Post-engagement data handling procedures               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🧠 Exam Tips & Common Pitfalls

### **🎯 Key Exam Concepts**

**Security Assessment Memory Aid: "PAGER"**
- **P**enetration Testing (Black/Gray/White box)
- **A**ssessment Types (Vulnerability, compliance, risk)
- **G**overnance (Rules of engagement, scope)
- **E**thical Considerations (Authorization, limits)
- **R**eporting (Executive summary, technical details)

### **⚠️ Common Exam Mistakes**

| Mistake | Correction | Key Distinguisher |
|---------|------------|-------------------|
| ❌ **Red Team = Penetration Testing** | ✅ Red Team tests detection/response | Red Team is broader, longer duration |
| ❌ **White box always better** | ✅ Each has specific use cases | Black box tests external posture |
| ❌ **Rules of Engagement optional** | ✅ RoE is legally required | Protects both parties from liability |
| ❌ **Vulnerability scan = Pen test** | ✅ Pen test includes exploitation | Scanning only identifies, doesn't exploit |

### **💡 Scenario Recognition Patterns**

**If the question mentions:**
- **"External attacker perspective"** → Black Box Testing
- **"Full system documentation provided"** → White Box Testing
- **"Standard user account provided"** → Gray Box Testing
- **"Test detection capabilities"** → Red Team Exercise
- **"MITRE ATT&CK framework"** → Red Team/Adversary Simulation
- **"Authorized activities and scope"** → Rules of Engagement
- **"PCI DSS quarterly requirement"** → Compliance-driven assessment

---

## 🔍 Practice Scenarios

### **Scenario 1: Testing Type Selection**
*A company wants to test their internet-facing web application security from the perspective of an external attacker with no prior knowledge of the system.*

**Question:** What type of testing approach is most appropriate?
- ✅ **Black Box Penetration Testing** - External perspective, no prior knowledge
- ❌ **White Box Testing** - Would provide too much internal information
- ❌ **Gray Box Testing** - Still provides some internal knowledge
- ❌ **Red Team Exercise** - Too comprehensive for single application

### **Scenario 2: Rules of Engagement**
*During a penetration test, the tester discovers they can access a database containing customer personal information.*

**Question:** What should the tester do?
- ✅ **Document the access without viewing data, notify client immediately** - Follows RoE for sensitive data
- ❌ **Extract sample data to prove impact** - Violates data protection rules
- ❌ **Continue testing other systems** - Must address critical finding immediately
- ❌ **Document in final report only** - Critical findings need immediate notification

### **Scenario 3: Assessment Objective**
*An organization needs to validate compliance with PCI DSS requirements for their payment processing systems.*

**Question:** What type of assessment is most appropriate?
- ✅ **Compliance-focused vulnerability assessment** - Specifically addresses PCI DSS requirements
- ❌ **Red Team exercise** - Too broad for specific compliance needs
- ❌ **Black box penetration test** - Doesn't focus on specific compliance controls
- ❌ **Code review only** - PCI DSS requires broader infrastructure assessment

---

## 📚 Quick Reference

### **Testing Types Comparison**
- **Black Box:** External perspective, no prior knowledge, realistic attack simulation
- **White Box:** Internal perspective, full knowledge, comprehensive coverage
- **Gray Box:** Limited knowledge, targeted assessment, balanced approach
- **Red Team:** Adversary simulation, detection testing, organizational scope

### **Assessment Methodologies**
- **OWASP:** Web application security testing guide
- **PTES:** Penetration Testing Execution Standard
- **NIST:** Risk assessment frameworks
- **MITRE ATT&CK:** Adversary tactics and techniques

### **Rules of Engagement Elements**
- **Scope:** In-scope and out-of-scope systems
- **Authorization:** Legal permission and limitations
- **Schedule:** Testing windows and restrictions
- **Communication:** Contact procedures and reporting
- **Prohibitions:** Forbidden activities and systems

---

## 🔗 Additional Resources

- 🧪 [PTES - Penetration Testing Execution Standard](http://www.pentest-standard.org/)
- 🌐 [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- ⚔️ [MITRE ATT&CK Framework](https://attack.mitre.org/)
- 📋 [NIST SP 800-115 Technical Guide to Information Security Testing](https://csrc.nist.gov/publications/detail/sp/800-115/final)

---

*Next: [Domain 3 - Enterprise Security →](../domain-3-security-architecture/08-enterprise-security.md)*