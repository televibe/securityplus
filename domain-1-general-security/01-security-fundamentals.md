# 🔰 Security Fundamentals

> **Domain 1.1 - Exam Weight: ~4%**  
> *Core security principles, concepts, and frameworks*

---

## 🎯 Learning Objectives

- Master the **CIA Triad** and its practical applications
- Understand **AAA Security Model** implementation
- Apply **Risk Management** frameworks in real scenarios
- Identify **Security Principles** in system design

---

## 🔑 CIA Triad - The Foundation

The **CIA Triad** is the cornerstone of information security:

```
    ┌─────────────────┐
    │   CONFIDENTIALITY   │
    │   ├─ Encryption     │
    │   ├─ Access Control │
    │   └─ Classification │
    └─────────────────┘
            │
            ▼
    ┌─────────────────┐
    │    INTEGRITY    │
    │   ├─ Hashing    │
    │   ├─ Digital Signs │
    │   └─ Checksums  │
    └─────────────────┘
            │
            ▼
    ┌─────────────────┐
    │   AVAILABILITY  │
    │   ├─ Redundancy │
    │   ├─ Load Balance │
    │   └─ Failover   │
    └─────────────────┘
```

### **🔒 Confidentiality**
*"Ensuring information is accessible only to authorized individuals"*

| Method | Implementation | Example |
|--------|----------------|---------|
| **Encryption** | AES-256, RSA | Database encryption at rest |
| **Access Controls** | RBAC, ACLs | File system permissions |
| **Data Classification** | Public, Internal, Confidential | Document labeling |
| **Steganography** | Hide data in images | Covert communications |

### **🛡️ Integrity**
*"Maintaining accuracy and completeness of data"*

| Method | Implementation | Example |
|--------|----------------|---------|
| **Hashing** | SHA-256, MD5 | File integrity verification |
| **Digital Signatures** | PKI, DSA | Code signing certificates |
| **Checksums** | CRC32, Parity bits | Network transmission |
| **Version Control** | Git, SVN | Source code integrity |

### **⚡ Availability**
*"Ensuring systems and data are accessible when needed"*

| Method | Implementation | Example |
|--------|----------------|---------|
| **Redundancy** | RAID, Clustering | Database high availability |
| **Load Balancing** | F5, HAProxy | Web server distribution |
| **Failover** | Active/Passive | Disaster recovery sites |
| **Backup & Recovery** | 3-2-1 Rule | Data protection strategy |

---

## 🔐 AAA Security Model

The **Authentication, Authorization, Accounting** framework:

```
User Request
     │
     ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│AUTHENTICATION│───▶│AUTHORIZATION│───▶│ ACCOUNTING  │
│(Who are you?)│    │(What can you│    │(What did you│
│             │    │    do?)     │    │    do?)     │
└─────────────┘    └─────────────┘    └─────────────┘
     │                    │                    │
     ▼                    ▼                    ▼
   Login                Access              Audit
  Verification          Control             Logs
```

### **🔑 Authentication Factors**

| Factor Type | Examples | Strength |
|-------------|----------|----------|
| **Something You Know** | Password, PIN, Passphrase | 🔴 Weak |
| **Something You Have** | Smart card, Token, Phone | 🟡 Medium |
| **Something You Are** | Fingerprint, Retina, Voice | 🟢 Strong |
| **Somewhere You Are** | GPS location, IP address | 🟡 Medium |
| **Something You Do** | Typing pattern, Gait | 🟢 Strong |

### **🎯 Multi-Factor Authentication (MFA)**
```
Factor 1 (Knowledge) + Factor 2 (Possession) = MFA
     Password      +      SMS Token       = 2FA
```

**🏆 Best Practices:**
- ✅ Use different factor types (not 2 passwords)
- ✅ Implement TOTP over SMS
- ✅ Consider biometric + hardware tokens
- ❌ Avoid single-factor authentication

---

## ⚖️ Risk Management Framework

Risk is calculated as: **Risk = Threat × Vulnerability × Asset Value**

### **📊 Risk Assessment Process**

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   IDENTIFY   │───▶│   ANALYZE    │───▶│   EVALUATE   │
│   Assets     │    │  Threats &   │    │    Risk      │
│ Threats &    │    │Vulnerabilities│    │   Level      │
│Vulnerabilities│    │              │    │              │
└──────────────┘    └──────────────┘    └──────────────┘
        │                   │                   │
        ▼                   ▼                   ▼
   Asset Register      Risk Analysis         Risk Matrix
```

### **🎯 Risk Treatment Strategies**

| Strategy | Definition | Example | Cost |
|----------|------------|---------|------|
| **🛡️ Mitigate** | Reduce risk likelihood/impact | Install firewall | 💰 Medium |
| **🔄 Transfer** | Shift risk to third party | Cyber insurance | 💰 Low |
| **🚫 Avoid** | Eliminate risk source | Don't use cloud | 💰💰 High |
| **✅ Accept** | Acknowledge and monitor | Accept low-risk vulnerabilities | 💰 Minimal |

### **📈 Risk Levels & Response**

```
Risk Matrix:
           LOW    MEDIUM    HIGH    CRITICAL
Impact     │        │        │        │
HIGH   ────┼────────┼────────┼────────┼────
           │ MEDIUM │  HIGH  │ CRITICAL│ CRITICAL
MEDIUM ────┼────────┼────────┼────────┼────
           │  LOW   │ MEDIUM │  HIGH   │ CRITICAL  
LOW    ────┼────────┼────────┼────────┼────
           │  LOW   │  LOW   │ MEDIUM  │  HIGH
     LOW  MEDIUM  HIGH  CRITICAL
         Likelihood →
```

---

## 🏗️ Security Principles

### **🔒 Defense in Depth (Layered Security)**

```
Internet
    │
    ▼
┌─────────────────┐  ← Perimeter Security (Firewall)
│                 │
│ ┌─────────────┐ │  ← Network Security (IDS/IPS)
│ │             │ │
│ │ ┌─────────┐ │ │  ← Host Security (Antivirus)
│ │ │   App   │ │ │  ← Application Security (WAF)
│ │ │ ┌─────┐ │ │ │  ← Data Security (Encryption)
│ │ │ │Data │ │ │ │
│ │ │ └─────┘ │ │ │
│ │ └─────────┘ │ │
│ └─────────────┘ │
└─────────────────┘
```

### **🎯 Zero Trust Model**

**Core Principle:** *"Never trust, always verify"*

```
Traditional: Trust but Verify
Zero Trust: Never Trust, Always Verify

Inside Network = Trusted ❌
Outside Network = Untrusted ❌

All Users/Devices = Untrusted ✅
Verify Every Access Request ✅
```

**🔑 Zero Trust Pillars:**
- **Identity Verification** - Multi-factor authentication
- **Device Trust** - Device compliance checking
- **Application Security** - Least privilege access
- **Data Protection** - Encryption everywhere
- **Network Segmentation** - Micro-segmentation
- **Analytics & Monitoring** - Behavioral analysis

### **🔑 Principle of Least Privilege**

```
Traditional Approach:
User → [Admin Rights] → All Resources ❌

Least Privilege:
User → [Minimum Rights] → Required Resources Only ✅

Implementation:
├── Role-Based Access Control (RBAC)
├── Just-in-Time Access (JIT)
├── Privileged Access Management (PAM)
└── Regular Access Reviews
```

---

## 🏛️ Security Frameworks

### **📋 NIST Cybersecurity Framework**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   IDENTIFY  │───▶│   PROTECT   │───▶│   DETECT    │
│             │    │             │    │             │
│ • Asset Mgmt│    │ • Access Ctrl│   │ • Anomalies │
│ • Risk Assess│   │ • Awareness  │   │ • Monitoring│
│ • Governance│    │ • Data Security│  │ • Detection │
└─────────────┘    └─────────────┘    └─────────────┘
        ▲                                     │
        │                                     ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   RECOVER   │◀───│   RESPOND   │◀───│   DETECT    │
│             │    │             │    │             │
│ • Recovery  │    │ • Response  │    │ • Events    │
│   Planning  │    │   Planning  │    │ • Analysis  │
│ • Improvements│   │ • Communications│ │ • Mitigation│
└─────────────┘    └─────────────┘    └─────────────┘
```

### **🔒 ISO 27001 Security Controls**

| Category | Controls | Examples |
|----------|----------|----------|
| **Organizational** | 37 controls | Security policies, HR security |
| **People** | 8 controls | Background verification, training |
| **Physical** | 14 controls | Physical access, equipment protection |
| **Technological** | 34 controls | Encryption, network security |

---

## 🧠 Exam Tips & Common Pitfalls

### **🎯 Key Exam Points**
- **CIA Triad** - Memorize definitions and examples
- **AAA Model** - Understand the sequence and purpose
- **Risk Formula** - Know how to calculate risk
- **Defense in Depth** - Multiple security layers
- **Zero Trust** - "Never trust, always verify"

### **⚠️ Common Mistakes**
- ❌ Confusing **Authentication** vs **Authorization**
- ❌ Mixing up risk **Mitigation** vs **Transfer**
- ❌ Forgetting that **Availability** includes performance
- ❌ Not understanding **Least Privilege** implementation

### **💡 Memory Aids**
- **CIA:** **C**lose **I**t **A**ll (Confidentiality, Integrity, Availability)
- **AAA:** **A**ll **A**ccess **A**udited (Authentication, Authorization, Accounting)
- **Risk Treatment:** **MATA** (**M**itigate, **A**void, **T**ransfer, **A**ccept)

---

## 🔍 Practice Scenarios

### **Scenario 1: Data Breach Response**
*A healthcare company discovers patient records were accessed by unauthorized users.*

**Which CIA principle was violated?** 
- ✅ Confidentiality (unauthorized access to sensitive data)

**Best risk treatment?**
- ✅ Mitigate (implement access controls, encryption)

### **Scenario 2: System Downtime**
*E-commerce website experiences 4-hour outage during Black Friday.*

**Which CIA principle was violated?**
- ✅ Availability (system not accessible to users)

**Preventive measure?**
- ✅ Implement redundancy and load balancing

---

## 📚 Quick Reference

### **Security Principles Checklist**
- [ ] **CIA Triad** - Confidentiality, Integrity, Availability
- [ ] **AAA Model** - Authentication, Authorization, Accounting  
- [ ] **Risk Management** - Identify, Analyze, Treat, Monitor
- [ ] **Defense in Depth** - Multiple security layers
- [ ] **Zero Trust** - Never trust, always verify
- [ ] **Least Privilege** - Minimum necessary access
- [ ] **Frameworks** - NIST CSF, ISO 27001

### **Key Formulas**
- **Risk = Threat × Vulnerability × Asset Value**
- **Security = Prevention + Detection + Response**
- **Defense = Multiple Layers + Monitoring + Response**

---

## 🔗 Additional Resources

- 📘 [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- 📋 [ISO/IEC 27001 Standard](https://www.iso.org/isoiec-27001-information-security.html)
- 🎯 [SANS Security Principles](https://www.sans.org/reading-room/whitepapers/basics/security-principles-practices-1697)
- 📊 [Risk Management Guide](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final)

---

*Next: [Security Controls →](02-security-controls.md)*