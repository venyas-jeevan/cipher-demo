# CIPHER — interactive demo

Outside-in attack surface management: CIPHER finds what an attacker would find about a company, tests it for known weaknesses, works out how the pieces combine into ways in, and turns it all into one ranked list of fixes, each with proof and the exact change to make.

**Open the demo:** https://venyas-jeevan.github.io/cipher-demo/

This is a read-only build of the real CIPHER web app running on recorded **test data**: five public, intentionally vulnerable test sites, plus a passive assessment of github.com. There is no backend: buttons that would change data are switched off, and nothing you do here leaves your browser. Source code is not included.

## What to look at

- **Overview and Fix first.** Every finding becomes one fix, ranked Act now / This week / Plan by CISA KEV, EPSS, how many attack paths it breaks and how long it has been exposed. Each fix has ready-to-paste changes for nginx, Apache, Caddy, IIS, certbot, cloud firewalls, and SPF/DMARC records.
- **Attack paths.** How the findings chain into ways in, tagged with MITRE ATT&CK. This includes the "ready-made phishing campaign" on the vulnerable test sites.
- **Zero-day.** "Are we affected?" for any CVE. New CISA known-exploited entries are checked against every host automatically.
- **Readiness.** A ransomware-readiness grade (A–F) from the entry points ransomware crews use, plus insurance-questionnaire answers backed by evidence.
- **Assets.** Each domain shows certificates and TLS, post-quantum readiness, screenshots, exposure timelines and third-party services found in DNS. Web services also show the API surface. Look-alike domains carry their certificate history.
- **Assets → Assess a domain you don't own.** A passive assessment of github.com from public records only: subdomains, look-alikes, email security and 18 third-party services. Nothing was sent to its servers.
- **Reports → Compliance evidence.** PCI DSS 4.0, ISO 27001:2022, NIS2 and DORA controls marked as evidence, attention or gap, each stating what outside-in evidence can't show.
- **Settings.** Alerts (Slack, webhook, email, Jira), the MCP endpoint for Claude and other agents, deploy webhooks, canary tokens and public-code leak search.
