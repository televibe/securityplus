# 🔄 Change Management

> **Domain 1.3 - Exam Weight: ~4%**  
> *Change control processes, documentation, and approval workflows*

---

## 🎯 Learning Objectives

- Implement **Change Control Process** for secure modifications
- Design **Change Advisory Board (CAB)** governance structure
- Apply **Configuration Management** for system baselines
- Manage **Emergency Changes** and rollback procedures
- Document **Version Control** and audit trails

---

## 📋 Change Management Overview

**Definition:** A systematic approach to dealing with change, both from the perspective of an organization and on the individual level, to ensure changes are implemented smoothly and successfully with lasting benefits.

### **🌟 Why Change Management Matters**

```
Without Change Management:
┌─────────────────────────────────────────────────────────┐
│ Uncontrolled Changes → Security Vulnerabilities         │
│ No Documentation → Troubleshooting Nightmares          │  
│ No Testing → Production Outages                        │
│ No Approval → Compliance Violations                    │
│ No Rollback Plan → Extended Downtime                   │
└─────────────────────────────────────────────────────────┘

With Change Management:
┌─────────────────────────────────────────────────────────┐
│ ✅ Controlled, Tested Changes                           │
│ ✅ Complete Documentation Trail                         │
│ ✅ Risk Assessment & Mitigation                         │
│ ✅ Stakeholder Approval & Communication                 │
│ ✅ Rollback Procedures & Recovery Plans                 │
└─────────────────────────────────────────────────────────┘
```

### **📊 Change Management Statistics**
- **70%** of outages caused by changes
- **80%** of security incidents involve configuration errors
- **60%** reduction in incidents with proper change management
- **50%** faster problem resolution with good documentation

---

## 🔄 Change Control Process

### **📋 ITIL Change Management Lifecycle**

```
Change Request Lifecycle:

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  1. REQUEST     │───▶│  2. ASSESS      │───▶│  3. AUTHORIZE   │
│                 │    │                 │    │                 │
│• Change Details │    │• Risk Analysis  │    │• CAB Review     │
│• Business Just. │    │• Impact Assess  │    │• Approval/Reject│
│• Implementation │    │• Resource Req   │    │• Schedule       │
│  Plan           │    │• Testing Plan   │    │  Assignment     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
        ▲                                             │
        │                                             ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  7. CLOSE       │◀───│  6. REVIEW      │◀───│ 4. IMPLEMENT    │
│                 │    │                 │    │                 │
│• Update CMDB    │    │• Post Implement │    │• Execute Plan   │
│• Lessons Learn  │    │  Review (PIR)   │    │• Monitor        │
│• Documentation  │    │• Success Metrics│    │• Communicate    │
│• Archive        │    │• Feedback       │    │• Document       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              ▲                        │
                              │                        ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │  ROLLBACK       │    │  5. TEST &      │
                       │  (If Needed)    │    │    VALIDATE     │
                       │                 │    │                 │
                       │• Execute        │    │• Functionality  │
                       │  Backout Plan   │    │• Performance    │
                       │• Restore State  │    │• Security       │
                       │• Investigate    │    │• User Accept    │
                       └─────────────────┘    └─────────────────┘
```

### **📝 Change Request Documentation**

#### **Essential Change Request Fields**

```
Change Request Form (CR-YYYY-NNNN):

┌─────────────────────────────────────────────────────────────┐
│                      CHANGE REQUEST                         │
├─────────────────────────────────────────────────────────────┤
│ BASIC INFORMATION                                           │
│ ├── Change ID: CR-2024-0001                                │
│ ├── Title: Implement MFA for VPN Access                    │
│ ├── Requestor: John Smith (Security Team)                  │
│ ├── Priority: High                                         │
│ ├── Category: Security Enhancement                         │
│ └── Requested Date: 2024-01-15                             │
├─────────────────────────────────────────────────────────────┤
│ BUSINESS JUSTIFICATION                                      │
│ ├── Business Need: Reduce VPN compromise risk              │
│ ├── Benefits: Enhanced security, compliance               │
│ ├── Risks if NOT implemented: Data breach, non-compliance  │
│ └── Cost: $15,000 software + 40 hours implementation       │
├─────────────────────────────────────────────────────────────┤
│ TECHNICAL DETAILS                                           │
│ ├── Systems Affected: VPN Gateway, AD, User Devices        │
│ ├── Configuration Changes: RADIUS, Group Policy            │
│ ├── Dependencies: Mobile device enrollment                 │
│ └── Testing Required: UAT, Security testing               │
├─────────────────────────────────────────────────────────────┤
│ IMPLEMENTATION PLAN                                         │
│ ├── Start Date: 2024-02-01 18:00                          │
│ ├── End Date: 2024-02-01 22:00                            │
│ ├── Maintenance Window: After hours                        │
│ ├── Resources: Security team, Network team                 │
│ └── Rollback Plan: Disable MFA, revert configs            │
├─────────────────────────────────────────────────────────────┤
│ RISK ASSESSMENT                                             │
│ ├── Risk Level: Medium                                     │
│ ├── Impact: High (All VPN users affected)                 │
│ ├── Likelihood: Low (Well-tested solution)                │
│ └── Mitigation: Staged rollout, 24/7 support              │
└─────────────────────────────────────────────────────────────┘
```

### **🎭 Change Categories & Types**

#### **Change Categories by Risk Level**

```
Change Risk Matrix:

                    LOW IMPACT    MEDIUM IMPACT    HIGH IMPACT
                         │             │             │
HIGH FREQUENCY     ┌─────┼─────┐  ┌─────┼─────┐  ┌─────┼─────┐
                   │ STANDARD  │  │  NORMAL   │  │  MAJOR    │
                   │ Changes   │  │  Changes  │  │  Changes  │
                   │           │  │           │  │           │
                   │• Pre-appr │  │• CAB      │  │• CAB +    │
                   │• Automated│  │  Review   │  │  Executive│
                   │• Low risk │  │• Testing  │  │• Extensive│
                   └───────────┘  └───────────┘  │  Testing  │
MEDIUM FREQUENCY   ┌─────┼─────┐  ┌─────┼─────┐  └───────────┘
                   │ STANDARD  │  │  NORMAL   │  ┌─────┼─────┐
                   │ Changes   │  │  Changes  │  │EMERGENCY  │
                   └───────────┘  └───────────┘  │ Changes   │
LOW FREQUENCY      ┌─────┼─────┐  ┌─────┼─────┐  │           │
                   │ MINOR     │  │  NORMAL   │  │• Post-    │
                   │ Changes   │  │  Changes  │  │  approval │
                   └───────────┘  └───────────┘  │• Critical │
                                                │  fixes    │
                                                └───────────┘
```

#### **Change Type Definitions**

| Type | Definition | Approval Process | Examples | Timeframe |
|------|------------|------------------|----------|-----------|
| **🟢 Standard** | Pre-approved, low-risk, routine | Pre-authorized | Password resets, user additions | Minutes |
| **🟡 Normal** | Regular changes requiring review | CAB approval | Software updates, config changes | Days-Weeks |
| **🔴 Major** | High-impact, significant changes | Executive + CAB | Infrastructure upgrades, new systems | Weeks-Months |
| **🚨 Emergency** | Urgent fixes for critical issues | Post-implementation approval | Security patches, system outages | Hours |

### **👥 Change Advisory Board (CAB)**

#### **CAB Structure & Roles**

```
Change Advisory Board Composition:

                    ┌─────────────────┐
                    │   CAB CHAIR     │
                    │  (IT Manager)   │
                    │                 │
                    │• Meeting Leader │
                    │• Final Decision │
                    │• Conflict Res.  │
                    └─────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  TECHNICAL  │    │  BUSINESS   │    │  SECURITY   │
│    SMEs     │    │   REPS      │    │    TEAM     │
│             │    │             │    │             │
│• Architects │    │• App Owners │    │• Security   │
│• Engineers  │    │• End Users  │    │  Review     │
│• Operations │    │• Management │    │• Compliance │
└─────────────┘    └─────────────┘    └─────────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                           ▼
                    ┌─────────────────┐
                    │  SUPPORT ROLES  │
                    │                 │
                    │• Change Manager │
                    │• CMDB Admin     │
                    │• Risk Manager   │
                    │• Compliance     │
                    └─────────────────┘
```

#### **CAB Meeting Process**

```
Weekly CAB Meeting Agenda:

1. REVIEW PREVIOUS WEEK
   ├── Post-Implementation Reviews (PIRs)
   ├── Failed changes analysis
   └── Outstanding issues

2. ASSESS NEW REQUESTS  
   ├── Risk assessment
   ├── Impact analysis
   ├── Resource allocation
   └── Schedule conflicts

3. APPROVE/REJECT/DEFER
   ├── Standard approvals
   ├── Normal change reviews
   ├── Major change evaluation
   └── Emergency change ratification

4. FORWARD SCHEDULE REVIEW
   ├── Upcoming changes
   ├── Blackout periods
   ├── Resource planning
   └── Risk mitigation

Decision Matrix:
┌─────────────────┬─────────────────┬─────────────────┐
│    APPROVE      │      DEFER      │     REJECT      │
├─────────────────┼─────────────────┼─────────────────┤
│• Low risk       │• Insufficient   │• High risk      │
│• Well planned   │  information    │• Poor planning  │
│• Resources OK   │• Resource       │• No business    │
│• Business value │  conflicts      │  justification  │
└─────────────────┴─────────────────┴─────────────────┘
```

---

## 📊 Configuration Management

### **🗃️ Configuration Management Database (CMDB)**

**Definition:** A centralized repository that acts as a data warehouse for IT installations, storing information about hardware and software assets and their relationships.

```
CMDB Relationship Model:

┌─────────────────────────────────────────────────────────────┐
│                    CONFIGURATION ITEMS (CIs)                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │  HARDWARE   │    │  SOFTWARE   │    │  SERVICES   │     │
│  │             │    │             │    │             │     │
│  │• Servers    │    │• OS         │    │• Email      │     │
│  │• Network    │    │• Apps       │    │• Database   │     │
│  │• Storage    │    │• Licenses   │    │• Web        │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
│         │                   │                   │          │
│         └───────────────────┼───────────────────┘          │
│                             │                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │ LOCATIONS   │    │   PEOPLE    │    │ DOCUMENTS   │     │
│  │             │    │             │    │             │     │
│  │• Data Ctr   │    │• Owners     │    │• Procedures │     │
│  │• Offices    │    │• Admins     │    │• Configs    │     │
│  │• Sites      │    │• Users      │    │• Contracts  │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
└─────────────────────────────────────────────────────────────┘

Relationships:
• DEPENDS ON: Service depends on servers
• PART OF: Disk is part of server  
• CONNECTED TO: Server connected to network
• LOCATED AT: Server located at data center
• OWNED BY: Application owned by business unit
```

#### **CI Attributes & Lifecycle**

```
Configuration Item Lifecycle:

┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   PLANNED   │───▶│   ORDERED   │───▶│ INSTALLED   │───▶│   ACTIVE    │
│             │    │             │    │             │    │             │
│• Budget     │    │• PO Created │    │• Received   │    │• In Prod    │
│• Approved   │    │• Delivery   │    │• Configured │    │• Monitored  │
│• Designed   │    │  Scheduled  │    │• Tested     │    │• Maintained │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
        ▲                                                       │
        │                                                       ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ DISPOSED    │◀───│  RETIRED    │◀───│  WITHDRAWN  │◀───│  INACTIVE   │
│             │    │             │    │             │    │             │
│• Data Wiped │    │• End of Life│    │• Maintenance│    │• Temp Down  │
│• Recycled   │    │• Replaced   │    │• Repair     │    │• Scheduled  │
│• Destroyed  │    │• Archived   │    │• Investigation   │  Outage    │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### **📋 Configuration Baselines**

**Definition:** An approved configuration specification for a system or component that serves as the basis for future builds, releases, and changes.

#### **Baseline Types**

```
Configuration Baseline Hierarchy:

┌─────────────────────────────────────────────────────────────┐
│                  FUNCTIONAL BASELINE                        │
│         (What the system should do)                         │
├─────────────────────────────────────────────────────────────┤
│• Business requirements                                      │
│• Functional specifications                                  │
│• Performance requirements                                   │
│• Security requirements                                      │
└─────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                  ALLOCATED BASELINE                         │
│         (How the system will do it)                         │
├─────────────────────────────────────────────────────────────┤
│• System architecture                                        │
│• Interface specifications                                   │
│• Resource allocation                                        │
│• Technology selection                                       │
└─────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                  PRODUCT BASELINE                           │
│         (Actual implementation)                             │
├─────────────────────────────────────────────────────────────┤
│• Source code                                                │
│• Configuration files                                        │
│• Installation procedures                                    │
│• Operational procedures                                     │
└─────────────────────────────────────────────────────────────┘
```

#### **Baseline Management Process**

```
Baseline Control Process:

Create Baseline → Review & Approve → Store & Protect → Monitor Changes
       │               │                  │                │
       ▼               ▼                  ▼                ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│• Document   │ │• Technical  │ │• Version    │ │• Change     │
│  Current    │ │  Review     │ │  Control    │ │  Detection  │
│  State      │ │• Security   │ │• Access     │ │• Drift      │
│• Test &     │ │  Review     │ │  Control    │ │  Analysis   │
│  Validate   │ │• Management │ │• Backup     │ │• Compliance │
│• Package    │ │  Approval   │ │• Archive    │ │  Checking   │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

Baseline Update Triggers:
• Security patches
• Software updates  
• Configuration changes
• Incident responses
• Compliance requirements
```

---

## 🚨 Emergency Change Management

### **🔥 Emergency Change Process**

**Definition:** A change that must be implemented quickly to resolve a critical incident or security vulnerability, bypassing normal change procedures.

```
Emergency Change Workflow:

Critical Incident Occurs
         │
         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   IMMEDIATE     │────▶│   IMPLEMENT     │────▶│ POST-APPROVAL   │
│   ASSESSMENT    │     │     CHANGE      │     │    PROCESS      │
│                 │     │                 │     │                 │
│• Impact Eval    │     │• Execute Fix    │     │• CAB Review     │
│• Risk Analysis  │     │• Document       │     │• Ratification   │
│• Authorization  │     │• Monitor        │     │• PIR            │
│  (Mgr/Dir)      │     │• Communicate    │     │• Lessons Learn  │
└─────────────────┘     └─────────────────┘     └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
   15-30 minutes           1-4 hours                Within 48h

Decision Criteria:
✅ System down affecting business operations
✅ Active security incident in progress  
✅ Data loss or corruption occurring
✅ Regulatory deadline missed without fix
❌ Non-critical bug fixes
❌ Enhancement requests
❌ Convenience improvements
```

### **⚡ Emergency Authorization Levels**

| Severity | Impact | Authorization Required | Max Duration | Examples |
|----------|---------|----------------------|--------------|----------|
| **🔴 Critical** | Business stopped | Director/VP | 1 hour | Production system down |
| **🟡 High** | Major degradation | Manager | 4 hours | Performance issues |
| **🟢 Medium** | Minor impact | Senior Engineer | 8 hours | Non-critical service down |

### **📋 Emergency Change Documentation**

```
Emergency Change Record Template:

┌─────────────────────────────────────────────────────────────┐
│                  EMERGENCY CHANGE RECORD                    │
├─────────────────────────────────────────────────────────────┤
│ INCIDENT INFORMATION                                        │
│ ├── Incident ID: INC-2024-0015                             │
│ ├── Severity: Critical                                     │
│ ├── Business Impact: E-commerce site completely down       │
│ ├── Financial Impact: $10,000/hour revenue loss           │
│ └── Detected: 2024-01-15 14:30                            │
├─────────────────────────────────────────────────────────────┤
│ AUTHORIZATION                                               │
│ ├── Authorized By: John Director                           │
│ ├── Authorization Time: 14:45                             │
│ ├── Authority Level: VP Operations                         │
│ └── Verbal Approval: Yes (Email sent)                     │
├─────────────────────────────────────────────────────────────┤
│ CHANGE DETAILS                                              │
│ ├── System: Web Application Server                         │
│ ├── Change: Restart application service                    │
│ ├── Risk: Low (standard procedure)                        │
│ └── Rollback: Service stop/start procedure                │
├─────────────────────────────────────────────────────────────┤
│ IMPLEMENTATION                                              │
│ ├── Start Time: 14:50                                     │
│ ├── End Time: 14:55                                       │
│ ├── Result: Successful - Site restored                    │
│ └── Side Effects: None observed                           │
├─────────────────────────────────────────────────────────────┤
│ POST-IMPLEMENTATION                                         │
│ ├── CAB Review Date: 2024-01-16                           │
│ ├── Ratification: Approved                                │
│ ├── Root Cause Analysis: Memory leak in app               │
│ └── Preventive Actions: Implement monitoring              │
└─────────────────────────────────────────────────────────────┘
```

---

## 📈 Version Control & Audit Trails

### **🔢 Version Control Systems**

#### **Version Numbering Schemes**

```
Semantic Versioning (SemVer):

MAJOR.MINOR.PATCH-PRERELEASE+BUILD
  │     │     │        │        │
  │     │     │        │        └── Build metadata
  │     │     │        └─────────── Pre-release identifier  
  │     │     └──────────────────── Patch version (bug fixes)
  │     └────────────────────────── Minor version (new features)
  └──────────────────────────────── Major version (breaking changes)

Examples:
• 1.0.0     - Initial release
• 1.1.0     - New feature added
• 1.1.1     - Bug fix
• 2.0.0     - Breaking change
• 2.0.0-rc1 - Release candidate
• 2.0.0+20240115 - Build metadata

Change Impact:
PATCH (1.1.1 → 1.1.2):  Low risk, bug fixes only
MINOR (1.1.2 → 1.2.0):  Medium risk, new features
MAJOR (1.2.0 → 2.0.0):  High risk, breaking changes
```

#### **Configuration Version Control**

```
Infrastructure as Code (IaC) Versioning:

Repository Structure:
├── environments/
│   ├── production/
│   │   ├── main.tf         (v2.1.3)
│   │   ├── variables.tf    (v2.1.1)  
│   │   └── terraform.tfvars (v2.1.3)
│   ├── staging/
│   │   └── ... (v2.2.0-beta)
│   └── development/
│       └── ... (v2.3.0-dev)
├── modules/
│   ├── networking/         (v1.0.5)
│   ├── security/           (v1.2.1)
│   └── monitoring/         (v1.1.0)
└── scripts/
    ├── deploy.sh           (v1.0.2)
    └── rollback.sh         (v1.0.1)

Git Workflow:
main branch     ← Production configs (stable)
  ├── staging   ← Testing configs  
  ├── develop   ← Development configs
  └── hotfix/   ← Emergency fixes

Tag Management:
• v2.1.3-prod  ← Production release
• v2.2.0-rc1   ← Release candidate
• v2.3.0-dev   ← Development snapshot
```

### **📊 Audit Trails & Change Logs**

#### **Change Audit Trail Components**

```
Comprehensive Audit Trail:

┌─────────────────────────────────────────────────────────────┐
│                     CHANGE AUDIT TRAIL                      │
├─────────────────────────────────────────────────────────────┤
│ WHO: User identification                                    │
│ ├── User ID: jsmith                                        │
│ ├── Full Name: John Smith                                  │
│ ├── Role: System Administrator                             │
│ └── Authentication: MFA verified                           │
├─────────────────────────────────────────────────────────────┤
│ WHAT: Change details                                        │
│ ├── Object: /etc/ssh/sshd_config                          │
│ ├── Action: Modified                                       │
│ ├── Before: PasswordAuthentication yes                     │
│ ├── After: PasswordAuthentication no                       │
│ └── Change ID: CR-2024-0001                               │
├─────────────────────────────────────────────────────────────┤
│ WHEN: Temporal information                                  │
│ ├── Timestamp: 2024-01-15 15:30:45 UTC                    │
│ ├── Duration: 00:02:15                                     │
│ └── Timezone: UTC (ISO 8601)                              │
├─────────────────────────────────────────────────────────────┤
│ WHERE: Location information                                 │
│ ├── Source IP: 192.168.1.100                              │
│ ├── Hostname: admin-workstation                            │
│ ├── Location: Data Center A                               │
│ └── Method: SSH session                                    │
├─────────────────────────────────────────────────────────────┤
│ WHY: Business justification                                 │
│ ├── Change Request: CR-2024-0001                          │
│ ├── Reason: Disable password auth per security policy      │
│ ├── Approval: CAB-2024-01-10                              │
│ └── Authority: Security Team directive                     │
├─────────────────────────────────────────────────────────────┤
│ HOW: Technical method                                       │
│ ├── Tool: Ansible playbook                                │
│ ├── Script: ssh-hardening.yml v1.2                        │
│ ├── Validation: Config syntax check passed                │
│ └── Rollback: Previous config backed up                   │
└─────────────────────────────────────────────────────────────┘
```

#### **Change Log Levels**

```
Change Logging Hierarchy:

┌─────────────────┐  ← CRITICAL: Emergency changes, security
│   CRITICAL      │     incidents, system failures
│   (Level 1)     │  
├─────────────────┤  ← HIGH: Major changes, new deployments,
│     HIGH        │     configuration updates
│   (Level 2)     │
├─────────────────┤  ← MEDIUM: Standard changes, patches,
│    MEDIUM       │     routine maintenance  
│   (Level 3)     │
├─────────────────┤  ← LOW: Minor changes, documentation,
│     LOW         │     non-production updates
│   (Level 4)     │
└─────────────────┘  ← DEBUG: Detailed technical information
                       for troubleshooting

Retention Policies:
• CRITICAL: 7 years (compliance)
• HIGH: 3 years (operational)  
• MEDIUM: 1 year (reference)
• LOW: 6 months (cleanup)
• DEBUG: 30 days (troubleshooting)
```

---

## 🧠 Exam Tips & Common Pitfalls

### **🎯 Key Exam Concepts**

**Change Management Memory Aids:**

**Change Process: "RAAIRT"**
- **R**equest - Submit formal change request
- **A**ssess - Risk and impact analysis  
- **A**uthorize - CAB approval
- **I**mplement - Execute the change
- **R**eview - Post-implementation review
- **T**rack - Document and close

**Emergency Change: "AID"**
- **A**ssess quickly (15-30 min)
- **I**mplement immediately  
- **D**ocument afterward (48h)

### **⚠️ Common Exam Mistakes**

| Mistake | Correction | Key Point |
|---------|------------|-----------|
| ❌ **Emergency bypasses all controls** | ✅ Still requires authorization | Manager/Director approval needed |
| ❌ **CAB approves all changes** | ✅ Standard changes are pre-approved | Only Normal/Major need CAB |
| ❌ **Change = Configuration Mgmt** | ✅ Change is process, Config is data | Different but related concepts |
| ❌ **Version control = Change control** | ✅ Version tracks what, Change tracks how | Version is tool, Change is process |

### **💡 Scenario Recognition Patterns**

**If the question mentions:**
- **"Production system down"** → Emergency change
- **"Routine maintenance"** → Standard change  
- **"New system deployment"** → Major change
- **"Security patch"** → Could be any type (depends on criticality)
- **"Need CAB approval"** → Normal or Major change
- **"Can be automated"** → Standard change

---

## 🔍 Practice Scenarios

### **Scenario 1: Change Classification**
*A security team wants to deploy a critical patch for a zero-day vulnerability affecting the web server. The patch has been tested in staging and the vendor confirms it's stable.*

**Question:** What type of change is this?
- ✅ **Emergency Change** - Zero-day is active threat requiring immediate fix
- ❌ **Standard Change** - Not routine/pre-approved
- ❌ **Normal Change** - Too critical for standard timeline
- ❌ **Major Change** - Not introducing new functionality

### **Scenario 2: Emergency Authorization**
*At 2 AM, the database server crashes and the DBA needs to restore from backup to minimize downtime.*

**Question:** What authorization is needed?
- ✅ **Manager/Director approval** - Critical system affecting business
- ❌ **CAB approval** - Too urgent, CAB meets weekly
- ❌ **No approval needed** - Emergency still needs authorization
- ❌ **Post-implementation only** - Need approval to proceed

### **Scenario 3: Configuration Baseline**
*A company wants to ensure all web servers have identical security configurations.*

**Question:** What should they implement?
- ✅ **Configuration baseline with automated compliance checking**
- ❌ **Manual configuration reviews** - Not scalable
- ❌ **Change documentation only** - Doesn't enforce consistency
- ❌ **Version control alone** - Doesn't ensure deployment

---

## 📚 Quick Reference

### **Change Types Summary**
```
Standard: Pre-approved, low-risk, routine (minutes)
Normal:   CAB review, tested, scheduled (days-weeks)  
Major:    Executive approval, high-impact (weeks-months)
Emergency: Critical fix, post-approval (hours)
```

### **CAB Decision Factors**
- **Risk Level** - Low/Medium/High impact
- **Business Value** - Cost vs. benefit
- **Resource Availability** - Staff and systems
- **Schedule Conflicts** - Blackout periods
- **Dependencies** - Other changes/systems

### **Documentation Essentials**
- **What changed** - Specific configurations
- **Who approved** - Authorization trail
- **When implemented** - Timestamps  
- **Why changed** - Business justification
- **How tested** - Validation results
- **Rollback plan** - Recovery procedure

---

## 🔗 Additional Resources

- 📘 [ITIL Change Management](https://www.axelos.com/best-practice-solutions/itil)
- 📋 [NIST SP 800-128 Configuration Management](https://csrc.nist.gov/publications/detail/sp/800-128/final)
- 🔧 [ISO/IEC 20000 Service Management](https://www.iso.org/isoiec-20000-service-management.html)
- 📊 [Configuration Management Best Practices](https://www.sans.org/reading-room/whitepapers/configuration/configuration-management-34337)

---

*Next: [Domain 2 - Threat Actors →](../domain-2-threats-vulnerabilities/04-threat-actors.md)*