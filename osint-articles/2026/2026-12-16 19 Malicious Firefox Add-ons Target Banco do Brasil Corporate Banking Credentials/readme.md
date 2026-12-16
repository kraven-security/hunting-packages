# 19 Malicious Firefox Add-ons Target Banco do Brasil Corporate Banking Credentials 

19 malicious extensions on Mozilla's official Add-ons site (AMO) masqueraded as bank support and diagnostic tools to target Banco do Brasil corporate customers. Published across 89 versions from 19 throwaway developer accounts, the extensions evolved from simple login sniffers into remote-controlled man-in-the-browser trojans harvesting passwords, `HttpOnly` cookies, and one-time 2FA codes.

Key takeaways:

**🎯 Target:** Corporate banking customers and finance endpoints using Banco do Brasil's Pessoa Jurídica (`PJ`) portal, alongside broader browser sessions where forms, cookies, `localStorage`, and `sessionStorage` are captured across all websites.

**💡 Insight:** Attackers impersonate bank support to trick victims into installing add-ons and disabling security controls, while using rotating AES-256-GCM C2 domains to push overlays and harvest credentials.

**☑️ Recommendation 1:** Immediately audit Firefox profiles across all corporate and finance workstations, remove any unauthorized or Banco do Brasil-themed diagnostic add-ons, revoke active banking sessions, and rotate corporate banking passwords and tokens.

**☑️ Recommendation 2:** Enforce enterprise browser extension management policies (such as strict allowlisting via `ExtensionSettings`) to block unapproved AMO installations and prevent users from overriding Quarantined Domains protections.

**☑️ Recommendation 3:** Hunt network and DNS logs for communications with the campaign's C2 infrastructure (such as `chavejverificacao[.]com` and `websessiondiagnostic[.]com`) and train finance teams that bank support never requests browser extension installs or activation codes over the phone, WhatsApp, or email.

🔗 [Source](https://socket.dev/blog/malicious-firefox-add-ons-banco-do-brasil)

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
