<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Sai Srujan Murthy: AI red teaming, detection engineering and AppSec. Offline security tools with local LLMs.">
</picture>

I build security tools that attack, detect and defend, mostly offline on a CPU-only laptop with local LLMs. I use AI to write faster. I use tests, real attack runs and honest numbers to decide what is true.

### Selected work

| Project | What it does | What I measured |
|---|---|---|
| **[Manthan](https://github.com/Shiva-destroyer/Manthan)** | AI red-teaming lab: prompt injection and jailbreaks (Crescendo, TAP), RAG poisoning, and AI agent / MCP tool attacks against local models. Findings mapped to OWASP LLM Top 10 and MITRE ATLAS. | 20 of 60 attacks leaked a fake secret (range 23–46%). A guard model blocked 18 of those 20 (range 70–97%). The judge was tested on 48 labelled replies: it caught 5 of 5 real wins but raised 8 false alarms in 43 (19%), above its 15% goal. 166 tests pass in CI. |
| **[Trinetra](https://github.com/Shiva-destroyer/Trinetra)** | Plain-English threat description to Sigma rule, validated, retried on failure, deployed to a Wazuh SIEM and mapped to MITRE ATT&CK. | 20 rules deployed, 2 confirmed firing under Atomic Red Team. Rules that passed validation but never fired were deleted. |
| **[Hamsa](https://github.com/Shiva-destroyer/Hamsa)** | WhatsApp bot that checks a medicine batch against 529 CDSCO drug alerts and cites the source. HMAC-verified webhooks, row-level security in PostgreSQL. | 512 tests passing. Built by a team of three in 36 hours; finalist at DSU DevHack 3.0. |
| **[NeuralWatch](https://github.com/Shiva-destroyer/NeuralWatch)** | Threat intelligence pipeline: collects IOCs from 11 public feeds, enriches them (AbuseIPDB, VirusTotal), analyses them with a local LLM and exports STIX 2.1. | 11 live feeds; LLM analysis runs locally and returns structured output mapped to MITRE ATT&CK. |

### How I work with AI

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-dark.svg">
  <img src="assets/workflow-light.svg" width="100%" alt="Five steps: I scope the threat, AI drafts code and tests, I check the output and rerun the tests, tests and live runs measure the result, then I ship with stated limits or cut it.">
</picture>

| I hand to AI | I keep for myself |
|---|---|
| First drafts of code, tests and configs | Threat model, scope and what counts as a win |
| Attack prompt variants and test data | What data may leave the machine; test labs use fake secrets only |
| Boilerplate, refactors and docs that tests can check | Whether a result is real: rules must fire under Atomic Red Team, and the judge is tested on labelled replies |
| | Which claims go public, and with what limits |

Model inference runs locally through Ollama wherever the data is sensitive.

### Rules I hold to

- **Validation is not detection.** A rule counts when it fires on a real attack, not when it parses.
- **Every rate ships with its sample size,** and a range where the sample is small.
- **Attack only what I own.** Local models, my own test apps, fake secrets.
- **Cut what does not hold.** If a measurement says it does not work, I say so or delete it.

### Toolbox

<img src="assets/stack.svg" height="40" alt="Python, FastAPI, Docker, PostgreSQL, SQLite, Linux, Bash, Git, GitHub Actions">

- **Security:** OWASP Top 10 and LLM Top 10, MITRE ATT&CK and ATLAS, Sigma, Wazuh, Atomic Red Team, STIX 2.1, Nmap, Wireshark, CSP and HSTS, SPF, DKIM and DMARC
- **AI:** Ollama, local models (Qwen, Llama, Phi), RAG, LangGraph agents, LLM-as-judge with calibration
- **Engineering:** Python, FastAPI, PostgreSQL, SQLite, Docker, Linux, Bash, Git, GitHub Actions, pytest

### Contact

[LinkedIn](https://www.linkedin.com/in/sai-srujan-murthy-bb6801322/) · saisrujanmurthy@gmail.com
