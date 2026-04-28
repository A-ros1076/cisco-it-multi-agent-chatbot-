# Cisco IT: Device Management, BYOD, and Hybrid Worker Bundles

## Overview
Cisco manages 125,000+ Mac and Windows endpoints and 60,000+ mobile devices. The fleet is a near-even split of Mac and Windows laptops. Device management uses Jamf (Mac), Microsoft SCCM/Intune (Windows), and Cisco Meraki Systems Manager (mobile).

## Company-Issued Devices

### Hybrid Worker Bundles
New hires and employees due for laptop refreshes receive a **Hybrid Worker Bundle** delivered directly to their doorstep. Bundles come in four tiers based on role:

| Tier | Typical Contents | Target Role |
|------|-----------------|-------------|
| **Entry** | Standard laptop, basic accessories, Cisco headset | Administrative, support staff |
| **Standard** | Mid-range laptop, monitor, Cisco headset, webcam | General knowledge workers |
| **Professional** | High-performance laptop (e.g., MacBook Pro 14" M1 Pro), dual monitors, Cisco headset, Webex Desk Camera | Engineers, analysts, managers |
| **Premium** | Top-tier laptop, premium monitors, Cisco Webex Desk Pro, full home office setup with Meraki networking | Senior leadership, specialized roles |

A personalized welcome page greets employees by name with curated device options for their role.

### Device Enrollment
All company-issued devices are automatically enrolled in corporate MDM during setup:
- **Mac**: Enrolled in **Jamf** via Apple Business Manager zero-touch deployment.
- **Windows**: Enrolled in **Microsoft Intune** via Windows Autopilot.
- Upon enrollment, devices automatically receive:
  - User identity certificate (for SSO authentication)
  - Device trust certificate (for Duo Trusted Endpoints)
  - Cisco Secure Client (VPN, Umbrella DNS, Secure Access)
  - Duo Device Health App
  - Cisco Secure Endpoint (antivirus/EDR)
  - Standard software suite via OnTrack

### Device Health Requirements
The **Duo Device Health App** performs continuous checks at every authentication:
- Operating system is current (within supported versions)
- Screen lock is enabled
- Firewall is active
- Full disk encryption is enabled (BitLocker for Windows, FileVault for Mac)
- Anti-virus (Cisco Secure Endpoint) is installed and running

Cisco performs **5.76 million health checks per month**, with **86,000 devices self-remediating monthly** after guided prompts.

### Laptop Refresh Cycle
- Standard refresh cycle is **3-4 years** depending on role and device condition.
- Employees are notified via the eStore when eligible for a refresh.
- Old devices must be returned or securely wiped per Cisco data disposal policy.

## BYOD (Bring Your Own Device)

### The AnyDevice Program
Cisco's BYOD program allows employees to use personal mobile devices (smartphones, tablets) for work. Benefits:
- **$300 million/year in productivity gains** (estimated 15 minutes saved per day per user)
- **$500,000/year saved** in device spend
- **25% reduction** in per-user support costs

### BYOD Enrollment Requirements
To enroll a personal device for corporate access:
1. Device must support **remote wipe** capability.
2. Minimum **4-digit PIN** or biometric lock required.
3. Password re-entry required after **10 minutes** of inactivity.
4. Install **Cisco Secure Client** (includes AnyConnect VPN with built-in device encryption).
5. Register the device with a **unique device identifier** through the Meraki Systems Manager enrollment portal.
6. Accept the **Cisco Mobility Rules of Use**, which includes:
   - Cisco may perform a **full device wipe upon employment termination**
   - Cisco may remotely lock or wipe the device if it is lost or stolen
   - Annual review and re-acceptance of the **Code of Business Conduct (COBC)** is required
7. Self-service enrollment takes approximately **10-15 minutes**.

### What BYOD Devices Can Access
- Email and calendar (via Microsoft Outlook mobile app)
- Webex Meetings and Messaging
- Approved cloud applications through Cisco Secure Access
- Cisco eStore and Help Zone portals

### What BYOD Devices Cannot Access
- Highly confidential internal applications (restricted to managed devices only)
- Source code repositories
- Administrative tools for network infrastructure

## Troubleshooting Device Issues

### "Device Not Enrolled" or "MDM Profile Missing"
1. **Mac**: Open System Preferences > Profiles. You should see the Jamf MDM profile. If missing, contact IT Help Desk for re-enrollment.
2. **Windows**: Open Settings > Accounts > Access work or school. You should see your Cisco account connected via Intune. If missing, click "Connect" and sign in with your Cisco credentials.
3. **Mobile**: Open Settings and check for the Meraki Systems Manager profile. If missing, re-enroll at the MDM enrollment portal.

### "Device Fails Health Check"
1. The Duo Device Health App will display exactly which check failed (OS, firewall, encryption, etc.).
2. Follow the guided remediation steps shown in the app.
3. Common fixes:
   - **OS outdated**: Install the latest OS update from System Preferences (Mac) or Settings > Windows Update (Windows).
   - **Firewall disabled**: Re-enable the firewall in System Preferences > Security (Mac) or Windows Security > Firewall (Windows).
   - **Disk encryption off**: Enable FileVault (Mac) or BitLocker (Windows). This may require a restart.
4. After fixing the issue, retry authentication. The health check runs automatically.

### "Lost or Stolen Device"
1. **Immediately** report to IT Help Desk via cisco.service-now.com/helpzone or call the global IT support line.
2. IT can remotely lock and wipe the device through the MDM platform.
3. For BYOD devices, the full device wipe will be initiated per the Mobility Rules of Use agreement.
4. Your user certificates will be revoked to prevent unauthorized access.
5. A replacement device can be ordered through the eStore.

### "Cannot Connect New Peripheral"
1. Cisco devices support standard USB-C, Thunderbolt, and Bluetooth peripherals.
2. For Cisco headsets and cameras, ensure firmware is updated via Webex app.
3. Bluetooth devices may require re-pairing after OS updates.
4. If a peripheral is not recognized, try a different USB port or restart your device.

## Key Contacts
- **Device issues**: IT Help Desk via cisco.service-now.com/helpzone
- **MDM enrollment**: Follow guided instructions in the eStore or contact IT Help Desk
- **Lost/stolen devices**: Call the global IT support line immediately (24/7)
