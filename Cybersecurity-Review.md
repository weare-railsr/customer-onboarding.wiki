# Helpful Overview Documents

1. Organization Chart showing key roles and (dotted) reporting lines.
   1. size of team(s) and roles under them
   1. statement (if necessary) on independence and non-subordination
1. RACI Matrix (ideally) — which roles are responsible and accountable for what?
1. "Network Diagram" — overview of the technology used, how components communicate. built/bought.
1. Data Flow Diagram — what types of data flow through which components
1. Audit reports & independent certifications (where they exist)
1. Any gap assessment reports

# InfoSec Policies
1. People
   1. background checks
   1. training
   1. joiners/movers/leavers
   1. access reviews
1. Contractors —
   1. competence
   1. training requirements
   1. confidentiality etc
1. Principle of Least Privilege
1. Segregation of Duties
1. Data Classification
1. Data Retention
1. Encryption
   1. In transit
   1. At rest
   1. In use
1. Encryption Keys, and Secrets Management
   1. Key Management
   1. Key Lifecycle
   1. Cryptoperiods — see e.g. [NIST SP 800-57](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
   1. Key Protections
1. Password policy (including MFA and Password Managers)
1. Minimal Technical Requirements for workers & contractors' devices
   1. Disk encryption
   1. Endpoint protection
   1. Firewall
   1. Lock Screen
   1. Passwords
   1. Biometric login / auth
   1. MDM enrollment
   1. Permitted software
   1. Web filtering / malware etc prevention
1. Minimal Technical Requirements for infrastructure (hosts, containers, etc)
   1. Baseline against…
1. Asset Register
   1. Physical devices
   1. Datacenter equipment
   1. Cloud infrastructure (could be managed by [Cartography](https://github.com/cartography-cncf/cartography))
1. Change Management
1. Patch Management
1. Vulnerability Management
1. Incident Management
1. Logs management, real-time analysis, retention, auditability, immutability/protection
1. DDoS & Intrusion Detection / Prevention. Firewalling, security groups, deny-by-default etc
1. Threat detection & prevention
1. Secure Software Development
   1. Segregation of environments
   1. Test data generation
   1. Methodology
   1. Peer-review
   1. Security gates
   1. DAST, SAST, SCA
   1. Software Testing & QA
   1. User-generated input validation(s)
   1. User-generated content scanning (individual)
   1. User-generated content scanning (serial)
   1. OWASP Top 10s Testing
1. Security of powerful interfaces (e.g. backoffices not on the public 'net)
1. Business Continuity, Stress Testing, Operational Resilience
1. Penetration Testing, Responsible Disclosure Programme, Bug bounty
1. Yellow-Teaming
1. Technology Risk Management
1. Backups
   1. Backup Testing
   1. Backup Security
1. Supply-chain and Third-parties Risk Management
   1. Identification of Critical Suppliers
   1. Software Bills of Materials
   1. Open-Source Licenses
   1. Third-party Technology Risk Management
   1. Third-party Financial Risk Management (if not covered elsewhere)
   1. Third-party Operational Risk Management (if not covered elsewhere)
1. AI / Machine Learning Policy

# Data & Privacy
1. Evidence Privacy by design
1. Evidence Privacy by default
1. Evidence Privacy culture
1. Privacy Policy
   1. website
   1. endusers
   1. employees/workers
   1. candidates
1. Definitions of Privacy Laws:
   1.  eIDAS regulations
   1. PECR
   1. GDPR
   1. UK Data Protection Act 2018
   1. European Union (Withdrawal) Act etc
1. How Data Subjects exercise their rights?
1. Positioning and independence of the DPO
1. Organization specific (and general) Privacy training
1. Masking, Anonymization, Redaction (including in logs)
1. Data Residency / Data Sovereignty
1. Data Governance
1. Data Transfers:
   1. SCCs
   1. IDTAs
   1. (BCRs)
   1. Data Processing Agreements
1. Contractual Requirements to Third-parties vis-a-vis privacy
1. Assessment of critical third-parties and approach to changing sub-processors post-contract signing (i.e. with/without notification, with/without prior approval/chance to object, ability to terminate if unacceptable)
1. Data Protection Impact Assessments, Legitimate Interests Assessments
1. Data Exfiltration detection, DLP
1. Records of Processing Activity,
1. Technical & Organizational Measures,
1. Breach & Near Miss Log & Reporting
1. Supervisory Authorities
1. Definitions for, and handling of: PII, SCD, SPD, PCI-DSS, PCI-PIN, Communications data types.
   1. Who has access to these, and why?
   1. Is access permanent, just-in-time, limited to precisely what's needed?
   1. Is MFA required to reveal protected information?
1. Data Retention:
   1. policy
   1. practice
1. Requests and Orders for Data from State departments/functions — approach
1. Cooperation with EFG in requests/responses

# Sector-specific
1. Security of Sensitive Payments Data
1. KYC Security
1. PSD2 Regulatory Technical Standard
1. Jailbroken devices detection/prevention

# Railsr integration
1. Idempotency
1. Oauth2 only
1. Responding to rate-limits
1. Status code handling
1. X-Forwarded For…