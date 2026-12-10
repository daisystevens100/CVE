CVE

Custom WAF signatures and exposure-checking tools for publicly disclosed vulnerabilities, with a focus on Citrix NetScaler.

When a new CVE is published, there's often a gap between disclosure and patching. This repository provides virtual-patching signatures you can drop into your Web Application Firewall to block exploitation attempts while you patch. It also includes checks to find out whether your systems are exposed. Everything here is meant to detect and block, not to exploit.

⚠️ For security enthusiasts, not commercial deployment

This is a personal project for researchers, students, home-lab users and anyone interested in WAF detection. The signatures are community-grade proof-of-concept rules. They are not a supported product, they come with no SLA, and they have not been tested against production traffic.

If you protect business or customer systems, use your vendor's official signatures and guidance. Treat anything here as a starting point for your own research and testing.

Supported platforms

Platform	Format
Citrix NetScaler (primary)	Web App Firewall custom signature XML, Responder / Rewrite policies
ModSecurity / OWASP CRS	SecRule .conf files
F5 BIG-IP ASM / Advanced WAF	Custom attack signatures
Cloud WAFs (AWS WAF, Azure WAF, Cloudflare)	JSON rule definitions / expressions
Exposure checks	Nuclei templates and scripts that safely check whether a host is affected

NetScaler signatures are the priority. Other platforms are added where it's useful, so not every CVE will cover every WAF. Each CVE folder says what's included.

Repository layout

CVE/
├── 2026/
│   └── CVE-2026-XXXXX/
│       ├── README.md                 # Summary, affected versions, references
│       ├── netscaler-signature.xml   # NetScaler WAF custom signature
│       ├── netscaler-responder.txt   # NetScaler Responder policy (CLI)
│       ├── modsecurity.conf
│       ├── f5-asm.xml
│       ├── aws-waf.json
│       └── nuclei.yaml               # Exposure check
├── tools/                            # Shared helper scripts
└── README.md

Each CVE folder has its own README with:

• A short summary of the vulnerability
• Affected products and versions
• What each signature matches, and the action it takes (log / block)
• Known false-positive conditions
• Links to the advisory and vendor patch

Getting started

Clone the repo:

git clone https://github.com/daisystevens100/CVE.git
cd CVE

Citrix NetScaler

Web App Firewall signatures: import the XML file into a signatures object, then bind it to your WAF profile.

1. In the NetScaler GUI go to Security → NetScaler Web App Firewall → Signatures.
2. Import the netscaler-signature.xml file, or merge it into your existing custom signatures object.
3. Make sure the rule is enabled, and set it to Log first.
4. Watch the logs for false positives, then switch it to Block.

Responder policies: paste the commands from netscaler-responder.txt into the NetScaler CLI, then bind the policy to the relevant virtual server.

Other WAFs

# ModSecurity: include the rule file in your config
Include /path/to/CVE/2026/CVE-2026-XXXXX/modsecurity.conf

# Exposure check with Nuclei
nuclei -t 2026/CVE-2026-XXXXX/nuclei.yaml -u https://target.example.com

For F5 and cloud WAFs, import the rule file using your platform's console or API.

Always deploy in log / monitor mode first. Test in a staging environment and tune for your traffic before blocking in production.

Responsible use

• Only scan systems you own or have explicit written permission to test.
• Exposure checks are designed to be non-destructive, but you run them at your own risk.
• No working exploits or weaponised payloads will be published here.
• If you find a new vulnerability, please report it to the vendor through coordinated disclosure first.

Contributing

Issues and pull requests are welcome, especially:

• False-positive / false-negative reports
• Bypasses of an existing signature (please report privately first)
• Ports of a signature to another WAF platform
• Corrections to affected versions or references

Please follow the folder structure above and include a short README with any new CVE folder.

Disclaimer

This repository is for educational and research purposes only. It is not intended, tested or supported for commercial or production deployment. If you choose to use any of it in a production environment, you do so entirely at your own risk.

This content is provided "as is", without warranty of any kind. Signatures may miss variants or block legitimate traffic. A WAF rule is a temporary mitigation, not a fix: always apply the vendor's patch as soon as possible.

This project is independent and is not affiliated with or endorsed by Cloud Software Group, Citrix, F5, or any other vendor.

License

This project is licensed under the GNU General Public License v2.0 (GPL-2.0).

You are free to use, study, share and modify these signatures and tools. If you distribute modified versions, you must release them under the same licence and make the source available. See the LICENSE file for the full terms.