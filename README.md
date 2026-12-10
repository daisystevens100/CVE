CVE

Custom detection signatures and exposure-checking tools for publicly disclosed vulnerabilities.

This repository collects detection content I write when new CVEs are published, so defenders can quickly find out whether their systems are exposed and spot attempts to exploit them. Everything here is meant to detect, not to exploit.

What's inside

Type	Description
Network signatures	Snort / Suricata rules that flag exploitation attempts in traffic
Log & SIEM rules	Sigma rules (and platform-specific queries) for spotting suspicious activity in logs
File & memory signatures	YARA rules for known malicious artifacts, web shells and payloads
Exposure checks	Nuclei templates and small scripts that safely check whether a host runs an affected version or configuration

Not every CVE will have every type of content. Each folder says what's included.

Repository layout

CVE/
├── 2026/
│   └── CVE-2026-XXXXX/
│       ├── README.md        # Summary, affected versions, references
│       ├── suricata.rules
│       ├── sigma.yml
│       ├── yara.yar
│       └── nuclei.yaml
├── tools/                   # Shared helper scripts
└── README.md

Content is grouped by year, then by CVE ID. Each CVE folder has its own README with:

• A short summary of the vulnerability
• Affected products and versions
• What each signature or check looks for
• Known false-positive conditions
• Links to the advisory and vendor patch

Getting started

Clone the repo:

git clone https://github.com/daisystevens100/CVE.git
cd CVE

Then use the files with your existing tooling, for example:

# Run an exposure check with Nuclei
nuclei -t 2026/CVE-2026-XXXXX/nuclei.yaml -u https://target.example.com

# Scan files with a YARA rule
yara -r 2026/CVE-2026-XXXXX/yara.yar /path/to/scan

# Convert a Sigma rule for your SIEM
sigma convert -t splunk 2026/CVE-2026-XXXXX/sigma.yml

Always test rules in a staging environment before deploying them to production. Tune thresholds and filters to suit your environment.

Responsible use

• Only scan systems you own or have explicit written permission to test.
• Exposure checks are designed to be non-destructive, but you run them at your own risk.
• No working exploits or weaponised payloads will be published here.
• If you find a new vulnerability, please report it to the vendor through coordinated disclosure first.

Contributing

Issues and pull requests are welcome, especially:

• False-positive / false-negative reports
• Detection improvements or new rule formats
• Corrections to affected versions or references

Please follow the folder structure above and include a short README with any new CVE folder.

Disclaimer

This content is provided "as is", without warranty of any kind. Signatures may miss variants or flag legitimate activity. They are a supplement to patching, not a replacement for it — always apply vendor fixes where available.

License

Released under the MIT License unless stated otherwise in a specific folder.