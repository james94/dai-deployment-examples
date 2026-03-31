# Prompt for GitHub Copilot: Write Problem Statement

Use the prompt below with GitHub Copilot to generate a high-quality problem statement for this project.

## Copilot Prompt

You are a senior backend architect and technical writer. Create a rigorous Problem Statement document for a Java-based Apache Flink data pipeline that deploys Driverless AI models using the MOJO2 Java Runtime API, with optional Kafka publishing for real-time predictions.

Project context to use:
- The system deploys Driverless AI MOJO scoring in Apache Flink as a Cloudera Data Flow integration point (CSA/Flink context).
- Runtime target is Ubuntu 18.04 EC2 and local single-node development-style cluster setup.
- Core model execution is implemented with a custom Flink RichMapFunction:
	- `DaiMojoTransform`
- Supporting pipeline classes include:
	- `BatchPredHydCoolCond`
	- `RealTimePredHydCoolCond`
	- `RealTimePredHydCoolCondKafka`
	- `FilterHeader`
	- `AddKeyToPrediction`
- The transform loads `pipeline.mojo` via `MojoPipelineService`, converts CSV row strings into MOJO input frames, executes `model.transform`, and serializes prediction rows back to strings.
- Batch mode reads a CSV file, filters out header lines, scores rows, prepends prediction headers, and prints/scans output in Flink job logs.
- Real-time mode reads per-row files, scores stream records, prepends prediction headers, and emits stream output.
- Kafka mode sends real-time predictions to a Kafka topic using `FlinkKafkaProducer`, with runtime args for topic and broker connectivity.
- Operational setup includes model artifact transfer (`mojo.zip`), Java/Maven dependency setup, Driverless AI license configuration, Flink cluster startup, and optional Kafka/ZooKeeper startup.

What the Problem Statement must cover:
1. Business and operational need:
- Why streaming and batch ML inference are needed within Flink data pipelines instead of disconnected offline scoring.
- Why near-real-time prediction and optional Kafka publication are important for downstream consumers and event-driven systems.

2. Technical gap in current state:
- Native Flink operators do not directly provide Driverless AI MOJO2 scoring logic.
- Need for a reusable model-scoring transform that handles model loading, row parsing, and prediction formatting.
- Need for unified handling of batch, stream, and Kafka sink variants without fragmented code paths.

3. Core engineering challenge:
- Building a reliable string/CSV-to-MOJO-frame conversion and back to prediction records.
- Maintaining schema consistency between model output columns and emitted prediction headers.
- Handling header filtering, single-row real-time ingestion, and batch row processing correctly.
- Ensuring fault-tolerant stream execution and robust sink behavior when publishing to Kafka.

4. Scope boundaries:
- In scope: backend Flink job logic, custom RichMapFunction behavior, MOJO model runtime integration, and Kafka sink integration.
- Out of scope: model training lifecycle, UI/dashboard work, and enterprise platform governance beyond this deployment.

5. Constraints and quality requirements:
- Reliability under job restarts and repeated batch/stream executions.
- Deterministic prediction formatting and output-header alignment.
- Performance expectations for both batch throughput and low-latency stream scoring.
- Maintainability of Java/Flink project packaging and reproducible deployment commands.
- Security assumptions around Driverless AI license handling and environment-level runtime configuration.

6. Risks and failure modes:
- Runtime dependency mismatch across Flink, Java, and MOJO runtime libraries.
- Input data format drift (header presence, column order, malformed rows) leading to scoring errors.
- Model artifact or license configuration issues preventing pipeline startup.
- Kafka connectivity or topic configuration failures causing sink delivery issues.
- Operational misconfiguration in command-line parameters or filesystem paths.

7. Success criteria:
- Successful execution of batch and real-time Flink jobs with valid prediction outputs.
- Successful optional Kafka publication of real-time predictions to configured topics.
- Reproducible end-to-end workflow from setup to job submission to output verification.
- Observable and diagnosable pipeline behavior via Flink job/task logs.

Writing requirements:
- Write in professional engineering language with concise but concrete detail.
- Keep the output between 500 and 900 words.
- Use section headings.
- Do not include implementation code.
- Do not include marketing language.
- Include a final section named Assumptions and Non-Goals.

Output format:
- Title: Problem Statement - Java Flink and Kafka Data Pipeline for Driverless AI Model Deployment
- Sections in this order:
	1. Context
	2. Problem Definition
	3. Current-State Gaps
	4. Scope
	5. Constraints and Quality Requirements
	6. Risks
	7. Success Criteria
	8. Assumptions and Non-Goals
