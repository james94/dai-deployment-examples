# Prompt for GitHub Copilot: Write Problem Statement

Use the prompt below with GitHub Copilot to generate a high-quality problem statement for this project.

## Copilot Prompt

You are a senior backend architect and technical writer. Create a rigorous Problem Statement document for a Java-based Apache NiFi backend application that deploys Driverless AI models using the MOJO2 Java Runtime API and a custom NiFi processor.

Project context to use:
- The system deploys Driverless AI MOJO scoring in Apache NiFi (Cloudera Data Flow / Cloudera Flow Management integration context).
- Runtime environment is documented for Ubuntu 18.04 EC2 and includes NiFi 1.11.4, Java 8, and Maven build tooling.
- The custom processor is implemented in Java as:
	- org.apache.nifi.processors.daimojo.record.ExecuteDaiMojoScoringPipeline
- The custom processor is packaged as a NAR and loaded into NiFi lib for runtime use.
- The processor uses Record-oriented NiFi APIs:
	- RecordReaderFactory and RecordSetWriterFactory controller services
	- CSVReader, CSVRecordSetWriter, and AvroSchemaRegistry integration
	- Record schema conversion from MOJO output metadata
- The processor loads pipeline.mojo on schedule, transforms incoming records through MojoPipeline, and writes scored records to a new FlowFile.
- Processor relationships include success, failure, and original, with failure/original termination patterns in templates.
- Dataflow templates include:
	- BatchPredHydCoolCond.xml (batch scoring)
	- RealTimePredHydCoolCond.xml (real-time scoring)
- Flow pattern is GetFile -> UpdateAttribute -> ExecuteDaiMojoScoringPipeline -> UpdateAttribute -> PutFile.
- Batch and real-time flows differ in input directory and CSV reader behavior (for example header handling) while sharing core scoring logic.

What the Problem Statement must cover:
1. Business and operational need:
- Why model scoring must run inside NiFi pipelines rather than as an external offline process.
- Why edge-adjacent or near-source scoring is required for timely operational decisions.

2. Technical gap in current state:
- Native NiFi processors do not directly provide Driverless AI MOJO2 Java scoring behavior.
- Need for a custom Java processor that integrates with NiFi Record abstractions and controller services.
- Need for production-grade packaging, deployment, and lifecycle management via NAR artifacts.

3. Core engineering challenge:
- Building a reliable record-to-MOJO-frame and MOJO-frame-to-record conversion path.
- Preserving schema correctness and type fidelity across read, transform, and write stages.
- Handling both real-time and batch workloads without duplicating scoring logic.
- Managing error routing and provenance-aware observability in NiFi.

4. Scope boundaries:
- In scope: backend dataflow and processor behavior, NiFi runtime integration, schema/controller-service dependencies, and deployment packaging.
- Out of scope: model training lifecycle, front-end/UI product work, and unrelated cloud orchestration.

5. Constraints and quality requirements:
- Reliability under restart and scheduling constraints.
- Deterministic output schema and record count tracking.
- Performance for single-row and multi-row scoring modes.
- Maintainability of Java/NAR build and deployment process.
- Security assumptions around Driverless AI licensing and environment secrets.

6. Risks and failure modes:
- NAR loading or classpath conflicts in NiFi runtime.
- Controller service misconfiguration (reader/writer/schema registry).
- Schema drift between incoming records and MOJO expected features.
- Incorrect flow routing causing dropped or unscored records.
- Runtime dependency mismatch across NiFi, Java, and MOJO library versions.

7. Success criteria:
- Successful batch and real-time flow execution using provided templates.
- Correct scored output written to configured prediction directories.
- Stable processor behavior with clear success/failure/original routing semantics.
- Reproducible deployment workflow from source build to NiFi runtime activation.

Writing requirements:
- Write in professional engineering language with concise but concrete detail.
- Keep the output between 500 and 900 words.
- Use section headings.
- Do not include implementation code.
- Do not include marketing language.
- Include a final section named Assumptions and Non-Goals.

Output format:
- Title: Problem Statement - Java NiFi Data Pipeline for Driverless AI Model Deployment
- Sections in this order:
	1. Context
	2. Problem Definition
	3. Current-State Gaps
	4. Scope
	5. Constraints and Quality Requirements
	6. Risks
	7. Success Criteria
	8. Assumptions and Non-Goals
