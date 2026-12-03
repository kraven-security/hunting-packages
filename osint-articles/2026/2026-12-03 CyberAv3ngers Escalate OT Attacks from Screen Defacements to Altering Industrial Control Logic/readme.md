# CyberAv3ngers Escalate OT Attacks from Screen Defacements to Altering Industrial Control Logic

Unit 42 uncovered a major operational shift by CyberAv3ngers (`TGR-STA-1128` / `Storm-0784`), moving from display defacements to multi-vendor intrusions into critical infrastructure. Over 18 months, the group used 65+ leased VPS hosts to target internet-exposed ICS networks and alter safety logic.

Key takeaways:

**🎯 Target:** Internet-exposed Programmable Logic Controllers (PLCs) and operational technology (OT) networks across U.S. water and wastewater systems, U.K. energy providers, state and local governments, healthcare, and higher education.

**💡 Insight:** Rather than relying on custom malware or product zero-days, CyberAv3ngers assembled legitimate engineering workstation software suites and standard industrial protocols on cloned cloud servers, allowing attackers to blend in with authorized engineers while rewriting safety logic, dulling alarms, and spoofing operator screens.

**☑️ Recommendation 1:** Immediately remove all PLCs, HMIs, SCADA servers, and engineering workstations from direct public internet exposure, auditing external attack surfaces for open industrial ports like TCP 44818\.

**☑️ Recommendation 2:** Enforce strict OT network segmentation and require phishing-resistant multi-factor authentication (MFA) over controlled jump hosts or VPNs for all remote engineering access.

**☑️ Recommendation 3:** Deploy industrial protocol-aware network monitoring to detect unauthorized CIP/OPC-UA discovery queries, rogue project file uploads, or logic modifications occurring outside scheduled maintenance windows. 

🔗 [Source](https://unit42.paloaltonetworks.com/cyberav3ngers-ics-attacks/)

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
