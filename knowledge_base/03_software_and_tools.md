# Cisco IT: Software, Tools, and the eStore Service Catalog

## Overview
Cisco employees access software and IT services through the **Cisco eStore**, a self-service portal that processes approximately 1.4 million orders per year across 1,700 available services. Software is provisioned based on your job role and can be requested through the eStore or automatically deployed during onboarding.

## Core Collaboration Tools

### Webex Suite
Webex is Cisco's primary collaboration platform, used by all employees:
- **Webex Meetings**: Video conferencing for scheduled and ad-hoc meetings.
- **Webex Messaging (formerly Webex Teams/Spaces)**: Persistent chat, file sharing, and team collaboration with 69,000+ daily active users.
- **Webex Calling**: Cloud-based phone service replacing legacy Cisco Unified Communications Manager (CUCM) desk phones. Over 88,500 Cisco IP phones are deployed across 467 buildings in 96 countries.
- **Vidcast**: Asynchronous video messaging tool. Has saved 47 million meeting minutes company-wide.
- **Webex Contact Center**: Used by internal service teams for helpdesk operations.

All Webex services are managed through **Webex Control Hub**.

### Email and Productivity
- **Microsoft Office 365**: Primary email (Exchange Online), document creation (Word, Excel, PowerPoint), and cloud storage (OneDrive).
- **Box**: Enterprise file sharing and collaboration platform.
- **Cisco Secure Email**: Screens 5.6 million emails daily, blocking approximately two-thirds as spam or malicious.

### Other Key Platforms
- **Salesforce**: Customer Relationship Management (CRM)
- **Workday**: Human Resources management
- **SAP and Oracle**: Enterprise Resource Planning (ERP)
- **AppDynamics**: Application performance monitoring
- **ServiceNow**: IT Service Management (ticketing, help desk, change management)
- **Cisco ThousandEyes**: Network intelligence and digital experience monitoring

## The Cisco eStore

### What It Is
The eStore is Cisco's unified internal self-service IT portal, launched in 2012. It functions as a one-stop shop where employees can request software, hardware, cloud services, security tools, and workplace resources.

### Key Metrics
- **70,000 monthly visits**
- **1.4 million orders per year**
- **~1,700 available services** (IT, corporate security, workplace resources, external cloud services)
- **3,000+ provisioning workflows** managed by Cisco Process Orchestrator
- **$4.6 million annual savings** from automation
- **Less than 1 support case per 1,000 users**
- **Average approval time**: 0.6 days (reduced from 1.8 days)
- **82% of users** begin by searching rather than browsing categories

### How to Request Software
1. Navigate to the **Cisco eStore** portal.
2. Search for the software or service you need (e.g., "Adobe Creative Cloud," "Tableau," "Visual Studio Code").
3. If the software is available for your role, click **Request**.
4. If manager approval is required, your request will be routed automatically.
5. Once approved, the software will be provisioned automatically:
   - **Laptop software**: Deployed via **OnTrack** (Cisco's internal provisioning tool)
   - **Mobile apps**: Deployed via **Cisco Meraki Systems Manager**
   - **Cloud services**: Access granted via SSO integration
6. You will receive a confirmation email when provisioning is complete.

### Software Provisioning by Role
Software is automatically provisioned based on your job role profile:
- When you join Cisco or change roles, your software bundle is updated automatically.
- Standard software (Webex, Office 365, Cisco Secure Client, Duo) is deployed to all employees.
- Role-specific software (e.g., development tools for engineers, design tools for marketing) requires a role match or manager approval.

### Requesting Software Not in the eStore
If you need software that is not listed in the eStore:
1. Submit a **New Service Request** through the eStore.
2. The request will be reviewed by the IT governance team for security, licensing, and compatibility.
3. Approved software will be added to the eStore catalog for future requests.
4. **Important**: Do not install unapproved software on your corporate device. Only Cisco-approved tools are permitted under the Acceptable Use Policy.

## CIRCUIT AI Assistant
Cisco's internal AI assistant **CIRCUIT** (also known as "Bridget") can help with software and IT questions:
- Ask CIRCUIT questions like "How do I install Webex?" or "What software is available for my role?"
- CIRCUIT has access to Help Zone articles, Cisco People and Communities, and internal documentation.
- It processes 156,000 daily interactions across 100,000+ users.
- CIRCUIT is approved for highly confidential Cisco data and uses Cisco AI Defense guardrails.

## Troubleshooting Software Issues

### "Software Failed to Install"
1. Ensure your device is connected to the corporate network or VPN.
2. Check that your device has sufficient disk space.
3. Restart your device and try the installation again through OnTrack.
4. If the issue persists, submit a ticket through Help Zone.

### "License Not Available"
1. Verify the software is approved for your role in the eStore.
2. If it shows as available but you cannot activate it, your license may not have propagated yet. Wait 24 hours.
3. If still unavailable, contact IT Help Desk. License pools may be exhausted and require procurement.

### "Cannot Access Cloud Service"
1. Verify you are authenticated (Duo MFA completed).
2. Check that the service is accessible through your zero trust access path.
3. Clear your browser cache and cookies, then try again.
4. If the service requires VPN, connect via Cisco Secure Client first.

## Key Contacts
- **eStore support**: cisco.service-now.com/helpzone
- **Software licensing**: Contact IT Help Desk via Help Zone
- **CIRCUIT AI Assistant**: Available through the Cisco internal portal
