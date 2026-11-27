# Complete Software and Technical Project Portfolio
**Carolina Gebler Crovador | Updated 27 November 2026**

This catalog includes my identifiable software products, public code, private prototypes, technical methods and AI benchmark work. It distinguishes working code, concepts, training exercises and confidential client assignments. Private code and client deliverables are not publicly accessible.

> **Dated public project record — 27 November 2026.** This page records the author's public descriptions of independent products, demos, technical workstreams and professional experience as of this date. The public GitHub commit history provides a dateable record of publication; it does not, by itself, establish legal ownership, inventorship, exclusivity or priority. No client-owned code, confidential benchmark instructions, hidden tests, internal solutions, credentials or unpublished commercial information are being released by this catalog.

**Public code vs. private work:** The independently publishable source is linked below; a private product may have a separately created, synthetic public demo. Describing professional client work is not a claim to own or publicly release the client's task materials.

## 1. Public open-source software

### Python LLM Evaluation Framework
**Status:** Public Python reference implementation  
**Repository:** https://github.com/carolinagebler/python-llm-evaluation-framework

Self-contained, criterion-based LLM output evaluation with JSONL input, per-criterion scoring, required/forbidden text checks, JSON field validation, tests, GitHub Actions and a CLI. Includes a fully fictional financial-analysis example with leverage, working capital, cash flow, EBITDA normalization and a 100-point expert-review rubric. **Limit:** deterministic text matching is not a semantic LLM judge.

### ForestryStock
**Status:** Public Python prototype  
**Repository:** https://github.com/carolinagebler/ForestryStock

CLI for simulated eucalyptus inventory records. Loads/validates stand and harvest-event CSVs; reports compartment and region summaries, executed harvest areas and event counts. Includes Python tests, synthetic fixtures and JSON output. **Limit:** physical timber volumes and boundary material reconciliation are planned but not implemented in this public version.

### Tikytos Adventure — Engine demonstration
**Status:** Public, standalone JavaScript reference demo  
**Repository:** https://github.com/carolinagebler/tikytos-engine-demo

A compact, independently authored demonstration of selected progression, inventory and mission-state mechanics, with synthetic inputs and automated tests. It is not the full private multiplayer/PWA/mobile game, and contains no private assets, music, server configurations or original client data.

### NEXO Corporate — Evidence reconciliation demonstration
**Status:** Public, standalone Python reference demo  
**Repository:** https://github.com/carolinagebler/nexo-evidence-demo

A synthetic evidence-metadata reconciliation demonstration with dated events, document references, human-review flags and unit tests. It is not the private NEXO application, a deployed legal service or an integration with real courts, and contains no actual legal documents.

## 2. Original private software products and applications

### PANDA Tower
**Stack:** React Native, Expo, TypeScript, Android/Health Connect, local storage.  
**Status:** Private development, v0.7.1 snapshot.

Mobile decision-support product combining user-reported conditions, contextual information and selected device data. Modules include Tower dashboards, early-signals analysis, Flight Plan/calendar-linked planning, local rule-based HOLIS guidance, Check-in, guided resting measurements, History, Food Diary, Vault, Profile and Settings. The domain/state engines are independently testable TypeScript modules. The project has versioned development snapshots and internal tests. **Limits:** not clinically validated; sensitive-data encryption, secure authentication and certain sync/device tests remain to be completed; no live generative-AI backend claimed.

### Tikytos Adventure
**Stack:** JavaScript, browser/PWA, PeerJS/WebRTC, Capacitor.  
**Status:** Private game-development packages, with v0.3–v0.6 builds.

Original multiplayer adventure with nine sequential levels across three environments, shared inventories, mission pickups, upgrades, a boss encounter and player/AI companion roles. Includes desktop controls, mobile virtual joystick and action buttons, Portuguese/English language switcher, responsive landscape orientation, service worker/PWA support and Android/iOS build scripts. Local artifacts include desktop/web and mobile releases plus testing scripts. No app-store launch is asserted. Third-party media and networking configurations require audit before publication. A deliberately separate, synthetic [public engine demonstration](https://github.com/carolinagebler/tikytos-engine-demo) is available; the private game source is not publicly released.

### Black Eagle
**Stack:** Python, HTML, JavaScript and structured financial records.  
**Status:** Private personal-finance application.

Local dashboard and data/reconciliation workflows, including financial document upload, OFX and other statement import experiments, transaction matching, user-reviewed exceptions, synchronization utilities, audit/status checks and many internal iterations. **Critical boundary:** the working folder includes real financial documents, account records and backups. Its code and data must not be copied directly into a public repo. Any release must be recreated with entirely synthetic financial fixtures.

### NEXO Corporate — Legal Intelligence
**Stack:** Interactive JavaScript/HTML/CSS prototype; Python exploratory tooling and tests.  
**Status:** Prototype and implementation design, not a production legal service.

A corporate legal monitoring and decision-support concept. The local project contains an interactive browser demo with fictional records, API outline, Python readiness/import/reconciliation utilities, tests, user-experience previews, architecture, security and integration specifications. It explores evidence provenance, case identifiers, human review, approvals, entity separation and financial/legal exposure. **Limits:** no verified live court integration, production tenant isolation, deployed AI backend or legal-advice function. Prototype data are fictitious; private feedback and any real documents remain excluded. A deliberately separate [public evidence-reconciliation demonstration](https://github.com/carolinagebler/nexo-evidence-demo) is available; it does not expose the private application.

### NEXO Law
**Status:** Future product variant, planning only.

Planned legal-office-specific product concept. The folder currently contains high-level planning notes; independent production code is not claimed. Related active prototype work is in NEXO Corporate.

### Supporting code and internal tools
The private product folders also contain Python data-cleanup utilities, UI smoke tests, version backups, launchers, import validators, build helpers and local debugging scripts. These are components of PANDA Tower, Tikytos, Black Eagle and NEXO, not exaggerated into separate launched products.

## 3. Coding-agent benchmark engineering and evaluations (confidential work)

### G2i / BenchPress — Software-engineering tasks and evaluation auditing (2026)
Engineering task definition, codebase inspection, reproducible tests, baseline/reference behavior review, model-run analysis, difficulty calibration and grading fairness investigation.

Representative public codebases studied: **Formance Ledger** (capital holds, consistency), **Apache Fineract** (repayment rescheduling), **Open TMS** (detention billing), **Apache OFBiz** (rental closure, milestone billing), **OpenELD** (duty audit), **pvlib** (multi-inverter forecasting), **MiningPy** (domain/validation work), and other enterprise/scientific repositories.

My contribution was benchmark design and technical auditing. This is **not** a claim of upstream repository maintenance, merged pull requests, accepted task publication or ownership of third-party source code. Internal prompts, golden fixes, hidden tests and run exports are not public.

### Handshake Project Insight — AI-agent task and rubric engineering (2026)
Expert-level evaluations across trade finance, escrow, logistics, aviation, marketing/compliance, insurance/claims and business operations. Work includes evidence traceability, scenario constraints, expected outcomes, task/rubric checks and analysis of failures. Client-specific materials remain confidential.

### Handshake Project Insight Scientific (2026)
Domain-grounded scientific evaluation including eucalyptus resource forecasting, physical inventory consistency, atmospheric/air-quality analysis and orbital/physics reasoning. Emphasis on reproducible calculations, domain assumptions, explicit tolerances, deterministic checks and test validity. Does not imply academic publications or publicly released scientific benchmarks.

### Handshake supplementary evaluation work
Other private tasks include structured evaluations and reviews across technical and business domains. Only high-level methodology can be published, not client test content.

### Alignerr evaluation projects — ForestryStock and ValleyFlow
Local assessment and evaluation artifacts exist for ForestryStock and ValleyFlow. Only the separately created public synthetic-data ForestryStock demonstration is publicly linked. Assessment prompts, trajectories and model responses are not distributed.

### Terminal-Bench task workspaces
Six **private** GitHub repositories under logistics, supply chain, marketing and compliance contain Terminal-Bench task templates and working materials. They should not be presented as six completed independent software products, nor made public without confirming client terms.

## 4. Sector-based engineering, decision systems and analytical workflows

The following are technology-informed projects and professional workstreams. Where there is no separately verified code repository or deployed product, I identify them as methods, systems design or domain expertise.

### Financial project approval and investment analysis
Evidence-backed screening and quantitative reasoning using cash flow, XIRR, DSCR, financial statements, debt capacity, guarantees, risk and investment criteria. Synthetic evaluation code is included in the Python LLM Evaluation Framework.

### International trade and commodities workflows
Complex pricing, logistics, Incoterms, documentary credits, guarantees, escrow, counterparty onboarding, commodity quality/quantity and cross-border controls. Used as domain expertise for real operations and AI benchmark scenarios; not represented as a public trading platform.

### Aviation technical sourcing and import economics
Rotorcraft/aircraft technical procurement, release documentation, life-limited parts, traceability, supplier qualification, eligibility and import-tax/commercial pricing analysis. These are technical-commercial processes, not an open-source airworthiness system.

### AI data operations, quality control and multimodal programs
Program design for contributor onboarding, structured collection, labeling/QA, written instructions, privacy and evidence traceability. This is not claimed as a published dataset or deployed annotation platform.

### Logistics, compliance and marketing evaluations
Domain tasks addressing operational exceptions, documentary evidence, source consistency, approval logic, shipping/transport rules and measurable outcomes.

### Forestry GIS, resource inventory and remote sensing
Analytical engineering involving geographic information systems (ArcGIS/QGIS), land use, forest resources, forecasting and spatial decision support. Industrial and client data remain private.

## 5. AI engineering and Python training archive

Coursework and exercises in a local archive span statistical modeling, regression, trees, random forests, KNN, clustering, PCA, AutoML, imbalanced data, neural networks, CNNs, LSTMs, autoencoders, anomaly detection, NLP, explainable AI, genetic algorithms, optimization, time series and fuzzy logic.

**These are training exercises, not equivalent to independent commercial deployments.** Instructor materials, third-party assets and course datasets have not been copied to public GitHub; independently authored notebooks may be released after license and provenance review.

## 6. Methods and tools

Python, TypeScript, JavaScript; Git and GitHub; Linux CLI; JSON and JSONL; testing and CI workflows; Docker-based benchmark environments; React Native, Expo, browser/PWA development; deterministic validation, rubrics, evidence provenance, numerical modeling and domain-driven evaluation; ArcGIS and QGIS.

## Public record of independent products and client-work boundaries — 27 November 2026

The independently developed products covered by this record are PANDA Tower, Tikytos Adventure, Black Eagle, NEXO Corporate and the planned NEXO Law variant, alongside original public educational/demo projects such as ForestryStock, Python LLM Evaluation Framework, the Tikytos engine demonstration and the NEXO evidence demonstration. Each is described above with its actual implementation and release status. A product description is not a representation that source code is public, deployed, independently certified or commercially launched.

BenchPress/G2i, Handshake/Insight, Alignerr and Terminal-Bench engagements are listed **only as experience domains**, not as public releases or assertions of ownership of employer/client problems, task prompts, hidden verification logic, reference patches, run artifacts or solutions. Independent domain knowledge can be demonstrated using newly written synthetic examples, but not by uploading confidential task packs or changing a private repository's visibility.

This record is a public snapshot of the author's stated projects and does not constitute patent filing, copyright registration, employment-contract clearance or legal ownership adjudication. Publishing details of a genuinely novel invention may affect trade-secret or patent options; sensitive implementation details remain private.

## Publication and confidentiality policy

Public releases use synthetic data, reproducible tests, explicit licenses and clear limitations. Never publish bank statements, case files, medical information, secrets, raw user uploads, unreleased licensed media, proprietary evaluation rubrics, client golden patches or internal task materials. Existing private repositories remain private until individually reviewed and authorized for release.
