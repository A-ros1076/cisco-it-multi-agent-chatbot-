# Cisco IT: Security Policies and Endpoint Protection

## Overview
Cisco's internal security program combines mandatory policy compliance, aggressive awareness training, and a comprehensive endpoint security stack. Every employee must read and accept the Cisco Code of Business Conduct annually, which governs acceptable use, data classification, and security responsibilities.

## Acceptable Use Policy

### What You Can Do
- Use Cisco-provided devices and approved software for work purposes.
- Access corporate data through approved channels (Cisco Secure Access, Duo-authenticated SSO, approved VPN).
- Store work files on approved platforms (Box, OneDrive, SharePoint).
- Use Webex for all corporate communications and collaboration.

### What You Cannot Do
- Install unapproved software on corporate devices.
- Use external, non-approved cloud file sharing tools (e.g., personal Dropbox, Google Drive personal accounts) for Cisco data.
- Share corporate credentials with anyone, including other Cisco employees.
- Connect corporate devices to untrusted networks without Cisco Secure Client active.
- Bypass or disable security controls (Cisco Secure Endpoint, Duo Device Health App, disk encryption, firewall).
- Transfer Cisco data to personal devices or accounts without authorization.

## Data Classification

Cisco uses a formal information classification system. All employees must learn to obtain, classify, mark, and store data appropriately.

| Classification | Description | Handling Requirements |
|---------------|-------------|----------------------|
| **Cisco Public** | Information approved for external distribution | No restrictions on sharing |
| **Cisco General** | Internal information not intended for public release | Share within Cisco only |
| **Cisco Confidential** | Sensitive business information | Restricted access, encrypted storage, no external sharing without NDA |
| **Cisco Highly Confidential** | Trade secrets, M&A, unreleased product details, source code | Strict need-to-know access, full encryption, DLP-monitored |
| **Customer Confidential** | Customer data received under NDA or contract | Handle per customer agreement, never share outside authorized team |

## Security Awareness Training

### Annual Requirements
- All employees must complete **mandatory annual security awareness training**.
- Training is delivered as interactive online video featuring real-world scenarios.
- The CEO, Chief Development Officer, and Chief Security Officer appear personally in training videos.
- The **"Keep Cisco Safe"** campaign uses gamification and engaging messaging to drive participation.

### Phish Pond Program
Cisco sends periodic mock phishing emails to test employee vigilance:
- **First click**: Redirected to an educational landing page explaining the phishing indicators.
- **Second failure**: Additional targeted training assigned.
- **Third failure**: Formal corrective course of action involving the employee's manager.

### SecCon Internal Conference
**Cisco SecCon** is an annual internal security conference (running since approximately 2008) with 2,000+ attendees. It offers hands-on training in scanning, static analysis, fuzzing, and reverse engineering.

## Endpoint Security Stack

Every Cisco-managed device runs the following security tools:

### Cisco Secure Endpoint (formerly AMP for Endpoints)
- Cloud-delivered next-generation antivirus and Endpoint Detection and Response (EDR).
- Runs on Windows, macOS, and Linux.
- Integrated with ThreatGRID analytics and Talos threat intelligence.
- Continuously monitors for malware, ransomware, and fileless attacks.
- **Do not disable or uninstall this software.**

### Cisco Umbrella (DNS Security)
- DNS-layer security for all employees, both on and off the corporate network.
- The roaming client is integrated into Cisco Secure Client.
- Blocks connections to known malicious domains before the connection is established.
- Blocks approximately 500,000+ malware downloads daily across Cisco.

### Cisco Secure Access (SSE)
- Full Security Service Edge platform for 130,000 users.
- Includes real-time inline scanning through the Secure Web Gateway.
- Blocks approximately 6-7 million suspicious website requests per day.
- Remote Browser Isolation available for high-risk web browsing.

### Full Disk Encryption
- **Required on all devices** as part of Trusted Device Standards.
- Windows: BitLocker
- Mac: FileVault
- The Duo Device Health App verifies encryption status at every authentication.

### Data Loss Prevention (DLP)
DLP operates at three layers:
1. **Real-time inline scanning**: Secure Web Gateway inspects data uploads and downloads.
2. **SaaS API scanning**: Scans data at rest in Webex, Microsoft 365, and Google Drive.
3. **Endpoint DLP**: Scans content moved to USB drives, network shares, Bluetooth, or printers.
- AI-powered classification protects source code, patent applications, NDAs, and M&A materials from exposure.

## Reporting Security Incidents

### What to Report
- Suspicious emails (forward to Cisco CSIRT phishing reporting address)
- Unauthorized access to your accounts or devices
- Lost or stolen devices (report immediately to IT Help Desk)
- Unusual system behavior (unexpected pop-ups, slow performance, unknown processes)
- Any suspected data breach or unauthorized data exposure

### How to Report
1. **Phishing emails**: Forward the suspicious email as an attachment to the CSIRT phishing mailbox.
2. **Security incidents**: Submit a ticket through Help Zone (cisco.service-now.com/helpzone) and select "Security Incident" as the category.
3. **Lost/stolen devices**: Call the Global IT Support Line immediately (24/7). Do not wait.
4. **Emergency security events**: Contact Cisco CSIRT directly.

## Compliance
Cisco maintains certifications across 20+ global standards through the **Cisco Cloud Controls Framework (CCF 4.0)**, including SOC 2 Type II, ISO 27001, FedRAMP, PCI DSS, GDPR, NIS2, and NIST CSF 2.0. The **Cisco Trust Portal** (trustportal.cisco.com) provides self-service access to certifications and compliance documentation.

## Key Contacts
- **Security Incidents**: Cisco CSIRT
- **Policy Questions**: cisco.service-now.com/helpzone
- **Compliance**: trustportal.cisco.com
- **Training Issues**: Contact your manager or HR
