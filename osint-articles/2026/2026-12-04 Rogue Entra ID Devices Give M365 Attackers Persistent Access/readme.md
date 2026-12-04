# Rogue Entra ID Devices Give M365 Attackers Persistent Access

Huntress tracked a device code phishing campaign that planted 468 rogue registrations across 326 identities in 305 organizations in November 2026\. Attackers used phished session tokens and ROADtools to register unauthorized devices in Microsoft Entra ID, obtaining Primary Refresh Tokens (PRTs) that maintain access to Exchange, OneDrive, and SharePoint past password resets.

Key takeaways:

**🎯 Target:** Enterprise Microsoft 365 users and cloud tenants across hundreds of organizations, particularly environments where users can register unmanaged devices in Entra ID without strict Conditional Access or device-code restrictions.

**💡 Insight:** Standard incident response playbooks fail against this tradecraft because the attacker's Primary Refresh Token is minted via a phished device-code token rather than a password; resetting the user's password does not revoke access, and the rogue devices leave distinct hunting artifacts (`MH-` followed by 16 hex characters and legacy Windows build `10.0.19041.928`).

**☑️ Recommendation 1:** Audit Entra ID registered devices and audit logs for unfamiliar entries matching the `MH-[16 hex chars]` naming pattern or reporting Windows build `10.0.19041.928`, manually delete unauthorized devices, revoke all active user sessions, and inspect inbox rules and MFA methods.

**☑️ Recommendation 2:** Enforce Conditional Access policies to block the device code authentication flow across your tenant, or strictly limit it to specific, verified service accounts and trusted network locations.

**☑️ Recommendation 3:** Restrict who can join or register devices in Entra ID, require multi-factor authentication for device registration, and enforce compliant-device Conditional Access controls so unmanaged attacker machines cannot enroll.

🔗 [Source](https://www.huntress.com/blog/device-code-phishing-m365-registrations)

## Package Content

- `iocs.txt`: List of all Indicators of Compromise (IOCs) in the article. All network IOCs.

<br>

> [!NOTE]
> Use the following scripts in [threat-hunting-scripts](../../threat-hunting-scripts/) to help you hunt:
>
> - `verify-iocs-vt.py`: Verify IOCs using VirusTotal Community API.
> - `iocs-to-cs.py`: Upload IOCs to CrowdStrike Falcon IOC Management for detection and blocking.
