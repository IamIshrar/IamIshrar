## Hi, I'm Syed Ishrar Ali 👋

SOC Lead and Microsoft Sentinel engineer focused on **detection engineering** and **threat hunting**.
Background in malware reverse engineering and detection signatures on Microsoft's Defender threat research team.

- 🛡️ Build and tune Sentinel analytics rules and hunting queries (KQL)
- 🔎 Write detections in KQL and Sigma, and adversary emulation tests in Atomic Red Team
- 🤖 Currently focused on AI-driven threats: attacks on AI agents, attackers using AI agents, and LLM-powered malware
- 🧬 Malware analysis and reverse engineering

---

### 🔓 Open-source security contributions

| Contribution | Project | Status |
|---|---|---|
| [ClickFix / FileFix execution via Run dialog](https://github.com/Azure/Azure-Sentinel/pull/15697) (hunting query, T1204.004) | Microsoft Azure-Sentinel | ✅ Merged |
| [AI coding agent startup hook executing a script or download](https://github.com/Azure/Azure-Sentinel/pull/15755) (Claude Code, Gemini CLI) | Microsoft Azure-Sentinel | 🔄 In review |
| [Persistence via Claude Code SessionStart hook](https://github.com/redcanaryco/atomic-red-team/pull/3511) (atomic test, T1546) | Red Canary Atomic Red Team | 🔄 In review |
| [Agentic offensive framework tool burst](https://github.com/Azure/Azure-Sentinel/pull/15756) (ARTEX, HexStrike, PentAGI, Cairn) | Microsoft Azure-Sentinel | 🔄 In review |
| [Process executes or compiles code after an LLM API call](https://github.com/Azure/Azure-Sentinel/pull/15759) (PROMPTSTEAL, PROMPTFLUX, HONESTCUE) | Microsoft Azure-Sentinel | 🔄 In review |
| [Copilot cross-prompt injection (XPIA) from a shared file](https://github.com/Azure/Azure-Sentinel/pull/15827) (blast radius, T1080) | Microsoft Azure-Sentinel | 🔄 In review |
| [Copilot access to sensitivity-labelled files above user baseline](https://github.com/Azure/Azure-Sentinel/pull/15828) (T1213.002) | Microsoft Azure-Sentinel | 🔄 In review |
| [Copilot used to access data shortly after a risky sign-in](https://github.com/Azure/Azure-Sentinel/pull/15829) (T1078.004) | Microsoft Azure-Sentinel | 🔄 In review |
| ClickFix / FileFix process-creation rule (Sigma) | detections.ai community | ✅ Published |

The AI coding agent hook detection and the Atomic Red Team test cover the same technique from both sides: one detects it, the other lets defenders safely reproduce it to validate their coverage.

---

### 🛠️ Projects

- **[sentinel-detections-as-code](https://github.com/IamIshrar/sentinel-detections-as-code)**: Microsoft Sentinel detections managed like software. YAML rules in Git, CI checks in GitHub Actions, positive and negative KQL tests in Azure Data Explorer, peer-reviewed pull requests, ARM build and an ATT&CK coverage report.
- **[Vigil EDR](https://github.com/IamIshrar/vigil-edr)**: a lightweight Windows EDR in Python. Process, network, file, persistence and event-log telemetry, 40 MITRE ATT&CK-mapped detections, guarded response actions, and a Flask dashboard.

---

### 🧰 Tools and skills

`Microsoft Sentinel` `KQL` `Microsoft Defender XDR` `Sigma` `Atomic Red Team` `MITRE ATT&CK` `QRadar` `Azure Data Explorer` `Python` `PowerShell` `Malware Reverse Engineering`

---

📫 Connect with me on [LinkedIn](https://www.linkedin.com/in/syedishrarali)
