# New Vite Dev Server Backdoor (_sw_rpc) Steals Claude Code, Codex, and Antigravity Credentials

Lupovis researchers uncovered an active campaign exploiting a Vite dev server vulnerability (`CVE-2026-140097`) to deploy an in-memory backdoor that steals AI coding tool credentials and escalates to root access. Operating with zero outbound network calls, the stealthy implant hides behind a `/_sw_rpc` endpoint and blocks standard termination signals.

Key takeaways:

**🎯 Target:** Developers and organizations running network-exposed Vite or `vite-plus` dev servers (e.g., via `--host`), specifically targeting credentials for Anthropic's Claude Code, OpenAI's Codex, Google's Antigravity and Gemini CLI, alongside cloud/Kubernetes configs and SSH keys.

**💡 Insight:** Unlike traditional malware, `_sw_rpc` patches Node's HTTP server prototypes in memory and returns stolen data directly inside inbound responses, eliminating outbound network indicators. It can also escalate to root, plant SSH keys, and exfiltrate private credentials.

**☑️ Recommendation 1:** If you run an exposed Vite dev server, terminate the process immediately with `kill -9` (standard `Ctrl+C` is blocked), upgrade Vite to the patched release, and audit `~/.ssh/authorized_keys` and `/etc/sudoers.d/99-*` for unauthorized entries.

**☑️ Recommendation 2:** Rotate all AI coding tool OAuth tokens and API keys (Claude Code, Codex, Antigravity, Gemini CLI), macOS Keychain credentials, SSH keys, and local cloud/Kubernetes secrets from a clean host if exposure is suspected.

**☑️ Recommendation 3:** Never expose development servers directly to the public internet. Bind Vite strictly to `localhost` or place dev environments behind a VPN or authenticating zero-trust proxy, and avoid granting developer accounts unnecessary Docker socket or passwordless `sudo` access.

🔗 [Source](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity)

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
