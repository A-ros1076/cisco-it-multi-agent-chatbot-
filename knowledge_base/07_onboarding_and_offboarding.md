# Cisco IT: Employee Onboarding and Offboarding

## Overview
Cisco's "My Onboarding Journey" program is a 90-day structured introduction for new hires. In FY2025, it welcomed more than 5,000 new hires with 90% saying the program exceeded expectations. IT provisioning is largely automated based on job role, with devices delivered to employees before or on Day 1.

## New Hire IT Onboarding

### Before Day 1 (Preboarding)
Several weeks before your start date:
- You receive preboarding communications via email with instructions and welcome materials.
- Your **Hybrid Worker Bundle** (laptop, accessories, Cisco collaboration devices) is shipped directly to your home or office, personalized by role across four tiers (Entry, Standard, Professional, Premium).
- A personalized welcome page greets you by name with curated device options.

### Day 1 - New Employee Orientation (NEO)
- NEO spans **two full days** of cross-functional networking, culture immersion, and IT setup.
- During NEO, you will:
  - Power on your pre-configured laptop (Mac or Windows).
  - Complete **Cisco Duo** MFA enrollment by scanning a QR code with the Duo Mobile app on your phone.
  - Verify your identity and activate your Cisco account.
  - Access Webex, email (Outlook/Office 365), and other core tools for the first time.

### IT Provisioning Sequence (Automated)
The following happens automatically based on your Azure Active Directory user profile and job role:
1. **User account created** in Microsoft Active Directory and Azure AD.
2. **Collaboration services provisioned**: Webex Messaging, Webex Meetings, video device registration, IP phone assignment.
3. **Network access configured**: Device certificates issued, Cisco ISE policies applied.
4. **Duo MFA enrollment email sent**: You receive instructions to set up Duo on your mobile device.
5. **Software auto-installed based on role**:
   - Laptop software via **OnTrack** (Cisco's internal provisioning tool)
   - Mobile apps via **Cisco Meraki Systems Manager**
   - Cloud service access granted via SSO integration
6. **Security tools deployed automatically**: Cisco Secure Endpoint, Cisco Umbrella, Duo Device Health App, full disk encryption enabled.

### First Week Checklist
- [ ] Laptop powered on and connected to Wi-Fi
- [ ] Duo MFA enrolled and working
- [ ] Cisco Secure Client installed and connected
- [ ] Webex Messaging and Meetings accessible
- [ ] Email (Outlook) configured and receiving messages
- [ ] eStore accessible for additional software requests
- [ ] Help Zone portal bookmarked for future IT support needs
- [ ] CIRCUIT AI assistant accessed and tested
- [ ] Code of Business Conduct (COBC) reviewed and accepted
- [ ] Security awareness training scheduled

### First 90 Days
- Complete mandatory **security awareness training** within your first 30 days.
- Review and accept the **Cisco Code of Business Conduct** (COBC).
- If you need additional software or tools beyond your default role bundle, request them through the **eStore**.
- Use the **CIRCUIT AI assistant** for any IT questions. It can help with device setup, software access, and navigating Cisco's internal systems.

## IT Offboarding

### When an Employee Leaves Cisco
IT offboarding is coordinated automatically through ServiceNow workflows triggered by HR status changes in Workday. The following actions occur:

1. **Account Deactivation**
   - Active Directory and Azure AD accounts are disabled.
   - SSO access is revoked across all SAML-connected applications.
   - Duo MFA is deactivated, preventing further authentication.

2. **Network Access Revocation**
   - Cisco ISE network access control policies are updated to deny the user's certificates.
   - VPN and Cisco Secure Access profiles are removed.
   - Wi-Fi authentication certificates are revoked.

3. **Device Management**
   - **Company-issued devices**: Must be returned. IT can remotely wipe the device if not returned within the required timeframe.
   - **BYOD devices**: Per the Cisco Mobility Rules of Use accepted at enrollment, personal devices enrolled in corporate MDM are subject to **full device wipe upon employment termination**.
   - Meraki MDM performs remote wipe and unenrollment of all managed mobile devices.

4. **Physical Access**
   - Building access badges are deactivated through physical security systems.
   - Any temporary or visitor access linked to the employee is also revoked.

5. **Data and Licensing**
   - Software licenses are reclaimed and returned to the license pool.
   - Email and OneDrive/Box data may be preserved per Cisco's data retention policies for a defined period, then purged.
   - The departing employee's manager may request data transfer for business continuity.

### Important Notes for Departing Employees
- Return all company-issued equipment (laptop, monitors, headsets, video devices, networking gear) within **14 business days** of your last day.
- Transfer any critical work files to shared team locations (Box, SharePoint) before your last day.
- Your BYOD device will be wiped. Back up all personal data before your last day.
- Your Cisco email and internal systems access will be revoked on your last day of employment.

## Key Contacts
- **Onboarding questions**: Contact your HR onboarding coordinator or use CIRCUIT
- **Device delivery issues**: IT Help Desk via cisco.service-now.com/helpzone
- **Offboarding equipment return**: Follow instructions from HR and IT in your offboarding checklist
