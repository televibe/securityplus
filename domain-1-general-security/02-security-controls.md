# 🛡️ Security Controls

> **Domain 1.2 - Exam Weight: ~4%**  
> *Administrative, Technical, and Physical security controls implementation*

---

## 🎯 Learning Objectives

- Classify security controls by **function** and **type**
- Implement **Administrative Controls** for governance
- Deploy **Technical Controls** for system protection
- Design **Physical Controls** for facility security
- Apply **Control Frameworks** in enterprise environments

---

## 📋 Security Control Classifications

Security controls are categorized by **Function** and **Implementation Type**:

### **🔄 Control Functions**

```
Security Control Functions:

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   PREVENTIVE    │    │   DETECTIVE     │    │   CORRECTIVE    │
│                 │    │                 │    │                 │
│ Stop incidents  │    │ Identify threats│    │ Fix problems    │
│ before they     │    │ and violations  │    │ and restore     │
│ occur           │    │ as they happen  │    │ normal state    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
   • Firewalls              • IDS/IPS               • Backups
   • Access Controls        • Log Monitoring        • Patch Management
   • Encryption             • Security Cameras      • Incident Response
   • Training               • Audit Trails          • System Recovery

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   DETERRENT     │    │   COMPENSATING  │    │   RECOVERY      │
│                 │    │                 │    │                 │
│ Discourage      │    │ Alternative     │    │ Restore business│
│ potential       │    │ controls when   │    │ operations      │
│ attackers       │    │ primary fails   │    │ after incident  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
   • Warning Signs          • Manual Processes      • Disaster Recovery
   • Security Guards        • Alternate Controls    • Business Continuity
   • Legal Notices          • Redundant Systems     • Data Restoration
```

### **🏗️ Control Implementation Types**

```
Control Types by Implementation:

Administrative (Management)    Technical (Logical)       Physical (Environmental)
├── Policies & Procedures     ├── Firewalls             ├── Locks & Barriers
├── Security Training         ├── Encryption            ├── Security Guards
├── Background Checks         ├── Antivirus             ├── Surveillance Systems
├── Risk Assessments          ├── Access Controls       ├── Environmental Controls
├── Incident Response Plans   ├── Intrusion Detection   ├── Secure Facilities
└── Security Awareness        └── Authentication        └── Hardware Security
```

---

## 📝 Administrative Controls (Management Controls)

**Definition:** Security measures implemented through organizational policies, procedures, and management directives.

### **🏢 Governance & Policy Framework**

```
Corporate Governance
        │
        ▼
┌─────────────────────────────────────────┐
│            SECURITY POLICY              │
│         (High-level direction)          │
└─────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────┐
│           STANDARDS                     │
│      (Mandatory requirements)           │
└─────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────┐
│           PROCEDURES                    │
│      (Step-by-step instructions)        │
└─────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────┐
│           GUIDELINES                    │
│        (Best practices)                 │
└─────────────────────────────────────────┘
```

### **👥 Human Resource Security**

| Control | Purpose | Implementation | Exam Focus |
|---------|---------|----------------|------------|
| **Background Verification** | Verify employee trustworthiness | Credit checks, criminal history, references | ⭐⭐⭐ |
| **Security Training** | Educate users on security practices | Annual training, phishing simulations | ⭐⭐⭐ |
| **Acceptable Use Policy (AUP)** | Define appropriate system usage | Email policy, internet usage, BYOD | ⭐⭐ |
| **Separation of Duties** | Prevent fraud through job rotation | No single person controls entire process | ⭐⭐⭐ |
| **Mandatory Vacations** | Detect fraud during absence | Force 2+ week consecutive vacation | ⭐⭐ |
| **Least Privilege** | Minimum necessary access | Role-based permissions, need-to-know | ⭐⭐⭐ |
| **Termination Procedures** | Secure departure process | Disable accounts, return assets, exit interview | ⭐⭐ |

### **📊 Risk Management Controls**

```
Risk Management Lifecycle:

┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   ASSESS    │───▶│    PLAN     │───▶│ IMPLEMENT   │───▶│   MONITOR   │
│             │    │             │    │             │    │             │
│• Risk Reg.  │    │• Treatment  │    │• Controls   │    │• KPIs       │
│• Impact Ana.│    │• Budget     │    │• Training   │    │• Audits     │
│• Likelihood │    │• Timeline   │    │• Testing    │    │• Reviews    │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       ▲                                                         │
       │                                                         │
       └─────────────────── FEEDBACK LOOP ◀────────────────────┘
```

### **🚨 Incident Response Framework**

```
Incident Response Process (NIST SP 800-61):

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   PREPARATION   │───▶│ DETECTION &     │───▶│  CONTAINMENT,   │
│                 │    │   ANALYSIS      │    │ ERADICATION &   │
│• IR Plan        │    │                 │    │   RECOVERY      │
│• Tools Ready    │    │• Monitor        │    │                 │
│• Team Training  │    │• Analyze        │    │• Isolate        │
│• Communication  │    │• Validate       │    │• Remove Threat  │
└─────────────────┘    └─────────────────┘    │• Restore        │
        ▲                       │             └─────────────────┘
        │                       ▼                      │
        │               ┌─────────────────┐             │
        └───────────────│ POST-INCIDENT   │◀────────────┘
                        │   ACTIVITY      │
                        │                 │
                        │• Lessons Learn  │
                        │• Report Writing │
                        │• Process Improve│
                        └─────────────────┘
```

---

## 💻 Technical Controls (Logical Controls)

**Definition:** Security measures implemented through technology, software, and hardware systems to protect digital assets.

### **🔥 Network Security Controls**

#### **Firewalls**

```
Firewall Types & Positions:

Internet
    │
    ▼
┌─────────────────┐  ← Packet Filtering Firewall
│   Perimeter     │    (Layer 3-4, Fast, Basic)
│    Firewall     │
└─────────────────┘
    │
    ▼
┌─────────────────┐  ← Stateful Inspection
│      DMZ        │    (Connection state tracking)
│ ┌─────────────┐ │
│ │Web Servers  │ │
│ └─────────────┘ │
└─────────────────┘
    │
    ▼
┌─────────────────┐  ← Next-Gen Firewall (NGFW)
│  Internal Net   │    (App awareness, IPS, DPI)
│ ┌─────────────┐ │
│ │   Hosts     │ │  ← Host-based Firewall
│ │ [Firewall]  │ │    (Per-device protection)
│ └─────────────┘ │
└─────────────────┘
```

**Firewall Rule Processing:**
```
Rule Order (Top to Bottom):
1. DENY   10.0.0.5    ANY      ANY     (Block specific host)
2. ALLOW  10.0.0.0/24 443      WEB     (Allow HTTPS to web)
3. ALLOW  10.0.0.0/24 80       WEB     (Allow HTTP to web)
4. DENY   ANY         ANY      ANY     (Default deny all)

⚠️ EXAM TIP: Rules processed top-down, first match wins!
```

#### **Intrusion Detection/Prevention Systems**

```
IDS vs IPS Comparison:

┌─────────────────────────────────────────────────────────────┐
│                    INTRUSION DETECTION (IDS)                │
├─────────────────────────────────────────────────────────────┤
│ Mode: PASSIVE (Monitor only)                                │
│ Action: DETECT and ALERT                                    │
│ Position: OUT-OF-BAND (copy of traffic)                     │
│ Impact: NO disruption to network flow                       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  INTRUSION PREVENTION (IPS)                 │
├─────────────────────────────────────────────────────────────┤
│ Mode: ACTIVE (Monitor and block)                            │
│ Action: DETECT, ALERT, and PREVENT                          │
│ Position: IN-LINE (in path of traffic)                      │
│ Impact: CAN disrupt network if misconfigured                │
└─────────────────────────────────────────────────────────────┘
```

**Detection Methods:**
- **Signature-based:** Match known attack patterns (fast, accurate for known threats)
- **Anomaly-based:** Detect deviations from baseline (catches zero-days, more false positives)
- **Behavioral-based:** Monitor user/system behavior patterns
- **Heuristic-based:** Use rules and algorithms to identify suspicious activity

### **🔐 Access Control Systems**

#### **Discretionary Access Control (DAC)**

```
DAC Model:
Owner controls access to their resources

File: budget.xlsx
Owner: Alice
    │
    ├── Bob: Read, Write
    ├── Carol: Read only
    └── Dave: No access

Advantages: Flexible, user-friendly
Disadvantages: Inconsistent, hard to manage at scale
```

#### **Mandatory Access Control (MAC)**

```
MAC Model:
System enforces access based on labels/classifications

Classification Levels:
┌─────────────────┐  ← TOP SECRET
│   Classified    │
├─────────────────┤  ← SECRET  
│     Data        │
├─────────────────┤  ← CONFIDENTIAL
│                 │
└─────────────────┘  ← UNCLASSIFIED

User Clearance ≥ Data Classification = ACCESS GRANTED
User Clearance < Data Classification = ACCESS DENIED

Advantages: High security, consistent
Disadvantages: Rigid, expensive to implement
```

#### **Role-Based Access Control (RBAC)**

```
RBAC Hierarchy:

Users ←→ Roles ←→ Permissions ←→ Objects

Example:
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    USERS    │    │    ROLES    │    │ PERMISSIONS │
├─────────────┤    ├─────────────┤    ├─────────────┤
│ Alice       │───▶│ HR Manager  │───▶│ Read HR DB  │
│ Bob         │    │             │    │ Write HR DB │
├─────────────┤    ├─────────────┤    ├─────────────┤
│ Carol       │───▶│ Accountant  │───▶│ Read Finance│
│ Dave        │    │             │    │ Write Finance│
└─────────────┘    └─────────────┘    └─────────────┘

Benefits:
✅ Scalable role management
✅ Easier user provisioning
✅ Consistent permissions
✅ Supports separation of duties
```

#### **Attribute-Based Access Control (ABAC)**

```
ABAC Dynamic Decision:

Subject Attributes + Object Attributes + Environment + Action = Decision
       │                    │               │          │
       ▼                    ▼               ▼          ▼
┌─────────────┐    ┌─────────────┐    ┌─────────┐    ┌─────────┐
│• Department │    │• Sensitivity│    │• Time   │    │• Read   │
│• Clearance  │    │• Owner      │    │• Location│   │• Write  │
│• Role       │    │• Type       │    │• Device │    │• Execute│
└─────────────┘    └─────────────┘    └─────────┘    └─────────┘
       │                    │               │          │
       └────────────────────┼───────────────┼──────────┘
                           ▼               ▼
                    ┌─────────────────────────┐
                    │    POLICY ENGINE        │
                    │                         │
                    │ IF (user.dept="HR" AND  │
                    │     file.type="employee"│
                    │     AND time="business") │
                    │ THEN ALLOW              │
                    └─────────────────────────┘
```

### **🔒 Cryptographic Controls**

#### **Encryption Types**

| Type | Key Management | Speed | Use Case | Example |
|------|----------------|-------|----------|---------|
| **Symmetric** | Shared secret key | Fast | Bulk data encryption | AES-256 |
| **Asymmetric** | Public/Private key pair | Slow | Key exchange, digital signatures | RSA, ECC |
| **Hashing** | No key (one-way) | Fast | Integrity verification | SHA-256 |

#### **Encryption Implementation**

```
Data Encryption States:

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  DATA AT REST   │    │ DATA IN TRANSIT │    │ DATA IN USE     │
│                 │    │                 │    │                 │
│• Database       │    │• Network        │    │• Memory         │
│• File System    │    │• Email          │    │• Processing     │
│• Backups        │    │• Web Traffic    │    │• RAM            │
│                 │    │                 │    │                 │
│🔐 AES-256       │    │🔐 TLS 1.3       │    │🔐 Homomorphic   │
│🔐 BitLocker     │    │🔐 IPSec         │    │🔐 Secure Enclaves│
│🔐 FileVault     │    │🔐 S/MIME        │    │🔐 Confidential  │
└─────────────────┘    └─────────────────┘    │   Computing     │
                                              └─────────────────┘
```

---

## 🏢 Physical Controls (Environmental Controls)

**Definition:** Security measures that protect physical assets, facilities, and personnel through tangible barriers and environmental protections.

### **🚪 Physical Access Controls**

#### **Perimeter Security Layers**

```
Multi-Layer Physical Security:

                    ┌─────────────────────────────────┐
                    │         PUBLIC AREA            │
                    │                                │
        ┌───────────┼─────────────────────────────────┼───────────┐
        │           │      RESTRICTED AREA           │           │
        │  ┌────────┼─────────────────────────────────┼────────┐  │
        │  │        │       CONTROLLED AREA          │        │  │
        │  │  ┌─────┼─────────────────────────────────┼─────┐  │  │
        │  │  │     │         SECURE AREA            │     │  │  │
        │  │  │ ┌───┼─────────────────────────────────┼───┐ │  │  │
        │  │  │ │   │      HIGHLY SECURE AREA        │   │ │  │  │
        │  │  │ │   └─────────────────────────────────┘   │ │  │  │
        │  │  │ └─── Server Room, Vault ─────────────────┘ │  │  │
        │  │  └────── Badge + Biometric ───────────────────┘  │  │
        │  └─────────── Badge Access ──────────────────────────┘  │
        └──────────────── Fence, Guards ──────────────────────────┘

Layer 1: Perimeter (Fence, lighting, cameras)
Layer 2: Building (Locks, guards, turnstiles)  
Layer 3: Floor/Area (Badge readers, mantraps)
Layer 4: Room (Biometrics, dual control)
Layer 5: Asset (Locked cabinets, cable locks)
```

#### **Access Control Methods**

| Method | Technology | Pros | Cons | Security Level |
|--------|------------|------|------|----------------|
| **Mechanical Locks** | Keys, tumbler pins | Simple, reliable | Key management issues | 🔴 Low |
| **Electronic Locks** | Keypad, RFID card | Audit trails, programmable | Battery dependent | 🟡 Medium |
| **Biometric Readers** | Fingerprint, iris | Hard to forge | Expensive, false rates | 🟢 High |
| **Smart Cards** | Proximity, chip | Multi-factor capable | Can be cloned/stolen | 🟡 Medium |
| **Mantraps** | Dual-door chamber | Prevents tailgating | Expensive, fire hazard | 🟢 High |

### **📹 Surveillance Systems**

#### **CCTV Implementation**

```
Camera Placement Strategy:

Building Layout:
┌─────────────────────────────────────┐
│Parking│     │🎥    Reception   🎥   │ ← Entrance monitoring
│   🎥  │Gate │      🎥               │
├───────┼─────┼─────────────────┬─────┤
│       │🎥   │    Hallway      │🎥   │ ← Chokepoint coverage
│ Lobby │     │       🎥        │     │
├───────┴─────┼─────────────────┼─────┤
│   🎥        │   Server Room   │ 🎥  │ ← Critical asset protection
│  Office     │       🎥        │     │
│   Area      │    (Interior)   │Exit │
└─────────────┴─────────────────┴─────┘

Coverage Zones:
🎥 Perimeter: Fence line, parking areas
🎥 Entrance: All entry/exit points  
🎥 Chokepoints: Hallways, stairwells
🎥 Critical Areas: Server rooms, vaults
🎥 Interior: Common areas, high-value zones
```

### **🌡️ Environmental Controls**

#### **Data Center Environmental Systems**

```
Environmental Control Systems:

┌─────────────────────────────────────────────────────────┐
│                  DATA CENTER FLOOR                      │
│                                                         │
│  🌡️ HVAC System                                        │
│  ├── Temperature: 68-72°F (20-22°C)                    │
│  ├── Humidity: 45-55% RH                               │
│  └── Air Flow: Hot/Cold aisle containment              │
│                                                         │
│  ⚡ Power Systems                                       │
│  ├── Utility Power (Primary)                           │
│  ├── UPS Systems (Short-term backup)                   │
│  ├── Generators (Long-term backup)                     │
│  └── Power Distribution Units (PDUs)                   │
│                                                         │
│  🔥 Fire Suppression                                   │
│  ├── Smoke Detection (VESDA - Very Early Smoke)        │
│  ├── Clean Agent Systems (FM-200, Halon alternatives)  │
│  ├── Pre-action Sprinklers (Dry pipe with detection)   │
│  └── Emergency Power-off (EPO) systems                 │
│                                                         │
│  💧 Water Detection                                    │
│  ├── Under-floor sensors                               │
│  ├── Above-ceiling monitors                            │
│  └── Equipment area sensors                            │
└─────────────────────────────────────────────────────────┘
```

#### **Fire Suppression Classes**

| Class | Fire Type | Suppression Agent | Data Center Use |
|-------|-----------|-------------------|-----------------|
| **Class A** | Ordinary combustibles (wood, paper) | Water, foam | 🟡 Limited use |
| **Class B** | Flammable liquids (oil, gasoline) | Foam, CO₂, dry chemical | 🟡 Limited use |
| **Class C** | Electrical fires | CO₂, clean agents, dry chemical | ✅ **Primary choice** |
| **Class D** | Combustible metals (magnesium) | Dry powder agents | ❌ Not applicable |
| **Class K** | Cooking oils and fats | Wet chemical agents | ❌ Not applicable |

**🎯 Data Center Preference:** **Clean agents** (FM-200, Halon alternatives) - don't damage equipment

---

## 🎛️ Control Implementation Strategies

### **🏗️ Defense in Depth Implementation**

```
Layered Security Control Matrix:

          │ Administrative │  Technical   │   Physical   │
          │   Controls     │   Controls   │   Controls   │
──────────┼────────────────┼──────────────┼──────────────┤
Preventive│ • Security     │ • Firewalls  │ • Locks      │
          │   Training     │ • Encryption │ • Fences     │
          │ • Policies     │ • Access     │ • Guards     │
          │               │   Controls   │              │
──────────┼────────────────┼──────────────┼──────────────┤
Detective │ • Audits       │ • IDS/IPS    │ • CCTV       │
          │ • Reviews      │ • Log        │ • Motion     │
          │ • Background   │   Monitoring │   Sensors    │
          │   Checks       │ • SIEM       │              │
──────────┼────────────────┼──────────────┼──────────────┤
Corrective│ • Incident     │ • Backups    │ • Recovery   │
          │   Response     │ • Patches    │   Sites      │
          │ • Disciplinary │ • Antivirus  │ • Redundant  │
          │   Actions      │   Updates    │   Systems    │
```

### **🔄 Control Testing & Validation**

```
Control Testing Hierarchy:

┌─────────────────┐ ← Documentation Review (Weakest)
│   EXAMINE       │   • Policies, procedures, configs
│                 │   • Low cost, limited assurance
├─────────────────┤
│   INTERVIEW     │ ← Personnel Interviews  
│                 │   • Process understanding
│                 │   • Moderate cost and assurance
├─────────────────┤
│     TEST        │ ← Functional Testing (Strongest)
│                 │   • Actual control operation
│                 │   • High cost, high assurance
└─────────────────┘

Testing Methods:
• Vulnerability Scans
• Penetration Testing  
• Configuration Reviews
• Access Control Testing
• Disaster Recovery Drills
```

---

## 🧠 Exam Tips & Common Pitfalls

### **🎯 Key Exam Concepts**

**Control Function Memory Aid: "PDDCRC"**
- **P**reventive - Block before it happens
- **D**etective - Find it when it happens  
- **D**eterrent - Scare them away
- **C**orrective - Fix the problem
- **R**ecovery - Get back to normal
- **C**ompensating - Alternative solution

**Control Type Memory Aid: "ATP"**
- **A**dministrative - People and processes
- **T**echnical - Technology solutions
- **P**hysical - Tangible barriers

### **⚠️ Common Exam Mistakes**

| Mistake | Correction | Example |
|---------|------------|---------|
| ❌ Confusing **IDS** vs **IPS** | IDS = Monitor, IPS = Block | IDS is passive, IPS is active |
| ❌ Mixing **DAC** vs **MAC** | DAC = Owner decides, MAC = System enforces | Linux permissions vs. Military classifications |
| ❌ Wrong **fire suppression** for data centers | Use **clean agents**, not water | FM-200, not sprinklers |
| ❌ Confusing **symmetric** vs **asymmetric** crypto | Symmetric = Same key, Asymmetric = Key pair | AES vs RSA |

### **💡 Quick Recognition Patterns**

**If the question mentions:**
- **"Owner decides access"** → DAC
- **"Classification levels"** → MAC  
- **"Job functions and roles"** → RBAC
- **"Multiple attributes considered"** → ABAC
- **"Monitors but doesn't block"** → IDS
- **"Can disrupt network flow"** → IPS
- **"Electrical fire in server room"** → Clean agent suppression

---

## 🔍 Practice Scenarios

### **Scenario 1: Control Selection**
*A financial institution needs to protect customer data stored in a database.*

**Question:** What combination of controls provides best protection?
- ✅ **Administrative:** Data classification policy, employee training
- ✅ **Technical:** Database encryption, access controls, audit logging  
- ✅ **Physical:** Locked server room, environmental controls

### **Scenario 2: Access Control Model**
*A hospital needs different staff levels to access patient records based on their role and patient relationship.*

**Question:** Which access control model is most appropriate?
- ✅ **ABAC** - Can consider role, patient relationship, time, location
- ❌ **RBAC** - Too rigid for dynamic healthcare scenarios
- ❌ **DAC** - Patients don't control their own medical records
- ❌ **MAC** - Not designed for healthcare workflow

### **Scenario 3: Fire Suppression**
*Data center experiences electrical fire in the server room.*

**Question:** What type of fire suppression should be used?
- ✅ **Clean agent (FM-200)** - Class C fires, no equipment damage
- ❌ **Water sprinklers** - Would destroy servers
- ❌ **Foam** - Messy, equipment damage
- ❌ **Halon** - Toxic to humans, mostly banned

---

## 📚 Quick Reference

### **Control Classifications**
```
Function:    Preventive | Detective | Corrective | Deterrent | Recovery | Compensating
Type:        Administrative | Technical | Physical
```

### **Access Control Models**
- **DAC:** Owner controls access (Linux file permissions)
- **MAC:** System enforces access (Military classifications)  
- **RBAC:** Role-based access (Job function permissions)
- **ABAC:** Attribute-based access (Dynamic, context-aware)

### **Fire Suppression for IT**
- **Class C fires** (electrical) = Clean agents (FM-200)
- **Never use water** on electrical equipment
- **Pre-action systems** delay water release

### **Crypto Quick Reference**
- **Symmetric:** Fast, bulk encryption (AES)
- **Asymmetric:** Slow, key exchange (RSA)  
- **Hashing:** Integrity verification (SHA-256)

---

## 🔗 Additional Resources

- 📘 [NIST SP 800-53 Security Controls](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- 🔒 [ISO/IEC 27002 Security Controls](https://www.iso.org/standard/75652.html)
- 🏢 [Physical Security Guidelines](https://www.sans.org/reading-room/whitepapers/physical/physical-security-101-1244)
- 🔧 [Access Control Best Practices](https://csrc.nist.gov/publications/detail/sp/800-162/final)

---

*Next: [Change Management →](03-change-management.md)*