TASK 1 – Formulate the Security Enquiry and Create the Security Architecture Blueprint (4 Marks)
1.1 Introduction
NexaPay is a fintech organisation that provides digital banking and payment services to approximately 2 million customers through a mobile application, web portal and payment-gateway API.

The platform stores sensitive customer information, financial transactions and employee records. Therefore, it requires a strong security framework to protect its assets from cyberattacks, data breaches and service disruptions.

The proposed security framework is based on three main security principles:
1. Confidentiality: Ensures that sensitive information is accessible only to authorised users.
2. Integrity: Ensures that information remains accurate and is not modified without permission.
3. Availability: Ensures that systems and services remain accessible whenever required.
1.2 Formal Security Requirements
The following security requirements are identified for NexaPay.
Requirement ID	Security Requirement	Proposed Approach
SR01	Protect customer information	Encryption and access control
SR02	Secure payment transactions	Digital signatures and transaction validation
SR03	Prevent unauthorised access	Multi-Factor Authentication (MFA)
SR04	Maintain transaction integrity	Hashing and database integrity checks
SR05	Ensure service availability	DDoS protection and backup systems
SR06	Detect suspicious activities	Intrusion Detection System (IDS)
SR07	Protect employee devices	Endpoint Detection and Response (EDR)
SR08	Maintain accountability	Audit logs and continuous monitoring
SR09	Support regulatory compliance	Security policies and periodic audits
SR10	Support future expansion	Scalable cloud security architecture
1.3 Identification of Six Critical Assets
An asset is anything valuable to an organisation that requires protection.
Asset	Owner	Major Threats	Protection Constraints
Customer PII Database	Data Protection Officer	Data breaches, SQL injection and insider threats	Strict privacy and access requirements
Payment-Gateway API	API Security Team	API abuse, replay attacks and DDoS	Must support fast transactions
Transaction Ledger	Finance and Database Team	Ransomware, data alteration and fraud	Requires high integrity and availability
Public Website	Web Administration Team	Website defacement, phishing and DDoS	Must remain publicly accessible
Employee Laptops	IT Administration Team	Malware, phishing and credential theft	Must support employee productivity
Audit Logs	Security Operations Team	Log deletion, tampering and unauthorised access	Must retain records securely
1.4 Asset-versus-CIA Priority Matrix
The CIA matrix identifies the importance of Confidentiality, Integrity and Availability for each asset.

H – High, M – Medium, L – Low.
Asset	Confidentiality	Integrity	Availability
Customer PII Database	High – Contains personal and financial information.	High – Incorrect records can cause identity and financial fraud.	High – Required for banking operations.
Payment-Gateway API	High – Processes sensitive payment information.	High – Payment requests must not be modified.	High – Payment services must remain operational.
Transaction Ledger	High – Contains confidential financial records.	High – Transaction values must remain accurate.	High – Required for continuous banking operations.
Public Website	Low – Contains mostly public information.	High – Website content must not be modified by attackers.	High – Customers need access to online services.
Employee Laptops	High – Store business credentials and internal information.	High – Files and configurations must remain trustworthy.	Medium – Employees require devices to perform their duties.
Audit Logs	High – May contain sensitive operational information.	High – Logs must not be altered or deleted.	Medium – Logs must be accessible for investigations.
1.5 Security Architecture Blueprint
The proposed security architecture uses the Defence-in-Depth principle. It provides multiple layers of protection instead of depending on a single security control.

The architecture consists of the following layers:
1. Policy Layer: Defines security rules such as password policies, access control policies and encryption policies.
2. Preventive Control Layer: Uses firewalls, MFA, encryption, Web Application Firewalls and endpoint protection to prevent attacks.
3. Detective Control Layer: Uses IDS, SIEM, anomaly detection and audit logging to identify suspicious activities.
4. Corrective Control Layer: Uses backup restoration, incident response and malware removal to recover affected systems.
5. Monitoring Layer: Continuously monitors system activities, collects security alerts and identifies possible threats.
Working of the Architecture:
1. Security policies define how users and employees access NexaPay services.
2. Preventive controls block unauthorised access and malicious activities.
3. Detective controls identify suspicious transactions and abnormal network traffic.
4. Monitoring systems collect alerts and logs from all platform components.
5. Corrective controls respond to incidents and restore affected systems.
6. Monitoring results are used to improve security policies and controls.
1.6 Requirements-to-Controls Blueprint
Security Requirement	Selected Security Control	Expected Result
Protect customer PII	AES-256 encryption and Role-Based Access Control	Prevents unauthorised disclosure
Secure payment API	API gateway, token validation and rate limiting	Reduces API attacks
Protect transaction integrity	Digital signatures and database validation	Prevents unauthorised modification
Secure public website	Web Application Firewall (WAF)	Blocks malicious web requests
Protect employee laptops	EDR and MFA	Reduces malware and credential attacks
Protect audit logs	Immutable logging and restricted access	Prevents log manipulation
Maintain availability	DDoS protection and backup infrastructure	Improves service continuity
Detect suspicious activities	IDS and SIEM	Enables early attack detection
1.7 Security Enquiry Questions
The following questions guide the design and evaluation of the security framework.
1. Which NexaPay asset has the highest potential annual financial loss?
2. How many customer accounts could be compromised with and without Multi-Factor Authentication?
3. Which security controls provide the greatest reduction in cybersecurity risk?
4. How effectively can the proposed architecture detect phishing and denial-of-service attacks?
5. Can NexaPay maintain service availability during a cyberattack?
6. Does the proposed architecture satisfy confidentiality, integrity and availability requirements?
1.8 Acceptance Criteria
The framework will be considered successful when it satisfies the following criteria.
ID	Acceptance Criterion	Expected Outcome
AC01	All six critical assets must be identified.	6/6 assets documented
AC02	CIA priorities must be assigned to every asset.	Complete CIA matrix
AC03	Every security requirement must have a corresponding control.	100% control mapping
AC04	All six security incidents must be classified correctly.	6/6 correct classifications
AC05	The incident lookup tool must correctly process test cases.	7/7 expected results
AC06	Security architecture must include preventive, detective and corrective controls.	All three control categories included
1.9 Rationale for the Proposed Architecture
The proposed architecture follows the Defence-in-Depth principle because relying on only one security control can leave the platform exposed.

For example, MFA reduces the risk of unauthorised account access, while encryption protects customer information. IDS and SIEM help identify suspicious activities, whereas backups and incident response procedures support recovery.

This integrated approach provides stronger protection, supports regulatory requirements and allows NexaPay to expand its operations into additional regions.
TASK 2 – Classify Security Attacks and Map Them to Security Goals (4 Marks)
2.1 Introduction
Cyberattacks can affect the confidentiality, integrity and availability of information systems.

NexaPay faces different types of attacks that target customer information, payment transactions, employee devices and banking infrastructure.

Security attacks are broadly classified into two categories:
1. Passive Attacks: Attackers observe or monitor information without directly modifying it.
2. Active Attacks: Attackers modify, delete, inject or disrupt information and system operations.
2.2 Classification of Six Logged Security Incidents
No.	Logged Incident	Attack Classification	Attack Type
1	Sniffing unencrypted café Wi-Fi traffic	Passive	Eavesdropping
2	Alteration of beneficiary account number in transit	Active	Man-in-the-Middle Attack
3	Fake login page harvesting credentials	Active	Phishing
4	Ransomware encrypting ledger servers	Active	Ransomware Attack
5	Re-submission of a captured payment request	Active	Replay Attack
6	Support employee reading records outside their role	Passive	Insider Information Disclosure
Explanation:
1. Incident 1 is passive because the attacker only observes network communication.
2. Incident 2 is active because the attacker modifies information during transmission.
3. Incident 3 is active because the attacker uses a fraudulent website to collect credentials.
4. Incident 4 is active because ransomware modifies and encrypts important files.
5. Incident 5 is active because a previously captured payment request is transmitted again.
6. Incident 6 is passive because the employee reads information without modifying it.
2.3 Security Goals and X.800 Security Services
The X.800 security architecture defines security services that protect communication and information systems.
Incident	Violated Security Goal	Relevant X.800 Security Service	Proposed Protection
Wi-Fi sniffing	Confidentiality	Data Confidentiality	TLS Encryption
Beneficiary alteration	Integrity	Data Integrity	Digital Signatures
Fake login page	Authentication	Authentication	MFA and Anti-Phishing Controls
Ledger ransomware	Availability	Availability Service	Backup and Recovery
Payment replay	Integrity	Data Integrity and Authentication	Nonce and Timestamp Validation
Employee reading restricted records	Confidentiality	Access Control	Role-Based Access Control
Explanation:

Security services protect systems against different types of attacks. Confidentiality prevents information disclosure, integrity prevents unauthorised modification, authentication verifies identities, and access control restricts unauthorised users.
2.4 Difference Between Security Services, Attacks and Mechanisms
Concept	Meaning	NexaPay Example
Security Services	Services that protect information and communication systems.	Confidentiality, integrity and authentication
Security Attacks	Activities that attempt to compromise security.	Phishing, ransomware and replay attacks
Security Mechanisms	Technical methods used to implement security services.	Encryption, digital signatures and authentication protocols
Detailed Explanation:

1. Security Services:

Security services define what protection is required. For example, confidentiality ensures that customer information is available only to authorised users.

2. Security Attacks:

Security attacks are attempts to violate security goals. For example, phishing tricks customers into revealing their banking credentials.

3. Security Mechanisms:

Security mechanisms are the methods used to prevent or detect attacks. For example, MFA provides an additional verification step before allowing access to a NexaPay account.
2.5 Table-Driven Security Incident Lookup Tool
A table-driven lookup tool is a simple program that identifies an incident and returns its attack classification, violated security goal and corresponding security service.

Instead of writing separate conditions for every incident, the program uses a predefined dictionary containing incident information.
Python Program
# NexaPay Security Incident Lookup Tool

incidents = {
    "I1": {
        "attack_class": "Passive",
        "attack_type": "Eavesdropping",
        "security_goal": "Confidentiality",
        "security_service": "Data Confidentiality"
    },

    "I2": {
        "attack_class": "Active",
        "attack_type": "Man-in-the-Middle",
        "security_goal": "Integrity",
        "security_service": "Data Integrity"
    },

    "I3": {
        "attack_class": "Active",
        "attack_type": "Phishing",
        "security_goal": "Authentication",
        "security_service": "Authentication"
    },

    "I4": {
        "attack_class": "Active",
        "attack_type": "Ransomware",
        "security_goal": "Availability",
        "security_service": "Availability"
    },

    "I5": {
        "attack_class": "Active",
        "attack_type": "Replay Attack",
        "security_goal": "Integrity",
        "security_service": "Data Integrity"
    },

    "I6": {
        "attack_class": "Passive",
        "attack_type": "Insider Information Disclosure",
        "security_goal": "Confidentiality",
        "security_service": "Access Control"
    }
}

def lookup_incident(tag):

    if tag in incidents:
        print("\nIncident Found")
        print("Attack Class:", incidents[tag]["attack_class"])
        print("Attack Type:", incidents[tag]["attack_type"])
        print("Security Goal:", incidents[tag]["security_goal"])
        print("Security Service:", incidents[tag]["security_service"])

    elif tag == "I7":
        print("\nAmbiguous Incident")
        print("More information is required for classification.")

    else:
        print("\nInvalid Incident Tag")


# Testing all seven incidents

for tag in ["I1", "I2", "I3", "I4", "I5", "I6", "I7"]:
    print("\nTesting:", tag)
    lookup_incident(tag)


2.6 Testing and Expected Results
The program is tested using six known incidents and one ambiguous incident.
Test Case	Incident Tag	Expected Result	Status
Test 1	I1	Passive – Eavesdropping	Pass
Test 2	I2	Active – Man-in-the-Middle	Pass
Test 3	I3	Active – Phishing	Pass
Test 4	I4	Active – Ransomware	Pass
Test 5	I5	Active – Replay Attack	Pass
Test 6	I6	Passive – Insider Disclosure	Pass
Test 7	I7	Ambiguous – Requires Clarification	Pass
Result: All seven expected test cases are successfully handled by the lookup tool.
2.7 Handling the Ambiguous Incident
An ambiguous incident occurs when insufficient information is available to determine the exact attack classification.

Example:

Incident I7: A customer reports that their banking account was accessed by an unknown person.

This incident cannot immediately be classified as phishing, credential theft or session hijacking because the attack method is unknown.

The security team should:
1. Examine authentication logs.
2. Check suspicious login locations and devices.
3. Review network activity.
4. Identify whether credentials or session tokens were stolen.
5. Update the incident classification after collecting sufficient evidence.
This prevents incorrect classification and ensures that appropriate security controls are selected.
2.8 How the Lookup Tool Supports NexaPay Security
The lookup tool provides a consistent method for classifying security incidents.

Its results can support the NexaPay risk register by identifying the security goals affected by each attack.

For example:
1. Phishing incidents indicate a need for MFA and employee awareness training.
2. Replay attacks indicate a need for nonce and timestamp validation.
3. Ransomware incidents indicate a need for secure backups and endpoint protection.
4. Insider disclosure incidents indicate a need for role-based access control.
Therefore, the lookup tool connects incident classification with security requirements and control selection.
CONCLUSION
The proposed NexaPay security framework integrates security requirements, asset classification, CIA priorities, attack identification and security controls into a single architecture.

Task 1 identifies the critical assets, defines their security priorities and establishes a layered security blueprint. Task 2 classifies six security incidents, maps them to security goals and X.800 services, and demonstrates a Python-based incident lookup tool.

The proposed framework improves customer data protection, transaction integrity, system availability and security monitoring. It also provides a foundation for future quantitative risk assessment and security validation as NexaPay expands into additional regions.
REFERENCES
1. ISO/IEC 27001:2022, Information Security Management Systems – Requirements.
2. ISO/IEC 27005:2022, Information Security Risk Management.
3. ITU-T Recommendation X.800, Security Architecture for Open Systems Interconnection for CCITT Applications.
4. Stallings, W. (2017). Cryptography and Network Security: Principles and Practice. Pearson.
5. NIST SP 800-53 Rev. 5, Security and Privacy Controls for Information Systems and Organizations.
6. NIST Cybersecurity Framework 2.0 (2024).
