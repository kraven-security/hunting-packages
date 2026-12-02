# 4 Trojanized Microsoft Store Apps Bypass Sandboxes and Disable Windows Defender

Unit 42 identified and coordinated the takedown of four malicious Microsoft Store apps (2FA Code Engine, Velora Auth, Vespera Auth, and Ascalora) that deployed persistent Trojans while performing their advertised features.

Key takeaways:

**🎯 Target:** Windows users downloading everyday utility tools, specifically two-factor authentication (2FA) generators and image upscalers, from the Microsoft Store.

**💡 Insight:** The apps abused the `runFullTrust` permission to escape app sandboxing, used Telegram channels with XOR markers to dynamically look up Command-and-Control (C2) servers, and added a drive-wide `C:\` exclusion to Microsoft Defender so secondary payloads disguised as *Boost Note*, *GitHub Desktop*, and *Fileside* could persist even after the Store app was uninstalled.

**☑️ Recommendation 1:** If any of the four apps were installed, disconnect the affected PC from the network, run a Microsoft Defender Offline scan, and inspect the system for unauthorized `C:\` Defender exclusions, scheduled tasks (`taskfjmjne`, `taskckygku`), and startup entries.

**☑️ Recommendation 2:** From a known-clean device, reset passwords and re-enroll 2FA secrets for every account added to *2FA Code Engine*, *Velora Auth*, or *Vespera Auth*, as changing a password alone will not revoke compromised 2FA tokens.

**☑️ Recommendation 3:** Restrict employee installation of unvetted consumer Microsoft Store apps and monitor or block packages requesting `runFullTrust` permissions across enterprise endpoints.

🔗 [Source](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-11-29-Trojanized-applications-in-app-store.txt)

## Package Content

- `iocs.txt`: List of all Indicators of Compromise (IOCs) in the article. 
- `endpoint-iocs.txt`: List of endpoint IOCs in the article.
- `network-iocs.txt`: List of network IOCs in the article.

<br>

> [!NOTE]
> Use the following scripts in [threat-hunting-scripts](../../threat-hunting-scripts/) to help you hunt:
>
> - `verify-iocs-vt.py`: Verify IOCs using VirusTotal Community API.
> - `iocs-to-cs.py`: Upload IOCs to CrowdStrike Falcon IOC Management for detection and blocking.
