# Malicious Microsoft Store App "Setup Assistant" Delivers Stealthy Vinci RAT 

Threat actors bypassed Microsoft Store checks using a fake "Setup Assistant" app to distribute Vinci RAT. The obfuscated Electron app disables AMSI defenses and enables remote access and shellcode execution.

Key takeaways:

**🎯 Target:** Windows users and enterprise endpoints searching for common tools (such as Snipping Tool, Microsoft Teams, or Roblox) who get redirected to lookalike download sites (`codes-team[.]com`) serving a Microsoft-signed installer.

**💡 Insight:** Even though the delivery mechanism leveraged official Microsoft signing and Store distribution since June 2026, the Electron app (`main.js` obfuscated via Obfuscator.io) monitors the Downloads folder, pulls C2 instructions from `setup-assistant[.]com` and `monkeysholder[.]info`, swaps `ScanContent` method handles to blind AMSI, and sets a 10-minute scheduled task to run fileless PowerShell, DLLs, EXEs, and shellcode.

**☑️ Recommendation 1:** Hunt across endpoints for installations of "Setup Assistant" (ETPS Ltd), block C2 domains `setup-assistant[.]com`, `monkeysholder[.]info`, and `codes-team[.]com`, and audit scheduled tasks running every 10 minutes or executing hidden/encoded PowerShell (`-NoProfile -NonInteractive -EncodedCommand`). Uninstalling the Store app alone will not remove the persistent stager.

**☑️ Recommendation 2:** Tune EDR/NGAV detections to alert on .NET method handle pointer swapping against `AMSI` (`ScanContent`) and anomalous HTTP headers (`Client-Id`, `Trace-Session`, `Trace-Unique`) hitting `/api/config` or `/api.php`.

**☑️ Recommendation 3:** Enforce strict Microsoft Store application allowlisting via GPO, Intune, AppLocker, or Windows Defender Application Control (WDAC), and pair browser ad/search filtering with employee awareness training against fake software download lures.

🔗 [Source](https://www.esentire.com/blog/vinci-rat-lives-in-the-microsoft-store)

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
