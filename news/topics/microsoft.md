---
company: Microsoft
aliases:
  - MSFT
  - Copilot
sources:
  - https://www.microsoft.com/en-us/research/feed/
updated: 2026-12-27
---

MOC page for **Microsoft** — AI-news items collected daily by the news routine (see [[workflow]]); newest week on top, one line per item.

## 2026-W50

- **2026-12-14** — [Small model edits can remove AI refusal behavior, but a training-based defense persists](https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/) — Microsoft tests its "Fool's Gold" defense (making harmful AI answers unreliable) against Sparbliterate, a new refusal-removal technique; the defense stays effective. Backfilled: missed by prior runs' fallbacks, confirmed today via primary source WebFetch.
- **2026-12-11** — [Research Shaping the Future of AI: Microsoft at NeurIPS 2026](https://www.microsoft.com/en-us/research/blog/research-shaping-the-future-of-ai-microsoft-at-neurips-2026/) — Microsoft showcases its NeurIPS 2026 presence (175 accepted papers, 7 orals); oral papers report concrete results in visual navigation, chain-of-thought, bias audits, robust synchronization, and 3D reconstruction.

## 2026-W49

- **2026-11-30** — [Forgotten, or just hidden? Stress testing how AI models unlearn](https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/) — Microsoft Research and UMass Amherst's paper "Can LLMs Truly Forget?" finds standard unlearning benchmarks overstate how well "forgotten" information is actually protected from adversarial extraction.

## 2026-W47

- **2026-11-16** — [TokenEconomizer: Learning from Experience to Make AI Coding Agents More Efficient](https://www.microsoft.com/en-us/research/blog/tokeneconomizer-learning-from-experience-to-make-ai-coding-agents-more-efficient/) — Microsoft Research, UC Berkeley, and Microsoft Security release TokenEconomizer, an open-source plugin that learns repository-specific patterns across agent sessions, cutting SWE-Bench token costs 18.4-30.9% without modifying the agent or model.

## 2026-W46

- **2026-11-10** — [Lazare, veni foras: Reprogramming Dormant Neurons to Backdoor AI Agents](https://www.microsoft.com/en-us/research/blog/lazare-veni-foras-reprogramming-dormant-neurons-to-backdoor-ai-agents/) — Microsoft Research describes "Lazarus," a backdoor reprogramming fewer than 10 dormant neurons (no retraining) to trigger attacker commands in an otherwise normal-passing AI agent; mostly discovered autonomously by Claude Code on Opus 4.5.

## 2026-W45

- **2026-11-05** — [Formally verifying agent-written full-stack web apps with PDD Kit](https://www.microsoft.com/en-us/research/blog/formally-verifying-agent-written-full-stack-web-apps-with-pdd-kit/) — Microsoft Research introduces PDD Kit, a Proof-Driven Development toolkit using the Verus proof language to formally verify agent-written Rust code against human-reviewed specifications.

## 2026-W44

- **2026-10-30** — [From synthetic enterprise data evaluations to real Microsoft Copilot AI confidence](https://www.microsoft.com/en-us/research/blog/from-synthetic-enterprise-data-evaluations-to-real-microsoft-copilot-ai-confidence/) — Microsoft Research describes its Industry Evaluation Data Generation Platform, building synthetic enterprise "tenants" to evaluate Copilot without real customer data, reporting a 39% quality-score improvement and ~$300K project savings.

(Research Focus Edition #97 podcast roundup dropped — not a standalone announcement, see run-log 2026-10-30.)

## 2026-W43

- **2026-10-22** — [Flint-interactive: A language for creating interactive data visualizations](https://www.microsoft.com/en-us/research/blog/flint-interactive-a-language-for-creating-interactive-data-visualizations/) — Microsoft Research introduces Flint-interactive, letting AI agents build interactive charts (click, filter, zoom, highlight, link) via high-level semantic events and update operators instead of low-level visualization code, usable via MCP, an app canvas, or a programming API.
- **2026-10-21** — [Solving a 31-year-old grand challenge in mathematics – the KLS conjecture](https://www.microsoft.com/en-us/research/blog/solving-a-31-year-old-grand-challenge-in-mathematics-the-kls-conjecture/) — Microsoft Research proves the 1995 Kannan–Lovász–Simonovits conjecture in high-dimensional geometry, showing the isoperimetric gap between flat and arbitrary-shaped cuts stays bounded by a universal constant in every dimension.

## 2026-W42

- **2026-10-15** — [Proof-based general-purpose computing with Magnetar](https://www.microsoft.com/en-us/research/blog/proof-based-general-purpose-computing-with-magnetar/) — Microsoft Research introduces Magnetar, a zero-knowledge virtual machine combining a decade of its ZK research into one system that is faster, more general, and relies only on standard hash functions.

## 2026-W41

- **2026-10-12** — [Simulating student learning for better AI tutoring](https://www.microsoft.com/en-us/research/blog/simulating-student-learning-for-better-ai-tutoring/) — Microsoft Research introduces StudentSim, personalized AI simulators of individual students (trained on de-identified records) for testing AI tutors before real learners see them; in chess, a tutor RL-trained against StudentSim reached 90.5% accuracy vs 75.7% without RL and 71.6% rewarded by GPT-5.4.
- **2026-10-07** — [Agent Lightning v1.0: A 3,500-Line Lightweight Agentic RL Framework for Training Agents with Real Harnesses](https://www.microsoft.com/en-us/research/blog/agent-lightning-v1-0-a-3500-line-lightweight-agentic-rl-framework-for-training-agents-with-real-harnesses/) — Microsoft Research Asia open-sources Agent Lightning v1.0, a ~3,500-line agentic RL framework training agents on their real deployment harnesses; Collocated Async RL gives ~2x speedup over synchronous RL, and a coding-agent experiment lifted Qwen3.5-9B's SWE-bench Verified Pass@1 from 41.8% to 56.4%.

## 2026-W40

- **2026-09-30** — [Forecasting space weather risks on power grids](https://www.microsoft.com/en-us/research/blog/forecasting-space-weather-risks-on-power-grids/) — Microsoft Research unveils a machine learning pipeline forecasting space-weather risk to the continental US power grid, combining solar-wind measurements, geomagnetic-index forecasts, and local geology for substation-level estimates 30-60 minutes ahead; 76.5% detection on major events, 81.2% on severe geomagnetic storms, across 66,935 substations.
- **2026-09-29** — [Introducing Quine: An AI research system designed for the complexity of biology](https://www.microsoft.com/en-us/research/blog/introducing-quine-an-ai-research-system-designed-for-the-complexity-of-biology/) — Microsoft Research introduces Quine, a multimodal AI system for biological discovery combining a world model (genomics, proteins, chemistry, cell state, bioimaging) with lab-experiment orchestration; with the Broad Institute, identified promising cancer-drug compounds in one weekend.

- **2026-09-28** — [One year in: How Microsoft Research Asia – Singapore is advancing research, partnership and talent for real-world impact](https://www.microsoft.com/en-us/research/blog/one-year-in-how-microsoft-research-asia-singapore-is-advancing-research-partnership-and-talent-for-real-world-impact/) — Microsoft Research Asia – Singapore marks its first anniversary: 9 new joint projects with NUS/NTU, 300+ AI Summer School students, 90+ interns, 13 fellowship recipients.

## 2026-W38

- **2026-09-23** — [Offloaded inference for real-world physical AI robotics](https://www.microsoft.com/en-us/research/blog/offloaded-inference-for-real-world-physical-ai-robotics) — Microsoft Research shows that moving AI inference off-robot (offloaded to nearby compute) improves task success and efficiency for physical-AI/robotics workloads compared to fully onboard inference.
- **2026-09-21** — [Improving synthesis prediction of small molecules at scale with RetroChimera](https://www.microsoft.com/en-us/research/blog/improving-synthesis-prediction-of-small-molecules-at-scale-with-retrochimera/) — Microsoft Research publishes RetroChimera in Nature: a retrosynthesis-prediction framework combining a Transformer and a GNN, reaching 90% expert-chemist acceptance vs 20-50% for either sub-model alone; open-source (MIT) and on Microsoft Foundry.

## 2026-W36

- **2026-08-31** — [GigaPath-Flash and GigaTIME-Flash: Toward population-scale discovery with efficient pathology foundation models](https://www.microsoft.com/en-us/research/blog/gigapath-flash-and-gigatime-flash-toward-population-scale-discovery-with-efficient-pathology-foundation-models/) — Microsoft Research releases two efficient pathology foundation models: GigaPath-Flash (~97% of GigaPath's accuracy at ~50x less compute) and GigaTIME-Flash (~6x faster, ~8x less memory), both open-weight (Apache 2.0).

## 2026-W34

- **2026-08-20** — [Broadening access to Skala creates a faster path to predictive DFT](https://www.microsoft.com/en-us/research/blog/broadening-access-to-skala-creates-a-faster-path-to-predictive-dft/) — Microsoft Research releases Skala 1.1, an updated DFT exchange-correlation functional trained on 2.5x more data, now integrated into CP2K with more packages in progress.

## 2026-W33

- **2026-08-12** — [MindTopo reveals VLMs' spatial reasoning abilities](https://www.microsoft.com/en-us/research/blog/mindtopo-reveals-vlms-spatial-reasoning-abilities/) — Microsoft Research introduces MindTopo, a benchmark for topological (non-Euclidean) spatial reasoning in VLMs; models lag well behind humans, especially on interactive planning.
- **2026-08-11** — [Introducing CARE-X: Towards Clinically Useful Radiology VLMs with Auxiliary Supervision, Reward-Aligned Learning, and Tool-Augmented Measurement](https://www.microsoft.com/en-us/research/blog/introducing-care-x-towards-clinically-useful-radiology-vlms-with-auxiliary-supervision-reward-aligned-learning-and-tool-augmented-measurement/) — Microsoft Research introduces CARE-X, a unified vision-language model for chest X-ray interpretation reaching first place on the ReXVQA leaderboard.

## 2026-W32

- **2026-08-07** — [Microsoft's newest India datacenter region goes live to power the country's AI economy and enable Frontier Firms](https://news.microsoft.com/source/asia/features/microsofts-newest-india-datacenter-region-goes-live-to-power-the-countrys-ai-economy-and-enable-frontier-firms/) — Microsoft launches a new India datacenter region, expanding AI infrastructure capacity to power the country's AI economy and Frontier Firms.
- **2026-08-06** — [Microsoft expands AI model choice for startups](https://www.microsoft.com/en-us/startups/blog/how-to-deploy-fireworks-ai-on-microsoft-foundry-a-startup-architecture-blueprint) — Microsoft publishes a startup architecture blueprint for deploying Fireworks AI on Microsoft Foundry, expanding the AI models startups can choose from on the platform.
- **2026-08-05** — [Advance Zero Trust for AI: New tools and guidance to secure AI agents and DevSecOps](https://www.microsoft.com/en-us/security/blog/2026/08/04/advance-zero-trust-for-ai-new-tools-and-guidance-to-secure-ai-agents-and-devsecops/) — Microsoft outlines new Zero Trust tools and guidance for securing AI agents and DevSecOps pipelines.
- **2026-08-04** — [Teaching AI to speak the language of pathology](https://news.microsoft.com/signal/articles/teaching-ai-to-speak-the-language-of-pathology) — Microsoft describes work teaching AI systems the specialized language of pathology.

## 2026-W31

- **2026-07-31** — [Microsoft unveils new AI cybersecurity model](https://microsoft.ai/news/introducing-mai-cyber-1-flash-inside-mdash/) — Microsoft introduces MAI-Cyber-1-Flash, a new AI model aimed at cybersecurity use cases.
- **2026-07-31** — [Echoverse: Deep, evolving environments for computer-use agents](https://www.microsoft.com/en-us/research/blog/echoverse-deep-evolving-environments-for-computer-use-agents/) — Microsoft Research introduces Echoverse, deep evolving environments for training and evaluating computer-use agents.
