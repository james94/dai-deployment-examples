# Problem Statement - Java NiFi Data Pipeline for Driverless AI Model Deployment

## 1. Context

This project targets operational model inference inside Apache NiFi for industrial data processing workflows that require continuous ingestion, transformation, and scoring near the point of data generation. The backend application integrates Driverless AI MOJO2 Java runtime capabilities into NiFi through a custom processor packaged as a NAR extension. The deployment pattern is designed for a Cloudera-aligned dataflow environment, where NiFi serves as the execution backbone for predictable, governed processing at scale.

The solution supports both batch and real-time scoring modes using dedicated NiFi templates. In both modes, flow files are read from local input directories, enriched with schema context, scored through a custom Java processor, and persisted to prediction output directories. This architecture enables teams to apply ML inference through native NiFi orchestration primitives such as relationships, provenance, controller services, and record-aware serialization, rather than relying on disconnected external scripts.

## 2. Problem Definition

The core problem is to make Driverless AI model inference a first-class, production-safe capability inside NiFi data pipelines. Existing standard NiFi processors do not directly execute MOJO2 scoring pipelines in a way that preserves record semantics, schema fidelity, and robust flow lifecycle management. Without a custom processor, organizations face fragmented processing, weak observability, and operational complexity caused by external scoring services.

The required backend capability must accept tabular records, invoke a MOJO pipeline reliably, and return scored records into the same controlled NiFi flow with clear routing behavior. It must also support operational expectations for both high-volume batch runs and low-latency event scoring, while maintaining consistency in record format, error handling, and deployment repeatability.

## 3. Current-State Gaps

Several gaps in the current state block reliable ML deployment in NiFi without custom engineering:

- Native processor coverage gap: out-of-the-box NiFi components do not provide direct Driverless AI MOJO2 execution.
- Integration gap: model scoring must interoperate with RecordReaderFactory, RecordSetWriterFactory, and schema services, but no default component provides this end-to-end bridge.
- Serialization and type gap: conversions between NiFi record structures and MOJO frame structures require explicit type-safe mapping logic.
- Packaging and runtime gap: deployment requires NAR build, classloading compatibility, and explicit runtime library alignment with NiFi and Java versions.
- Flow governance gap: scoring must emit output through managed success, failure, and original relationships to preserve auditability and operational trust.

These limitations create a risk of ad hoc inference execution patterns that are difficult to scale, troubleshoot, and maintain.

## 4. Scope

In scope:

- Java backend processor behavior for MOJO pipeline loading, record ingestion, transformation, scoring, and record output.
- NiFi flow integration using record controller services, schema registry, and CSV serialization services.
- Template-driven batch and real-time deployment paths based on dedicated flow definitions.
- Operational flow behavior for relationship routing, provenance updates, and output persistence.
- Build and deployment workflow from Java source to NAR artifact and runtime activation in NiFi.

Out of scope:

- Model training, feature engineering, and experiment lifecycle in Driverless AI.
- Front-end/UI redesign beyond standard NiFi interface usage.
- Enterprise orchestration concerns outside the NiFi runtime and required infrastructure setup.

## 5. Constraints and Quality Requirements

The backend must satisfy the following constraints and quality attributes:

- Reliability: processor scheduling, model loading, and record scoring must remain stable across restarts and repeated executions.
- Determinism: output record schema and type handling must be consistent for equivalent inputs.
- Observability: provenance updates, record counts, and relationship routing must provide transparent operational diagnostics.
- Performance: real-time pipelines must support low-latency single-row scoring, while batch pipelines must process multi-row datasets efficiently.
- Maintainability: the Java/NAR codebase and deployment process must be repeatable for upgrades and environment changes.
- Compatibility: implementation must align with NiFi 1.11.4 runtime behaviors, Java 8 constraints, and MOJO runtime library expectations.
- Security assumptions: license keys and environment-level secrets must be handled as protected operational inputs.

## 6. Risks

Primary risks include:

- NAR or classloader incompatibilities that prevent processor registration or stable execution.
- Controller service misconfiguration, including schema registry bindings and reader/writer selection mismatches.
- Data contract drift where incoming records diverge from model feature expectations.
- Type conversion edge cases causing malformed outputs or runtime exceptions during frame and record translation.
- Incorrect relationship routing that results in dropped records, hidden failures, or duplicate handling.
- Dependency version drift between NiFi, Java runtime, and MOJO libraries that introduces non-deterministic behavior.

## 7. Success Criteria

The project is successful when the custom Java processor enables consistent Driverless AI scoring as an integrated NiFi backend capability across batch and real-time flows. Success is measured by:

- Successful runtime execution of both batch and real-time templates without manual workaround steps.
- Accurate scored output persisted to the configured prediction directories for each flow mode.
- Stable routing semantics where success, failure, and original paths behave as designed.
- Consistent record schema and serialization quality across repeated runs.
- Reproducible build and deployment from source code through NAR packaging to active NiFi runtime usage.
- Actionable observability through provenance and flow metadata that supports production troubleshooting.

## 8. Assumptions and Non-Goals

Assumptions:

- The runtime environment provides valid Driverless AI licensing, compatible Java and NiFi versions, and accessible MOJO artifacts.
- Input data is available in expected tabular formats and can be processed by configured reader and schema services.
- Operators follow documented setup and deployment procedures for NAR installation and template execution.

Non-Goals:

- Improving model accuracy or retraining model artifacts.
- Replacing NiFi with an alternative orchestration platform.
- Building a generalized ML platform abstraction beyond this NiFi and MOJO deployment use case.
