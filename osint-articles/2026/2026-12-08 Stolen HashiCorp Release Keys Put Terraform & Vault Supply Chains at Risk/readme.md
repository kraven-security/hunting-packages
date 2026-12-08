# Stolen HashiCorp Release Keys Put Terraform & Vault Supply Chains at Risk

Two compromised HashiCorp bot accounts pushed malicious GitHub Actions workflows and Go tests to 12 repositories on December 5, exfiltrating critical CI/CD secrets, including release signing keys, registry sync tokens, and a Vercel API token. While no malicious code has hit production releases yet, attackers now hold the credentials needed to build, sign, and publish tainted updates.

Key takeaways:

**🎯 Target:** HashiCorp’s internal CI/CD pipelines across 12 repositories, including Vault, Packer, `dev-portal`, and major Terraform providers (AWS, Azure, Google, and HCP), putting downstream enterprise cloud infrastructure teams at risk.

**💡 Insight:** Beyond exfiltrating secrets via external tunnels and webhooks, the attackers bypassed GitHub’s automatic log masking by base64- and hex-encoding stolen cloud credentials directly into public job logs, and stole a Vercel token capable of modifying official install commands on `developer.hashicorp.com`.

**☑️ Recommendation 1:** Immediately freeze automatic upgrades (Dependabot, Renovate, `terraform init -upgrade`), pin exact versions in `.terraform.lock.hcl`, and only use HashiCorp packages published prior to December 5 until key rotation is confirmed.

**☑️ Recommendation 2:** Cross-check any installation commands or download links from `developer.hashicorp.com` against secondary verified sources, and verify that future releases carry official tags, changelogs, and announcements rather than relying solely on cryptographic signatures.

**☑️ Recommendation 3:** Audit your own CI/CD pipelines to prevent secret leakage via encoded log output, restrict OIDC token trust policies, and enforce dependency cooldowns or package-vetting controls on developer machines and build runners.

🔗 [Source](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)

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
