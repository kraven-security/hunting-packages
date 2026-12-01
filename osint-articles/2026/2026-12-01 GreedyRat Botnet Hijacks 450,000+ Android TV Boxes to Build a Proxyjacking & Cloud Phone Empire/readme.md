# "GreedyRat" Botnet Hijacks 450,000+ Android TV Boxes to Build a Proxyjacking & Cloud Phone Empire

QiAnXin XLab uncovered GreedyRat, a Go-based botnet compromising off-brand Android TV boxes and projectors via firmware updates and pre-installed malware. By turning consumer hardware into residential proxy nodes and virtualized "cloud phones," operators generate \~\$70,000 monthly using commercial bandwidth-sharing ecosystems.

Key takeaways:

**🎯 Target:** Consumers and residential networks globally using uncertified or low-cost Android TV boxes (such as T95MAX, T95N, MXQ PRO, A95X F3, HK1 RBOX) and smart projectors (HY320), with over 450,000 active nodes observed across Brazil, South Africa, the US, and beyond.

**💡 Insight:** Rather than relying solely on traditional DDoS attacks, GreedyRat installs 6 to 8 legitimate bandwidth-sharing SDKs (including Pawns.app, Honeygain, and Repocket) per device, and uses QEMU/Docker virtualization to run isolated "cloud phone" instances on victims' hardware for account farming, click fraud, and financial scams.

**☑️ Recommendation 1:** Audit your home network for budget Android TV boxes or projectors experiencing unexplained sluggishness, check device MAC addresses against known affected ranges (`c4:2a:fe`, `cc:f3:05`, `00:1a:79`, `68:1d:ef`), and disconnect or replace compromised hardware immediately.

**☑️ Recommendation 2:** Block known GreedyRat command-and-control domains (`aibigdatausa[.]com`, `iot.pansy[.]pw`, `emqx.supbox[.]net`) and monitor outbound traffic for unauthorized SOCKS5/HTTP proxies, MQTT traffic (ports 1883/1884), or unexpected connections to commercial proxy-sharing platforms.

**☑️ Recommendation 3:** Avoid uncertified Android devices lacking Google Play Protect certification, enforce strict IoT network segmentation (VLANs) with egress filtering on home and corporate Wi-Fi, and demand cryptographic firmware signing verification across hardware supply chains.

🔗 [Source](https://blog.xlab.qianxin.com/greedyrat-large-scale-malicious-resource-monetization-through-the-abuse-of-legitimate-commercial-ecosystems/)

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
