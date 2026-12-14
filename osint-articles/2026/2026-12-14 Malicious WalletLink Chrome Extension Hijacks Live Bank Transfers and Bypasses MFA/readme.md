# Malicious WalletLink Chrome Extension Hijacks Live Bank Transfers and Bypasses MFA

A newly uncovered Man-in-the-Browser (MitB) fraud kit dubbed "WalletLink" uses a stealthy Chrome extension to silently rewrite bank transfer recipients and amounts in real time. Delivered via fake invoices and ClickFix lures, the malware pairs browser manipulation with OS-level control to drain accounts while hiding transaction receipts.

Key takeaways:

**🎯 Target:** Online banking customers, both personal and business, across 14 targeted financial applications in Italy and Germany.

**💡 Insight:** Unlike standard phishing sites, WalletLink waits inside the browser (disguised under names starting with "Cloud") until a user initiates a legitimate transfer. It bypasses Chrome Web Store reviews by abusing enterprise policies, uses operator-driven overlays to relay Multi-Factor Authentication (MFA) codes, and blocks receipt downloads with fake errors to cover its tracks.

**☑️ Recommendation 1:** Verify all payee details, IBANs, and transfer amounts on an independent device (such as your mobile banking app) before approving any transaction.

**☑️ Recommendation 2:** Never paste commands into the Windows Run dialog (`Win+R`) or PowerShell from website prompts, and scrutinize email attachments for deceptive double extensions (like `.pfd.js`).

**☑️ Recommendation 3:** Security teams should audit browser configurations for unauthorized Chrome enterprise policy keys (`ExtensionInstallAllowlist`, `ExtensionInstallSources`) and perform full OS remediation, not just extension removal, on compromised hosts.

🔗 [Source](https://www.cleafy.com/cleafy-labs/walletlink-a-malicious-browser-extension-adapted-for-fraud-operations)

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
