# GitHub Commit History Exposes 80,409 Espionage Commands from "GitDoor" Backdoor

Apiiro researchers decoded over 80,000 tasking commands from China-linked cyber espionage operations after operators accidentally committed encrypted files in public GitHub repositories. Because Git retains commit history, defenders uncovered a full two-year log of victim targeting across 23 countries before GitHub removed all 104 repositories in late November 2026\.

Key takeaways:

**🎯 Target:** Government agencies, political parties, ministries, and critical infrastructure across at least 23 countries (including Taiwan, the Philippines, the US, and Peru), alongside workstations and storage appliances such as QNAP NAS devices.

**💡 Insight:** Operators used public GitHub repositories as a covert command-and-control channel, committing Base64, XOR, and AES-256 encrypted files, forgetting that Git retains deleted files and timestamps, while also testing backup channels like GitLab, Pusher, Microsoft Graph, and Tailscale.

**☑️ Recommendation 1:** Immediately hunt for GitHub API polling (`api.github.com`) from non-developer servers, endpoints, or NAS appliances, and audit repositories visible to your organization for `INSOMNIA` commits or `main..*.js` files appearing and being deleted in bulk.

**☑️ Recommendation 2:** Inspect endpoints and logs for signed binary DLL side-loading from staging folders, suspicious scheduled tasks, and credential-harvesting or session-token theft, treating any exposed tokens or sessions as compromised.

**☑️ Recommendation 3:** Enforce strict egress filtering and identity/access controls across cloud, SaaS, and code-hosting platforms so unauthorized hosts cannot poll external repositories or abuse alternative relays like Microsoft Graph, Pusher, or Tailscale

🔗 [Source](https://apiiro.com/blog/gitdoor)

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
