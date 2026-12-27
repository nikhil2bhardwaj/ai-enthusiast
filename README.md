# Merged AI Engineering + AI Security Roadmap v3 ("HiL for AI")

**Pace:** 3 hrs/day × 5 days (Mon–Fri) = **15 hrs/week** | **Total Duration:** **18 Weeks (~270 hours)**  
**Hardware Baseline:** Windows Workstation + NVIDIA RTX 3050 (4GB VRAM) + free cloud GPU (Kaggle/Colab) only if optional post-training labs are run  
**Core Strategy:** Keep Playbook 01's **70% shipped code / 30% targeted study** spine, pair it with the highest-signal primary papers from the 24-item X roadmap, cherry-pick **5 graded labs** from [`rohitg00/ai-engineering-from-scratch`](https://github.com/rohitg00/ai-engineering-from-scratch), and interleave **AI Red Teaming 101** + **surgical Cybersecurity modules** right before you code each matching defense.

---

## Daily 3-Hour Operating Rhythm (Mon–Fri)
* **Mon–Wed (Study + Guided Labs):** 90 mins reading primary docs/papers/security notes + 90 mins running stripped-down code, `rohitg00` graded labs, or PyRIT/security drills.
* **Thu–Fri (Pure Build & Portfolio Time):** 3 hours/day writing typed Python, automated tests, security regression suites, benchmarks, and README/postmortem writeups for your public repos.
* **Hard Guardrail:** All private data (Zone 3 air-gap) stays strictly on local Ollama. Every public GitHub repo ships with a sanitized public-domain corpus so hiring managers can run `git clone && pytest`.

---

## Workstation Baseline (Setup on Day 1)
* **Env & Quality:** [`uv`](https://docs.astral.sh/uv/), [`ruff`](https://docs.astral.sh/ruff/), [`pytest`](https://docs.pytest.org/), `mypy` (optional fast companion: `ty`)
* **Local Models (RTX 3050 4GB VRAM):** `qwen2.5:3b`, `qwen2.5-coder:3b`, `nomic-embed-text` (~274MB), `phi4-mini` (benchmark comparison), `faster-whisper` (`small.en int8`)
* **Observability & Security Tools:** Lightweight SQLite/JSONL OpenTelemetry trace logger + optional self-hosted [Langfuse](https://github.com/langfuse/langfuse) (Docker), [PyRIT](https://github.com/Azure/PyRIT), and [Trivy](https://github.com/aquasecurity/trivy)
* **Reference Lab Repo (Clone Locally, Skip Phases 00–09):** `git clone https://github.com/rohitg00/ai-engineering-from-scratch.git`

---

## Phase 1: Python Backbone, Transformer Intuition, Direct Injection & Evals (Weeks 1–4 | 60 hrs)
**Interleaved Loop 1 (AI → Cybersec → AI):** Learn Transformers & Pydantic contracts → Study Direct Prompt Injection, HTTP/TLS, & Auth/RBAC → Build `prompt-hil-bench` with adversarial direct-injection tests.  
**Phase Deliverable:** **Project 1 — `prompt-hil-bench`** (CLI deterministic agent, structured-output, and direct-injection eval harness benchmarking local Ollama vs. cloud APIs with automated Markdown reports).

| Week | Day / Block | Topic & Type | What It Actually Does | Primary Resources & Links |
| :--- | :--- | :--- | :--- | :--- |
| **W1** | Mon–Tue | **Production Python & Tooling** *(AI Code)* | Replaces untyped scripts with deterministic lockfiles (`uv`), strict linting (`ruff`), static typing (`mypy`), async I/O (`asyncio`), and automated regression suites (`pytest`). | [uv Docs](https://docs.astral.sh/uv/) · [ruff Docs](https://docs.astral.sh/ruff/) · [pytest Docs](https://docs.pytest.org/) |
| **W1** | Wed | **3Blue1Brown Transformers Series** *(AI Study)* | Builds geometric intuition for embeddings, Q/K/V self-attention, residual streams, and MLP memory lookups without drowning in algebra. | [3Blue1Brown Neural Networks](https://www.3blue1brown.com/topics/neural-networks) |
| **W1** | Thu–Fri | **Local Data Backbone** *(AI Code)* | Sets up zero-server analytical and full-text storage: SQLite (`FTS5` BM25) for instant local search and DuckDB/Polars for fast trace/metric analytics. | [SQLite FTS5](https://www.sqlite.org/fts5.html) · [DuckDB Docs](https://duckdb.org/docs/) |
| **W2** | Mon–Tue | **The Illustrated Transformer + Attention Paper + Bitter Lesson** *(AI Study)* | Explains why quadratic $O(N^2)$ attention drives latency and context rot, why general compute-scalable methods win long-term, and how Chinchilla scaling laws work. | [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) · [Attention (arXiv:1706.03762)](https://arxiv.org/abs/1706.03762) · [Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) · [Chinchilla (arXiv:2203.15556)](https://arxiv.org/abs/2203.15556) |
| **W2** | Wed | **Loop 1 Hop: Direct Injection, HTTP/TLS & Auth/RBAC** *(Cybersec Study)* | Connects tokenization & post-training refusal brittleness to Direct Prompt Injection (`AI Red Teaming 101` Ch. 0 & Ch. 1 §1–2), plus HTTP/TLS 1.3 and OAuth/OIDC/RBAC (`Cybersec Notes` Mod 1 N3 & Mod 4 N4). | [AI Red Teaming Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) · [Lakera Gandalf](https://gandalf.lakera.ai/) · [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) · [OAuth 2.0](https://oauth.net/2/) |
| **W2** | Thu–Fri | **Pydantic v2 + `[rohitg00]` `json-schema-output-guard`** *(AI Code / Graded Lab)* | Treats prompts/outputs as strict typed contracts (discriminated unions, retry-on-validation-error, TTFT, token-cost accounting) and drills schema guarding via staged auto-graded tests. | [Pydantic v2 Docs](https://docs.pydantic.dev/latest/) · [Ollama API](https://github.com/ollama/ollama/blob/main/docs/api.md) · [rohitg00 Repo](https://github.com/rohitg00/ai-engineering-from-scratch) |
| **W3** | Mon–Tue | **Hamel Husain: Your AI Product Needs Evals + FAQ** *(AI Study)* | Teaches the real-world error analysis loop: collect traces → **open coding** (label errors) → **axial coding** (group failure taxonomy) → deterministic assertions or calibrated LLM judges. | [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/index.html) · [AI Evals FAQ](https://hamel.dev/blog/posts/evals-faq/) |
| **W3** | Wed | **`[rohitg00]` `prompt-regression-tester` Lab** *(Graded Lab)* | Gives test-driven reps catching silent prompt regressions across golden test cases before writing your own harness. | [rohitg00 Repo](https://github.com/rohitg00/ai-engineering-from-scratch) |
| **W3** | Thu–Fri | **Build `prompt-hil-bench` Core + Direct-Injection Suite** *(AI+Sec Code)* | Builds the CLI runner, golden YAML dataset loader, deterministic schema/epistemic-leak assertions, and a direct-injection/persona-override suite proving zero secrets leak from system prompts. | Local Repo (`prompt-hil-bench`) |
| **W4** | Mon–Wed | **LLM-as-a-Judge Calibration** *(AI Code)* | Adds position-swap bias mitigation and human-vs-judge agreement scoring on 30+ real failure traces from `prompt-hil-bench`. | [Pydantic Evals Docs](https://ai.pydantic.dev/evals/) |
| **W4** | Thu–Fri | **CI Regression & Public Release** *(Code + Write)* | Wires `pytest` eval + security suite into GitHub Actions, outputs Markdown pass/fail matrices, and publishes **Postmortem #1** on LinkedIn/GitHub. | GitHub Actions |

---

## Phase 2: Local-First Hybrid RAG, Context Engineering & Indirect Injection (Weeks 5–8 | 60 hrs)
**Interleaved Loop 2 (AI → Cybersec → AI):** Build Hybrid RAG & Context Engineering → Study Indirect Prompt Injection, Spotlighting, & OWASP Broken Access Control/SQLi → Harden your RAG vault against poisoned docs & cross-tenant leaks.  
**Phase Deliverable:** **Project 2 — Local Hybrid Vault Search** (Offline SQLite FTS5 + dense embeddings + RRF engine returning cited answers in `<1.5s` on RTX 3050, hardened with permission filtering and poisoned-doc tests).

| Week | Day / Block | Topic & Type | What It Actually Does | Primary Resources & Links |
| :--- | :--- | :--- | :--- | :--- |
| **W5** | Mon–Tue | **Embeddings, Chunking & Contextual Retrieval** *(AI Study)* | Explains why naive chunking breaks cross-references, how bi-encoders differ from cross-encoder rerankers, and how prepending document context slashes retrieval failures. | [Anthropic Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) · [SBERT Docs](https://www.sbert.net/) |
| **W5** | Wed–Fri | **SQLite FTS5 + `nomic-embed-text` Indexer** *(AI Code)* | Indexes Markdown/PDF documents completely offline on 4GB VRAM with exact document/section citation metadata and incremental file hashing. | Local Repo |
| **W6** | Mon–Tue | **Effective Context Engineering for AI Agents** *(AI Study)* | Teaches attention-budget management: combating context rot via compaction, structured note-taking (`NOTES.md`), just-in-time retrieval, and sub-agent isolation. | [Anthropic Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) |
| **W6** | Wed | **Loop 2 Hop: Indirect Injection, Spotlighting & OWASP A01/A05** *(Cybersec Study)* | Covers Indirect Prompt Injection & Spotlighting (`AI Red Teaming 101` Ch. 1 §3 & Ch. 3: delimiting, data marking, encoding) plus OWASP Top 10:2025 Broken Access Control/IDOR & SQLi (`Cybersec Notes` Mod 9 N1–2, N4). | [OWASP Top 10:2025](https://owasp.org/Top10/2025/) · [PortSwigger SQLi](https://portswigger.net/web-security/learning-paths/sql-injection) · [PortSwigger Access Control](https://portswigger.net/web-security/access-control) |
| **W6** | Thu–Fri | **Hybrid Search + RRF + Pre-Retrieval Access Control** *(AI+Sec Code)* | Combines lexical BM25/FTS5 with dense vector similarity via RRF, enforcing metadata/permission filters *before* retrieval to prevent RAG Broken Access Control. | Local Repo |
| **W7** | Mon–Wed | **Hierarchical Memory + Spotlighting Benchmark** *(AI+Sec Code)* | Separates episodic, semantic, and flat-token working state (~700 tokens/turn) and benchmarks Delimiting vs. Data Marking vs. Base64 Spotlighting on local 3B Ollama models vs. cloud APIs. | Local Repo |
| **W7** | Thu–Fri | **`[rohitg00]` `retrieval-evaluation-lab` + Poisoned-Doc Harness** *(Graded Lab + Code)* | Adds per-query NDCG/recall@k regression checks (catching single-query regressions) plus poisoned-document fixtures to your 50-question public-domain benchmark (*Sherlock Holmes* / tech docs). | [rohitg00 Repo](https://github.com/rohitg00/ai-engineering-from-scratch) |
| **W8** | Mon–Fri | **Latency Profiling, Docs & Release** *(Code + Write)* | Profiles VRAM footprint on RTX 3050, validates `<1.5s` offline search, packages clean CLI, and publishes **Postmortem #2** (Naive RAG vs. Hardened Hybrid RRF). | GitHub Release |

---

## Phase 3: Stateful Agents, Multi-Turn Red Teaming & Post-Training (Weeks 9–12 | 60 hrs)
**Interleaved Loop 3A (AI → Cybersec → AI):** Build deterministic stateful agents → Study Multi-Turn Attacks (Skeleton Key, Crescendo) & PyRIT automation → Stress-test your agent with automated multi-turn red teaming.  
**Phase Deliverable:** **Project 3 — Stateful Continuity & Dialect Linter Agent** (Deterministic Node 1 → LLM Node 2 → Pydantic validator Node 3 → HITL diff approval Node 4, stress-tested against multi-turn jailbreaks).

| Week | Day / Block | Topic & Type | What It Actually Does | Primary Resources & Links |
| :--- | :--- | :--- | :--- | :--- |
| **W9** | Mon–Tue | **Building Effective Agents + ReAct + Lilian Weng** *(AI Study)* | Distinguishes predictable **workflows** (chaining, routing, parallelization, evaluator-optimizer) from autonomous **agent loops**, and teaches Reason+Act tool interleaving. | [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) · [ReAct (arXiv:2210.03629)](https://arxiv.org/abs/2210.03629) · [Lilian Weng](https://lilianweng.github.io/posts/2023-06-23-agent/) |
| **W9** | Wed–Fri | **Pydantic AI V2 Typed Agent Runtime** *(AI Code)* | Implements type-safe dependencies, structured tool outputs, automatic retry-on-validation-error, and 0.0s deterministic Node 1 pre-filters before any LLM call. | [Pydantic AI Docs](https://ai.pydantic.dev/) |
| **W10** | Mon–Tue | **LangGraph Durable Checkpointing** *(AI Study + Code)* | Adds cyclic state graphs and **human-in-the-loop (HITL) interrupts** so an agent pauses cleanly for human diff approval and resumes without losing state. | [LangGraph Tutorials](https://langchain-ai.github.io/langgraph/tutorials/) |
| **W10** | Wed–Fri | **Build Multi-Node Linter Agent** *(AI Code)* | Connects Node 1 (deterministic rules) → Node 2 (LLM audit) → Node 3 (Pydantic schema check) → Node 4 (HITL diff approval) with full state persistence. | Local Repo |
| **W11** | Mon–Tue | **LoRA, InstructGPT (RLHF), DPO & DeepSeek-R1** *(AI Study)* | Builds senior mental models for post-training without spending weeks on CUDA: low-rank adapter math (LoRA), preference alignment (RLHF vs. DPO), and verifiable-reward RL (GRPO). | [LoRA (arXiv:2106.09685)](https://arxiv.org/abs/2106.09685) · [DPO (arXiv:2305.18290)](https://arxiv.org/abs/2305.18290) · [DeepSeek-R1 (arXiv:2501.12948)](https://arxiv.org/abs/2501.12948) |
| **W11** | Wed | **Loop 3A Hop: Skeleton Key, Crescendo & PyRIT** *(Cybersec Study + Lab)* | Studies single-turn encoding evasions, multi-turn Skeleton Key & Crescendo escalation, and PyRIT's `Orchestrator → Converter → Target → Scorer` architecture (`AI Red Teaming 101` Ch. 2 & Ch. 4). | [Microsoft PyRIT](https://github.com/Azure/PyRIT) · [AI Red Teaming Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) |
| **W11** | Thu–Fri | **Workflow vs. Loop Ablation + Multi-Turn Attack Test** *(AI+Sec Code)* | Benchmarks your deterministic state-machine pipeline against an unconstrained ReAct loop on accuracy, token cost, latency, and multi-turn Crescendo attack resistance. | Local Repo |
| **W12** | Mon–Fri | **Hardening, Public Corpus & Release** *(Code + Write)* | Ships runnable public demo corpus, architecture diagram, and **Postmortem #3** ("Why Deterministic State Machines Beat Autonomous Loops Under Attack"). | GitHub Release |

---

## Phase 4: Observability, Inference Economics & SOC-Style Detection (Weeks 13–15 | 45 hrs)
**Interleaved Loop 3B (AI → Cybersec → AI):** Master KV-cache math & OTel tracing → Study MITRE ATT&CK & SOC `filter → aggregate → threshold` anomaly detection → Build a cost-router with automated abuse/injection telemetry.  
**Phase Deliverable:** **Project 4 — OTel Agent Telemetry, Cost-Router & Prompt-Injection Suite** (Reusable Python wrapper routing local Ollama vs. frontier APIs, full trace trees, KV-cache estimator, and SOC-style anomaly alerts).

| Week | Day / Block | Topic & Type | What It Actually Does | Primary Resources & Links |
| :--- | :--- | :--- | :--- | :--- |
| **W13** | Mon–Tue | **PagedAttention + `[rohitg00]` `FIG_GPU` & Phase 10 (L11–12, 15)** *(AI Study + Sim)* | Uses interactive simulation to master prefill/decode phases, KV-cache memory explosion, quantization (Q4/INT4/FP8), speculative decoding, and constrained JSON outputs. | [vLLM Paper (arXiv:2309.06180)](https://arxiv.org/abs/2309.06180) · [vLLM Structured Outputs](https://docs.vllm.ai/en/latest/features/structured_outputs.html) · [rohitg00 Repo](https://github.com/rohitg00/ai-engineering-from-scratch) |
| **W13** | Wed–Fri | **OTel GenAI + `[rohitg00]` `agent-trace-debugger` Spec** *(AI Code)* | Instruments every LLM/tool step with trace trees (**TTFT**, **TPOT**, cache hit rate, dollar cost) and implements overlapping parent/child span math so tokens are never double-counted. | [OTel GenAI SemConv](https://opentelemetry.io/docs/specs/semconv/gen-ai/) · [Langfuse Repo](https://github.com/langfuse/langfuse) |
| **W14** | Mon–Tue | **Eugene Yan: Patterns for Building LLM Systems** *(AI Study)* | Covers production patterns: semantic caching, defensive UX, graceful degradation, guardrails, and user-feedback data flywheels. | [LLM Patterns](https://eugeneyan.com/writing/llm-patterns) |
| **W14** | Wed | **Loop 3B Hop: MITRE ATT&CK & SOC Anomaly Detection** *(Cybersec Study)* | Maps agent abuse to MITRE ATT&CK tactics (`Cybersec Notes` Mod 4 N2) and learns the SOC `filter → aggregate → threshold` detection pattern & IDS vs. IPS tradeoffs (`Cybersec Notes` Mod 6 N2–3). | [MITRE ATT&CK Enterprise](https://attack.mitre.org/matrices/enterprise/) · [Snort 3 Rules Guide](https://docs.snort.org/start/rules) |
| **W14** | Thu–Fri | **Build Automatic Cost-Router + Anomaly Alerts** *(AI+Sec Code)* | Routes simple nodes to free local Ollama (`qwen2.5:3b`), escalates hard nodes to frontier APIs, adds a KV-cache VRAM calculator, and alerts on token-exhaustion DoS or tool-loop spikes. | Local Repo |
| **W15** | Mon–Tue | **OWASP LLM Top 10 + `[rohitg00]` Phase 14 L27 (PVE Defense)** *(AI+Sec Study)* | Masters **indirect prompt injection** defenses via the **Prompt-Validator-Executor (PVE)** pattern, content-source tagging (`user_message`, `tool_output`, `retrieved`), and memory-write guardrails. | [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/) · [Simon Willison Series](https://simonwillison.net/series/prompt-injection/) · [rohitg00 Repo](https://github.com/rohitg00/ai-engineering-from-scratch) |
| **W15** | Wed–Fri | **Adversarial Red-Team Suite & Release** *(AI+Sec Code + Write)* | Adds 20+ indirect prompt-injection & multi-turn test cases into `prompt-hil-bench`, verifies hard guardrails block unauthorized actions, and publishes **Postmortem #4**. | Local Repo |

---

## Phase 5: FastMCP Servers, Tool Firewalls & Real-World Exploit Defense (Weeks 16–18 | 45 hrs)
**Interleaved Loop 4 (AI → Cybersec → AI):** Learn MCP & SWE-agent ACI design → Study Linux hardening, SSRF/Command Injection, OWASP API BOLA, & Docker/Trivy scanning → Ship a locked-down FastMCP server that blocks confused-deputy exploits.  
**Phase Deliverable:** **Project 5 — Creative Studio FastMCP Server** (Open-source MCP server exposing typed, path-sandboxed, allowlisted local tools to Claude Code / Cursor / local agents, scanned with Trivy and verified via CI).

| Week | Day / Block | Topic & Type | What It Actually Does | Primary Resources & Links |
| :--- | :--- | :--- | :--- | :--- |
| **W16** | Mon–Tue | **Model Context Protocol (MCP) Spec + SWE-agent (ACI)** *(AI Study)* | Standardizes agent-to-tool connections via JSON-RPC 2.0 (`Tools`, `Resources`, `Prompts`) and proves that clean **Agent-Computer Interface (ACI)** ergonomics dramatically lift solve rates. | [MCP Specification](https://modelcontextprotocol.io/specification) · [SWE-agent (arXiv:2405.15793)](https://arxiv.org/abs/2405.15793) |
| **W16** | Wed–Thu | **Loop 4 Hop: Hardening, SSRF/Cmd-Injection, API BOLA & Trivy** *(Cybersec Study)* | Closes the classic exploits an LLM with tools can trigger: Linux `rwx`/SUID (`Cybersec Notes` Mod 2 N1), Allowlisting > Blocklisting (Mod 7 N1), SSRF/Upload (Mod 9 N5), API BOLA & Docker/Trivy (Mod 11 N1–2). | [OWASP API Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) · [PortSwigger SSRF](https://portswigger.net/web-security/learning-paths/ssrf-attacks) · [Aqua Trivy](https://github.com/aquasecurity/trivy) |
| **W16** | Fri | **`[rohitg00]` `tool-call-firewall` Concepts** *(Sec Lab)* | Implements single-use approval receipts bound to exact tool-call payloads to block confused-deputy privilege escalation. | [rohitg00 Repo](https://github.com/rohitg00/ai-engineering-from-scratch) |
| **W17** | Mon–Fri | **Build Hardened, Sandboxed FastMCP Server** *(AI+Sec Code)* | Implements idempotent MCP tools with strict allowlists, canonicalized file paths, parameterized DuckDB/SQLite queries, non-root Docker + `trivy` scan, and integration tests via MCP Inspector. | [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) |
| **W18** | Mon–Wed | **Chip Huyen: *AI Engineering* (Synthesis)** *(AI Study)* | Ties end-to-end architecture together: dataset curation, eval pipelines, inference optimization, UX feedback loops, and senior GCC interview system-design vocabulary. | [aie-book Repo](https://github.com/chiphuyen/aie-book) |
| **W18** | Thu–Fri | **Portfolio Lock-In & Postmortem #5** *(Code + Write)* | Audits all 5 public repos (README, architecture diagram, `pytest` + security green badges), publishes **Postmortem #5**, and validates next local-first desktop tool via a 72-hour interactive HTML demo. | GitHub Profile |

---

## Separate Post-Week 18 Course (Optional — Parked to Avoid Detours)
Revisit the remaining ~85% of `10. Cybersecurity-Complete-Course-Notes.html` **only after Week 18** (or if pivoting into a dedicated SOC/Pentest/SecOps role):
* **Networking & Infra:** Subnetting drills, DNS/DHCP/ARP spoofing, Wireless WEP/WPA2/WPA3, Firewalls/VPNs (Modules 1 N1–2, 5)
* **Blue Team Forensics:** Splunk Free SPL labs, Snort PCAPs, NIST SP 800-61 Rev. 3 IR playbooks, Autopsy disk forensics, Volatility 3 memory forensics (Modules 6–7)
* **Offensive & Certs:** GoPhish campaigns, Nessus/OpenVAS, Metasploit, Hashcat/John/Hydra, LinPEAS/WinPEAS privesc, picoCTF/OverTheWire/HTB, and **CompTIA Security+ SY0-701** prep (Modules 8, 10, 12, 13)

---

## Deliberately Deferred & Quick India Packaging Notes (Late 2026)
* **Skipped for 15 hrs/wk focus:** `rohitg00` Phases 00–09, `llm.c`, full Stanford CS336 kernel builds, Ilya's 30 papers linearly, Kubernetes/multi-node GPU ops, and weekly wrapper frameworks beyond **Pydantic AI** + **LangGraph**.
* **Windows Code Signing (India):** Azure Artifact Signing does not issue Public Trust certs for India-based entities/individuals. Once cumulative software revenue crosses `$2,500–$3,000`, budget **~$350–$450/yr** for Apple Developer (`$99/yr`) + a Standard OV cert (`SSL.com OV` or `Certum Standard`), or distribute via Microsoft Store MSIX (`$0` signing).
* **Resume Positioning:** **`Founder & Independent AI Systems Engineer`** backed by 5 public, `pytest`-verified, security-hardened GitHub repos and shipped local-first software.
