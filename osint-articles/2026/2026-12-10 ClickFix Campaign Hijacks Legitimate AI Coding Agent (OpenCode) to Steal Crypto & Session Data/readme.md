# ClickFix Campaign Hijacks Legitimate AI Coding Agent (OpenCode) to Steal Crypto & Session Data

Microsoft Threat Intelligence uncovered a ClickFix campaign targeting crypto users that tricks victims into installing a rogue browser extension and deploying OpenCode, an open-source AI coding agent. Threat actors feed natural-language prompts to the local agent to harvest browser cookies, system data, and crypto assets.

Key takeaways:

**🎯 Target:** Cryptocurrency holders, Web3 users, and Windows endpoint users visiting compromised crypto price-tracking websites, as well as enterprise SOCs managing endpoints where unmonitored AI developer agents can execute local commands.

**💡 Insight:** Attackers use a fake reCAPTCHA to trick victims into installing a rogue "PDF Viewer" extension and configuring `OpenCode` with auto-approval permissions. A runner then feeds it AI prompts to steal data, while a scheduled task (`PDFViewerMaintenance`) reinstalls deleted components.

**☑️ Recommendation 1:** If a device is suspected of compromise, remove the `PDFViewerMaintenance` scheduled task first before deleting the rogue "PDF Viewer" browser extension and `OpenCode` installation, then immediately revoke active browser sessions, rotate passwords, and audit crypto wallet security.

**☑️ Recommendation 2:** Harden Windows endpoints in the short term by enabling PowerShell Script Block Logging, enforcing PowerShell Constrained Language Mode, and blocking or restricting access to the Windows Run dialog (`Win + R`) via Group Policy for non-administrative users.

**☑️ Recommendation 3:** Implement long-term governance and application allowlisting over local AI coding agents and CLI tools, treating autonomous agent runtimes as privileged execution engines and educating users that legitimate CAPTCHAs never ask users to paste commands into system terminals.

🔗 [Source](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)

## Package Content

- `iocs.txt`: List of all Indicators of Compromise (IOCs) in the article. 
- `endpoint-iocs.txt`: List of endpoint IOCs in the article.
- `network-iocs.txt`: List of network IOCs in the article.
- `threat-hunting-queries.kql`: List of Microsoft advanced threat hunting queries in the article.

<br>

> [!NOTE]
> Use the following scripts in [threat-hunting-scripts](../../threat-hunting-scripts/) to help you hunt:
>
> - `verify-iocs-vt.py`: Verify IOCs using VirusTotal Community API.
> - `iocs-to-cs.py`: Upload IOCs to CrowdStrike Falcon IOC Management for detection and blocking.
