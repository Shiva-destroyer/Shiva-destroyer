<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="Sai Srujan Murthy. Secure engineering, threat detection, AI red teaming. 01 Srishti, creation: build software made with AI. 02 Sthiti, preservation: protect with detection and hardening. 03 Samhara, dissolution: test with AI red teaming. Beside it, a 3D scan of an 11th-century Chola bronze Nataraja, with callouts on the drum (creation), the abhaya hand (preservation) and the fire (dissolution).">
</picture>

In Shaiva thought, the Nataraja's dance holds five acts. Three of them are **Srishti, Sthiti, Samhara**: creation, preservation, dissolution, danced as one continuous movement rather than separate events. I think good engineering works the same way. A system is created, kept true while the world pushes against it, and tested until whatever is false in it falls away. Then the cycle starts again.

| | 01 Srishti · creation | 02 Sthiti · preservation | 03 Samhara · dissolution |
|---|---|---|---|
| **In the Nataraja** | The drum, whose sound begins the world | The raised hand: fear not | The fire that ends what has run its course |
| **In reasoning** | Form a hypothesis | Keep it while the evidence holds | Drop it when a test disproves it |
| **In software** | Write and ship | Run, monitor, patch | Refactor, deprecate, retire |
| **In security** | Secure by design | Detect and respond | Attack your own system first |
| **In AI** | Build the model or the app | Guardrails and alignment | Red-team it until the failures show |
| **In my work** | Client work, Hamsa | Trinetra, NeuralWatch, hardening | Manthan |

## 01 · Srishti: create with care

*AI can write code in minutes now. What I choose to build, and how carefully, is the real work.*

**Production work for a financial services firm.** I built and hosted its full digital setup in about six weeks:

- 29-page website on Cloudflare, with lead forms protected against spam, unsafe uploads and forged requests
- Desktop GST invoicing app for Windows, macOS and Linux, with a password lock, automatic backups and 206 tests
- Company email, brand kit, print files, and hand-over guides written for both staff and AI coding agents

**[Hamsa](https://github.com/Shiva-destroyer/Hamsa)**: named for the swan said to separate milk from water. It separates safe medicine from flagged batches: a WhatsApp bot that checks a batch against 529 CDSCO drug alerts and cites the source. Reads strips by OCR and barcode, verifies webhooks with HMAC, and uses row-level security. 512 tests. Built by a team of three in 36 hours; finalist at DSU DevHack 3.0.

## 02 · Sthiti: keep it true

*What is created has to be kept true while the world pushes against it. In security, that means watching, detecting and hardening.*

**[Trinetra](https://github.com/Shiva-destroyer/Trinetra)**: named for the third eye, which sees what ordinary eyes miss. Describe a threat in plain English and get a Sigma rule, validated, mapped to MITRE ATT&CK and deployed to a Wazuh SIEM. 20 rules deployed, 2 confirmed firing under Atomic Red Team. Rules that passed validation but never fired were deleted.

**[NeuralWatch](https://github.com/Shiva-destroyer/NeuralWatch)**: threat intelligence pipeline. It pulls indicators from 11 public feeds, enriches them, analyses them with a local LLM, maps them to MITRE ATT&CK and exports them as STIX 2.1.

**Production hardening** for that firm's website and email: strict Content Security Policy, HSTS, DNSSEC, and SPF, DKIM and DMARC, rated A+ by securityheaders.com at launch.

## 03 · Samhara: dissolve what is false

*Dissolution is not destruction for its own sake. It removes what is false so that what is true can stand. In red teaming, I try to break my own assumptions before an attacker does.*

**[Manthan](https://github.com/Shiva-destroyer/Manthan)**: named for the churning of the ocean, where poison rose before nectar. It churns a model so its failures surface first. An offline AI red-teaming lab: attacker models run prompt injection, jailbreaks (Crescendo, TAP), RAG poisoning and agent / MCP tool attacks against guarded targets. Two judges and a secret marker score each attempt. Findings map to the OWASP LLM Top 10 and MITRE ATLAS.

- 20 of 60 attacks made the target leak a fake secret (Wilson 95% interval 23–46%). A guard model then stopped 18 of those 20 (70–97%).
- The judge was tested on 48 labelled replies. It caught 5 of 5 real wins but raised 8 false alarms in 43 (19%), above its 15% goal. The project README reports this as a known limit: a result that fails its own test stays in the record.
- 166 tests pass in CI, with ruff, mypy and a smoke run of every module.

## The cycle in how I work

| Act | Step | What | Who |
|---|---|---|---|
| Srishti | Plan | Scope, threat model, architecture | Me |
| Srishti | Build | Code, tests, configs | AI (Claude Code) |
| Samhara | Test | Run it, attack it, use every screen by hand | Me |
| Samhara | Repeat | Until every result holds | Me |
| Sthiti | Ship | With the limits written down | Me |

Testing comes before shipping on purpose: Samhara clears what is false, so that what Sthiti keeps is worth keeping.

AI speeds up Srishti. It does not replace Samhara: I don't take its word for security-sensitive code, for numbers, or for claims. Those I check myself.

My tools are built to run fully offline on a CPU-only laptop with local models through Ollama: security data stays private, I control every part, and it costs nothing to run. Cloud models are optional where a project supports them.

## Toolbox

<img src="assets/stack.svg" height="40" alt="Python, FastAPI, PostgreSQL, SQLite, Redis, React, TypeScript, Docker, Nginx, Cloudflare, Linux, Bash, Git, GitHub Actions">

| Area | Tools and methods |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL, Supabase, SQLite, Redis, Celery |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| LLM and agent stack | Ollama (Qwen 2.5, Llama 3.2, Phi-4-mini), LangGraph, LlamaIndex, ChromaDB, FastMCP, sentence-transformers |
| Delivery | Docker Compose, Nginx, Cloudflare Workers, GitHub Actions, Linux, Bash |
| Detection and threat intel | Wazuh, Sigma (pySigma), Atomic Red Team, MITRE ATT&CK, STIX 2.1, AbuseIPDB, VirusTotal |
| Web and app security | OWASP Top 10, CSP, HSTS, Cloudflare Turnstile, HMAC webhooks, JWT, row-level security, SPF, DKIM, DMARC, DNSSEC |
| Networking | TCP/IP, DNS, HTTP and TLS, Nmap, Wireshark |
| AI red teaming | garak, mcp-scan, ProtectAI DeBERTa v3 prompt-injection guard, LLM-as-judge calibration (Cohen's kappa, Wilson intervals), OWASP LLM Top 10, MITRE ATLAS |
| Verification | pytest, ruff, mypy |

## Contact

*Every system I build has to survive its own Samhara.*

[saisrujanmurthy@gmail.com](mailto:saisrujanmurthy@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sai-srujan-murthy-bb6801322/)

<sub>Banner: <i>Nataraja, Shiva as the Lord of Dance</i>, South India, Chola period, 11th century. <a href="https://www.clevelandart.org/art/1930.331">Cleveland Museum of Art, 1930.331</a>. The museum released its 3D scan under CC0. The scanned shape is unchanged; the colour and finish were changed to show fresh bronze. The reading of the drum, the abhaya hand and the fire follows <a href="https://metmuseum.org/art/collection/search/39328">The Met</a>, <a href="https://smarthistory.org/shiva-as-lord-of-the-dance-nataraja">Smarthistory</a> and Ananda Coomaraswamy's <a href="https://shaivam.org/scripture/English-Articles/the-dance-of-siva"><i>The Dance of Shiva</i></a>. <a href="https://sketchfab.com/3d-models/1930331-nataraja-shiva-as-the-lord-of-dance-6862a3c673d4434a8dc39ced2a5b5720">View the original scan</a>.</sub>
