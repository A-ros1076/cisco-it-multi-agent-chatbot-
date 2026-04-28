# Cisco IT: VPN and Network Access Guide

## Overview
Cisco is transitioning from traditional VPN to a zero trust network access model. Most employees now connect through **Cisco Secure Access** (Security Service Edge) or **Duo Network Gateway** without needing a VPN client. However, some legacy applications still require **Cisco Secure Client** (formerly AnyConnect) VPN connections.

## How Network Access Works Today

### Zero Trust Access (Primary Method)
Cisco's zero trust architecture performs four checks for every connection:
1. **Verify the user**: Identity certificate + Cisco Duo MFA
2. **Confirm device health**: Duo Device Health App checks OS currency, screen lock, firewall, disk encryption, and anti-virus
3. **Validate a Cisco-managed device**: Device trust certificate confirms corporate enrollment
4. **Application accessible through zero trust path**: Connection routes through Duo Network Gateway or Cisco Secure Access

Most corporate applications are accessible without VPN through this zero trust path.

### Duo Network Gateway (VPN-less Access)
The **Duo Network Gateway (DNG)** is a reverse proxy that allows employees to reach on-premises applications without VPN. When you access an internal application:
- Your DNS query is redirected to the Duo Network Gateway instead of the application server directly.
- DNG authenticates you through the standard Duo MFA flow.
- Once authenticated, DNG proxies your connection to the internal application.

DNG currently handles **410,000+ VPN-less authentications per month** across Cisco.

### Cisco Secure Access (SSE)
**Cisco Secure Access** is deployed to **130,000 users** and combines:
- Zero Trust Network Access (ZTNA)
- Secure Web Gateway (SWG)
- Cloud Access Security Broker (CASB)
- Firewall-as-a-Service
- VPN-as-a-Service (for legacy apps that still require it)
- DNS Security (Umbrella integration)
- Remote Browser Isolation
- Digital Experience Monitoring

The Cisco Secure Client on your device handles the connection to Cisco Secure Access automatically.

### Legacy VPN Access (When Required)
Some older on-premises applications still require a direct VPN tunnel. For these:
1. Open **Cisco Secure Client** (formerly AnyConnect) on your device.
2. Connect to the appropriate VPN gateway for your region (Americas, EMEA, or APJC).
3. Authenticate using your identity certificate and Duo MFA.
4. **Split tunneling** is enabled: only traffic destined for Cisco internal networks routes through the VPN. Internet traffic goes directly from your device.

## Connecting to the Corporate Network

### From the Office
- Your device automatically connects to the **CiscoEmployee** SSID.
- Authentication is handled by **Cisco ISE** using 802.1X with your device certificate.
- No manual configuration is needed if your device is properly enrolled in MDM.

### From Home or Remote Locations
- **Most apps**: Simply open your browser and navigate to the application. Cisco Secure Access and DNG handle authentication automatically.
- **Legacy apps requiring VPN**: Open Cisco Secure Client, select your regional gateway, and connect.
- Ensure the **Duo Device Health App** is running and your device passes all health checks.

### Guest Wi-Fi
- The **CiscoGuest** SSID provides internet-only access for visitors and personal devices.
- No access to internal Cisco resources is available on the guest network.
- Guests must accept the Acceptable Use Policy on the captive portal before connecting.
- Guest access requires a Cisco employee sponsor.

## Troubleshooting VPN and Network Issues

### "Cannot Connect to VPN"
1. Ensure **Cisco Secure Client** is updated to the latest version.
2. Verify your internet connection is working (try loading an external website).
3. Try a different VPN gateway (Americas, EMEA, APJC).
4. Restart the Cisco Secure Client and try again.
5. If the issue persists, check the **Cisco IT Service Status** page for known outages.

### "Connected to VPN but Cannot Access Internal Sites"
1. Verify you are connected to the correct VPN gateway for the application you need.
2. Try disconnecting and reconnecting.
3. Clear your DNS cache: run `ipconfig /flushdns` (Windows) or `sudo dscacheutil -flushcache` (Mac).
4. Check if the application is accessible through Duo Network Gateway instead (many apps have migrated off VPN).

### "Wi-Fi Not Connecting in the Office"
1. Ensure your device is enrolled in the corporate MDM (Jamf for Mac, Intune for Windows).
2. Verify the **CiscoEmployee** SSID is visible. If not, you may be out of range or the access point may be down.
3. Forget the network and reconnect. Your device certificate should authenticate automatically via 802.1X.
4. If you see "Authentication Failed," your device certificate may have expired. Contact IT Help Desk.
5. As a temporary workaround, connect to **CiscoGuest** for internet access while troubleshooting.

### "Slow Network Performance"
1. Check the **Digital Experience Monitoring** dashboard in Cisco Secure Access for network health metrics.
2. If working remotely, test your home internet speed at speedtest.net.
3. Disconnect from VPN and try accessing the application directly (it may be available through zero trust).
4. If in the office, try moving to a different location or connecting via ethernet.

## SD-WAN and Branch Networking
Cisco deploys **SD-WAN across 450+ branch offices** worldwide. Branch employees connect to the same corporate network through local Cisco Catalyst 9000 switches and ISE-based authentication. The SD-WAN fabric optimizes traffic routing between branches, data centers, and cloud services.

## Key Contacts
- **Network outages**: Check cisco.service-now.com/helpzone for service status
- **VPN issues**: IT Help Desk via Help Zone or the global IT support line
- **Security concerns**: Report to Cisco CSIRT
