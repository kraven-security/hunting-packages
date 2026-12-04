# Lunex Stealer Targets European Hospitality With Multi-Stage Script Chain

ThreatDown has uncovered a new multi-stage JavaScript and PowerShell delivery chain for Lunex Stealer primarily targeting the European hospitality sector, using fake Cloudflare verification lures to steal browser credentials, session tokens, and cryptocurrency wallet data. Alongside credential theft, the malware installs a rogue browser extension and native messaging host that can maintain remote access even if the primary stealer binary is removed.

Key takeaways:

**🎯 Target:** European hospitality businesses holding high volumes of guest and operational data, as well as Windows users targeted via fake Cloudflare verification prompts and ClickFix-style script execution.

**💡 Insight:** Rather than relying solely on a single dropper, Lunex pairs credential and session theft with a persistent browser extension and native messaging host backed by an Ethereum-based command-and-control (C2) resolver, giving attackers resilient remote access and shell/file capabilities that survive binary cleanup.

**☑️ Recommendation 1:** Monitor endpoints for hidden PowerShell windows launched by script hosts, short-lived executables in local application data folders, and unauthorized browser extensions paired with native messaging hosts.

**☑️ Recommendation 2:** Remove unnecessary local administrator privileges across endpoints and require phishing-resistant multi-factor authentication to blunt credential and session abuse.

**☑️ Recommendation 3:** If an investigation indicates Lunex accessed a host, revoke active session tokens in addition to resetting passwords, and block known C2 infrastructure and on-chain resolution paths at the network layer.

🔗 [Source](https://www.threatdown.com/blog/lunex-stealer/)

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
