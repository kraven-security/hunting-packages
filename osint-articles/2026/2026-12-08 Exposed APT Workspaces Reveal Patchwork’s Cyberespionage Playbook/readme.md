# Exposed APT Workspaces Reveal Patchwork’s Cyberespionage Playbook

Group-IB Threat Intelligence researchers uncovered two publicly accessible workspaces belonging to the India-nexus Patchwork APT group, exposing their hands-on intrusion scripts alongside linked phishing campaigns delivering the BADNEWS backdoor. The findings reveal how the operators weaponize compromised organizational assets to bypass automated defenses and maintain persistent remote access.

Key takeaways:

**🎯 Target:** Government entities, telecommunications companies, and internet service providers (ISPs) primarily in Pakistan, alongside organizations in Sri Lanka and other neighboring countries across Asia.

**💡 Insight:** Patchwork turned its victims' own environments against them—sending spear-phishing emails from compromised legitimate mailboxes with stolen internal documents as decoys, while hiding malicious LNK shortcuts inside password-protected RAR archives to evade email gateway inspection and deploy malware via DLL side-loading.

**☑️ Recommendation 1:** Immediately quarantine or block password-protected archive attachments (`.rar`, `.zip`) from external senders at the email gateway, and hunt for suspicious scheduled tasks launching binaries from `C:\Users\Public` or `C:\Windows\Tasks`.

**☑️ Recommendation 2:** Enforce phishing-resistant multi-factor authentication (MFA) across all corporate email accounts and audit mail logs for unauthorized logins to prevent account takeovers from fueling downstream spear-phishing.

**☑️ Recommendation 3:** Deploy application allowlisting and behavioral EDR rules to block obfuscated PowerShell chains and detect legitimate executables loading untrusted DLLs from non-standard directories.

🔗 [Source](https://www.group-ib.com/blog/patchwork-exposed/)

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
