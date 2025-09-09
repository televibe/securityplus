# 🔧 Secure Development Lifecycle

> **Domain 3.3 - Exam Weight: ~10%**  
> *SDLC security, DevSecOps, secure coding practices, and application security*

---

## 🎯 Learning Objectives

- Implement **Secure Software Development Lifecycle (SSDLC)** practices
- Deploy **DevSecOps** methodologies and automation tools
- Apply **Secure Coding Practices** and vulnerability prevention techniques
- Design **Application Security** architecture and controls
- Establish **Code Review** and security testing processes

---

## 🔄 Secure Software Development Lifecycle (SSDLC)

**Definition:** A systematic approach to integrating security activities throughout all phases of the software development lifecycle to identify and mitigate security risks early in the development process.

### **📋 SSDLC Phases and Security Activities**

```
Secure Software Development Lifecycle Framework:

PHASE 1: PLANNING AND REQUIREMENTS
┌─────────────────────────────────────────────────────────────┐
│ Security Requirements Analysis:                             │
│                                                             │
│ Business Requirements Security:                             │
│ ├── Security and privacy requirements gathering            │
│ ├── Regulatory and compliance requirements analysis        │
│ ├── Threat modeling and risk assessment                    │
│ ├── Security control requirements definition               │
│ ├── Data classification and protection requirements        │
│ ├── User authentication and authorization requirements     │
│ └── Performance and security trade-off analysis            │
│                                                             │
│ Security Architecture Design:                               │
│ ├── High-level security architecture definition            │
│ ├── Security patterns and frameworks selection             │
│ ├── Integration with existing security infrastructure      │
│ ├── Third-party security service requirements              │
│ ├── Security monitoring and logging requirements           │
│ ├── Incident response and recovery planning                │
│ └── Security testing strategy and approach                 │
│                                                             │
│ Deliverables:                                               │
│ ├── Security requirements specification                    │
│ ├── Security architecture document                         │
│ ├── Threat model and risk assessment                       │
│ ├── Security test plan                                     │
│ └── Security acceptance criteria                           │
└─────────────────────────────────────────────────────────────┘

PHASE 2: DESIGN AND ARCHITECTURE
┌─────────────────────────────────────────────────────────────┐
│ Secure Design Implementation:                               │
│                                                             │
│ Architecture Security Review:                               │
│ ├── Security architecture pattern validation               │
│ ├── Attack surface analysis and minimization               │
│ ├── Security control placement and design                  │
│ ├── Data flow and trust boundary identification            │
│ ├── Cryptographic requirements and key management          │
│ ├── Secure communication protocol selection                │
│ └── Error handling and logging design                      │
│                                                             │
│ Threat Modeling Activities:                                 │
│ ├── Asset identification and classification                │
│ ├── Threat actor and attack vector analysis                │
│ ├── Attack tree and scenario development                   │
│ ├── Risk prioritization and mitigation planning            │
│ ├── Security control effectiveness evaluation              │
│ ├── Residual risk assessment and acceptance                │
│ └── Threat model documentation and maintenance             │
│                                                             │
│ Design Security Validation:                                 │
│ ├── Security architecture review and approval              │
│ ├── Secure coding standards development                    │
│ ├── Security testing approach finalization                 │
│ ├── Third-party security integration planning              │
│ ├── Security metrics and measurement definition            │
│ └── Security documentation and training materials          │
│                                                             │
│ Deliverables:                                               │
│ ├── Detailed security architecture                         │
│ ├── Threat model and mitigation strategies                 │
│ ├── Secure coding guidelines                               │
│ ├── Security test cases and scenarios                      │
│ └── Security design review report                          │
└─────────────────────────────────────────────────────────────┘

PHASE 3: IMPLEMENTATION AND CODING
┌─────────────────────────────────────────────────────────────┐
│ Secure Coding Implementation:                               │
│                                                             │
│ Static Code Analysis:                                       │
│ ├── Automated SAST (Static Application Security Testing)   │
│ ├── Manual code review and pair programming                │
│ ├── Secure coding standard compliance checking             │
│ ├── Common vulnerability pattern detection                 │
│ ├── Code quality and security metrics collection           │
│ ├── Third-party library and dependency analysis            │
│ └── Code signing and integrity verification                │
│                                                             │
│ Security Control Implementation:                            │
│ ├── Input validation and sanitization                      │
│ ├── Output encoding and data protection                    │
│ ├── Authentication and authorization mechanisms            │
│ ├── Cryptographic implementation and key management        │
│ ├── Error handling and information disclosure prevention   │
│ ├── Logging and monitoring integration                     │
│ └── Security configuration management                      │
│                                                             │
│ Development Environment Security:                           │
│ ├── Secure development environment configuration           │
│ ├── Version control security and access management         │
│ ├── Build pipeline security and integrity                  │
│ ├── Secrets management and secure storage                  │
│ ├── Developer training and security awareness              │
│ └── Security tool integration and automation               │
│                                                             │
│ Deliverables:                                               │
│ ├── Secure source code with security controls              │
│ ├── Static analysis reports and remediation               │
│ ├── Code review documentation                              │
│ ├── Security unit tests and test results                   │
│ └── Build and deployment security documentation            │
└─────────────────────────────────────────────────────────────┘

PHASE 4: TESTING AND VALIDATION
┌─────────────────────────────────────────────────────────────┐
│ Security Testing and Validation:                           │
│                                                             │
│ Dynamic Security Testing:                                   │
│ ├── DAST (Dynamic Application Security Testing)            │
│ ├── Interactive Application Security Testing (IAST)        │
│ ├── Runtime Application Self-Protection (RASP)             │
│ ├── Penetration testing and vulnerability assessment       │
│ ├── Fuzz testing and input validation verification         │
│ ├── Security regression testing                            │
│ └── Performance and load testing with security focus       │
│                                                             │
│ Integration Security Testing:                               │
│ ├── API security testing and validation                    │
│ ├── Database security and SQL injection testing            │
│ ├── Authentication and authorization testing               │
│ ├── Session management and token security testing          │
│ ├── Cross-site scripting (XSS) and CSRF testing           │
│ ├── Business logic and workflow security testing           │
│ └── Third-party integration security validation            │
│                                                             │
│ Security Test Automation:                                   │
│ ├── Automated security test execution in CI/CD pipeline   │
│ ├── Security test result analysis and reporting            │
│ ├── False positive analysis and tuning                     │
│ ├── Security test metrics and trend analysis               │
│ ├── Continuous security testing and monitoring             │
│ └── Security test environment management                   │
│                                                             │
│ Deliverables:                                               │
│ ├── Security test execution reports                        │
│ ├── Vulnerability assessment and penetration test results  │
│ ├── Security defect tracking and remediation plans         │
│ ├── Security acceptance test results                       │
│ └── Go-live security approval and sign-off                 │
└─────────────────────────────────────────────────────────────┘

PHASE 5: DEPLOYMENT AND MAINTENANCE
┌─────────────────────────────────────────────────────────────┐
│ Secure Deployment and Operations:                          │
│                                                             │
│ Secure Deployment:                                          │
│ ├── Production environment security hardening              │
│ ├── Secure configuration management and deployment         │
│ ├── Security monitoring and logging implementation         │
│ ├── Incident response and recovery procedure setup         │
│ ├── Security baseline and compliance validation            │
│ ├── User training and security awareness                   │
│ └── Post-deployment security verification                  │
│                                                             │
│ Ongoing Security Maintenance:                               │
│ ├── Continuous vulnerability scanning and assessment       │
│ ├── Security patch management and update procedures        │
│ ├── Security monitoring and threat detection               │
│ ├── Regular security testing and validation                │
│ ├── Security incident response and forensics               │
│ ├── Security metrics collection and reporting              │
│ └── Security control effectiveness evaluation              │
│                                                             │
│ Security Lifecycle Management:                              │
│ ├── Regular security architecture reviews                  │
│ ├── Threat model updates and maintenance                   │
│ ├── Security requirements evolution and updates            │
│ ├── Security tool and technology updates                   │
│ ├── Security training and skill development                │
│ └── Lessons learned and continuous improvement             │
│                                                             │
│ Deliverables:                                               │
│ ├── Production security configuration and baselines        │
│ ├── Security monitoring and alerting setup                 │
│ ├── Security operations procedures and runbooks            │
│ ├── Ongoing security assessment and testing schedules      │
│ └── Security maintenance and lifecycle management plans    │
└─────────────────────────────────────────────────────────────┘
```

### **📊 SSDLC Maturity Assessment**

```
SSDLC Implementation Maturity Levels:

LEVEL 1: INITIAL (AD HOC)
┌─────────────────────────────────────────────────────────────┐
│ Characteristics:                                            │
│ ├── Security activities are reactive and informal          │
│ ├── Security testing occurs late in development cycle      │
│ ├── Limited security requirements and documentation        │
│ ├── Security knowledge concentrated in few individuals      │
│ ├── Inconsistent security practices across projects        │
│ └── High cost of security defect remediation               │
│                                                             │
│ Typical Activities:                                         │
│ ├── Basic vulnerability scanning before release            │
│ ├── Informal code reviews                                  │
│ ├── Reactive penetration testing                           │
│ ├── Manual security testing                                │
│ └── Limited security training                              │
│                                                             │
│ Risk Level: High - Security issues discovered late         │
│ Current State: 45% of organizations (2024)                 │
└─────────────────────────────────────────────────────────────┘

LEVEL 2: MANAGED (REPEATABLE)
┌─────────────────────────────────────────────────────────────┐
│ Characteristics:                                            │
│ ├── Basic security processes documented and followed       │
│ ├── Security requirements captured for most projects       │
│ ├── Some security testing automation implemented           │
│ ├── Security training provided to development teams        │
│ ├── Security tools integrated into development pipeline    │
│ └── Metrics collected for security process improvement     │
│                                                             │
│ Typical Activities:                                         │
│ ├── Automated SAST/DAST scanning                           │
│ ├── Security requirements in user stories                  │
│ ├── Regular code review processes                          │
│ ├── Basic threat modeling for critical applications        │
│ └── Security-focused testing phases                        │
│                                                             │
│ Risk Level: Medium - Proactive security measures in place  │
│ Current State: 35% of organizations (2024)                 │
└─────────────────────────────────────────────────────────────┘

LEVEL 3: DEFINED (STANDARDIZED)
┌─────────────────────────────────────────────────────────────┐
│ Characteristics:                                            │
│ ├── Comprehensive SSDLC process defined and standardized   │
│ ├── Security activities integrated into all SDLC phases    │
│ ├── Automated security testing in CI/CD pipelines         │
│ ├── Regular threat modeling and security architecture      │
│ ├── Security champions program established                 │
│ └── Consistent security practices across organization      │
│                                                             │
│ Typical Activities:                                         │
│ ├── Shift-left security with early threat modeling         │
│ ├── Automated security gates in deployment pipeline        │
│ ├── Comprehensive security test suites                     │
│ ├── Regular security architecture reviews                  │
│ └── Developer security training and certification          │
│                                                             │
│ Risk Level: Low - Security integrated throughout lifecycle │
│ Current State: 18% of organizations (2024)                 │
└─────────────────────────────────────────────────────────────┘

LEVEL 4: QUANTITATIVELY MANAGED (MEASURED)
┌─────────────────────────────────────────────────────────────┐
│ Characteristics:                                            │
│ ├── Security processes measured and optimized              │
│ ├── Predictable security outcomes and quality metrics      │
│ ├── Data-driven security decision making                   │
│ ├── Advanced security testing and validation techniques    │
│ ├── Continuous security monitoring and improvement         │
│ └── Security ROI and business value measurement            │
│                                                             │
│ Typical Activities:                                         │
│ ├── Security metrics dashboard and reporting               │
│ ├── Predictive security analytics and trend analysis       │
│ ├── Advanced threat modeling with quantitative risk        │
│ ├── Continuous security validation and testing             │
│ └── Security performance benchmarking                      │
│                                                             │
│ Risk Level: Very Low - Data-driven security optimization   │
│ Current State: 2% of organizations (2024)                  │
└─────────────────────────────────────────────────────────────┘

LEVEL 5: OPTIMIZING (CONTINUOUS IMPROVEMENT)
┌─────────────────────────────────────────────────────────────┐
│ Characteristics:                                            │
│ ├── Continuous security process innovation and improvement │
│ ├── AI/ML-driven security testing and validation           │
│ ├── Self-healing and adaptive security mechanisms          │
│ ├── Industry-leading security practices and research       │
│ ├── Security-by-design culture throughout organization     │
│ └── Proactive threat hunting and prevention                │
│                                                             │
│ Typical Activities:                                         │
│ ├── AI-powered security code analysis and generation       │
│ ├── Automated security architecture optimization           │
│ ├── Predictive security vulnerability detection            │
│ ├── Self-adaptive threat modeling and response             │
│ └── Continuous security innovation and research             │
│                                                             │
│ Risk Level: Minimal - Leading-edge security practices      │
│ Current State: <1% of organizations (2024)                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 DevSecOps Implementation

**Definition:** A cultural and technical approach that integrates security practices and tools into the DevOps process, enabling organizations to deliver secure software at the speed of business.

### **🔄 DevSecOps Pipeline Architecture**

```
DevSecOps CI/CD Pipeline with Security Integration:

DEVELOPMENT PHASE:
┌─────────────────────────────────────────────────────────────┐
│                     Developer Workstation                   │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   IDE/      │    │   Local     │    │   Git/      │      │
│  │  Editor     │    │  Testing    │    │  Version    │      │
│  │  Security   │    │  Security   │    │  Control    │      │
│  │  Plugins    │    │  Scanning   │    │             │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│         │                   │                   │           │
│         ▼                   ▼                   ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ • SonarLint │    │ • Unit Tests│    │ • Pre-commit│      │
│  │ • ESLint    │    │ • SAST Scan │    │   Hooks     │      │
│  │ • Security  │    │ • Dependency│    │ • Secrets   │      │
│  │   Rules     │    │   Check     │    │   Detection │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
└─────────────────────────────────────────────────────────────┘

BUILD AND INTEGRATION PHASE:
┌─────────────────────────────────────────────────────────────┐
│                    CI/CD Pipeline Security                  │
│                                                             │
│ SOURCE CODE MANAGEMENT:                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │    Git/     │───▶│   Branch    │───▶│   Merge     │      │
│  │   GitHub/   │    │ Protection  │    │  Request    │      │
│  │   GitLab    │    │   Rules     │    │   Review    │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│         │                   │                   │           │
│         ▼                   ▼                   ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ • Access    │    │ • Required  │    │ • Security  │      │
│  │   Control   │    │   Reviews   │    │   Approval  │      │
│  │ • Audit Log │    │ • Status    │    │ • Code      │      │
│  │ • Backup    │    │   Checks    │    │   Quality   │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│                                                             │
│ BUILD SECURITY PIPELINE:                                    │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   Source    │───▶│   Static    │───▶│ Dependency  │      │
│  │    Code     │    │  Analysis   │    │  Scanning   │      │
│  │  Checkout   │    │   (SAST)    │    │   (SCA)     │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│         │                   │                   │           │
│         ▼                   ▼                   ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ • Sonarqube │    │ • Checkmarx │    │ • OWASP     │      │
│  │ • Veracode  │    │ • Fortify   │    │   Dependency│      │
│  │ • CodeClimate│    │ • ESLint    │    │   Check     │      │
│  │ • PMD       │    │ • Bandit    │    │ • Snyk      │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│                                                             │
│ CONTAINER SECURITY:                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   Image     │───▶│   Image     │───▶│   Image     │      │
│  │   Build     │    │  Scanning   │    │  Signing    │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│         │                   │                   │           │
│         ▼                   ▼                   ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ • Docker    │    │ • Clair     │    │ • Notary    │      │
│  │ • Kaniko    │    │ • Trivy     │    │ • Cosign    │      │
│  │ • Buildpacks│    │ • Anchore   │    │ • Harbor    │      │
│  │ • Jib       │    │ • Twistlock │    │ • Docker    │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
└─────────────────────────────────────────────────────────────┘

TEST AND VALIDATION PHASE:
┌─────────────────────────────────────────────────────────────┐
│                    Security Testing Pipeline                │
│                                                             │
│ DYNAMIC SECURITY TESTING:                                   │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ Application │───▶│   Dynamic   │───▶│Interactive  │      │
│  │ Deployment  │    │  Analysis   │    │  Analysis   │      │
│  │  (Staging)  │    │   (DAST)    │    │   (IAST)    │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│         │                   │                   │           │
│         ▼                   ▼                   ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ • Blue/Green│    │ • OWASP ZAP │    │ • Contrast  │      │
│  │ • Canary    │    │ • Burp Suite│    │ • Seeker    │      │
│  │ • Feature   │    │ • Acunetix  │    │ • Veracode  │      │
│  │   Flags     │    │ • Nessus    │    │   IAST      │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│                                                             │
│ INFRASTRUCTURE SECURITY TESTING:                            │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │Infrastructure│───▶│Configuration│───▶│ Compliance  │      │
│  │   as Code   │    │  Security   │    │  Scanning   │      │
│  │   (IaC)     │    │  Testing    │    │             │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│         │                   │                   │           │
│         ▼                   ▼                   ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ • Terraform│    │ • Checkov   │    │ • Prowler   │      │
│  │ • Ansible   │    │ • Terrascan │    │ • Scout     │      │
│  │ • CloudForm │    │ • tfsec     │    │ • Compliance│      │
│  │ • Pulumi    │    │ • KICS      │    │   Reports   │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
└─────────────────────────────────────────────────────────────┘

DEPLOYMENT AND MONITORING PHASE:
┌─────────────────────────────────────────────────────────────┐
│                Production Security Pipeline                 │
│                                                             │
│ SECURE DEPLOYMENT:                                          │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   Release   │───▶│   Security  │───▶│ Production  │      │
│  │  Approval   │    │   Gates     │    │ Deployment  │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│         │                   │                   │           │
│         ▼                   ▼                   ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ • Security  │    │ • Quality   │    │ • Zero-     │      │
│  │   Officer   │    │   Gates     │    │   Downtime  │      │
│  │   Review    │    │ • Vuln Scan │    │ • Rollback  │      │
│  │ • Compliance│    │ • Pen Test  │    │ • Monitoring│      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│                                                             │
│ RUNTIME SECURITY MONITORING:                                │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ Application │───▶│   Security  │───▶│  Incident   │      │
│  │ Performance │    │ Information │    │  Response   │      │
│  │ Monitoring  │    │   & Event   │    │ & Recovery  │      │
│  │   (APM)     │    │  Mgmt(SIEM) │    │             │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│         │                   │                   │           │
│         ▼                   ▼                   ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ • New Relic │    │ • Splunk    │    │ • PagerDuty │      │
│  │ • Datadog   │    │ • ELK Stack │    │ • VictorOps │      │
│  │ • AppDynamics│    │ • ArcSight  │    │ • Automated │      │
│  │ • Dynatrace │    │ • QRadar    │    │   Response  │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### **🛠️ DevSecOps Tool Integration**

```
DevSecOps Security Tool Ecosystem:

STATIC APPLICATION SECURITY TESTING (SAST):
┌─────────────────────────────────────────────────────────────┐
│ Code Analysis and Vulnerability Detection:                 │
│                                                             │
│ Commercial SAST Tools:                                      │
│ ├── Veracode Static Analysis                               │
│ │   ├── Support for 100+ languages and frameworks         │
│ │   ├── IDE integration and developer feedback             │
│ │   ├── Policy-based security scanning                     │
│ │   ├── Compliance reporting (OWASP, SANS)                 │
│ │   └── CI/CD pipeline integration                         │
│ │                                                          │
│ ├── Checkmarx CxSAST                                       │
│ │   ├── Source code analysis with low false positives     │
│ │   ├── Custom rule creation and tuning                    │
│ │   ├── Incremental scanning for faster results            │
│ │   ├── Visual code flow analysis                          │
│ │   └── Enterprise integration and scalability             │
│ │                                                          │
│ ├── Fortify Static Code Analyzer                           │
│ │   ├── Advanced taint analysis and data flow tracking    │
│ │   ├── Security rule packs and custom rules               │
│ │   ├── Prioritization and risk-based analysis            │
│ │   ├── Integration with Fortify Software Security Center │
│ │   └── Audit workbench for result analysis               │
│ │                                                          │
│ └── SonarQube Security                                      │
│     ├── Code quality and security analysis                 │
│     ├── Technical debt and maintainability metrics         │
│     ├── Quality gates and branch analysis                  │
│     ├── Developer IDE integration                          │
│     └── Community and enterprise editions                  │
│                                                             │
│ Open Source SAST Tools:                                     │
│ ├── Bandit (Python security linter)                        │
│ ├── ESLint (JavaScript security rules)                     │
│ ├── PMD (Java, JavaScript, XML analysis)                   │
│ ├── SpotBugs (Java bytecode analysis)                      │
│ ├── Brakeman (Ruby on Rails security scanner)              │
│ └── Gosec (Go security analyzer)                           │
└─────────────────────────────────────────────────────────────┘

DYNAMIC APPLICATION SECURITY TESTING (DAST):
┌─────────────────────────────────────────────────────────────┐
│ Runtime Security Testing and Validation:                   │
│                                                             │
│ Web Application DAST Tools:                                 │
│ ├── OWASP ZAP (Zed Attack Proxy)                          │
│ │   ├── Free and open source web app scanner              │
│ │   ├── Automated and manual security testing              │
│ │   ├── API security testing capabilities                  │
│ │   ├── CI/CD integration and automation                   │
│ │   └── Extensive plugin ecosystem                         │
│ │                                                          │
│ ├── Burp Suite Professional                                │
│ │   ├── Advanced web vulnerability scanner                 │
│ │   ├── Manual testing and penetration testing tools      │
│ │   ├── Extensible through BApp Store                      │
│ │   ├── Collaboration and reporting features               │
│ │   └── Enterprise edition for scaled testing              │
│ │                                                          │
│ ├── Acunetix Web Vulnerability Scanner                     │
│ │   ├── Automated vulnerability detection                  │
│ │   ├── JavaScript and SPA application support            │
│ │   ├── Network security scanning                          │
│ │   ├── Compliance reporting (PCI DSS, OWASP)             │
│ │   └── Integration with issue tracking systems           │
│ │                                                          │
│ └── Rapid7 AppSpider                                       │
│     ├── Enterprise web application security scanning       │
│     ├── Modern web technology support (AJAX, HTML5)        │
│     ├── Attack replay and validation                       │
│     ├── Custom scripting and workflow automation           │
│     └── Integration with Rapid7 Insight platform           │
│                                                             │
│ API Security Testing:                                       │
│ ├── Postman Security Testing                               │
│ ├── REST Assured (Java API testing framework)              │
│ ├── OWASP API Security Top 10 testing                      │
│ ├── GraphQL security testing tools                         │
│ └── gRPC security testing frameworks                       │
└─────────────────────────────────────────────────────────────┘

SOFTWARE COMPOSITION ANALYSIS (SCA):
┌─────────────────────────────────────────────────────────────┐
│ Third-party Component and Dependency Security:             │
│                                                             │
│ Commercial SCA Solutions:                                   │
│ ├── Snyk Open Source                                       │
│ │   ├── Vulnerability database with detailed remediation   │
│ │   ├── License compliance and legal risk analysis         │
│ │   ├── Automated pull request generation for fixes        │
│ │   ├── IDE and CI/CD integration                          │
│ │   └── Container and infrastructure scanning              │
│ │                                                          │
│ ├── WhiteSource (Mend)                                     │
│ │   ├── Comprehensive open source inventory                │
│ │   ├── Real-time vulnerability alerts                     │
│ │   ├── Policy enforcement and governance                  │
│ │   ├── Remediation guidance and prioritization            │
│ │   └── Supply chain risk management                       │
│ │                                                          │
│ ├── Black Duck by Synopsys                                 │
│ │   ├── Binary and source code analysis                    │
│ │   ├── Comprehensive vulnerability and license database   │
│ │   ├── Container and cloud environment scanning           │
│ │   ├── Supply chain security and risk assessment          │
│ │   └── Enterprise policy management                       │
│ │                                                          │
│ └── Veracode Software Composition Analysis                 │
│     ├── Agent-based and agentless scanning                 │
│     ├── Policy-based vulnerability management              │
│     ├── Developer-friendly remediation guidance            │
│     ├── Integration with Veracode platform                 │
│     └── Continuous monitoring and alerting                 │
│                                                             │
│ Open Source SCA Tools:                                      │
│ ├── OWASP Dependency Check                                 │
│ ├── npm audit (Node.js dependency auditing)                │
│ ├── pip-audit (Python package vulnerability scanner)       │
│ ├── Bundler Audit (Ruby gem vulnerability scanner)         │
│ ├── Go vulnerability scanner (govulncheck)                 │
│ └── Retire.js (JavaScript library vulnerability scanner)   │
└─────────────────────────────────────────────────────────────┘

INTERACTIVE APPLICATION SECURITY TESTING (IAST):
┌─────────────────────────────────────────────────────────────┐
│ Runtime Application Security Analysis:                     │
│                                                             │
│ IAST Solutions:                                             │
│ ├── Contrast Security                                       │
│ │   ├── Runtime application security and protection        │
│ │   ├── Accurate vulnerability detection with low FPs      │
│ │   ├── Real-time attack blocking and protection           │
│ │   ├── DevSecOps integration and developer experience     │
│ │   └── Language-specific instrumentation agents           │
│ │                                                          │
│ ├── Seeker by Synopsys                                     │
│ │   ├── Interactive application security testing           │
│ │   ├── Microservices and API security analysis            │
│ │   ├── Cloud-native application support                   │
│ │   ├── Integration with existing testing frameworks       │
│ │   └── Detailed remediation guidance                      │
│ │                                                          │
│ └── Veracode IAST                                           │
│     ├── Continuous security analysis during QA testing     │
│     ├── Accurate results with application context          │
│     ├── Integration with existing test automation          │
│     ├── Seamless developer workflow integration            │
│     └── Comprehensive vulnerability coverage               │
│                                                             │
│ Benefits of IAST:                                           │
│ ├── Lower false positive rates compared to SAST/DAST       │
│ ├── Real-time vulnerability detection during testing       │
│ ├── Detailed attack vectors and remediation guidance       │
│ ├── Integration with existing development and test tools    │
│ └── Continuous security validation throughout development   │
└─────────────────────────────────────────────────────────────┘
```

### **📈 DevSecOps Metrics and KPIs**

```
DevSecOps Security Metrics Dashboard:

SECURITY PERFORMANCE INDICATORS:
┌─────────────────────────────────────────────────────────────┐
│ Velocity and Quality Metrics:                              │
│                                                             │
│ Development Velocity:                                       │
│ ├── Mean Time to Detection (MTTD): 2.1 days (target: <1d)  │
│ ├── Mean Time to Resolution (MTTR): 5.3 days (target: <3d) │
│ ├── Security Defect Density: 1.2 per KLOC (target: <0.8)  │
│ ├── Security Test Coverage: 78% (target: >85%)             │
│ ├── Failed Security Gates: 12% (target: <5%)               │
│ └── Security Debt Ratio: 15% (target: <10%)                │
│                                                             │
│ Security Quality:                                           │
│ ├── Critical Vulnerabilities in Production: 0 (target: 0)  │
│ ├── High Severity Issues: 3 (target: <2)                   │
│ ├── False Positive Rate: 25% (target: <15%)                │
│ ├── Security Review Coverage: 95% (target: 100%)           │
│ ├── Automated vs Manual Testing: 80/20 (target: 85/15)     │
│ └── Security Training Completion: 89% (target: >95%)       │
│                                                             │
│ Business Impact:                                            │
│ ├── Security-related Downtime: 0.2% (target: <0.1%)        │
│ ├── Customer Security Incidents: 0 (target: 0)             │
│ ├── Compliance Violations: 1 (target: 0)                   │
│ ├── Security ROI: 300% (target: >250%)                     │
│ └── Customer Trust Score: 4.2/5 (target: >4.5)            │
└─────────────────────────────────────────────────────────────┘

PIPELINE SECURITY METRICS:
┌─────────────────────────────────────────────────────────────┐
│ CI/CD Security Performance:                                │
│                                                             │
│ Build Security:                                             │
│ ├── SAST Scan Success Rate: 98% (target: >99%)             │
│ ├── SAST Scan Duration: 8 min (target: <10 min)            │
│ ├── Dependency Check Success: 95% (target: >98%)           │
│ ├── Container Image Scan Pass Rate: 92% (target: >95%)     │
│ ├── Secret Detection Accuracy: 97% (target: >99%)          │
│ └── Build Security Gate Failures: 8% (target: <5%)         │
│                                                             │
│ Test Security:                                              │
│ ├── DAST Scan Coverage: 85% (target: >90%)                 │
│ ├── DAST Scan Duration: 45 min (target: <30 min)           │
│ ├── API Security Test Coverage: 78% (target: >85%)         │
│ ├── Security Test Automation: 82% (target: >90%)           │
│ ├── Penetration Test Frequency: Quarterly (target: Monthly)│
│ └── Security Regression Detection: 15 (target: >20)        │
│                                                             │
│ Deployment Security:                                        │
│ ├── Production Security Gate Pass: 88% (target: >95%)      │
│ ├── Security Configuration Drift: 5% (target: <2%)         │
│ ├── Runtime Security Alerts: 23/day (target: <10/day)     │
│ ├── Security Incident Response Time: 25 min (target: <15min)│
│ ├── Rollback Due to Security: 2% (target: <1%)             │
│ └── Security Monitoring Coverage: 94% (target: >98%)       │
└─────────────────────────────────────────────────────────────┘

TEAM AND CULTURE METRICS:
┌─────────────────────────────────────────────────────────────┐
│ Security Culture and Maturity:                             │
│                                                             │
│ Security Awareness:                                         │
│ ├── Security Training Hours per Developer: 16 (target: >20)│
│ ├── Security Certification Rate: 45% (target: >60%)        │
│ ├── Security Champions Active: 12 (target: >15)            │
│ ├── Security Best Practice Adoption: 78% (target: >85%)    │
│ ├── Security Policy Compliance: 92% (target: >95%)         │
│ └── Developer Security Satisfaction: 3.8/5 (target: >4.0) │
│                                                             │
│ Collaboration and Communication:                            │
│ ├── Security-Dev Collaboration Score: 4.1/5 (target: >4.5)│
│ ├── Cross-functional Security Reviews: 89% (target: >95%)  │
│ ├── Security Feedback Loop Time: 2.3 days (target: <1 day)│
│ ├── Security Knowledge Sharing Sessions: 8/month (target: >10)│
│ ├── Security Issue Escalation Rate: 12% (target: <8%)      │
│ └── Security Tool User Adoption: 85% (target: >90%)        │
│                                                             │
│ Continuous Improvement:                                     │
│ ├── Security Process Improvement Suggestions: 25 (target: >30)│
│ ├── Security Tool Evaluation and Updates: 4/year (target: >6)│
│ ├── Security Lessons Learned Sessions: 6/year (target: >8) │
│ ├── Security Innovation Projects: 3 (target: >5)           │
│ └── Security Maturity Level: 3.2/5 (target: >4.0)         │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔒 Secure Coding Practices

**Definition:** A set of programming techniques, standards, and methodologies designed to prevent common security vulnerabilities and ensure that software is developed with security considerations integrated from the beginning.

### **🛡️ OWASP Top 10 Secure Coding Guidelines**

```
OWASP Top 10 2021 Secure Coding Prevention:

A01:2021 - BROKEN ACCESS CONTROL
┌─────────────────────────────────────────────────────────────┐
│ Vulnerability Description:                                  │
│ Failures related to the enforcement of proper access       │
│ control policies, allowing users to access resources       │
│ they should not be able to access.                         │
│                                                             │
│ Common Attack Scenarios:                                    │
│ ├── Vertical privilege escalation (user to admin)          │
│ ├── Horizontal privilege escalation (user to user)         │
│ ├── Direct object reference manipulation                   │
│ ├── Missing function level access control                  │
│ ├── Insecure direct object references (IDOR)               │
│ └── Metadata manipulation and tampering                    │
│                                                             │
│ Secure Coding Prevention:                                   │
│ ├── Implement deny-by-default access control               │
│ ├── Use centralized access control mechanisms              │
│ ├── Validate permissions on server-side for every request  │
│ ├── Implement proper session management                    │
│ ├── Use attribute-based access control (ABAC) when needed  │
│ ├── Log access control failures and alert administrators   │
│ └── Conduct regular access control testing and reviews     │
│                                                             │
│ Code Example (Java):                                        │
│ ```java                                                     │
│ @PreAuthorize("hasRole('ADMIN') and #userId == authentication.principal.id")                                          │
│ public User updateUser(@PathVariable Long userId, @RequestBody User user) {                                          │
│     // Server-side authorization check                     │
│     if (!securityService.canAccessUser(getCurrentUser(), userId)) {                                                  │
│         throw new AccessDeniedException("Insufficient privileges");                                                  │
│     }                                                       │
│     return userService.updateUser(userId, user);           │
│ }                                                           │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘

A02:2021 - CRYPTOGRAPHIC FAILURES
┌─────────────────────────────────────────────────────────────┐
│ Vulnerability Description:                                  │
│ Failures related to cryptography or lack thereof, which    │
│ often lead to sensitive data exposure or system compromise. │
│                                                             │
│ Common Attack Scenarios:                                    │
│ ├── Weak or outdated cryptographic algorithms              │
│ ├── Insufficient key management and protection             │
│ ├── Data transmitted in clear text                         │
│ ├── Weak password storage mechanisms                       │
│ ├── Improper certificate validation                        │
│ └── Missing encryption of sensitive data at rest           │
│                                                             │
│ Secure Coding Prevention:                                   │
│ ├── Use strong, up-to-date cryptographic algorithms        │
│ ├── Implement proper key management practices              │
│ ├── Encrypt sensitive data at rest and in transit          │
│ ├── Use secure password hashing (bcrypt, Argon2)           │
│ ├── Implement proper certificate validation                │
│ ├── Disable insecure protocols (SSL, TLS < 1.2)            │
│ └── Use cryptographically secure random number generators  │
│                                                             │
│ Code Example (Python):                                      │
│ ```python                                                   │
│ import bcrypt                                               │
│ from cryptography.fernet import Fernet                      │
│                                                             │
│ def hash_password(password: str) -> bytes:                  │
│     """Securely hash password using bcrypt"""              │
│     salt = bcrypt.gensalt(rounds=12)                        │
│     return bcrypt.hashpw(password.encode('utf-8'), salt)    │
│                                                             │
│ def encrypt_sensitive_data(data: str, key: bytes) -> bytes: │
│     """Encrypt sensitive data using Fernet"""              │
│     f = Fernet(key)                                         │
│     return f.encrypt(data.encode('utf-8'))                  │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘

A03:2021 - INJECTION
┌─────────────────────────────────────────────────────────────┐
│ Vulnerability Description:                                  │
│ Occurs when untrusted data is sent to an interpreter as    │
│ part of a command or query, allowing attackers to execute  │
│ unintended commands or access data without authorization.   │
│                                                             │
│ Common Injection Types:                                     │
│ ├── SQL Injection (SQLi)                                   │
│ ├── NoSQL Injection                                        │
│ ├── OS Command Injection                                   │
│ ├── LDAP Injection                                         │
│ ├── Expression Language Injection                          │
│ └── Server-Side Template Injection (SSTI)                  │
│                                                             │
│ Secure Coding Prevention:                                   │
│ ├── Use parameterized queries/prepared statements          │
│ ├── Implement input validation and sanitization            │
│ ├── Use stored procedures with proper parameter binding    │
│ ├── Escape special characters in dynamic queries           │
│ ├── Implement least privilege database access              │
│ ├── Use allow-list input validation                        │
│ └── Enable database query logging and monitoring           │
│                                                             │
│ Code Example (Java with JPA):                              │
│ ```java                                                     │
│ @Repository                                                 │
│ public class UserRepository {                               │
│     @PersistenceContext                                     │
│     private EntityManager entityManager;                   │
│                                                             │
│     // SECURE: Using parameterized query                   │
│     public User findUserByEmail(String email) {            │
│         TypedQuery<User> query = entityManager.createQuery(│
│             "SELECT u FROM User u WHERE u.email = :email", User.class);                                             │
│         query.setParameter("email", email);                │
│         return query.getSingleResult();                    │
│     }                                                       │
│                                                             │
│     // INSECURE: String concatenation - DON'T DO THIS      │
│     // String sql = "SELECT * FROM users WHERE email = '" + email + "'";                                            │
│ }                                                           │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘

A04:2021 - INSECURE DESIGN
┌─────────────────────────────────────────────────────────────┐
│ Vulnerability Description:                                  │
│ Risks related to design flaws and missing or ineffective   │
│ control design, representing different weaknesses          │
│ expressed as "missing or ineffective control design."      │
│                                                             │
│ Common Design Flaws:                                        │
│ ├── Missing business logic validation                      │
│ ├── Insufficient threat modeling                           │
│ ├── Inadequate security architecture                       │
│ ├── Missing defense in depth                               │
│ ├── Insufficient secure development lifecycle              │
│ └── Lack of security requirements                          │
│                                                             │
│ Secure Design Prevention:                                   │
│ ├── Establish secure development lifecycle (SSDLC)         │
│ ├── Use threat modeling in design phase                    │
│ ├── Implement defense in depth strategies                  │
│ ├── Apply secure design principles and patterns            │
│ ├── Conduct security architecture reviews                  │
│ ├── Define clear security requirements                     │
│ └── Use security reference architectures                   │
│                                                             │
│ Design Pattern Example:                                     │
│ ```                                                         │
│ Secure Multi-Factor Authentication Design:                 │
│                                                             │
│ 1. Primary Authentication (something you know)             │
│    ├── Strong password policy enforcement                  │
│    ├── Account lockout after failed attempts               │
│    └── Password complexity requirements                    │
│                                                             │
│ 2. Secondary Authentication (something you have)           │
│    ├── TOTP (Time-based One-Time Password)                 │
│    ├── SMS/Email codes with rate limiting                  │
│    └── Hardware tokens or mobile apps                      │
│                                                             │
│ 3. Risk-based Authentication                               │
│    ├── Device fingerprinting                               │
│    ├── Geolocation analysis                                │
│    ├── Behavioral pattern analysis                         │
│    └── Adaptive authentication based on risk score        │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘

A05:2021 - SECURITY MISCONFIGURATION
┌─────────────────────────────────────────────────────────────┐
│ Vulnerability Description:                                  │
│ Security misconfigurations occur when security settings    │
│ are defined, implemented, and maintained improperly,       │
│ often due to insecure default configurations.              │
│                                                             │
│ Common Misconfigurations:                                   │
│ ├── Default accounts and passwords                         │
│ ├── Unnecessary features enabled                           │
│ ├── Missing security headers                               │
│ ├── Outdated software components                           │
│ ├── Improper error handling                                │
│ └── Excessive privileges and permissions                   │
│                                                             │
│ Secure Configuration Prevention:                            │
│ ├── Implement secure configuration baselines               │
│ ├── Use automated configuration management                 │
│ ├── Regular security configuration reviews                 │
│ ├── Implement proper error handling                        │
│ ├── Remove or disable unnecessary features                 │
│ ├── Configure appropriate security headers                 │
│ └── Establish secure deployment processes                  │
│                                                             │
│ Security Headers Example (Spring Boot):                    │
│ ```java                                                     │
│ @Configuration                                              │
│ @EnableWebSecurity                                          │
│ public class SecurityConfig {                               │
│                                                             │
│     @Bean                                                   │
│     public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {                                    │
│         http.headers(headers -> headers                     │
│             .frameOptions().deny()                          │
│             .contentTypeOptions().and()                     │
│             .httpStrictTransportSecurity(hstsConfig ->      │
│                 hstsConfig.maxAgeInSeconds(31536000)        │
│                     .includeSubdomains(true))               │
│             .and()                                          │
│         ).sessionManagement(session ->                      │
│             session.sessionCreationPolicy(STATELESS)       │
│         );                                                  │
│         return http.build();                                │
│     }                                                       │
│ }                                                           │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘

A06:2021 - VULNERABLE AND OUTDATED COMPONENTS
┌─────────────────────────────────────────────────────────────┐
│ Vulnerability Description:                                  │
│ Using components with known vulnerabilities or outdated    │
│ versions that may contain security flaws, including        │
│ both directly used and nested dependencies.                │
│                                                             │
│ Common Component Risks:                                     │
│ ├── Outdated libraries and frameworks                      │
│ ├── Unmaintained dependencies                              │
│ ├── Unknown component inventory                            │
│ ├── Insecure component configurations                      │
│ ├── Missing security patches                               │
│ └── Transitive dependency vulnerabilities                  │
│                                                             │
│ Secure Component Management:                                │
│ ├── Maintain component inventory and versions              │
│ ├── Regular vulnerability scanning of dependencies         │
│ ├── Implement automated dependency updates                 │
│ ├── Use dependency management tools                        │
│ ├── Monitor security advisories                            │
│ ├── Remove unused or unnecessary components                │
│ └── Verify component integrity and authenticity            │
│                                                             │
│ Dependency Management Example (Maven):                     │
│ ```xml                                                      │
│ <plugins>                                                   │
│     <!-- OWASP Dependency Check Plugin -->                 │
│     <plugin>                                                │
│         <groupId>org.owasp</groupId>                        │
│         <artifactId>dependency-check-maven</artifactId>     │
│         <version>8.4.0</version>                            │
│         <configuration>                                     │
│             <failBuildOnCVSS>7</failBuildOnCVSS>           │
│             <suppressionFiles>                              │
│                 <suppressionFile>dependency-check-suppressions.xml</suppressionFile>                               │
│             </suppressionFiles>                             │
│         </configuration>                                    │
│         <executions>                                        │
│             <execution>                                     │
│                 <goals><goal>check</goal></goals>           │
│             </execution>                                    │
│         </executions>                                       │
│     </plugin>                                               │
│ </plugins>                                                  │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘
```

### **🔍 Input Validation and Output Encoding**

```
Comprehensive Input Validation and Output Encoding:

INPUT VALIDATION STRATEGIES:
┌─────────────────────────────────────────────────────────────┐
│ Server-Side Input Validation:                              │
│                                                             │
│ Validation Approaches:                                      │
│ ├── Allow-list (Whitelist) Validation                      │
│ │   ├── Define acceptable input patterns                   │
│ │   ├── Use regular expressions for format validation      │
│ │   ├── Validate against predefined value sets             │
│ │   ├── Check data type and length constraints             │
│ │   └── Reject any input that doesn't match criteria       │
│ │                                                          │
│ ├── Deny-list (Blacklist) Validation                       │
│ │   ├── Block known malicious patterns                     │
│ │   ├── Filter dangerous characters and strings            │
│ │   ├── Use with caution - easy to bypass                  │
│ │   ├── Should be supplementary to allow-list              │
│ │   └── Regular updates needed for new threats             │
│ │                                                          │
│ └── Hybrid Validation Approach                             │
│     ├── Combine allow-list and deny-list techniques        │
│     ├── Multi-layered validation strategy                  │
│     ├── Context-specific validation rules                  │
│     └── Defense in depth principle                         │
│                                                             │
│ Validation Implementation (Java):                           │
│ ```java                                                     │
│ @Component                                                  │
│ public class InputValidator {                               │
│                                                             │
│     private static final Pattern EMAIL_PATTERN =           │
│         Pattern.compile("^[A-Za-z0-9+_.-]+@([A-Za-z0-9.-]+\\.[A-Za-z]{2,})$");                                     │
│                                                             │
│     private static final Pattern PHONE_PATTERN =           │
│         Pattern.compile("^\\+?[1-9]\\d{1,14}$");           │
│                                                             │
│     public boolean validateEmail(String email) {           │
│         if (email == null || email.length() > 254) {       │
│             return false;                                   │
│         }                                                   │
│         return EMAIL_PATTERN.matcher(email).matches();     │
│     }                                                       │
│                                                             │
│     public boolean validatePhoneNumber(String phone) {     │
│         if (phone == null || phone.length() > 15) {        │
│             return false;                                   │
│         }                                                   │
│         return PHONE_PATTERN.matcher(phone).matches();     │
│     }                                                       │
│                                                             │
│     public String sanitizeInput(String input) {            │
│         if (input == null) return null;                     │
│         // Remove dangerous characters                      │
│         return input.replaceAll("[<>\"'%;()&+]", "");      │
│     }                                                       │
│ }                                                           │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘

OUTPUT ENCODING STRATEGIES:
┌─────────────────────────────────────────────────────────────┐
│ Context-Aware Output Encoding:                             │
│                                                             │
│ HTML Context Encoding:                                      │
│ ├── HTML Entity Encoding                                   │
│ │   ├── < becomes &lt;                                     │
│ │   ├── > becomes &gt;                                     │
│ │   ├── & becomes &amp;                                    │
│ │   ├── " becomes &quot;                                   │
│ │   └── ' becomes &#x27;                                   │
│ │                                                          │
│ ├── HTML Attribute Encoding                                │
│ │   ├── Encode for HTML attribute context                  │
│ │   ├── Additional encoding for quotes and spaces          │
│ │   ├── Use proper quoting of attribute values             │
│ │   └── Validate attribute names and values                │
│ │                                                          │
│ └── JavaScript Context Encoding                            │
│     ├── Unicode escaping for JavaScript strings            │
│     ├── JSON encoding for data structures                  │
│     ├── Avoid dynamic code generation                      │
│     └── Use safe APIs for DOM manipulation                 │
│                                                             │
│ URL Context Encoding:                                       │
│ ├── URL Parameter Encoding                                 │
│ │   ├── Percent-encoding for special characters            │
│ │   ├── Space becomes %20                                  │
│ │   ├── & becomes %26                                      │
│ │   └── + becomes %2B                                      │
│ │                                                          │
│ └── Path Segment Encoding                                  │
│     ├── Encode path separators and special characters      │
│     ├── Prevent directory traversal attacks                │
│     └── Validate and canonicalize paths                    │
│                                                             │
│ CSS Context Encoding:                                       │
│ ├── CSS Property Value Encoding                            │
│ ├── Unicode escaping for CSS content                       │
│ ├── Avoid user-controlled CSS injection                    │
│ └── Use CSS property whitelisting                          │
│                                                             │
│ Output Encoding Implementation (Java):                     │
│ ```java                                                     │
│ import org.apache.commons.text.StringEscapeUtils;          │
│                                                             │
│ @Component                                                  │
│ public class OutputEncoder {                                │
│                                                             │
│     public String encodeForHTML(String input) {            │
│         if (input == null) return null;                     │
│         return StringEscapeUtils.escapeHtml4(input);        │
│     }                                                       │
│                                                             │
│     public String encodeForHTMLAttribute(String input) {   │
│         if (input == null) return null;                     │
│         return StringEscapeUtils.escapeHtml4(input)         │
│             .replace("'", "&#x27;")                         │
│             .replace("/", "&#x2F;");                        │
│     }                                                       │
│                                                             │
│     public String encodeForJavaScript(String input) {      │
│         if (input == null) return null;                     │
│         return StringEscapeUtils.escapeEcmaScript(input);   │
│     }                                                       │
│                                                             │
│     public String encodeForURL(String input) {             │
│         if (input == null) return null;                     │
│         try {                                               │
│             return URLEncoder.encode(input, StandardCharsets.UTF_8);                                                │
│         } catch (Exception e) {                             │
│             throw new RuntimeException("URL encoding failed", e);                                                   │
│         }                                                   │
│     }                                                       │
│ }                                                           │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘

CONTENT SECURITY POLICY (CSP):
┌─────────────────────────────────────────────────────────────┐
│ CSP Implementation for XSS Prevention:                     │
│                                                             │
│ CSP Directive Categories:                                   │
│ ├── Resource Loading Directives                            │
│ │   ├── script-src: Control script sources                 │
│ │   ├── style-src: Control stylesheet sources              │
│ │   ├── img-src: Control image sources                     │
│ │   ├── font-src: Control font sources                     │
│ │   └── media-src: Control audio/video sources             │
│ │                                                          │
│ ├── Document Directives                                     │
│ │   ├── base-uri: Restrict <base> element URLs             │
│ │   ├── sandbox: Enable sandboxing                         │
│ │   ├── form-action: Restrict form submission targets      │
│ │   └── frame-ancestors: Control frame embedding           │
│ │                                                          │
│ └── Navigation Directives                                   │
│     ├── navigate-to: Restrict navigation targets           │
│     ├── upgrade-insecure-requests: Force HTTPS             │
│     └── block-all-mixed-content: Block mixed content       │
│                                                             │
│ CSP Configuration Example:                                  │
│ ```                                                         │
│ Content-Security-Policy:                                   │
│   default-src 'self';                                      │
│   script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net;                                                       │
│   style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;                                                    │
│   img-src 'self' data: https:;                             │
│   font-src 'self' https://fonts.gstatic.com;               │
│   connect-src 'self' https://api.example.com;              │
│   frame-src 'none';                                        │
│   object-src 'none';                                       │
│   upgrade-insecure-requests;                               │
│   report-uri /csp-report                                   │
│ ```                                                         │
│                                                             │
│ CSP Implementation (Spring Boot):                          │
│ ```java                                                     │
│ @Configuration                                              │
│ public class SecurityHeadersConfig implements WebMvcConfigurer {                                                    │
│                                                             │
│     @Override                                               │
│     public void addInterceptors(InterceptorRegistry registry) {                                                     │
│         registry.addInterceptor(new HandlerInterceptor() { │
│             @Override                                       │
│             public boolean preHandle(HttpServletRequest request,                                                    │
│                     HttpServletResponse response, Object handler) {                                                 │
│                 response.setHeader("Content-Security-Policy",                                                       │
│                     "default-src 'self'; " +               │
│                     "script-src 'self' 'unsafe-inline'; " +│
│                     "style-src 'self' 'unsafe-inline'; " + │
│                     "img-src 'self' data: https:; " +      │
│                     "font-src 'self' https://fonts.gstatic.com; " +                                                │
│                     "frame-src 'none'; " +                 │
│                     "object-src 'none'");                  │
│                 return true;                                │
│             }                                               │
│         });                                                 │
│     }                                                       │
│ }                                                           │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘
```

### **🔐 Authentication and Session Management**

```
Secure Authentication and Session Management:

AUTHENTICATION BEST PRACTICES:
┌─────────────────────────────────────────────────────────────┐
│ Multi-Factor Authentication Implementation:                 │
│                                                             │
│ Authentication Factors:                                     │
│ ├── Something You Know (Knowledge)                         │
│ │   ├── Strong password requirements                       │
│ │   ├── Password complexity enforcement                    │
│ │   ├── Password history and expiration                    │
│ │   ├── Account lockout policies                           │
│ │   └── CAPTCHA for brute force protection                 │
│ │                                                          │
│ ├── Something You Have (Possession)                        │
│ │   ├── Time-based One-Time Passwords (TOTP)              │
│ │   ├── SMS-based authentication codes                     │
│ │   ├── Hardware security keys (FIDO2/WebAuthn)            │
│ │   ├── Mobile authenticator applications                  │
│ │   └── Smart cards and certificates                       │
│ │                                                          │
│ └── Something You Are (Inherence)                          │
│     ├── Fingerprint recognition                            │
│     ├── Facial recognition                                 │
│     ├── Voice recognition                                  │
│     ├── Iris scanning                                      │
│     └── Behavioral biometrics                              │
│                                                             │
│ Password Security Implementation (Java):                   │
│ ```java                                                     │
│ @Service                                                    │
│ public class AuthenticationService {                        │
│                                                             │
│     private final BCryptPasswordEncoder passwordEncoder =  │
│         new BCryptPasswordEncoder(12);                      │
│                                                             │
│     public String hashPassword(String plainPassword) {     │
│         return passwordEncoder.encode(plainPassword);       │
│     }                                                       │
│                                                             │
│     public boolean verifyPassword(String plainPassword, String hashedPassword) {                                   │
│         return passwordEncoder.matches(plainPassword, hashedPassword);                                             │
│     }                                                       │
│                                                             │
│     public boolean isPasswordComplex(String password) {    │
│         return password.length() >= 12 &&                  │
│                password.matches(".*[a-z].*") &&            │
│                password.matches(".*[A-Z].*") &&            │
│                password.matches(".*\\d.*") &&              │
│                password.matches(".*[!@#$%^&*()].*");       │
│     }                                                       │
│                                                             │
│     @Async                                                  │
│     public void logFailedAttempt(String username, String ipAddress) {                                              │
│         securityEventService.recordFailedLogin(username, ipAddress);                                               │
│         if (getFailedAttempts(username) >= 5) {            │
│             accountLockoutService.lockAccount(username);    │
│         }                                                   │
│     }                                                       │
│ }                                                           │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘

SESSION MANAGEMENT SECURITY:
┌─────────────────────────────────────────────────────────────┐
│ Secure Session Implementation:                              │
│                                                             │
│ Session Security Controls:                                  │
│ ├── Session Token Generation                               │
│ │   ├── Cryptographically secure random tokens             │
│ │   ├── Sufficient token length (128+ bits)                │
│ │   ├── No predictable patterns in tokens                  │
│ │   ├── Base64 or hexadecimal encoding                     │
│ │   └── Regular token rotation                             │
│ │                                                          │
│ ├── Session Cookie Security                                 │
│ │   ├── Secure flag for HTTPS-only transmission            │
│ │   ├── HttpOnly flag to prevent XSS access                │
│ │   ├── SameSite attribute for CSRF protection             │
│ │   ├── Appropriate domain and path settings               │
│ │   └── Reasonable expiration times                        │
│ │                                                          │
│ ├── Session Lifecycle Management                            │
│ │   ├── Session regeneration after authentication          │
│ │   ├── Session invalidation on logout                     │
│ │   ├── Idle timeout enforcement                           │
│ │   ├── Absolute session timeout                           │
│ │   └── Concurrent session limitation                      │
│ │                                                          │
│ └── Session Storage Security                                │
│     ├── Server-side session storage                        │
│     ├── Encrypted session data                             │
│     ├── Database or Redis session store                    │
│     ├── Session data integrity validation                  │
│     └── Secure session cleanup                             │
│                                                             │
│ Session Management Implementation (Spring Boot):           │
│ ```java                                                     │
│ @Configuration                                              │
│ @EnableWebSecurity                                          │
│ public class SessionConfig {                                │
│                                                             │
│     @Bean                                                   │
│     public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {                                   │
│         http.sessionManagement(session -> session          │
│             .sessionCreationPolicy(IF_REQUIRED)            │
│             .maximumSessions(1)                             │
│             .maxSessionsPreventsLogin(false)                │
│             .sessionRegistry(sessionRegistry())             │
│             .and()                                          │
│             .sessionFixation().changeSessionId()           │
│             .invalidSessionUrl("/login?expired")           │
│         );                                                  │
│                                                             │
│         // Configure session cookies                        │
│         http.sessionManagement(session -> session          │
│             .sessionCookieName("JSESSIONID")               │
│         );                                                  │
│                                                             │
│         return http.build();                                │
│     }                                                       │
│                                                             │
│     @Bean                                                   │
│     public HttpSessionEventPublisher httpSessionEventPublisher() {                                                │
│         return new HttpSessionEventPublisher();             │
│     }                                                       │
│                                                             │
│     @EventListener                                          │
│     public void onSessionCreated(HttpSessionCreatedEvent event) {                                                  │
│         HttpSession session = event.getSession();           │
│         session.setMaxInactiveInterval(1800); // 30 minutes│
│         securityAuditService.logSessionCreated(session.getId());                                                   │
│     }                                                       │
│                                                             │
│     @EventListener                                          │
│     public void onSessionDestroyed(HttpSessionDestroyedEvent event) {                                              │
│         securityAuditService.logSessionDestroyed(event.getSession().getId());                                     │
│     }                                                       │
│ }                                                           │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘

JSON WEB TOKEN (JWT) SECURITY:
┌─────────────────────────────────────────────────────────────┐
│ Secure JWT Implementation:                                  │
│                                                             │
│ JWT Security Best Practices:                                │
│ ├── Algorithm Security                                      │
│ │   ├── Use strong signing algorithms (RS256, ES256)       │
│ │   ├── Avoid the "none" algorithm                         │
│ │   ├── Validate algorithm in token header                 │
│ │   ├── Use asymmetric keys for distributed systems        │
│ │   └── Implement proper key rotation                      │
│ │                                                          │
│ ├── Payload Security                                        │
│ │   ├── Minimize sensitive data in payload                 │
│ │   ├── Use appropriate expiration times (exp claim)       │
│ │   ├── Include audience validation (aud claim)            │
│ │   ├── Use issuer validation (iss claim)                  │
│ │   └── Implement not-before validation (nbf claim)        │
│ │                                                          │
│ ├── Storage and Transmission                                │
│ │   ├── Store tokens securely (HttpOnly cookies)           │
│ │   ├── Use HTTPS for token transmission                   │
│ │   ├── Implement token refresh mechanisms                 │
│ │   ├── Consider token blacklisting for logout             │
│ │   └── Monitor for token abuse and anomalies              │
│ │                                                          │
│ └── Validation and Verification                             │
│     ├── Verify signature and integrity                     │
│     ├── Validate all standard claims                       │
│     ├── Check token expiration                             │
│     ├── Validate issuer and audience                       │
│     └── Implement proper error handling                    │
│                                                             │
│ JWT Implementation (Java):                                  │
│ ```java                                                     │
│ @Service                                                    │
│ public class JwtService {                                   │
│                                                             │
│     private final String SECRET_KEY = getSecretKey();       │
│     private final int EXPIRATION_TIME = 900000; // 15 min   │
│                                                             │
│     public String generateToken(Authentication auth) {     │
│         return Jwts.builder()                               │
│             .setSubject(auth.getName())                     │
│             .setIssuedAt(new Date(System.currentTimeMillis()))                                                     │
│             .setExpiration(new Date(System.currentTimeMillis() + EXPIRATION_TIME))                                │
│             .setIssuer("myapp.com")                         │
│             .setAudience("myapp-users")                     │
│             .claim("roles", getAuthorities(auth))           │
│             .signWith(SignatureAlgorithm.RS256, getPrivateKey())                                                   │
│             .compact();                                     │
│     }                                                       │
│                                                             │
│     public boolean validateToken(String token) {           │
│         try {                                               │
│             Jwts.parserBuilder()                            │
│                 .setSigningKey(getPublicKey())              │
│                 .requireIssuer("myapp.com")                 │
│                 .requireAudience("myapp-users")             │
│                 .build()                                    │
│                 .parseClaimsJws(token);                     │
│             return true;                                    │
│         } catch (JwtException | IllegalArgumentException e) {                                                       │
│             logger.error("Invalid JWT token: {}", e.getMessage());                                                 │
│             return false;                                   │
│         }                                                   │
│     }                                                       │
│ }                                                           │
│ ```                                                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 🧠 Exam Tips & Common Pitfalls

### **🎯 Key Exam Concepts**

**Secure Development Memory Aid: "SSDIC"**
- **S**SDL (Secure Software Development Lifecycle)
- **S**ecure Coding (input validation, output encoding)
- **D**evSecOps (CI/CD security integration)
- **I**njection Prevention (SQL, XSS, command injection)
- **C**rypto and Authentication (secure implementation)

### **⚠️ Common Exam Mistakes**

| Mistake | Correction | Key Distinguisher |
|---------|------------|-------------------|
| ❌ **SAST finds all vulnerabilities** | ✅ SAST + DAST + IAST needed for comprehensive coverage | Different tools find different vulnerability types |
| ❌ **Input validation on client-side is sufficient** | ✅ Server-side validation is mandatory | Client-side can be bypassed |
| ❌ **DevSecOps slows down development** | ✅ Shift-left approach actually accelerates secure delivery | Early detection reduces fix costs |
| ❌ **Strong passwords eliminate authentication risks** | ✅ Multi-factor authentication required for security | Passwords can be compromised |

### **💡 Scenario Recognition Patterns**

**If the question mentions:**
- **"Shift-left security"** → DevSecOps implementation
- **"SQL injection prevention"** → Parameterized queries/prepared statements
- **"XSS prevention"** → Input validation and output encoding
- **"Session hijacking prevention"** → Secure session management
- **"CI/CD security gates"** → Automated security testing integration
- **"OWASP Top 10"** → Common web application vulnerabilities
- **"Static code analysis"** → SAST tools and techniques

---

## 🔍 Practice Scenarios

### **Scenario 1: SSDLC Implementation**
*An organization wants to implement a secure software development lifecycle to improve their application security posture.*

**Question:** What are the key security activities in the SSDLC design phase?
- ✅ **Threat modeling, security architecture review, secure design patterns** - Core design phase security activities
- ❌ **Penetration testing and vulnerability scanning** - These are testing phase activities
- ❌ **Code review and static analysis** - These are implementation phase activities
- ❌ **Security monitoring and incident response** - These are deployment/maintenance activities

### **Scenario 2: Input Validation Strategy**
*A web application needs to prevent injection attacks while maintaining usability for legitimate users.*

**Question:** What is the most effective input validation approach?
- ✅ **Server-side allow-list validation with context-specific output encoding** - Most secure and comprehensive approach
- ❌ **Client-side validation only** - Can be easily bypassed
- ❌ **Deny-list validation only** - Easy to bypass with new attack vectors
- ❌ **No validation with WAF protection only** - Defense in depth requires application-level controls

### **Scenario 3: DevSecOps Pipeline Design**
*A development team wants to integrate security testing into their CI/CD pipeline without significantly impacting deployment speed.*

**Question:** What security testing approach should be prioritized?
- ✅ **Automated SAST/SCA in build stage, fast DAST in test stage, manual security review for critical releases** - Balanced approach for speed and security
- ❌ **Manual penetration testing for every deployment** - Too slow for CI/CD
- ❌ **Only dependency scanning** - Insufficient coverage
- ❌ **Security testing only in production** - Too late in the lifecycle

---

## 📚 Quick Reference

### **SSDLC Phase Security Activities**
- **Planning:** Security requirements, threat modeling
- **Design:** Security architecture, secure patterns
- **Implementation:** Secure coding, SAST, code review
- **Testing:** DAST, IAST, penetration testing
- **Deployment:** Security configuration, monitoring

### **OWASP Top 10 Prevention Techniques**
- **Injection:** Parameterized queries, input validation
- **Broken Authentication:** MFA, secure session management
- **Sensitive Data Exposure:** Encryption, proper key management
- **XSS:** Input validation, output encoding, CSP
- **Broken Access Control:** Least privilege, server-side validation

### **DevSecOps Security Tools**
- **SAST:** SonarQube, Checkmarx, Veracode
- **DAST:** OWASP ZAP, Burp Suite, Acunetix
- **SCA:** Snyk, WhiteSource, OWASP Dependency Check
- **IAST:** Contrast Security, Seeker

---

## 🔗 Additional Resources

- 🔒 [OWASP Top 10 2021](https://owasp.org/Top10/)
- 🔧 [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
- 🚀 [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
- 📋 [SANS Secure Development Lifecycle](https://www.sans.org/white-papers/1684/)

---

*Next: [Identity & Access Management →](11-identity-access.md)*