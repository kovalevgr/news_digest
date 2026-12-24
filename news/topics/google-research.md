---
company: Google Research
aliases:
  - Google AI
sources:
  - https://research.google/blog/rss/
updated: 2026-12-24
---

MOC page for **Google Research** — AI-news items collected daily by the news routine (see [[workflow]]); newest week on top, one line per item.

## 2026-W52

- **2026-12-23** — [Transforming raw NMR spectra into precise molecular structures](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/) — Google Research introduces a scientist-guided multi-agent system (built on Gemini 4 Argon + NMRNet) that infers molecular 2D/3D structure from experimental NMR data, reaching 95% top-1 / 100% top-3 exact match on 20 curated NMRBank problems — roughly double the single-agent baseline.
- **2026-12-22** — [Embedding-free topic discovery in Google Shopping](https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/) — Google Research introduces CLIOPE, an LLM-driven topic-discovery framework with differential-privacy guarantees that skips vector embeddings entirely; now powering "AI insights" in Google Merchant Center.

## 2026-W51

- **2026-12-18** — [Why Europe's search data sharing mandate puts users' privacy at risk](https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/) — Google Research argues the EU's DMA-mandated search-data-sharing scheme uses ad-hoc anonymization heuristics instead of k-anonymity/differential privacy; finds 4 compounding re-identification attack surfaces, with ~91.8% of events (700B+/year) shared with verbatim query text.
- **2026-12-18** — [Mathematical proof discovery with Gemini](https://research.google/blog/mathematical-proof-discovery-with-gemini/) — Google Research's Cogentic multi-agent system (built on Gemini 4) reports new results across number theory, game theory, combinatorics and complexity, including the first new exact Cohen-Lenstra case since 1971.
- **2026-12-18** — [Beyond the bottleneck: Rapid AI prototyping with Model Specializer](https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/) — Google Research launches Model Specializer, an experimental agent system helping domain experts adapt LLMs to their own data; cut failure rate from 14.7% to 5.3% across 150 stress-test rollouts in simulated evals.
- **2026-12-16** — [Building planetary resilience against disease outbreaks](https://research.google/blog/building-planetary-resilience-against-disease-outbreaks/) — Google Research launches Outbreak Resilience, applying Google Earth AI (PDFM, Geospatial Reasoning, Planetary Prediction Engine) to help partners anticipate disease outbreaks; tested on Ebola (DRC, Bundibugyo) and dengue (Brazil) forecasting.
- **2026-12-15** — [Google Research 2026: Asking bold questions, accelerating breakthroughs](https://research.google/blog/asking-bold-questions-accelerating-breakthroughs/) — Google Research's 2026 year-in-review: Co-Scientist/ERA (Nature), Deep Review (80K+ documents analyzed), a complete fruit-fly brain map, quantum contextuality on 105 qubits, and flood/damage-assessment AI now covering 150+ countries.

## 2026-W50

- **2026-12-11** — [10 years: From a landmark paper to one million AI eye screenings](https://research.google/blog/10-years-from-a-landmark-paper-to-one-million-ai-eye-screenings/) — Ten years after the 2016 JAMA study on AI diabetic-retinopathy screening, Google's licensed model has powered over 1 million screenings across clinics in India, Thailand, and Australia, with partners targeting 6 million within a decade.

## 2026-W49

- **2026-12-08** — [Global models, local rivers: our flood forecasting pilot with the WMO](https://research.google/blog/global-models-local-rivers-our-flood-forecasting-pilot-with-the-wmo/) — Google Research reports a three-year pilot with the WMO testing its global ML (LSTM, Earth AI) flood-forecasting model against national operational systems in Czechia, Uruguay, Vietnam, and Nigeria (279 shared river gauges); adding national streamflow data raised median KGE 0.57→0.73 and median NSE 0.51→0.64; Flood Hub now covers 150 countries (~2B people), framework open-sourced on GitHub.
- **2026-12-04** — [Commitment tuning: Training reasoning models without annotated rationales](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales) — Google Research introduces commitment tuning (parameter q interpolating RL↔SFT) and GARL, letting reasoning models train from input-output pairs alone, without annotated rationales; escapes GRPO's zero-score cold start on FinQA/HotPotQA/MuSiQue.
- **2026-12-03** — [Introducing MedGemma 2: Our most capable open model for health AI developers](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/) — Google Research releases MedGemma 2 (Gemma 4-based, 26B MoE + E4B edge sizes) adding native medical tool calling (SQL/FHIR queries, clinical Python) and grounded citations; MedAgentBench/AgentEHR/MedCalc-Bench gains of 6-56% over Gemma 4 depending on size/benchmark.
- **2026-11-30** — [Bringing climate risk into focus with GenFocal](https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/) — Google Research introduces GenFocal, a probabilistic ML framework (published in Nature Machine Intelligence) that downscales coarse global climate simulations into sharp, 2-hourly regional weather projections with uncertainty quantification.

## 2026-W47

- **2026-11-25** — [Verifiable Social Reasoning for LLM Assistants](https://research.google/blog/verifiable-social-reasoning-for-llm-assistants/) — Google Research introduces an evaluation framework and 20,000+-example open dataset testing whether LLM assistants can infer a hidden motive from a user's one-sided account of a social situation; accuracy drops across all 12 evaluated models when events are filtered through the user's perspective.
- **2026-11-23** — [Supercharging transformer residual connections](https://research.google/blog/supercharging-transformer-residual-connections/) — Google Research introduces DeepCrossAttention (DCA), a learnable depth-wise cross-attention replacement for standard residual connections, reaching the same quality in up to 5x fewer training steps and retrofittable onto pre-trained transformers.
- **2026-11-20** — [How Google Duplex evolved to also call businesses for you in Gemini](https://research.google/blog/how-google-duplex-evolved-to-also-call-businesses-for-you-in-gemini) — Google details how Duplex (2018) now powers Tasks in Gemini, letting the assistant call businesses for reservations/appointments/other chores using Gemini 4 Hydrogen/Neon; every call discloses it's automated, businesses can opt out via their Google Business Profile.
- **2026-11-19** — [A game you cannot win unless you have a quantum computer](https://research.google/blog/a-game-you-cannot-win-unless-you-have-a-quantum-computer/) — Google Quantum AI runs contextuality "games" (magic square, GHZ parity, hidden linear function) on its Willow processor, winning 98.30% of magic-square rounds vs. an 88.89% classical limit; published in Science.

## 2026-W46

- **2026-11-13** — [Advancing science & engineering with Antigravity's /teamwork](https://research.google/blog/advancing-science-engineering-with-antigravitys-teamwork-feature/) — Google Research details /teamwork, a multi-agent Antigravity workflow pairing parallel exploration with automated "falsifiers" (Lean 4, test suites, simulators); highlights include a full Lean-4 proof of the Courtade–Kumar conjecture and a 20-30% faster Rust rewrite of libgav1.

- **2026-11-11** — [Using wearables to enable cardiovascular-kidney-metabolic (CKM) risk profiling for personalized coaching](https://research.google/blog/using-wearables-to-enable-cardiovascular-kidney-metabolic-ckm-risk-profiling-for-personalized-coaching/) — Google Research introduces SensorWM, a world model trained on 2.28M person-weeks of Fitbit data that simulates 12-week habit scenarios for a coachable health-age score and early CKM risk flagging; coaches preferred its plans 71.4% of the time in a blinded study.

- **2026-11-09** — [Exploring the world's languages with Language Explorer](https://research.google/blog/exploring-the-worlds-languages-with-language-explorer/) — Google Research (with Google DeepMind) launches Language Explorer, an interactive platform visualizing global linguistic diversity built on the open-source LinguaMeta dataset, anchoring a Berlin/Frankfurt museum exhibition.

## 2026-W45

- **2026-11-05** — [Detecting signs of hypertension using wearable sensors](https://research.google/blog/detecting-signs-of-hypertension-using-wearable-sensors/) — Google Research publishes AI-PPG-ACC-HTN, a smartwatch-based hypertension-screening model validated against 24-hour ambulatory blood pressure monitoring in a 196-participant study, informing a new blood-pressure-trends feature in the Google Health app.
- **2026-11-04** — [Agile Deliberation: How AI helps humans define the gray areas](https://research.google/blog/agile-deliberation-how-ai-helps-humans-define-the-gray-areas/) — Google Research introduces Agile Deliberation, an iterative-conversation framework for building image classifiers of subjective categories; outperforms zero-shot and manual-prompting baselines in 18 live user sessions.

## 2026-W44

- **2026-10-27** — [The Sleep framework: A new way for LLMs to retain knowledge in continual learning](https://research.google/blog/the-sleep-framework-a-new-way-for-llms-to-retain-knowledge-in-continual-learning) — Google Research introduces Sleep, alternating "wake" interaction with offline "sleep" consolidation into new MoE low-rank experts, reporting near-zero forgetting on continual translation and strong results on BABILong, SQuAD/CPT, and math reasoning vs. SFT/GRPO/SEAL baselines.

## 2026-W43

- **2026-10-23** — [Bringing foundational models to the front lines of TB screening](https://research.google/blog/bringing-foundational-models-to-the-front-lines-of-tb-screening/) — Google Research, Google for Health, and Nexus AI turn a chest-X-ray TB-screening algorithm (built on the open MedGemma model) into a certified diagnostic tool now active in ~40 facilities across six countries, 25,000+ radiographs evaluated, 3,000+ free screenings delivered.
- **2026-10-21** — [Empowering frontline maternal care with AI-assisted ultrasound](https://research.google/blog/empowering-frontline-maternal-care-with-ai-assisted-ultrasound/) — Google Research introduces an AI model estimating gestational age from "blind sweep" ultrasounds doable by non-sonographers, matching expert accuracy in a multi-center study (Chicago + Nairobi) published in JAMA Network Open.

## 2026-W42

- **2026-10-14** — [Research@ 2026: 10 ways we're amplifying human ingenuity](https://research.google/blog/research-2026-10-ways-were-amplifying-human-ingenuity/) — Google Research rounds up 10 updates from its Research@ 2026 event: Earth AI access expansion, multi-agent science tools, the public launch of Deep Review, a new Edge AI chip, TimesFM/TabFM, MedGemma, AMIE, Groundsource flood forecasting, Learning Interactives, and Play with Putty.
- **2026-10-14** — [Putting Earth AI to work: Geospatial agents for our planet's biggest challenges](https://research.google/blog/putting-earth-ai-to-work-geospatial-agents-for-our-planets-biggest-challenges/) — Google Research expands its experimental Geospatial Reasoning agent (Gemini + Earth AI models), publishing a technical report with two new benchmarks and real-world results from WHO, People in Need, GiveDirectly, WPP, and the Milken Institute.
- **2026-10-14** — [Analyzing technical documents with Deep Review](https://research.google/blog/analyzing-technical-documents-with-deep-review/) — Google Research publicly launches Deep Review, an agentic document-verification system that grew from a conference-paper review pilot (16,000+ manuscripts) to also cover legal and financial documents.

## 2026-W41

- **2026-10-07** — [Does better work always mean better workers?](https://research.google/blog/does-better-work-always-mean-better-workers/) — Google Research's 3-month field experiment with 133 patent lawyers at 11 IP firms finds AI-assisted drafting improved quality 0.34-0.38 SD, but only senior lawyers kept a gain (+0.45 SD) once the AI was removed; junior lawyers showed no average gain.
- **2026-10-06** — [Unlocking Earth AI's planetary geospatial foundation models for global public health](https://research.google/blog/earth-ais-planetary-geospatial-foundation-models-for-global-public-health/) — Google Research applies its Earth AI geospatial foundation models (the Population Dynamics Foundation Model) to global public-health workflows; five partner case studies show measurable gains in MMR-vaccination, dengue, and cholera-outbreak forecasting.
- **2026-10-05** — [Open and Emergent Problems in Agentic Privacy and Security: A Contextual Angle](https://research.google/blog/open-and-emergent-problems-in-agentic-privacy-and-security-a-contextual-angle/) — Google Research publishes a 50+-contributor workshop report proposing Contextual Integrity theory for agent design and standardized "Agent Gym" evaluation environments for agentic privacy/security.

## 2026-W40

- **2026-10-02** — [Toward provably private learning from federated data](https://research.google/blog/toward-provably-private-learning-from-federated-data/) — Google Research details a next-gen federated-learning system using Trusted Execution Environments and public transparency logs for externally-verifiable privacy guarantees, moving compute from devices to servers; deployed in Gboard for English/Japanese next-word prediction, cutting training time from 1-2 months per model.
- **2026-09-29** — [How Diffusion Controller unifies and simplifies AI image generation](https://research.google/blog/how-diffusion-controller-unifies-and-simplifies-ai-image-generation/) — Google Research introduces Diffusion Controller, a lightweight add-on network steering image generation toward better prompt alignment without modifying the base model; 90% win rate over baseline on Stable Diffusion v1.4, beats LoRA on Human Preference Score v2.

## 2026-W39

- **2026-09-24** — [Automating coherent long-form video generation](https://research.google/blog/coherent-long-form-video-generation/) — Google Research introduces a multi-agent orchestration framework (AI Video Co-Director, CANVAS, A²RD, VQQA) on top of Gemini/Veo that autonomously generates minutes-long, visually coherent video, scoring 81.4 on its new GenAD-Bench.

## 2026-W38

- **2026-09-18** — [MilleMiglia: A realistic instance generator for middle-mile logistics](https://research.google/blog/millemiglia-a-realistic-instance-generator-for-middle-mile-logistics/) — Google Research open-sources MilleMiglia, a C++ generator for realistic, privacy-preserving synthetic benchmarks of continental-scale middle-mile logistics, a domain starved of public datasets.
- **2026-09-17** — [The future of practice: Enabling teachers to create learning interactives with generative UI](https://research.google/blog/the-future-of-practice-enabling-teachers-to-create-learning-interactives-with-generative-ui/) — Google Research introduces a generative-UI system letting teachers create custom interactive STEM learning simulations from a stated objective, backed by a public library of 30+ vetted interactives.
- **2026-09-15** — [Bypassing inference bottlenecks: Accelerating complex AI search with Retrieve-for-Train](https://research.google/blog/bypassing-inference-bottlenecks-accelerating-complex-ai-search-with-retrieve-for-train/) — Google Research trains a compact 53.9M-parameter diffusion model offline to map queries directly to full search-result sets in one pass, a 12-20x speedup over autoregressive fan-out approaches.

## 2026-W37

- **2026-09-10** — [ToolGrad: Efficient tool-use dataset generation with textual "gradients"](https://research.google/blog/toolgrad-efficient-tool-use-dataset-generation-with-textual-gradients/) — Google Research introduces ToolGrad, an "answer-first" framework generating tool-use training data by building valid API workflows first, then matching queries; Gemma-3-12B fine-tuned on it scores 83.1, matching/exceeding Gemini 2.5-pro.

## 2026-W36

- **2026-09-03** — [A connectomics milestone: Mapping the complete male fruit fly brain](https://research.google/blog/a-connectomics-milestone-mapping-the-complete-male-fruit-fly-brain/) — Google Research and HHMI Janelia publish in Cell the first complete connectome of the male fruit fly brain (166,000 neurons, 125M synapses), reconstructed with AI flood-filling networks.
- **2026-09-03** — [Transfer learning for genomic prediction in underrepresented populations](https://research.google/blog/transfer-learning-for-genomic-prediction-in-underrepresented-populations/) — Google Research finds transfer learning from European genetic data helps genomic-risk prediction for other populations only up to ~15-40k target-cohort samples, after which population-specific models win.
- **2026-09-01** — [Mapping global methane emissions from space with deep learning](https://research.google/blog/mapping-global-methane-emissions-from-space-with-deep-learning/) — Google Research introduces MAPL-EMIT, a Swin-S-based deep-learning model detecting methane plumes from NASA EMIT hyperspectral satellite data at 84% accuracy, with the plume database, model, and inference library released on Earth Engine, Kaggle, and GitHub.
- **2026-08-31** — [TimesFM-3: A zero-shot foundation model for multivariate forecasting](https://research.google/blog/timesfm-3-a-zero-shot-foundation-model-for-multivariate-forecasting/) — Google Research releases TimesFM-3, a 330M-parameter forecasting foundation model with the family's first native multivariate support, topping Gift-Eval/FEV-Bench/Time benchmarks.

## 2026-W35

- **2026-08-27** — [Planetary prediction engine: Automating global models via Earth AI](https://research.google/blog/planetary-prediction-engine-automating-global-models-via-earth-ai/) — Google Research introduces PPE, an autonomous system automating geospatial-modeling workflows for public-health, food-security, and environmental predictions, cutting manual data-engineering from weeks to minutes.
- **2026-08-26** — [GlucoFM: Foundation model for continuous glucose monitoring](https://research.google/blog/glucofm-foundation-model-for-continuous-glucose-monitoring/) — Google Research introduces GlucoFM, a self-supervised dual-stream foundation model for CGM data, beating competing approaches by 5.8 PR-AUC points with strong cross-dataset transfer.
- **2026-08-25** — [AgentHands: Generating interactive hand gestures for spatially grounded agent conversations in XR](https://research.google/blog/agenthands-generating-interactive-hand-gestures-for-spatially-grounded-agent-conversations-in-xr/) — Google Research introduces AgentHands, an LLM-powered XR prototype synchronizing agent speech with hand gestures for spatially grounded guidance, showing statistically significant gains over speech-only baselines in a 12-person study.

## 2026-W34

- **2026-08-21** — [An AI tool for prioritizing candidate biomarkers from wearable sensor data](https://research.google/blog/an-ai-tool-for-prioritizing-candidate-biomarkers-from-wearable-sensor-data/) — Google Research introduces an AI tool that prioritizes candidate biomarkers derived from wearable sensor data.
- **2026-08-21** — [How mobility gives language models a deeper understanding of place](https://research.google/blog/how-mobility-gives-language-models-a-deeper-understanding-of-place/) — Google Research explores how human mobility data deepens language models' understanding of place.

- **2026-08-17** — [Seeing beyond BMI: Estimating cardiometabolic risk with smartphone imagery](https://research.google/blog/seeing-beyond-bmi-estimating-cardiometabolic-risk-with-smartphone-imagery/) — Google Research introduces PhotoScan, a deep-learning framework estimating body composition from smartphone photos to predict insulin resistance at near-DXA accuracy.

## 2026-W33

- **2026-08-12** — [Empty shelves or lost keys? Recall is the bottleneck for parametric factuality](https://research.google/blog/empty-shelves-or-lost-keys-recall-is-the-bottleneck-for-parametric-factuality/) — Google Research introduces "knowledge profiling," finding frontier LLMs encode 95-98% of facts but directly recall only 66-74% of them.
- **2026-08-11** — [Advancing AMIE towards expert-level audio-visual clinical consultations](https://research.google/blog/advancing-amie-towards-expert-level-audio-visual-clinical-consultations/) — Google Research extends AMIE to real-time video consultations, matching board-certified physicians in a 300-consultation randomized study.

## 2026-W31
