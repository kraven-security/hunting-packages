# “Godfather Tech" Android Fraud Toolkit Targets 182 Banks and 38 Crypto Platforms Using AI

A development folder exposed by CloudSEK reveals a commercial Android malware ecosystem operated via Telegram under the name "Godfather Tech". The toolkit enables remote device takeover, credential-stealing screen overlays, and AI-assisted victim profiling to automate high-value financial fraud.

Key takeaways:

**🎯 Target:** Android smartphone users globally, specifically customers of 182 major banks across 56 countries (including JPMorgan Chase, Bank of America, HSBC, and Barclays) and 38 cryptocurrency exchanges, wallets, and payment apps (such as Binance, Coinbase, MetaMask, and Google Pay).

**💡 Insight:** Beyond standard keylogging, fake login overlays, and liveness-video capture to bypass facial verification, the malware's control panel integrates a Large Language Model (LLM) to automatically analyze victims' SMS messages and estimate their net worth, so operators can prioritize the wealthiest targets first.

**☑️ Recommendation 1:** Only install apps from official app stores, never follow instructions to bypass security warnings or install apps in Airplane Mode, and strictly deny Accessibility Service permissions to untrusted applications.

**☑️ Recommendation 2:** Flag active remote-control sessions, screen sharing, and anomalous Android Accessibility Service activity as high-risk signals in real-time transaction scoring, and enforce out-of-band verification for high-value transfers rather than SMS OTPs.

**☑️ Recommendation 3:** Harden biometric liveness detection against pre-recorded video injection attacks and continuously monitor underground Telegram channels and deceptive domains impersonating your brand's mobile portals.

🔗 [Source](https://www.cloudsek.com/blog/182-banks-38-crypto-platforms-one-toolkit-the-godfather-tech-android-fraud-arsenal)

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
