# 🏛️ Security Governance & Compliance

> **Domain 5.1 - Exam Weight: ~8%**  
> *Governance frameworks, regulatory compliance, audit processes, and policy management*

---

## 🎯 Learning Objectives

- Implement **Security Governance** frameworks and structures
- Navigate **Regulatory Compliance** requirements across industries
- Execute **Audit Processes** and compliance assessments
- Develop comprehensive **Policy Management** systems
- Apply **Risk-Based Governance** approaches

---

## 🏢 Security Governance Framework

**Definition:** Security governance is the system by which an organization directs and controls IT security. It specifies the decision rights and accountability framework to encourage desirable behavior in the use of IT security.

### **🎯 Governance vs. Management**

```
Security Governance vs. Management:

┌─────────────────────────────────────────────────────────────┐
│                    GOVERNANCE LAYER                        │
├─────────────────────────────────────────────────────────────┤
│ WHAT & WHY                                                  │
│ ├── 📋 Policies and strategic direction                    │
│ ├── 🎯 Risk appetite and tolerance                         │
│ ├── 📊 Performance measurement and oversight               │
│ ├── 🏛️ Organizational structure and authority             │
│ ├── 🎖️ Accountability and responsibility assignment       │
│ └── 📈 Strategic alignment with business objectives        │
├─────────────────────────────────────────────────────────────┤
│                    MANAGEMENT LAYER                        │
├─────────────────────────────────────────────────────────────┤
│ HOW & WHEN                                                  │
│ ├── 🔧 Procedures and operational guidance                 │
│ ├── 💼 Resource allocation and management                  │
│ ├── 🛠️ Implementation of security controls               │
│ ├── 📋 Operational risk management                        │
│ ├── 📊 Performance monitoring and reporting               │
│ └── 🔄 Continuous improvement processes                    │
└─────────────────────────────────────────────────────────────┘

Key Difference:
• Governance = Strategic oversight and direction
• Management = Tactical execution and operations
```

### **🏗️ Governance Structure Components**

```
Organizational Security Governance Structure:

                    ┌─────────────────┐
                    │  BOARD OF       │ ← Ultimate accountability
                    │  DIRECTORS      │   • Fiduciary responsibility
                    └─────────────────┘   • Risk oversight
                           │
                           ▼
                    ┌─────────────────┐
                    │ AUDIT COMMITTEE │ ← Independent oversight
                    │                 │   • Compliance monitoring
                    └─────────────────┘   • External auditor mgmt
                           │
                           ▼
                    ┌─────────────────┐
                    │ CHIEF EXECUTIVE │ ← Executive leadership
                    │ OFFICER (CEO)   │   • Strategic direction
                    └─────────────────┘   • Resource allocation
                           │
                           ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ CHIEF RISK      │ │ CHIEF INFO      │ │ CHIEF SECURITY  │
│ OFFICER (CRO)   │ │ OFFICER (CIO)   │ │ OFFICER (CISO)  │
│                 │ │                 │ │                 │
│• Enterprise risk│ │• IT strategy    │ │• Security prog  │
│• Risk appetite  │ │• Technology gov │ │• Incident resp  │
│• Risk reporting │ │• Digital trans  │ │• Compliance     │
└─────────────────┘ └─────────────────┘ └─────────────────┘
         │                   │                   │
         └───────────────────┼───────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ SECURITY        │ ← Implementation layer
                    │ STEERING        │   • Priority setting
                    │ COMMITTEE       │   • Resource approval
                    └─────────────────┘   • Cross-functional coord
```

---

## 📋 Policy Management Framework

**Definition:** A systematic approach to creating, maintaining, and enforcing organizational policies that guide security decision-making and behavior.

### **📊 Policy Hierarchy**

```
Security Policy Hierarchy:

Level 1: ORGANIZATIONAL POLICY
├── High-level strategic statements
├── Board-approved and CEO-endorsed
├── Broad scope covering entire organization
├── Example: "Information Security Policy"
└── Review cycle: Annual

Level 2: DOMAIN-SPECIFIC POLICIES  
├── Focused on specific security domains
├── Senior management approved
├── Departmental or functional scope
├── Example: "Access Control Policy"
└── Review cycle: Bi-annual

Level 3: STANDARDS
├── Mandatory specifications and requirements
├── Technical implementation details
├── System or technology-specific
├── Example: "Password Standard"
└── Review cycle: Annual

Level 4: PROCEDURES
├── Step-by-step implementation guidance
├── Operational "how-to" instructions
├── Role-specific responsibilities
├── Example: "Account Provisioning Procedure"
└── Review cycle: Quarterly

Level 5: GUIDELINES & BASELINES
├── Recommended practices and configurations
├── Optional but encouraged approaches
├── Technology-specific recommendations
├── Example: "Secure Coding Guidelines"
└── Review cycle: As needed

Enforcement Strength:
Policy > Standards > Procedures > Guidelines
```

### **🔄 Policy Lifecycle Management**

```
Policy Development Lifecycle:

1. INITIATION & PLANNING
   ├── Business need identification
   ├── Stakeholder analysis
   ├── Resource requirement assessment
   ├── Project charter development
   └── Timeline establishment

2. DEVELOPMENT & DRAFTING
   ├── Research and benchmarking
   ├── Legal and regulatory review
   ├── Risk assessment integration
   ├── Stakeholder consultation
   └── Draft policy creation

3. REVIEW & APPROVAL
   ├── Technical review by SMEs
   ├── Legal and compliance validation
   ├── Business impact assessment
   ├── Management approval process
   └── Final policy ratification

4. COMMUNICATION & TRAINING
   ├── Awareness campaign development
   ├── Training material creation
   ├── Role-specific guidance
   ├── Communication plan execution
   └── Competency validation

5. IMPLEMENTATION & MONITORING
   ├── Control implementation
   ├── Compliance monitoring setup
   ├── Metrics and KPI definition
   ├── Exception handling process
   └── Incident correlation

6. REVIEW & MAINTENANCE
   ├── Periodic effectiveness review
   ├── Regulatory change assessment
   ├── Business change impact analysis
   ├── Continuous improvement
   └── Policy retirement process

Typical Review Cycles:
• Critical policies: Quarterly
• Standard policies: Annually  
• Supporting procedures: Bi-annually
• Guidelines: As needed
```

---

## 🏛️ Regulatory Compliance Landscape

**Definition:** The process of adhering to laws, regulations, guidelines, and specifications relevant to business operations and data handling.

### **🌍 Global Compliance Framework**

```
Major Regulatory Compliance Requirements by Region:

UNITED STATES
├── SOX (Sarbanes-Oxley Act)
│   ├── Scope: Public companies
│   ├── Focus: Financial reporting integrity
│   ├── IT Requirements: Change management, access controls
│   └── Penalties: Criminal charges, fines up to $5M
├── HIPAA (Health Insurance Portability)
│   ├── Scope: Healthcare entities
│   ├── Focus: Protected health information (PHI)
│   ├── IT Requirements: Encryption, access logs, BAAs
│   └── Penalties: Up to $1.9M per incident
├── GLBA (Gramm-Leach-Bliley Act)
│   ├── Scope: Financial institutions
│   ├── Focus: Consumer financial information
│   ├── IT Requirements: Security programs, customer notice
│   └── Penalties: Criminal and civil penalties
└── FISMA (Federal Info Security Management)
    ├── Scope: Federal agencies and contractors
    ├── Focus: Information system security
    ├── IT Requirements: NIST framework compliance
    └── Penalties: Contract termination, debarment

EUROPEAN UNION
├── GDPR (General Data Protection Regulation)
│   ├── Scope: EU residents' data (global reach)
│   ├── Focus: Personal data protection and privacy
│   ├── IT Requirements: Privacy by design, breach notification
│   └── Penalties: Up to 4% of global revenue or €20M
├── NIS Directive (Network and Information Security)
│   ├── Scope: Essential services and digital providers
│   ├── Focus: Network and information system security
│   ├── IT Requirements: Security measures, incident reporting
│   └── Penalties: National implementation varies
└── PCI DSS (Payment Card Industry)
    ├── Scope: Organizations handling card data
    ├── Focus: Cardholder data protection
    ├── IT Requirements: 12 security requirements
    └── Penalties: Fines up to $100K per month

INDUSTRY-SPECIFIC
├── ISO 27001 (International Standard)
│   ├── Scope: Any organization
│   ├── Focus: Information security management
│   ├── IT Requirements: ISMS implementation
│   └── Benefits: Certification, customer confidence
└── COBIT (Control Objectives for IT)
    ├── Scope: IT governance and management
    ├── Focus: IT control and risk management
    ├── IT Requirements: Control framework implementation
    └── Benefits: Governance maturity, risk management
```

### **📊 Compliance Mapping Matrix**

| Regulation | Data Types | Key Controls | Reporting Req. | Breach Penalties |
|------------|------------|--------------|----------------|------------------|
| **GDPR** | Personal data | Consent, encryption, access | 72-hour notification | 4% revenue/€20M |
| **HIPAA** | PHI/ePHI | Access controls, audit logs | Immediate to 60 days | $1.9M per incident |
| **SOX** | Financial data | Change mgmt, segregation | Quarterly/Annual | Criminal charges |
| **PCI DSS** | Card data | Tokenization, network segmentation | Quarterly ASV scans | $100K/month fines |
| **FISMA** | Government data | NIST controls, continuous monitoring | Annual security reports | Contract termination |

---

## 🔍 Audit Processes & Methodologies

**Definition:** Systematic examination of security controls, processes, and systems to assess compliance, effectiveness, and identify areas for improvement.

### **🎯 Types of Security Audits**

```
Security Audit Classification:

BY SCOPE:
┌─────────────────────────────────────────────────────────────┐
│ COMPREHENSIVE AUDIT                                         │
│ ├── Full organizational security assessment                │
│ ├── All domains and controls evaluated                     │
│ ├── 6-12 month engagement typical                         │
│ └── Usually annual or bi-annual frequency                  │
├─────────────────────────────────────────────────────────────┤
│ FOCUSED AUDIT                                              │
│ ├── Specific domain or control area                       │
│ ├── Targeted scope and objectives                         │
│ ├── 1-3 month engagement typical                          │
│ └── Quarterly or as-needed frequency                       │
├─────────────────────────────────────────────────────────────┤
│ FOLLOW-UP AUDIT                                            │
│ ├── Validation of remediation efforts                     │
│ ├── Previous findings verification                        │
│ ├── 2-4 week engagement typical                           │
│ └── Post-remediation validation                           │
└─────────────────────────────────────────────────────────────┘

BY PERFORMER:
┌─────────────────────────────────────────────────────────────┐
│ INTERNAL AUDIT                                             │
│ ├── Performed by internal audit team                      │
│ ├── Organizational knowledge advantage                    │
│ ├── Lower cost, regular frequency                         │
│ └── May lack independence/objectivity                      │
├─────────────────────────────────────────────────────────────┤
│ EXTERNAL AUDIT                                             │
│ ├── Third-party auditing firm                             │
│ ├── Independent perspective and expertise                 │
│ ├── Higher cost but objective view                        │
│ └── Industry benchmarking capabilities                    │
├─────────────────────────────────────────────────────────────┤
│ REGULATORY AUDIT                                           │
│ ├── Government or regulatory body                         │
│ ├── Compliance-focused examination                        │
│ ├── Legal consequences for failures                       │
│ └── Often triggered by incidents or complaints            │
└─────────────────────────────────────────────────────────────┘
```

### **🔄 Audit Process Framework**

```
Security Audit Lifecycle:

Phase 1: PLANNING & PREPARATION (2-4 weeks)
├── Audit scope and objectives definition
├── Regulatory requirement identification
├── Risk assessment and materiality analysis
├── Audit team selection and training
├── Resource allocation and timeline
├── Communication with auditee
└── Audit program development

Phase 2: FIELDWORK & TESTING (4-12 weeks) 
├── Control walkthrough and documentation
├── Design effectiveness evaluation
├── Operating effectiveness testing
├── Sampling methodology application
├── Evidence collection and validation
├── Exception identification and analysis
└── Management interview and inquiry

Phase 3: EVALUATION & REPORTING (2-4 weeks)
├── Findings analysis and risk rating
├── Root cause analysis performance
├── Recommendations development
├── Management response solicitation
├── Report drafting and review
├── Quality assurance and approval
└── Final report presentation

Phase 4: FOLLOW-UP & MONITORING (Ongoing)
├── Remediation plan validation
├── Progress monitoring and tracking
├── Re-testing of corrected controls
├── Residual risk assessment
├── Closure documentation
└── Lessons learned integration

Key Success Factors:
• Clear audit objectives and scope
• Adequate resource allocation
• Strong project management
• Effective communication
• Independent and objective approach
• Timely and actionable reporting
```

### **📋 Audit Evidence & Documentation**

```
Types of Audit Evidence (Reliability Ranking):

1. Physical Examination (HIGHEST)
   ├── Direct observation of controls
   ├── Testing of security devices
   ├── Physical access verification
   └── Asset verification and validation

2. Confirmation
   ├── Third-party verification
   ├── External party responses
   ├── Independent validation
   └── Regulatory body confirmation

3. Re-performance
   ├── Independent control execution
   ├── Procedure re-execution
   ├── Calculation verification
   └── Process validation

4. Analytical Procedures
   ├── Trend analysis and comparison
   ├── Ratio analysis and benchmarking
   ├── Statistical sampling
   └── Data analytics and correlation

5. Inquiry
   ├── Management interviews
   ├── Staff questionnaires
   ├── Subject matter expert consultation
   └── Process owner discussions

6. Inspection (LOWEST)
   ├── Document review and analysis
   ├── Record examination
   ├── Policy and procedure review
   └── Log file analysis

Documentation Requirements:
├── Evidence must be sufficient and appropriate
├── Working papers must be complete and accurate
├── Conclusions must be supported by evidence
├── Documentation must be retained per requirements
└── Quality review must be performed and documented
```

---

## 🎖️ Security Control Frameworks

**Definition:** Structured approaches to organizing and implementing security controls to manage risk and achieve compliance objectives.

### **🏛️ NIST Cybersecurity Framework**

```
NIST CSF Core Functions:

┌─────────────────────────────────────────────────────────────┐
│                      IDENTIFY (ID)                         │
├─────────────────────────────────────────────────────────────┤
│ Asset Management (ID.AM)                                   │
│ ├── Physical devices and systems inventory                │
│ ├── Software platforms and applications catalog           │
│ ├── Organizational communication flows mapping            │
│ └── External information systems dependencies             │
│                                                            │
│ Business Environment (ID.BE)                              │
│ ├── Organizational mission and objectives                 │
│ ├── Critical business functions identification            │
│ ├── Resilience requirements determination                 │
│ └── Information protection requirements                   │
│                                                            │
│ Governance (ID.GV)                                        │
│ ├── Information security policy establishment             │
│ ├── Risk management strategy development                  │
│ ├── Legal and regulatory requirements identification      │
│ └── Information security roles and responsibilities       │
└─────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                     PROTECT (PR)                           │
├─────────────────────────────────────────────────────────────┤
│ Identity Management & Access Control (PR.AC)              │
│ ├── Access permissions and authorizations management      │
│ ├── Physical access to assets control                     │
│ ├── Remote access management                              │
│ └── Identity verification and authentication              │
│                                                            │
│ Awareness & Training (PR.AT)                              │
│ ├── Security awareness program implementation             │
│ ├── Privileged users training                             │
│ ├── Third-party stakeholders awareness                    │
│ └── Senior executives cybersecurity awareness             │
│                                                            │
│ Data Security (PR.DS)                                     │
│ ├── Data at rest protection                               │
│ ├── Data in transit protection                            │
│ ├── Asset disposal procedures                             │
│ └── Data backup and recovery procedures                   │
└─────────────────────────────────────────────────────────────┘

Implementation Maturity Levels:
• Partial (Tier 1): Ad hoc, reactive approach
• Risk Informed (Tier 2): Risk management practices approved
• Repeatable (Tier 3): Formal policies and procedures
• Adaptive (Tier 4): Continuous improvement culture
```

### **🔒 ISO 27001 Control Framework**

```
ISO 27001:2022 Control Categories:

ORGANIZATIONAL CONTROLS (A.5)
├── A.5.1 Information security policies
├── A.5.2 Information security roles and responsibilities  
├── A.5.3 Segregation of duties
├── A.5.4 Management responsibilities
├── A.5.5 Contact with authorities
├── A.5.6 Contact with special interest groups
└── A.5.7 Threat intelligence

PEOPLE CONTROLS (A.6)
├── A.6.1 Screening
├── A.6.2 Terms and conditions of employment
├── A.6.3 Information security awareness, education and training
├── A.6.4 Disciplinary process
├── A.6.5 Responsibilities after termination
├── A.6.6 Confidentiality or non-disclosure agreements
├── A.6.7 Remote working
└── A.6.8 Information security event reporting

PHYSICAL CONTROLS (A.7)  
├── A.7.1 Physical security perimeters
├── A.7.2 Physical entry controls
├── A.7.3 Protection against environmental threats
├── A.7.4 Equipment maintenance
├── A.7.5 Secure disposal or reuse of equipment
├── A.7.6 Clear desk and clear screen
├── A.7.7 Equipment siting and protection
├── A.7.8 Equipment maintenance
├── A.7.9 Secure disposal or reuse of equipment
└── A.7.10 Storage media

TECHNOLOGICAL CONTROLS (A.8)
├── A.8.1 User endpoint devices
├── A.8.2 Privileged access rights
├── A.8.3 Information access restriction
├── A.8.4 Access to source code
├── A.8.5 Secure authentication
└── [... continues with technical controls]

Control Selection Process:
1. Risk assessment results analysis
2. Legal and regulatory requirements review
3. Business requirements consideration
4. Control applicability determination
5. Risk treatment decision
6. Statement of Applicability (SoA) development
```

---

## 📈 Governance Metrics & KPIs

**Definition:** Quantitative and qualitative measures used to assess the effectiveness of security governance programs and drive continuous improvement.

### **🎯 Governance Effectiveness Metrics**

```
Security Governance KPI Dashboard:

STRATEGIC METRICS (Board/Executive Level)
┌─────────────────────────────────────────────────────────────┐
│ Metric                    │ Target  │ Current │ Trend       │
├─────────────────────────────────────────────────────────────┤
│ Security Budget as % Rev  │  2.5%   │  2.3%   │ ↗ Improving │
│ Board Meeting Security    │   4/yr  │   4     │ → Stable    │
│ Policy Review Completion  │  100%   │  95%    │ ↗ Improving │
│ Regulatory Violations     │    0    │   1     │ ↘ Concern   │
│ Audit Finding Closure     │  <30d   │  25d    │ ↗ Improving │
│ Risk Appetite Adherence   │  >90%   │  88%    │ ↘ Watch     │
└─────────────────────────────────────────────────────────────┘

OPERATIONAL METRICS (Management Level)
┌─────────────────────────────────────────────────────────────┐
│ Metric                    │ Target  │ Current │ Trend       │
├─────────────────────────────────────────────────────────────┤
│ Policy Compliance Rate    │  >95%   │  92%    │ ↗ Improving │
│ Training Completion       │  100%   │  98%    │ → Stable    │
│ Access Review Completion  │  100%   │  97%    │ ↗ Improving │
│ Incident Response Time    │  <4hrs  │  3.2h   │ ↗ Improving │
│ Control Effectiveness     │  >90%   │  89%    │ → Stable    │
│ Exception Approval Time   │  <5d    │  4.1d   │ ↗ Improving │
└─────────────────────────────────────────────────────────────┘

TACTICAL METRICS (Operational Level)
┌─────────────────────────────────────────────────────────────┐
│ Metric                    │ Target  │ Current │ Trend       │
├─────────────────────────────────────────────────────────────┤
│ Vulnerability Patching    │  <30d   │  28d    │ ↗ Improving │
│ Security Event Response   │  <1hr   │  45min  │ ↗ Improving │
│ Control Testing Frequency │ Annual  │ 10 mos  │ ↗ Improving │
│ Documentation Currency    │  100%   │  94%    │ → Stable    │
│ Audit Finding Resolution  │  <60d   │  52d    │ ↗ Improving │
│ Change Approval Rate      │  100%   │  99%    │ → Stable    │
└─────────────────────────────────────────────────────────────┘

Reporting Frequency:
• Strategic: Quarterly to Board
• Operational: Monthly to Leadership
• Tactical: Weekly to Management
```

### **📊 Compliance Monitoring Dashboard**

```
Regulatory Compliance Status:

┌─────────────────────────────────────────────────────────────┐
│                  COMPLIANCE SCORECARD                      │
├─────────────────────────────────────────────────────────────┤
│ Regulation   │ Status    │ Score │ Last Audit │ Next Audit  │
├─────────────────────────────────────────────────────────────┤
│ GDPR         │ ✅ Compliant │  94%  │ 2024-Q1   │ 2024-Q4    │
│ SOX          │ ✅ Compliant │  98%  │ 2024-Q2   │ 2025-Q1    │
│ HIPAA        │ ⚠️ Minor Gap │  89%  │ 2024-Q1   │ 2024-Q3    │
│ PCI DSS      │ ✅ Compliant │  96%  │ 2024-Q2   │ 2024-Q4    │
│ ISO 27001    │ ✅ Certified │  92%  │ 2024-Q1   │ 2025-Q1    │
│ FISMA        │ ❌ Non-Comp. │  76%  │ 2024-Q1   │ 2024-Q3    │
└─────────────────────────────────────────────────────────────┘

Gap Analysis Summary:
┌─────────────────────────────────────────────────────────────┐
│ High Priority Gaps: 3                                      │
│ ├── FISMA: Continuous monitoring implementation            │
│ ├── HIPAA: Breach notification process update              │
│ └── GDPR: Data retention policy alignment                  │
│                                                             │
│ Medium Priority Gaps: 7                                    │
│ ├── Access control documentation updates                   │
│ ├── Vendor risk assessment process enhancement             │
│ └── [Additional items...]                                  │
│                                                             │
│ Remediation Timeline: 6 months                             │
│ Estimated Cost: $450,000                                   │
│ Resource Requirements: 3 FTE, external consultant          │
└─────────────────────────────────────────────────────────────┘
```

---

## 🧠 Exam Tips & Common Pitfalls

### **🎯 Key Exam Concepts**

**Governance Memory Aid: "GRAPE"**
- **G**overnance (Strategic oversight and direction)
- **R**egulatory Compliance (Legal and industry requirements)
- **A**udit Processes (Systematic examination and validation)
- **P**olicy Management (Documentation and enforcement)
- **E**ffectiveness Measurement (Metrics and continuous improvement)

### **⚠️ Common Exam Mistakes**

| Mistake | Correction | Key Distinguisher |
|---------|------------|-------------------|
| ❌ **Governance = Management** | ✅ Governance is strategic oversight | Governance directs, management executes |
| ❌ **All audits are the same** | ✅ Different types serve different purposes | Internal vs external vs regulatory |
| ❌ **Policies are just documents** | ✅ Policies drive organizational behavior | Must be enforced and measured |
| ❌ **Compliance is one-time** | ✅ Compliance requires ongoing monitoring | Continuous process, not point-in-time |

### **💡 Scenario Recognition Patterns**

**If the question mentions:**
- **"Board oversight, strategic direction"** → Governance
- **"GDPR, HIPAA, regulatory requirements"** → Compliance
- **"Independent examination, findings"** → Audit
- **"Organizational standards, procedures"** → Policy
- **"Metrics, KPIs, effectiveness"** → Measurement

---

## 🔍 Practice Scenarios

### **Scenario 1: Governance Structure**
*A large financial institution needs to establish proper security governance. The CEO wants to ensure appropriate oversight while maintaining operational efficiency.*

**Question:** What governance structure component should have ultimate accountability?
- ✅ **Board of Directors** - Ultimate fiduciary responsibility
- ❌ **CISO** - Operational responsibility, not ultimate accountability
- ❌ **Audit Committee** - Oversight role, not ultimate accountability
- ❌ **CEO** - Executive leadership, accountable to board

### **Scenario 2: Audit Type Selection**
*An organization discovered a significant data breach involving customer PII. They need to understand what went wrong and validate their current controls.*

**Question:** What type of audit is most appropriate?
- ✅ **External Audit** - Independent, objective assessment needed
- ❌ **Internal Audit** - May lack objectivity after incident
- ❌ **Compliance Audit** - Broader scope needed than just compliance
- ❌ **Financial Audit** - Not focused on security controls

### **Scenario 3: Policy Hierarchy**
*A company needs to establish password requirements. They want mandatory specifications that all systems must implement.*

**Question:** What level of the policy hierarchy is most appropriate?
- ✅ **Standards** - Mandatory specifications and requirements
- ❌ **Policy** - Too high-level for specific requirements
- ❌ **Procedures** - Too detailed for system requirements
- ❌ **Guidelines** - Optional, not mandatory

---

## 📚 Quick Reference

### **Governance Framework Components**
- **Strategic:** Board oversight, executive leadership
- **Tactical:** Management execution, resource allocation
- **Operational:** Daily operations, control implementation

### **Audit Evidence Reliability (High to Low)**
1. Physical Examination
2. Confirmation
3. Re-performance
4. Analytical Procedures
5. Inquiry
6. Inspection

### **Policy Hierarchy (High to Low Authority)**
1. Organizational Policy
2. Domain-Specific Policies
3. Standards
4. Procedures
5. Guidelines & Baselines

### **Key Compliance Regulations**
- **GDPR:** Personal data protection (EU)
- **HIPAA:** Healthcare information (US)
- **SOX:** Financial reporting (US Public Companies)
- **PCI DSS:** Payment card data (Global)
- **FISMA:** Federal government systems (US)

---

## 🔗 Additional Resources

- 📘 [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- 🏛️ [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- 📊 [COBIT 2019 Framework](https://www.isaca.org/resources/cobit)
- 🔍 [COSO Internal Control Framework](https://www.coso.org/Pages/default.aspx)
- 📋 [GDPR Official Text](https://gdpr.eu/tag/gdpr/)
- 🏥 [HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/index.html)

---

*Next: [Risk Management →](17-risk-management.md)*