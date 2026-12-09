# Rust-Based macOS RAT Disguised as System Components Delivers Hidden Remote Control 

Jamf Threat Labs discovered LawfulRAT, a macOS remote access trojan and infostealer. It evades static detection, mimics Apple naming, and uses WebSocket-tunneled TLS for remote desktop and browser control. It also installs keyloggers and multi-path persistence via LaunchAgents, shell profiles, and Git hooks.

Key takeaways:

**🎯 Target:** macOS users, especially developers and traders or creators downloading trojanized software, audio/creative bundles, or TradingView-themed lures, who bypass Gatekeeper warnings on downloaded disk images.

**💡 Insight:** LawfulRAT pairs encrypted strings (via per-string seeded xorshift64\*) and a Cloudflare-backed WebSocket tunnel with an inner mutually authenticated TLS connection, yet its five-minute `.repair` watchdog contains implementation bugs that copy the script itself over `core` and fail to expand variables when rewriting its LaunchAgent plist.

**☑️ Recommendation 1:** Block and hunt for indicators of LawfulRAT immediately by inspecting `~/Library/Application Support/com.apple.updateservice/`, `~/.githooks/` (`core.hooksPath`), `~/.zshrc`, and LaunchAgents containing `com.apple.updateservice` or the non-standard `AfterInitialLaunch` key.

**☑️ Recommendation 2:** Audit developer workstations and local Git repositories for unexpected `core.hooksPath` overrides or broken local `.git/hooks` execution, and rotate credentials or keys exposed on suspicious systems.

**☑️ Recommendation 3:** Enforce macOS Gatekeeper and endpoint security controls that block unsigned/ad-hoc binaries and user-approved quarantine bypasses, and train users to avoid unverified software downloads and cracked bundles.

🔗 [Source](https://www.jamf.com/blog/lawfulrat-macos-rat/)

## Package Content

- `iocs.txt`: List of all Indicators of Compromise (IOCs) in the article. All network IOCs.

<br>

> [!NOTE]
> Use the following scripts in [threat-hunting-scripts](../../threat-hunting-scripts/) to help you hunt:
>
> - `verify-iocs-vt.py`: Verify IOCs using VirusTotal Community API.
> - `iocs-to-cs.py`: Upload IOCs to CrowdStrike Falcon IOC Management for detection and blocking.
