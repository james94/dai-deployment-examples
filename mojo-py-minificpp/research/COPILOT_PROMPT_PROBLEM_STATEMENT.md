# Prompt for GitHub Copilot: Write Problem Statement

Use the prompt below with GitHub Copilot to generate a high-quality problem statement for this project.

## Copilot Prompt

You are a senior systems architect and technical writer. Create a rigorous Problem Statement document for a backend application project that deploys Driverless AI models at the edge using Apache MiNiFi C++ with Python processor extensions.

Project context to use:
- The system deploys a Driverless AI MOJO Scoring Pipeline (MOJO2 runtime) inside a MiNiFi C++ data flow managed by Cloudera Edge Management (CEM), including EFM and NiFi Registry.
- Runtime target is an edge-like Ubuntu environment (documented with Ubuntu 18.04 EC2 setup).
- Core custom processor path is based on MiNiFi Python processor integration and includes:
	- ExecuteDaiMojoScoringPipeline.py
	- ExecuteDaiPspBatchScoring.py
	- ExecuteDaiPspRealTimeScoring.py
- The processing pattern is FlowFile-driven:
	- Input data enters via GetFile.
	- Custom Python processor performs inference.
	- Predictions are transformed/logged/renamed and written out via PutFile.
- The system supports both real-time and batch scoring:
	- Real-time: single-row/single-event inference behavior.
	- Batch: multi-row tabular inference behavior.
- Processor logic includes metadata propagation (for example prediction-related FlowFile attributes and scoring counts) for observability and downstream routing.
- MiNiFi C2/EFM integration and manifest registration are operational concerns, including custom processor discoverability in EFM.

What the Problem Statement must cover:
1. Business and operational need:
- Why edge inference is needed instead of cloud-only scoring.
- Why model execution must run in a constrained, intermittently connected edge dataflow runtime.

2. Technical gap in current state:
- Native MiNiFi C++ flow design alone does not provide direct Driverless AI MOJO2 scoring capability.
- Need for Python bridge layer to execute scoring logic while preserving MiNiFi flow semantics.
- Need for maintainable deployment and registration of custom processors and manifests.

3. Core engineering challenge:
- Designing a reliable C++-hosted, Python-extended inference pipeline that handles both batch and real-time payloads.
- Ensuring deterministic data schema handling, prediction output formatting, and metadata enrichment.
- Maintaining throughput, fault isolation, and clear failure handling within flow relationships.

4. Scope boundaries:
- In scope: backend pipeline, processor behavior, deployment integration with CEM components, and edge inference data handling.
- Out of scope: UI feature design, model training lifecycle, and non-edge cloud orchestration beyond required endpoints.

5. Quality attributes and constraints:
- Reliability and restart resilience.
- Observability through logs and FlowFile attributes.
- Performance expectations for near-real-time scoring and scalable batch throughput.
- Security and credential handling assumptions for license-protected and subscription-protected components.
- Environment/dependency constraints (MOJO runtime wheel, Python packages, and MiNiFi processor directories).

6. Risks and failure modes:
- Processor registration/manifests not visible in EFM.
- Runtime dependency mismatch (Python/runtime/package versions).
- Schema drift between incoming data and expected model features.
- Data loss or misrouting during flow transitions.

7. Success criteria:
- Clear statement of what a successful backend deployment achieves operationally.
- Measurable outcomes for inference correctness, processing continuity, and maintainability.

Writing requirements:
- Write in professional engineering language with concise but concrete detail.
- Keep the output between 500 and 900 words.
- Use section headings.
- Do not include implementation code.
- Do not include marketing language.
- Include a final section named Assumptions and Non-Goals.

Output format:
- Title: Problem Statement - C++ Python Binding MiNiFi Edge Data Pipeline for Driverless AI Model Deployment
- Sections in this order:
	1. Context
	2. Problem Definition
	3. Current-State Gaps
	4. Scope
	5. Constraints and Quality Requirements
	6. Risks
	7. Success Criteria
	8. Assumptions and Non-Goals
