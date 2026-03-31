# Problem Statement - Java Flink and Kafka Data Pipeline for Driverless AI Model Deployment

## 1. Context

This project addresses the operational need to run machine learning inference inside a Java-native stream and batch processing stack, using Apache Flink as the execution engine and Apache Kafka as an optional downstream event sink. The deployment target is a Driverless AI MOJO Scoring Pipeline executed through the MOJO2 Java Runtime API, integrated into custom Flink jobs rather than external scoring services. The implementation is positioned as a Cloudera Data Flow integration pattern in a streaming analytics context, where near-real-time model outputs must be produced and consumed with predictable latency.

The application supports three runtime modes: batch scoring, real-time scoring, and real-time scoring with Kafka publication. A shared custom transform class (`DaiMojoTransform`) handles model loading and prediction logic, while job-level classes orchestrate ingestion paths and sinks. For batch execution, CSV input is read from file, header rows are filtered, predictions are generated, and output is surfaced through Flink job output. For real-time execution, per-row data is consumed as a stream and transformed continuously. For event-driven integration, keyed prediction payloads are emitted to Kafka using `FlinkKafkaProducer`.

## 2. Problem Definition

The core problem is to operationalize Driverless AI inference within Flink pipelines in a way that is reusable, deterministic, and deployable across batch and stream workloads, while preserving compatibility with optional Kafka-based distribution. Native Flink operators do not provide direct MOJO2 scoring behavior or out-of-the-box model-specific record conversion logic. Without a custom scoring layer, teams are forced to split inference into external services or ad hoc scripts, increasing latency, coupling, and operational fragility.

The backend system must ingest tabular sensor data, normalize and transform each record into MOJO-compatible input frames, execute model scoring consistently, and emit prediction records in a format suitable for both human validation and machine consumption. It must also support environment setup realities: model artifact transfer, Java runtime dependencies, license file handling, and repeatable job submission for local cluster execution.

## 3. Current-State Gaps

Current-state limitations create several engineering gaps:

- Flink does not natively implement Driverless AI MOJO scoring operators, requiring custom model transform logic.
- Input data handling differs by mode (header-bearing batch files versus per-row real-time files), creating inconsistency risk if not centrally managed.
- Model I/O conversion from CSV string rows to MOJO frames and back to serialized predictions requires explicit implementation and type-safe assumptions.
- Batch, stream, and Kafka sink paths can diverge without a unified transform abstraction, increasing maintenance overhead.
- Deployment reliability depends on correct runtime dependencies (Flink, Java, MOJO runtime, license configuration), which are failure-prone when handled manually.
- Kafka sink behavior requires strict runtime parameter and connectivity configuration, introducing delivery and operability risks.

These gaps prevent straightforward production adoption unless the pipeline is designed as a coherent backend application rather than a collection of isolated jobs.

## 4. Scope

In scope:

- Java backend Flink job implementation for batch, stream, and stream-to-Kafka scoring.
- Shared model transform behavior for loading `pipeline.mojo`, scoring records, and serializing prediction outputs.
- Input preprocessing logic including optional header filtering for batch data.
- Prediction post-processing and key enrichment for Kafka publication.
- Operational execution flow from environment setup through job compilation and submission.

Out of scope:

- Model training, feature engineering, and experiment lifecycle in Driverless AI.
- UI/dashboard implementation beyond existing Flink and Kafka operational interfaces.
- Multi-region or enterprise-scale platform governance not required for this deployment pattern.

## 5. Constraints and Quality Requirements

The solution must satisfy the following requirements:

- Reliability: jobs must execute repeatedly without inconsistent model initialization or scoring failures across normal restarts.
- Determinism: prediction formatting and output header alignment must remain stable across runs and modes.
- Performance: batch jobs must process multiple records efficiently; streaming jobs must provide low-latency per-record inference.
- Maintainability: shared transformation logic should reduce duplication and simplify extension across sink variants.
- Compatibility: implementation must align with Java/Flink runtime versions and MOJO2 library expectations.
- Deployability: build and run commands must remain reproducible from source to compiled JAR to cluster execution.
- Security assumptions: license file handling and runtime environment variables must be managed without embedding sensitive material in code.

## 6. Risks

Primary risks include:

- Runtime dependency drift among Flink, Java, and MOJO runtime components causing classloading or execution failures.
- Incorrect file path, model artifact, or license configuration preventing model load in transform initialization.
- CSV input variability (unexpected headers, column order changes, malformed rows) causing scoring errors.
- Divergent behavior across batch and streaming pipelines if transformation and formatting logic are not consistently reused.
- Kafka configuration or connectivity issues (topic, brokers, ZooKeeper/cluster settings) leading to sink delivery failures.
- Operational command or parameter misconfiguration during job submission leading to silent misrouting or no output.

## 7. Success Criteria

The project is successful when the backend consistently executes Driverless AI scoring within Flink and optionally delivers predictions to Kafka with a reproducible deployment workflow. Success is measured by:

- Successful execution of batch and real-time Flink jobs using the same MOJO model artifact.
- Correct prediction outputs that include expected model output columns and stable formatting.
- Verified Kafka topic publication in the Kafka-enabled real-time path.
- Repeatable end-to-end setup and execution from environment preparation through `mvn clean install` and job submission.
- Clear operational observability via Flink job status, task logs, and output inspection mechanisms.
- Reduced engineering overhead through reuse of shared transform logic across pipeline variants.

## 8. Assumptions and Non-Goals

Assumptions:

- Required runtime artifacts are available: `pipeline.mojo`, valid Driverless AI license file, and compatible Java/Flink dependencies.
- Input datasets are supplied in expected CSV-compatible formats for batch and per-record streaming use cases.
- Kafka infrastructure is reachable and correctly configured when Kafka sink mode is enabled.

Non-Goals:

- Improving predictive model quality or retraining model artifacts.
- Replacing Flink or Kafka with alternative frameworks.
- Building a generalized MLOps platform beyond this scoped Flink and Kafka inference deployment application.
