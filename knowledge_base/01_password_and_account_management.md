# Cisco IT: Password and Account Management Guide

## Overview
Cisco uses a certificate-based, passwordless authentication system powered by Cisco Duo. Approximately 90% of employee authentications require no password. This guide covers how to manage your account, reset credentials, and resolve common authentication issues.

## How Authentication Works at Cisco
When you access any Cisco application, the following happens automatically:
1. The corporate SSO identity engine retrieves your **user identity certificate** from your device.
2. Your identity is verified against **Microsoft Active Directory** to confirm you are an active employee.
3. Second-factor authentication is triggered through **Cisco Duo** (push notification, biometric, or security key).
4. The SSO system issues a **SAML 2.0** assertion granting access to the requested application.

You do not need to type a username and password for most applications. Your device certificate and Duo MFA handle authentication automatically.

## Supported MFA Methods
- **Duo Push**: Approve a notification on the Duo Mobile app on your phone.
- **TouchID / FaceID**: Use biometric authentication on your Mac or iPhone.
- **YubiKey**: Insert your hardware security key and tap when prompted.
- **Windows Hello**: Use fingerprint or facial recognition on Windows devices.
- **Duo Passport**: Reduces redundant authentication prompts. Once verified, you won't be prompted again for trusted sessions.

## How to Reset Your Password
Since Cisco has moved to passwordless authentication, traditional password resets are rarely needed. However, if you need to reset your Active Directory password:

### Self-Service Reset (Recommended)
1. Navigate to the **Cisco Password Portal** at https://password.cisco.com.
2. Verify your identity using **Cisco Duo** (push notification or biometric).
3. Create a new password following Cisco's password policy.
4. Your new password will sync across all Active Directory-connected services within 15 minutes.

### Help Desk Assisted Reset
1. Contact Cisco IT Help Desk via the **Help Zone** portal at cisco.service-now.com/helpzone.
2. The help desk agent will verify your identity using **Cisco Persona** identity verification.
3. Persona verification requires a government-issued photo ID, a live selfie, and liveness detection (including deepfake resistance).
4. Once verified, the agent will issue a temporary password and require you to change it at next login.

## Cisco Password Policy
If you do need a password (e.g., for legacy systems), it must meet these requirements:
- **Minimum length**: 12 characters
- **Complexity**: Must include uppercase, lowercase, numbers, and special characters
- **Expiration**: Passwords expire every 90 days for standard accounts
- **History**: Cannot reuse your last 12 passwords
- **Lockout**: Account locks after 5 failed attempts; auto-unlocks after 30 minutes

## Device Trust and Certificates
Your device must be enrolled and trusted to access corporate applications:
- **Managed devices** (company-issued laptops) receive user identity certificates and device trust certificates automatically upon enrollment.
- **The Duo Device Health App** runs real-time checks at every authentication, verifying OS currency, screen lock status, firewall, disk encryption, and anti-virus.
- If your device fails a health check, you will see a guided prompt explaining what needs to be fixed. Most issues can be self-remediated.

## Common Account Issues

### "Duo Push Not Received"
- Ensure the Duo Mobile app is installed and updated on your phone.
- Check that your phone has an active internet connection (Wi-Fi or cellular data).
- If the push still doesn't arrive, open the Duo Mobile app and pull down to refresh.
- As a fallback, use a YubiKey or enter a Duo passcode from the app.

### "Device Not Trusted" Error
- This means your device does not have a valid device trust certificate.
- Ensure your device is enrolled in the corporate MDM (Jamf for Mac, Intune for Windows).
- Contact IT Help Desk if your device was recently reimaged or replaced.

### "Account Locked" After Failed Attempts
- Wait 30 minutes for automatic unlock.
- If urgent, contact IT Help Desk for manual unlock after Persona identity verification.

## Privileged Access
For network administrators and engineers requiring privileged access to Cisco infrastructure:
- Privileged access is managed through **Cisco ISE** combined with Duo for **TACACS+ device administration**.
- All privileged sessions are logged and audited.
- Elevated permissions require additional Duo MFA verification at each session.

## Key Contacts
- **IT Help Desk**: cisco.service-now.com/helpzone or call the global IT support line
- **Security Incidents**: Report to Cisco CSIRT (Computer Security Incident Response Team)
- **Duo Issues**: Check duo.cisco.com for service status
