# Official Q-Dir & DesktopOK Installers Compromised in Software Supply Chain Attack 

Threat actors tampered with official installation files and update channels for popular Windows utilities Q-Dir and DesktopOK on SoftwareOK to quietly deploy a bundled Python Remote Access Trojan (RAT). Even when users run the legitimate-looking app, the trojanized installer pulls down a standalone Python runtime and RAT payload while checking for over 1,200 security tools.

Key takeaways:

**🎯 Target:** Windows users and organizations downloading or updating Q-Dir (versions 12.85.0.0, 12.84.0.0, 12.83.0.0) or DesktopOK (versions 12.85.0.0, 12.82.0.0) via the official SoftwareOK distribution channel and in-app update routines.

**💡 Insight:** The compromised installer launches the authentic, developer-signed utility from `C:\Users\Public` to mask compromise, fetches `7zr.exe` and `dsv2_py39_agent.7z` from `mail.c1a2[.]top`, stages a self-contained Python RAT under `C:\ProgramData\Microsoft\DeviceSync\b2` via a scheduled task `\UPnp\MicrosoftEdge_dcntel`, connects to C2 `8.210.69[.]51:9876`, and scans for 1,206 AV/EDR process names (including CrowdStrike Falcon, SentinelOne, and AhnLab V3) alongside Chinese-language artifacts.

**☑️ Recommendation 1:** Audit endpoints for recent Q-Dir or DesktopOK installs/updates, compare file SHA-256 hashes against published values, block outbound connections to `8.210.69[.]51:9876` and `mail.c1a2[.]top`, inspect scheduled task `\UPnp\MicrosoftEdge_dcntel` and `DeviceSync` folders, and isolate any host showing RAT activity; uninstalling the utility alone will not remove the payload.

**☑️ Recommendation 2:** Update endpoint detection signatures and run full system scans across any potentially affected machines to check for follow-on payloads, credential theft, or screen/file exfiltration.

**☑️ Recommendation 3:** Enforce strict build-to-release integrity controls, continuous hash verification, and egress monitoring on software distribution pipelines and update mechanisms to detect unauthorized tampering early.

🔗 [Source](https://asec.ahnlab.com/en/96827/)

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
