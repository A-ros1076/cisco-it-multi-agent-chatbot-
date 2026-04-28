# Cisco IT: IT Support Structure, Ticketing, and Escalation Procedures

## Overview
Cisco's IT organization comprises approximately 10,000 staff supporting 90,000-140,000 employees across 400+ offices in 96 countries, with a $1.54 billion annual IT budget. IT support uses ServiceNow for ticketing, a tiered support model, and the CIRCUIT AI assistant as the first line of defense.

## How to Get IT Help

### Option 1: CIRCUIT AI Assistant (Fastest)
Cisco's internal AI assistant processes **156,000 daily interactions** and is the recommended first step for IT questions:
- Access CIRCUIT through the Cisco internal portal.
- Ask natural language questions: "How do I reset my password?", "Why can't I connect to VPN?", "What software is available for engineers?"
- CIRCUIT draws from Help Zone knowledge articles, Cisco People and Communities, SalesConnect, and Cisco.com documentation.
- 73% of users report increased productivity, with an average of 5 hours saved per week.
- CIRCUIT is approved for highly confidential Cisco data.

### Option 2: Help Zone Self-Service Portal
- Navigate to **cisco.service-now.com/helpzone**.
- Browse knowledge articles or search for your issue.
- If self-service doesn't resolve the issue, submit a ticket directly from Help Zone.

### Option 3: IT Help Desk (Phone/Chat)
- Call the **Global IT Support Line** (available 24/7 for critical issues).
- Use live chat through the Help Zone portal during business hours.
- For identity verification, the help desk uses **Cisco Persona** (government ID + selfie + liveness detection).

### Option 4: Cisco eStore
- For service requests (software, hardware, access permissions), use the **eStore** portal.
- 82% of users find what they need by searching the eStore.
- Average approval time: 0.6 days.

## Ticket Priority Levels and SLAs

Cisco follows ITIL-aligned incident management through ServiceNow:

| Priority | Description | Support Hours | Target Resolution |
|----------|-------------|---------------|-------------------|
| **P1 - Critical** | Service outage affecting multiple users or business-critical system down | 24x7 | 4-8 hours |
| **P2 - High** | Major functionality impaired, no workaround available | 24x7 | 24 hours |
| **P3 - Medium** | Functionality impaired but workaround available | Business hours | 3 business days |
| **P4 - Low** | Minor issue, cosmetic problem, or general inquiry | Business hours | 5 business days |

**SLA performance**: After restructuring to a lifecycle-based model, Cisco achieved a 60% reduction in incidents, ~70% faster time to repair, and 90% of cases meeting SLAs.

## How Escalation Works

### Tier 1: Cisco Remote Operations Services (ROS)
- Handles day-to-day monitoring and all incidents of **Priority 2 or lower**.
- First responders for all inbound tickets, phone calls, and chat requests.
- Resolves common issues: password resets, software provisioning, VPN troubleshooting, device enrollment.
- If unable to resolve, escalates to Tier 2 with detailed notes.

### Tier 2: Specialized IT Teams
- Platform-specific teams of 6-10 employees handle escalated issues.
- Examples: Webex team, Workday team, SAP team, network infrastructure team.
- Tier 2 handles complex configuration issues, application-specific bugs, and cross-system integration problems.

### Tier 3: Core Cisco IT / Engineering
- Handles **Priority 1 (critical) outages** with ROS assisting.
- Core IT staff focus on architecture, design, next-generation infrastructure, and security.
- Engages product engineering teams when issues involve Cisco product defects.

### When to Escalate
A ticket should be escalated when:
- The issue cannot be resolved at the current tier within the SLA timeframe.
- The issue requires access or expertise beyond the current tier's scope.
- The issue affects multiple users or a critical business process.
- The user has requested escalation after Tier 1 troubleshooting is exhausted.

### How to Escalate an Existing Ticket
1. Log into **Help Zone** at cisco.service-now.com/helpzone.
2. Find your existing ticket and add a comment requesting escalation.
3. Explain why the current resolution is insufficient.
4. The ticket will be reassigned to the next tier within the SLA framework.
5. You will receive email notifications at each stage of escalation.

## Ticket Anatomy (What Gets Filed)
When a ticket is created (manually or by the AI system), it includes:
- **Ticket ID**: Auto-generated (e.g., INC0012345)
- **Summary**: Brief description of the issue
- **Description**: Detailed explanation including steps to reproduce
- **Priority**: P1-P4 based on impact and urgency
- **Category**: Network, Software, Hardware, Access, Security, etc.
- **Assigned Group**: The team responsible for resolution
- **User Context**: Employee name, location, department, device information
- **Severity Assessment**: Business impact statement

## Common Scenarios and Expected Response

| Scenario | Priority | First Response |
|----------|----------|---------------|
| Cannot log in to any Cisco application | P2 | Help Desk, Duo verification, credential reset |
| VPN not connecting | P3 | Self-service troubleshooting via CIRCUIT or Help Zone |
| Laptop hardware failure | P2 | Help Desk creates ticket, replacement ordered via eStore |
| Cannot access a specific cloud service | P3 | Verify Duo authentication, check zero trust path |
| Suspicious email received | P2 | Forward to Cisco CSIRT, report via Help Zone |
| Office Wi-Fi down for entire floor | P1 | Automatic detection by network monitoring, ROS responds |
| Software license expired | P4 | Request renewal through eStore |
| New hire device not arriving | P3 | Contact Help Desk, escalate to logistics |

## Key Contacts
- **Help Zone Portal**: cisco.service-now.com/helpzone
- **CIRCUIT AI Assistant**: Available on the Cisco internal portal
- **Global IT Support Line**: 24/7 for P1/P2 issues
- **Cisco CSIRT**: For security incidents and suspicious activity
- **eStore**: For service requests and hardware orders
