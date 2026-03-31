# Problem Statement - C++ Python Binding MiNiFi Edge Data Pipeline for Driverless AI Model Deployment

## 1. Context

This project addresses edge inference deployment for Driverless AI models in environments where centralized cloud scoring is either too slow, too costly, or not consistently available. The backend architecture uses Apache MiNiFi C++ as the edge dataflow runtime and integrates custom Python processors to execute Driverless AI MOJO scoring logic. Flow orchestration and lifecycle management are handled through Cloudera Edge Management components, specifically Edge Flow Manager (EFM) and NiFi Registry.

The deployment pattern is FlowFile-centric and operationally practical for edge data handling: data is collected at the edge, transformed as needed, scored by a custom processor, then routed to output sinks for downstream analytics or control decisions. The system must support both single-event, low-latency scoring and multi-row batch scoring from tabular inputs. This dual-mode behavior is expected to run under constrained infrastructure conditions, including finite compute, memory, storage, and intermittent network connectivity to management planes.

## 2. Problem Definition

The core problem is how to operationalize Driverless AI model inference at the edge within a production-manageable MiNiFi C++ dataflow, while preserving reliability, observability, and maintainability. Native MiNiFi C++ processors alone do not provide direct support for Driverless AI MOJO2 scoring pipeline execution. As a result, the project requires a robust C++-hosted Python extension approach that can execute model scoring consistently across real-time and batch workloads.

The backend must normalize incoming tabular payloads, align feature headers with model expectations, produce structured prediction outputs, and emit metadata for downstream monitoring and routing. It must also remain compatible with EFM deployment workflows, NiFi Registry versioning patterns, and agent manifest constraints that determine whether custom processors are discoverable and usable in managed edge flows.

## 3. Current-State Gaps

The current state reveals several technical gaps that prevent straightforward edge model deployment:

- MiNiFi C++ lacks native Driverless AI MOJO2 scoring capability, creating a runtime functionality gap.
- Model execution requires Python dependencies and a MOJO runtime wheel, introducing dependency-coupling and version-compatibility risk.
- Custom processor registration is sensitive to manifest content and agent-class association, which can block processor visibility in EFM and stall flow design.
- Schema mismatches between incoming flow content and expected model features can degrade inference correctness unless explicitly handled.
- Operational metadata is available but must be consistently propagated to ensure confidence in scored outputs, row-level accountability, and downstream traceability.

These gaps create an integration burden: teams must bridge low-level runtime details, data contract expectations, and control-plane operability without breaking edge flow continuity.

## 4. Scope

In scope:

- Backend edge data pipeline behavior implemented through MiNiFi C++ flows plus custom Python scoring processors.
- Support for both real-time and batch scoring paths over tabular FlowFile content.
- Processor-level responsibilities: input parsing, feature alignment, score execution, output serialization, and prediction metadata enrichment.
- Deployment and management integration with EFM, NiFi Registry, and MiNiFi C2 connectivity.
- Operational readiness concerns related to startup, registration, and dataflow publish/deploy procedures.

Out of scope:

- Frontend or dashboard product design beyond required operational UIs already provided by EFM and NiFi Registry.
- Model training, feature engineering lifecycle, or experiment management inside Driverless AI.
- Broad cloud orchestration strategy beyond required edge-to-management communication endpoints.

## 5. Constraints and Quality Requirements

The solution must satisfy the following constraints and quality attributes:

- Reliability: edge agent and scoring path must recover from restarts and continue processing without silent data loss.
- Determinism: input schema reconciliation and prediction output formatting must be consistent across runs.
- Observability: logs and FlowFile attributes must expose scoring metadata, processing counts, and context needed for root-cause analysis.
- Performance: real-time flow should support near-immediate inference response, while batch flow should scale to larger tabular payloads without unacceptable delay.
- Security and access assumptions: Cloudera subscription-gated artifacts, Driverless AI licensing artifacts, and host credentials must be handled as protected operational inputs.
- Environment compatibility: runtime requires a specific set of Python packages, MOJO runtime wheel availability, and correct MiNiFi Python processor directory configuration.
- Manageability: processor discoverability in EFM and stable manifest registration are mandatory for repeatable deployment.

## 6. Risks

Key risks include:

- Processor discoverability failures caused by stale or incompatible agent manifest definitions.
- Dependency drift across Python, package versions, and runtime binaries, resulting in scoring failures at trigger time.
- Input schema drift from data producers that silently changes column order or names, causing incorrect predictions.
- Throughput bottlenecks if processor execution and flow scheduling are not tuned for workload profile.
- Edge storage pressure leading to queue growth or repository stress during network outages.
- Operational misconfiguration in C2 endpoints, agent class identifiers, or publish workflows that blocks flow updates.
- Incomplete metadata propagation that reduces auditability and undermines trust in deployment outcomes.

## 7. Success Criteria

The project is successful when it reliably deploys and runs Driverless AI scoring at the edge through a managed MiNiFi C++ pipeline, with predictable behavior across real-time and batch modes. Success is measured by:

- Correct and repeatable inference outputs for representative edge inputs.
- Stable execution of custom processors in deployed flows without manual rework per release.
- Verified processor availability in EFM for the intended agent class.
- Continuous flow operation under expected restart and transient connectivity conditions.
- Actionable operational telemetry through logs and FlowFile attributes for troubleshooting and governance.
- Maintainable deployment runbook alignment between setup, manifest management, and flow publication.

## 8. Assumptions and Non-Goals

Assumptions:

- Edge hosts can run the required MiNiFi C++ and Python runtime stack.
- Required licenses and restricted artifacts are available during setup and updates.
- Input data remains tabular and can be normalized to model-required feature names.

Non-Goals:

- Redesigning MiNiFi core internals or replacing EFM/NiFi Registry control-plane components.
- Defining enterprise-wide MLOps governance beyond this deployment surface.
- Optimizing model quality metrics, which are owned by upstream model development workflows.
