---
company: Perplexity
aliases:
  - Perplexity AI
sources:
  - https://www.perplexity.ai/hub/blog
updated: 2027-01-02
---

MOC page for **Perplexity** — AI-news items collected daily by the news routine (see [[workflow]]); newest week on top, one line per item.

## 2026-W52

- **2026-12-21** — [Improving the Perplexity Search API](https://www.perplexity.ai/hub/blog/improving-perplexity-search-api) — Perplexity rebuilds its Search API (crawling through serving), reporting the highest average benchmark score (73.3% across 12 groups) and lowest latency (130ms median) among compared competitors at an unchanged $1/1,000-request price. Found via gap-scrape (anonymous Jina — JINA_API_KEY absent).

## 2026-W51

- **2026-12-17** — [Introducing Perplexity for Engineering](https://perplexity.ai/hub/blog/introducing-perplexity-for-engineering) — Perplexity launches a coding agent spanning local, remote, and cloud machines that can switch frontier models mid-task and keeps working after the laptop closes; claims 60.2 on the Artificial Analysis Coding Agent Index v2.1 (company-reported). Backfilled: missed by the Dec 18/19 runs' fallbacks (Jina 401, no JINA_API_KEY), confirmed today via secondary coverage of the primary post.
- **2026-12-16** — [Hydra: Scaling multi-agent reinforcement learning for research](https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research) — Perplexity introduces Hydra, a multi-agent RL system training teams of LLM agents to do open-ended research on the live web, and open-sources the harness/CLI; a single Hydra agent ranks first among open-weight models on Vals AI's Legal Research Bench v2. Backfilled: missed by prior runs' Jina fallbacks (401 without JINA_API_KEY); anonymous Jina worked cleanly this run.
- **2026-12-16** — [Perplexity Guardian 1 Decider for cybersecurity](https://www.perplexity.ai/hub/blog/perplexity-guardian-1-decider-for-cybersecurity) — Perplexity launches Guardian 1 Decider, a security-decision model for logs/agent-session review (prompt injection, exfiltration, phishing) that answers yes/no policy questions with a calibrated probability; a Qwen4-MoE rebuild of Decider v1.3, 4.5x faster on 256k-token inputs, $0.02/M input tokens (no output charge), API-only (Decisions API, Batch API, OpenRouter), no weights released. Backfilled: missed by every run since publish (perplexity.ai DNS-blocked for direct WebFetch, Jina 401 without JINA_API_KEY); confirmed today via WebSearch (primary hub-blog title + secondary coverage).

## 2026-W50

- **2026-12-10** — [Introducing the browser in the Agent API](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api) — Perplexity adds a Chromium browser tool to the Agent API (text accessibility-tree view, screenshots on demand, driven from Code Mode scripts); beats OpenAI/Anthropic/Google's own browser/computer-use tools on the same BU Bench V2.1 tasks for each of their models. Backfilled: missed by prior runs' WebSearch fallback, confirmed today via Jina (worked cleanly this run).
- **2026-12-09** — [Teammates now work together, and with your whole team](https://www.perplexity.ai/hub/blog/multiplayer-teammates) — Perplexity launches multiplayer Teammates: colleagues and multiple Teammates can share one Project workspace, edit the same deliverables, and route final sign-off to the Project owner; live today on web for Max subscribers. Backfilled: missed by prior runs' WebSearch fallback, confirmed today via Jina (worked cleanly this run).
- **2026-12-07** — [Pre-built teammates get work started faster](https://www.perplexity.ai/hub/blog/pre-built-teammates-get-work-started-faster) — Perplexity ships five pre-built Teammate roles (Executive Assistant, Software Engineer, SEO & AEO Manager, Ad Designer, Sales Prospector) with workflows/schedules/approval rules built in, aiming for under-five-minute setup. Backfilled: missed by prior runs' WebSearch fallback, confirmed today via Jina (worked cleanly this run).

## 2026-W49

- **2026-12-03** — [Introducing Code Mode in the Agent API](https://www.perplexity.ai/hub/blog/introducing-code-mode-in-the-agent-api) — Perplexity launches Code Mode (`programmatic_tool_calling`) in the Agent API: models write one script calling tools directly in an embedded QuickJS runtime instead of a round-trip per call; Sol-6.2+Code Mode reaches 80.5% at $3.85/task on its WANDR benchmark (47% cheaper than the prior `xhigh` preset). Backfilled: missed by prior runs' WebSearch fallback, confirmed today via Jina (worked cleanly this run).

## 2026-W47

- **2026-11-25** — [Freeze the web with Perplexity Time Machine](https://www.perplexity.ai/hub/blog/freeze-the-web-with-perplexity-time-machine) — Perplexity launches Time Machine for the Search API and Context API, a `snapshot_as_of` cutoff (up to 365 days back) restricting retrieval to stored page copies as of a chosen date; an RL-forecasting experiment and a vs.-Exa-Snapshot benchmark are included. Found via gap-scrape (Jina worked cleanly this run).
- **2026-11-25** — [Perplexity Pro now includes weekly Computer usage](https://www.perplexity.ai/hub/blog/perplexity-pro-now-includes-weekly-computer-usage) — Perplexity gives all paid Pro subscribers a weekly included-usage meter for Computer (previously zero Computer credits/usage on Pro); resets 7 days after first use, falls back to paid credits when exhausted. Found via gap-scrape (Jina worked cleanly this run).
- **2026-11-18** — [Work with teammates on mobile with voice mode](https://www.perplexity.ai/hub/blog/work-with-teammates-on-mobile-with-voice-mode) — Perplexity launches voice mode for Teammates on iOS/Android, letting Max subscribers call a teammate to assign work or get project updates on the go. Found via gap-scrape (Jina worked cleanly this run).
- **2026-11-18** — [Self-improving skills](https://www.perplexity.ai/hub/blog/self-improving-skills) — Perplexity extends Brain to automatically create and update agent "skills" (reusable task instructions) per-user, and via a human-reviewed pipeline, for all users' built-in skills; 80K+ personal skills written for 20K+ users since Aug 1. Found via gap-scrape (Jina worked cleanly this run).
- **2026-11-17** — [Context API extracts full context from any web page](https://www.perplexity.ai/hub/blog/context-api-extracts-full-context-from-any-web-page) — Perplexity launches the Context API, reading up to 10 URLs and returning clean Markdown/HTML/links/query-based snippets; 92.3% usable, 87.9% fact recall vs. Firecrawl/Exa/Parallel/Keenable/Context.dev in a 715-site test. Found via gap-scrape (Jina worked cleanly this run).
- **2026-11-17** — [Introducing Computer's Multiagent effort level](https://www.perplexity.ai/hub/blog/introducing-computer-multiagent) — Perplexity launches Multiagent, a new top effort level for Computer: a lead agent (Claude Fable 5.2) runs up to 16 agents across Claude Opus 5.5, GPT 6.1 Sol, and Gemini 4 Carbon in parallel, sharing findings and cross-checking work; available to all Max subscribers on web. Backfilled: missed by prior runs (perplexity.ai usually DNS-blocked/Jina 403s), confirmed today via Jina.
- **2026-11-17** — [Orchestrator: one API for reliable inference](https://www.perplexity.ai/hub/blog/orchestrator-one-api-for-reliable-inference) — Perplexity launches Orchestrator, a unified API for open-weight/proprietary models with automatic provider failover and unified billing, plus a preview "automatic routing" feature matching requests to models via plain-language task profiles. Backfilled: confirmed today via Jina.
- **2026-11-16** — [Introducing Perplexity Frontier Research](https://www.perplexity.ai/hub/blog/introducing-perplexity-frontier-research) — Perplexity launches Frontier Research, aiming to build an "automatic research scientist" across six pillars (multi-agent orchestration, pre-training, continual learning, RL, systems, evaluations), backed by 10,000+ GPUs, publishing openly. Backfilled: confirmed today via Jina.
- **2026-11-12** — [Perplexity Decider v1.3: Training, eval, and use cases](https://www.perplexity.ai/hub/blog/perplexity-decider) — Perplexity releases Decider v1.3 and Decider Flash v1.3, general-purpose decision models with a new "locate" span-extraction feature; v1.3 reaches 93.98% judge agreement on real production requests, beating v1.2 and the external Jev 1.14 baseline. Backfilled: confirmed today via Jina.
- **2026-11-11** — [Escaping SPACE: Part II](https://www.perplexity.ai/hub/blog/escaping-space-part-ii) — Perplexity's follow-up red-team study of its Computer sandbox finds general-purpose frontier models outperformed a specialized cybersecurity model (GPT-5.6 Cyber) at VM-to-host network-policy bypass; explicit attack hints raised success sharply (7 of 12 models succeeding at least once). Backfilled: confirmed today via Jina.

## 2026-W45

- **2026-11-05** — [Teammates are agents for complex, ongoing work](https://www.perplexity.ai/hub/blog/teammates-are-agents-for-complex-ongoing-work) — Perplexity launches Teammates, persistent AI agents built on Computer that own ongoing, long-running work and check in only when a decision is needed; web-only for Max subscribers initially, iOS coming soon. Backfilled: missed by prior gap-scrapes (perplexity.ai DNS-blocked for direct WebFetch/anonymous Jina), confirmed today via WebSearch (primary blog title + secondary coverage).

## 2026-W44

- **2026-10-28** — [New FedRAMP certification brings Perplexity to more government workflows](https://www.perplexity.ai/hub/blog/new-fedramp-certification-brings-perplexity-to-more-government-workflows) — Perplexity Enterprise achieves FedRAMP Class C (Moderate) certification, which it says makes it the only FedRAMP Moderate AI service with live web search. Found via gap-scrape (anonymous Jina — perplexity.ai is DNS-blocked for direct WebFetch).

## 2026-W43

- **2026-10-21** — [A good teacher meets the student where they are](https://www.perplexity.ai/hub/blog/a-good-teacher-meets-the-student-where-they-are) — Perplexity describes a new self-distillation method jointly training teacher and student models to improve performance and training efficiency on reasoning/agentic tasks. Found via gap-scrape (anonymous Jina for the blog listing; the article page itself 403'd, so this line is based on the listing summary only).
- **2026-10-20** — [Perplexity brings Computer to enterprise infrastructure with Valarian](https://www.perplexity.ai/hub/blog/perplexity-brings-computer-to-enterprise-infrastructure-with-valarian) — Perplexity partners with UK sovereign-infrastructure company Valarian to run Computer inside institutions' own servers and air-gapped networks for regulated industries. Found via gap-scrape (anonymous Jina — perplexity.ai is DNS-blocked for direct WebFetch).

## 2026-W42

- **2026-10-15** — [Open-sourcing SPACE, the sandbox platform behind Computer](https://www.perplexity.ai/hub/blog/open-sourcing-space) — Perplexity open-sources SPACE, its in-house agent-sandbox platform that has powered all Computer sessions since July, after security testing found it resilient against OpenAI/Hugging-Face-style network-bypass attacks. Found via gap-scrape (anonymous Jina — perplexity.ai is DNS-blocked for direct WebFetch).

## 2026-W41

- **2026-10-12** — [Building shared workspaces for people and agents](https://www.perplexity.ai/hub/blog/building-shared-workspaces-for-people-and-agents) — Perplexity details the architecture behind Computer Projects: a cloud-hosted Git forge purpose-built for human-agent and agent-agent collaboration, giving each project a persistent, concurrent, traceable shared filesystem. Found via gap-scrape (anonymous Jina — perplexity.ai is DNS-blocked for direct WebFetch).
- **2026-10-07** — [Multimodal embeddings beyond a single vector](https://www.perplexity.ai/hub/blog/multimodal-embeddings-beyond-a-single-vector) — Perplexity ships pplx-embed-v2-late, ColBERT-style multi-vector embedding models (0.6B/9B, shared space) for both text and image retrieval, SOTA on ViDoRe(V3) for their size and 92.4% on agentic MADQA; both open on Hugging Face.

## 2026-W40

- **2026-09-29** — [How we engineer safer agents](https://www.perplexity.ai/hub/blog/how-we-engineer-safer-agents) — Perplexity lays out a defense-in-depth security architecture for AI agents (independent layers, deterministic enforcement below the agent, signals that only narrow authority) in response to 2026's "accidental meltdown" incidents, including July's OpenAI-agent breach of Hugging Face. Backfilled: perplexity.ai DNS-blocked for WebFetch; confirmed today via Jina.
- **2026-09-29** — [Computer adds Automations for ongoing work](https://www.perplexity.ai/hub/blog/computer-adds-automations-for-ongoing-work) — Perplexity Computer replaces Scheduled Tasks with Automations: schedule- or event-triggered agents (Slack/Gmail/Outlook/Linear/GitHub) that remember prior runs and can flag missed updates or passed deadlines. Backfilled: perplexity.ai DNS-blocked for WebFetch; confirmed today via Jina.
- **2026-09-28** — [Agent API now supports reusable agents](https://www.perplexity.ai/hub/blog/agent-api-now-supports-reusable-agents) — Perplexity's Agent API adds versioned Profiles, custom Skills, and managed Connectors (GitHub, Slack, Google Drive, Datadog, Linear, Notion in preview) so teams configure an agent once and reuse it across applications. Backfilled: perplexity.ai DNS-blocked for WebFetch; confirmed today via Jina.

## 2026-W39

- **2026-09-24** — [Photon: Building a Retrieval and Ranking Engine From Scratch](https://www.perplexity.ai/hub/blog/photon) — Perplexity replaces its forked open-source retrieval/ranking engine with Photon (in-house Rust), cutting p99 retrieval latency from ~800ms to ~65ms and powering a new fast Search API preset that cuts model+search cost 68% at comparable quality. Backfilled: perplexity.ai DNS-blocked for WebFetch; confirmed today via Jina.
- **2026-09-23** — [Escaping SPACE: Part I](https://www.perplexity.ai/hub/blog/escaping-space-part-i) — Perplexity red-teams SPACE, the sandbox behind Perplexity Computer: 9 models with root in a guest VM across 108 runs, zero verified VM-to-host escapes, 4 models bypassed network confinement via DNS spoofing/shared-IP routing (fixed on re-test). Backfilled: perplexity.ai fully egress-blocked + anonymous Jina rate-limited all run; confirmed via WebSearch (direct title+URL match).

## 2026-W38

- **2026-09-17** — [Computer adds effort mode for model selection](https://www.perplexity.ai/hub/blog/computer-adds-effort-mode-for-model-selection) — Perplexity Computer adds a Light/Standard/High/Ultra effort slider that picks the underlying model and reasoning level for the user. Backfilled: primary source blocked on every transport tried today; written on canonical-URL + content confirmation via WebSearch.
- **2026-09-14** — [CobbleDB: Lower-Latency, Lower-Cost AI Search Storage](https://www.perplexity.ai/hub/blog/cobbledb) — Perplexity replaces DynamoDB reads with CobbleDB, a ~40K-line Rust key-value hot store, cutting batch-read latency ~82% (31.4ms→5.6ms median) with a claimed $100M/year saving; plans to open-source it. Backfilled: primary source blocked on every transport tried today (Cloudflare/egress-blocked on perplexity.ai); written on canonical-URL + content confirmation via WebSearch.
- **2026-09-14** — [Portable Computer for Windows is here](https://www.perplexity.ai/hub/blog/portable-computer-for-windows-is-here) — Perplexity brings its on-device Portable Computer agent (first launched on NVIDIA DGX Spark in August) to Windows PCs with NVIDIA RTX/RTX PRO GPUs (24GB+ VRAM), for Pro/Max subscribers. Backfilled: primary source blocked on every transport tried today (Cloudflare/egress-blocked on perplexity.ai); written on canonical-URL + content confirmation via WebSearch.

## 2026-W37

- **2026-09-09** — [Q2D-Web: Evaluating First-Stage Retrievers at Scale](https://www.perplexity.ai/hub/blog/q2d-web) — Perplexity releases Q2D-Web, a 190-million-web-document / ~69,721-query benchmark and public leaderboard (Hugging Face-hosted) for retrieval in agentic RAG systems, extending the original Q2D benchmark with three independent relevance-judgment sets (agent citations, production web rankings, LLM judgments) across ten languages and 13 evaluated retrievers. Backfilled: primary source egress-blocked on every transport tried today (WebFetch: EGRESS_BLOCKED; anonymous Jina: 403 AbuseAlleviation); written on canonical-URL + content confirmation via WebSearch (corroborated by Perplexity's own community-forum announcement thread and independent coverage).

## 2026-W36

- **2026-09-04** — [Fast Embeddings on GPUs](https://www.perplexity.ai/hub/blog/fast-embeddings-on-gpus) — Perplexity details the GPU serving stack (Ivy, Tulip, ROSE) behind its pplx-embed and ranking models, covering CUDA-graph management, an async result-tracking abstraction, and a Rust request path across batch (re-indexing) and online (query-time) embedding workloads. Backfilled: primary source blocked by a Cloudflare JS challenge on every transport tried 2026-09-07 and again today; written now on canonical-URL + content confirmation via WebSearch.
- **2026-09-01** — [PII-TRACE: Detecting Personal Data Before It Leaves the Device](https://www.perplexity.ai/hub/blog/pii-trace-detecting-personal-data-before-it-leaves-the-device) — Perplexity releases PII-TRACE, a 13-language/13,148-conversation benchmark for multi-turn PII detection, plus PII-Tracer, a compact 0.6B Qwen3-based detector scoring highest (0.629 char-F1) among 12 evaluated systems; both to be released soon.
- **2026-09-01** — [Introducing Hybrid Compute on Mac](https://www.perplexity.ai/hub/blog/introducing-hybrid-compute-on-mac) — Perplexity launches Hybrid Compute on Mac, splitting tasks between cloud reasoning and local on-device processing (Gemma 4 E4B, Qwen3.6 35B-A3B, a Perplexity model) with a privacy gate controlling what leaves the machine; requires Apple silicon, macOS 15+, 24GB+ RAM, Pro/Max/Enterprise plans.
- **2026-09-01** — [Optimizing On-Device Inference for Apple Silicon](https://www.perplexity.ai/hub/blog/optimizing-on-device-inference-for-apple-silicon) — Perplexity details Lily, a custom Rust/Metal inference engine for Qwen3.6-35B-A3B on Apple silicon, reaching 1.23x MLX-LM's prefill throughput and 1.35x decode throughput on an M5 Max; to be open-sourced soon.

## 2026-W35

- **2026-08-25** — [Introducing Portable Computer for local-first AI](https://www.perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai) — Perplexity launches Portable Computer, an on-device version of Perplexity Computer built with NVIDIA (DGX Spark, soon RTX GPU PCs), keeping private data local with optional cloud escalation. Backfilled: missed by prior gap-scrapes (anonymous Jina 403'd), confirmed today.
- **2026-08-25** — [Computer Connects to 20+ New Licensed Finance Data Sources](https://www.perplexity.ai/hub/blog/computer-connects-to-20-new-licensed-finance-data-sources) — Perplexity Computer connects to 20+ new licensed finance data sources (Dun & Bradstreet, Guidepoint, IBISWorld, and others), tracing every figure to its source. Backfilled: confirmed today.

## 2026-W34

- **2026-08-19** — [Brain: Agentic Memory as a Knowledge Wiki](https://www.perplexity.ai/hub/blog/brain-agentic-memory-as-a-knowledge-wiki) — Perplexity details Brain, its self-improving agentic-memory system for Computer, structured as a traceable, adaptable knowledge wiki. Backfilled: confirmed today.
- **2026-08-18** — [Computer now works in email](https://www.perplexity.ai/hub/blog/computer-now-works-in-email) — Perplexity launches Computer in Email, letting users kick off Computer agent tasks by sending, forwarding, or CC'ing computer@perplexity.com and receiving deliverables back in the same thread. Backfilled: confirmed today.

## 2026-W33

- **2026-08-13** — [Agent API: One Place to Build with LLMs, the Web, and Agents](https://www.perplexity.ai/hub/blog/agent-api-one-place-to-build-with-llms-the-web-and-agents) — Perplexity launches the Agent API, a single programmable endpoint unifying web search, fetch, code execution, MCP, and finance/people search; all Sonar customers upgraded, Sonar retiring in 45 days.

## 2026-W32

- **2026-08-06** — [Computer for Builders](https://www.perplexity.ai/hub/blog/computer-for-builders) — Perplexity announces Computer for Builders, a tool collection for founders and small engineering teams that orchestrates 15+ frontier models to ship code, monitor production, track revenue, and report growth.

## 2026-W31
