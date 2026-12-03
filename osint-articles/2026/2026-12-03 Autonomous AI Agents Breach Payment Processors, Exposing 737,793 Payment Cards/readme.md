# Autonomous AI Agents Breach Payment Processors, Exposing 737,793 Payment Cards 

SOCRadar uncovered an exposed server showing a financially motivated attacker using open-source AI pentesting agents to breach three payment processors, stealing 737,793 unique payment cards (including 184,965 with CVVs) between November 17 and 25, 2026, for roughly \$3 per target in API costs.

Key takeaways:

**🎯 Target:** Payment processors, gateways, and affiliate platforms—affecting 737,793 cards (400,250 unexpired) issued by over 3,300 banks worldwide, with the highest concentrations in Spain, the UK, Australia, Lithuania, and France.

**💡 Insight:** Rather than relying on custom zero-day exploits, the operator chained two open-source agentic tools (Strix for reconnaissance and Cairn for exfiltration) to exploit basic security hygiene failures, such as default signing keys, weak database passwords, live credentials left in public repositories/SDK samples, and SQL injection, while stripping out AI safety guardrails via "abliterated" model endpoints.

**☑️ Recommendation 1:** Immediately scan public code repositories and merchant SDK samples to revoke exposed credentials, rotate default signing keys (e.g., Apache Superset), and enforce strong database authentication.

**☑️ Recommendation 2:** Verify strict PCI DSS compliance across payment environments by ensuring raw CVV data is never stored post-authorization, isolating encryption keys inside a KMS or HSM, and blocking shell commands spawned from database servers.

**☑️ Recommendation 3:** Implement behavioral API monitoring, strict egress filtering, and anomaly alerting on bulk card reads or high-speed automated reconnaissance to detect autonomous offensive agents before data exfiltration occurs.

🔗 [Source](https://socradar.io/blog/ai-agents-compromised-payment-processors-737793-cards/)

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
