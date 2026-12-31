**I find and fix bugs in open-source security tools.**

3rd-year Software Development student in Gdynia, Poland. I work with Python on AI automation and security: cloud checks, digital forensics and incident response tools. [LinkedIn](https://www.linkedin.com/in/gorkemhayan/)

### Selected contributions

80+ merged pull requests in projects I don't own, [all of them here](https://github.com/search?q=author%3Agorkemhayan+is%3Apr+is%3Amerged+-user%3Agorkemhayan&type=pullrequests&s=created&o=desc).

| Project | What I fixed |
| --- | --- |
| [MVT](https://github.com/mvt-project/mvt/pull/1038) | Spyware running as `package:process` on Android was not detected |
| [Prowler](https://github.com/prowler-cloud/prowler/pull/13869) | The check for Kubernetes Secrets in environment variables could never fail |
| [Cortex-Analyzers](https://github.com/TheHive-Project/Cortex-Analyzers/pull/1590) | A quote in a case field could add keys to a Wazuh request |
| [cve-bin-tool](https://github.com/ossf/cve-bin-tool/pull/6320) | Debian versions were matched to the wrong upstream version |
| [SOPS](https://github.com/getsops/sops/pull/2406) | Multi-line YAML strings starting with a tab were replaced by null |
| [Trivy checks](https://github.com/aquasecurity/trivy-checks/pull/708) | A container's own user setting was ignored |
| [DeerFlow](https://github.com/bytedance/deer-flow/pull/9523) | Blocked tags could be hidden from an AI agent's filter with invisible characters |
| [Locust](https://github.com/locustio/locust/pull/3695) | Ctrl+C sometimes stopped a random task instead of the load test |

I also contribute to the [OWASP Cheat Sheets](https://github.com/OWASP/CheatSheetSeries/pulls?q=is%3Apr+is%3Amerged+author%3Agorkemhayan), Velociraptor, Scapy, DefectDojo and Nub.

### Projects

[**k8s-blindspots**](https://github.com/gorkemhayan/k8s-blindspots): a Kubernetes risk can be written in many ways, and scanners miss some of them. This tool writes ten risks in up to 26 forms and shows which ones your policy lets through. The [chart](https://gorkemhayan.github.io/k8s-blindspots/) compares seven popular scanners.

[**diamond-expert-copilot**](https://github.com/gorkemhayan/diamond-expert-copilot): Claude drafts a customer service reply, a validator checks it, a human sends it. I tested it with 12 attacks that it had not seen before: keyword rules caught 4, Claude Sonnet caught all 12. The method and its limits are in the [evaluation report](https://github.com/gorkemhayan/diamond-expert-copilot/blob/main/docs/EVALUATION_REPORT.md).

### Tools

Python, FastAPI, Claude API, MCP, n8n, TypeScript, Cloudflare Workers, GitHub Actions
