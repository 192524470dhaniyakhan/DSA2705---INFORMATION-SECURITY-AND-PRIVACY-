TASK 3 – Design Security Policies and Mechanisms (4 Marks)

3.1 Five-Clause Security Policy for NexaPay

Purpose: This policy protects NexaPay systems, customer information, payment data and business services. It applies to all employees, contractors, third parties and systems that access NexaPay resources.

Clause 1 – Acceptable Use

NexaPay devices, networks, email and applications shall be used only for authorised business purposes. Users must not install unapproved software, bypass security controls, visit malicious sites or share accounts. Company devices must be locked when unattended and suspected misuse must be reported.

Mechanisms: Authentication exchange; access control; digital signature | Control type: Preventive (with detective monitoring)

Clause 2 – Access Control

Every user must have a unique account and strong multi-factor authentication. Access shall follow least privilege and role-based access control. Privileged access must be approved, time-limited where possible and reviewed regularly. Accounts must be disabled promptly when a user leaves or changes role.

Mechanisms: Authentication exchange; access control; digital signature | Control type: Preventive and detective

Clause 3 – Data Protection

Customer and payment data must be classified and handled according to sensitivity. Sensitive data must be encrypted in transit and at rest, access must be logged, and data changes must be checked for integrity. Data may be shared only with approved recipients and through approved channels.

Mechanisms: Encipherment; data integrity; digital signature; routing control | Control type: Preventive and detective

Clause 4 – Incident Response

Employees must report suspected phishing, malware, data loss or unauthorised access immediately to the security team. The team shall record, triage, contain, investigate and eradicate incidents, preserve evidence, notify required parties and document lessons learned.

Mechanisms: Data integrity; notarization; authentication exchange; access control | Control type: Detective and corrective

Clause 5 – Backup and Continuity

Critical systems and data must be backed up on a defined schedule. Backups must be encrypted, access-restricted and regularly restore-tested; at least one protected copy must be offline or immutable. NexaPay shall maintain and test a business continuity and disaster recovery plan with assigned recovery objectives.

Mechanisms: Encipherment; access control; data integrity; notarization | Control type: Preventive and corrective

3.2 Clause-to-Mechanism and Control-Type Matrix

Policy clause

Security mechanism(s)

Control type

How the mechanism supports the policy

1. Acceptable use

Authentication exchange; access control; digital signature

Preventive; detective

Identifies users, limits permitted actions and supports accountability for approved software or transactions.

2. Access control

Authentication exchange; access control; digital signature

Preventive; detective

Verifies identity, enforces least privilege and records approval or privileged actions.

3. Data protection

Encipherment; data integrity; digital signature; routing control

Preventive; detective

Protects confidentiality, detects unauthorised changes, verifies origin and restricts data paths.

4. Incident response

Data integrity; notarization; authentication exchange; access control

Detective; corrective

Reliable logs and timestamps preserve evidence; verified access enables containment and recovery.

5. Backup and continuity

Encipherment; access control; data integrity; notarization

Preventive; corrective

Protects backup confidentiality, restricts deletion, verifies backup integrity and supports trusted recovery.

3.3 Gap Analysis: Policy and Technical Enforcement

Cases where a policy cannot be reliably enforced without a technical mechanism:

Access control: A rule saying “only Finance staff may view payment records” is ineffective without identity verification, role-based permissions and access-control enforcement in the application and database.

Data protection: A rule requiring customer data to remain confidential cannot prevent interception or unauthorised reading by itself. Encryption (encipherment), key management and controlled routing are required.

Backup protection: A rule requiring backups does not stop ransomware or an attacker from deleting them. Immutable/offline storage, restricted backup credentials and integrity checks are needed.

Case where a mechanism is useless without a policy:

Encryption software alone does not define which data must be encrypted, who may access the keys, when data may be shared, or how keys are rotated and revoked. Without a data-classification and key-management policy, encryption may be applied inconsistently or keys may be mishandled.

3.4 Incident-Trace Validation

The exact Task 2 incident descriptions were not included with this brief. The table below uses three representative NexaPay incidents; replace the scenario wording with the corresponding Task 2 incidents if they differ.

Incident (representative example)

Relevant clause

Policy outcome and mechanism

Control role

1. Employee receives a fake bank/security email and enters credentials on a fraudulent page.

Clause 1 – Acceptable use; Clause 2 – Access control; Clause 4 – Incident response

Approved-use and reporting rules discourage unsafe interaction; MFA and access controls reduce account takeover; the incident team resets credentials, revokes sessions and investigates.

Prevent (Clauses 1–2); detect/correct (Clause 4).

2. An unauthorised user attempts to access or alter customer payment records.

Clause 2 – Access control; Clause 3 – Data protection; Clause 4 – Incident response

RBAC and authentication block unauthorised access; encryption protects data; integrity checks and audit evidence expose unauthorised changes; incident response contains the account and restores trusted data.

Prevent (Clauses 2–3); detect/correct (Clause 4).

3. Ransomware encrypts files on a NexaPay server.

Clause 1 – Acceptable use; Clause 3 – Data protection; Clause 4 – Incident response; Clause 5 – Backup and continuity

Application restrictions and endpoint controls reduce execution; monitoring detects suspicious encryption; response isolates affected systems; protected, tested backups enable recovery.

Prevent (Clauses 1, 3, 5); detect/correct (Clauses 4–5).


Assignment 1 | NexaPay Security Policies and Malware Analysis

TASK 4 – Analyse and Classify Malware Samples (4 Marks)

4.1 Classification of the Five Quarantined Samples

Sample

Classification

Justification

(a) Copies itself across the network through an unpatched service without user action.

Worm

A worm self-replicates and spreads automatically across networks by exploiting vulnerabilities. User action is not required.

(b) Free PDF-reader installer that opens a backdoor.

Trojan (Trojanised installer / backdoor Trojan)

It appears to be legitimate software but carries a hidden malicious function. A Trojan relies on deception or installation rather than self-replication.

(c) Code dormant until 31 December, then deletes records.

Logic bomb

A logic bomb is malicious code triggered by a specified condition, such as a date or event. Its destructive payload activates when the condition is met.

(d) Utility records keystrokes and sends them out.

Spyware (keylogger)

It secretly monitors user activity, captures keystrokes and exfiltrates information. Its main purpose is surveillance and data theft.

(e) Program encrypts files and demands payment.

Ransomware

It denies access to data by encrypting files and demands payment for a decryption key or restoration. Payment does not guarantee recovery.

4.2 Comparison of Malware Types

Malware type

Propagation

Typical payload

Typical detection method

Virus

Attaches to a legitimate file or program; spreads when the infected host file is executed or shared.

Infects or modifies files, programs or boot areas; may damage or alter data.

Endpoint antivirus/EDR, signature and heuristic scanning, file-integrity monitoring.

Worm

Self-replicates, commonly across networks by exploiting vulnerabilities; no host file or user action may be needed.

Consumes resources, spreads additional payloads or disrupts services.

Network IDS/IPS, EDR behaviour alerts, unusual scanning/traffic detection and vulnerability monitoring.

Trojan

Disguises itself as legitimate or useful software; typically installed or executed through deception.

Backdoor access, credential theft, downloader activity or remote control.

Application allow-listing, code-signing/reputation checks, EDR and monitoring for unexpected processes or connections.

Logic bomb

Does not necessarily propagate; remains dormant until a condition or trigger occurs.

Executes a destructive or unauthorised action, such as deleting or changing records.

Code review, change control, file-integrity monitoring, scheduled-task and privileged-activity monitoring.

Spyware

Often arrives bundled with software, through a Trojan or malicious links; may persist on the device.

Secretly monitors activity, captures credentials or keystrokes and exfiltrates data.

EDR/anti-spyware, detection of keylogging behaviours, outbound traffic/DNS monitoring and data-loss prevention.

Ransomware

Commonly delivered by phishing, exposed services, compromised credentials or other malware; may spread laterally.

Encrypts files, disrupts operations and demands payment; may also steal data.

EDR behavioural detection, mass-file-change alerts, network monitoring and backup integrity/restore tests.

4.3 Prevention and Detection Controls for Each Sample

Sample/type

Prevention controls

Detection and response controls

(a) Worm

Patch operating systems and exposed services promptly; disable unnecessary services; segment networks; restrict east-west traffic; use least privilege.

Network IDS/IPS and EDR; alert on scanning and rapid connection attempts; isolate infected hosts; patch the exploited weakness.

(b) Trojan/backdoor

Download software only from trusted sources; application allow-listing; verify publisher signatures and hashes; restrict installation rights; user awareness.

EDR and application-control alerts; monitor unexpected persistence and outbound connections; quarantine the installer; remove persistence and rotate exposed credentials.

(c) Logic bomb

Secure development practices; peer code review; separation of duties; change approval; restrict privileged access and production deployment.

File-integrity monitoring; audit logs; alerts for unusual scheduled or date-triggered tasks; investigate and disable the trigger; restore affected records from verified backups.

(d) Spyware/keylogger

Endpoint protection; application allow-listing; least privilege; browser/email protection; block untrusted downloads and restrict outbound traffic.

EDR behavioural detection; monitor suspicious input-capture processes and data exfiltration; isolate the endpoint; remove malware and reset credentials from a clean device.

(e) Ransomware

Patch systems; MFA; email/web filtering; application allow-listing; network segmentation; least privilege; offline or immutable backups.

EDR alerts for mass file changes; monitor unusual encryption and lateral movement; isolate affected devices; preserve evidence; rebuild clean systems and restore tested backups.

4.4 Ransomware Lifecycle Timeline and Control Breakpoints

The timeline below shows the typical chain of activity and where NexaPay controls can interrupt it. Controls should operate in layers because no single control guarantees prevention.

Lifecycle stage

What happens

Control that breaks or limits the chain

1. Infection / delivery

The ransomware arrives through a phishing attachment or link, a compromised account, or an exposed vulnerable service.

Email/web filtering, user awareness, patching, MFA and secure remote access can block delivery or initial access.

2. Execution

The malicious file or script runs on the endpoint or server.

Application allow-listing, endpoint protection/EDR, restricted privileges and script controls can block or quarantine execution.

3. Encryption / spread

The malware encrypts files and may attempt lateral movement to shared drives or other systems.

EDR behavioural blocking, network segmentation, least privilege, restricted share permissions and rapid host isolation can stop or limit encryption and spread.

4. Ransom demand

A note or message demands payment and may threaten data exposure.

Incident-response procedures, communications plans and evidence preservation guide containment and reporting. Do not assume payment will restore data.

5. Recovery

Systems are rebuilt, data is restored and services are safely returned.

Offline/immutable backups, verified restore tests, clean rebuilds, credential rotation and integrity checks support recovery and prevent reinfection.


Assignment 1 | NexaPay Security Policies an
