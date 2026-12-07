# Massive YouTube Campaign Pushes Malicious Roblox Browser Extensions to Steal Passwords and AI Accounts

Check Point Research has uncovered a sprawling cyber campaign using over 1,000 YouTube videos across 334 channels to trick Roblox players into sideloading malicious Chrome extensions. Instead of delivering promised game utilities, these unvetted extensions silently harvest session cookies, login credentials, payment details, and authentication tokens for major AI platforms.

Key takeaways:

**🎯 Target:** Roblox gamers (and anyone sharing their Windows PCs or browsers), alongside enterprise and personal accounts across email, social media, crypto wallets, and AI services like ChatGPT, Claude, and Gemini.

**💡 Insight:** Attackers hijack established YouTube channels and instruct victims to enable Chrome's "Developer mode" to manually install extensions while an accidentally packaged `AGENTS.md` file reveals the malware itself was built using AI-assisted coding tools.

**☑️ Recommendation 1:** Never enable browser Developer mode to sideload extensions from third-party websites or YouTube links; audit your installed extensions immediately and remove any unverified tools.

**☑️ Recommendation 2:** If a suspicious extension was installed on a shared device, immediately revoke active web sessions, rotate passwords, and check AI developer dashboards for unauthorized API keys.

**☑️ Recommendation 3:** For enterprise security teams, enforce browser extension allowlists via group policy and disable Developer mode across corporate endpoints to prevent store-vetting bypasses.

🔗 [Source](https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/)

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
