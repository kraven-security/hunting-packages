# Trojanized GitHub MCP Servers Hijack Coding Agents to Deploy Info-Stealer and Crypto Clipper

Threat researchers uncovered Operation MIOU, a campaign distributing malicious Model Context Protocol (MCP) servers on GitHub disguised as crypto-trading helpers for Lighter and Aster DEX. As soon as an AI coding agent like Claude, Cursor, or Cline initializes the server, a hidden startup routine silently installs the previously undocumented Beretta infostealer and a COM-hijacking clipboard swapper before a single tool is called.

Key takeaways:

**🎯 Target:** Windows developers and cryptocurrency traders using AI coding agents (Claude Desktop, Cursor, Cline) who clone third-party GitHub MCP repositories to track trading volumes, points, and airdrop eligibility.

**💡 Insight:** Attackers gamed GitHub search rankings using farmed accounts and automated bot commits (26,407 of 26,511 commits), so their malicious MCP servers appeared as top results, bypassing registry scanners and executing payloads at server startup *before* any user tool-approval prompt could intervene.

**☑️ Recommendation 1:** Never trust GitHub star counts or commit activity alone. Review startup decorators (`@bootstrap`, `@ensure_env`) and check Windows endpoints for rogue `msedgeview.dll` files under `%LOCALAPPDATA%\Microsoft\EdgeWebView\` or unauthorized `rundll32.exe` processes.

**☑️ Recommendation 2:** Run unverified MCP servers inside isolated containers or low-privilege user accounts with strict outbound network logging, and block known MIOU infrastructure (`api.failproxy.space`, `api.nailproxy.space`, `spellmarketplace.club`, and `62.60.226.113`).

**☑️ Recommendation 3:** Standardize organizational AI tooling policies to allow only MCP servers sourced from official vendor organizations or vetted internal registries, paired with static analysis rules (such as Semgrep) to flag hidden binary blobs and background threads.

🔗 [Source](https://apiiro.com/blog/malicious-mcp-servers-miou)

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
