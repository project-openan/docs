<!--
Copyright (c) 2026 Huawei Technologies Co., Ltd.
All Rights Reserved.

SPDX-License-Identifier: Apache-2.0

   Licensed under the Apache License, Version 2.0 (the "License"); you may
   not use this file except in compliance with the License. You may obtain
   a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
   WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
   License for the specific language governing permissions and limitations
   under the License.
-->
# Release Notes

This document is the release notes for OpenAN 2026 Winter.

# Introduction

OpenAN is an autonomous network open source project collection, supporting the development and deployment of telecom intelligent agents through a series of open source projects, enabling multi-vendor, cross-layer, cross-domain integration, and accelerating autonomous networks toward L4-L5. Its core vision is:

- End-to-end closed-loop autonomous network: Accelerating cross-layer, cross-domain integration and deployment of telecom-specific agents, efficient multi-agent orchestration and collaboration, enabling global operators to accelerate achieving AN L4.

- Vendor-neutral and open ecosystem: Based on industry standards (value scenario Solution Package, agent interconnection protocol, etc.), advancing vendor-neutral, industry-shared scenario-based "skills, components, knowledge, and practices," forming a telecom industry-wide collaborative ecosystem around AN, jointly improving the industry's AN level.

- Industry-led and future evolution: Driving OpenAN to become the telecom industry de facto standard, exploring integration and collaboration toward next-generation intelligent systems for AN L5.

# User Notes

OpenAN version numbering uses year and season as the version number, allowing users to understand the release time. For example, 2026 Winter indicates the release time is winter 2026.

# Version Introduction

This version's modules include registry-center, orchestration-center, A2A-T SDK (a2a-t-sdk-python, a2a-t-sdk-java), knowledge-service, Workflow Engine SDK (workflow-engine-sdk-python, workflow-engine-sdk-java), observation-center, Observability SDK (observability-sdk-java), and Unified Portal (openan-portal).

**Table 0** 2026 Winter Module Change Overview

| Module | Version | Change Type | Change Description (2026 Winter vs v26.06) | Repository | Key Features & Reference | Release Page | Artifact Downloads |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Registry Center | v1.2.0 | Enhancement | Enhances agent registration, review and operations: AgentCard required-field validation and discovery filtering, a review state machine and unified publish/reject/unpublish/deprecate actions across REST, CLI and Web (unpublish returns a card to pending review), heartbeat detection and webhook change broadcast, agent layer registration and layer queries, MySQL/GaussDB storage backends, an integration access plane, a Web console and security hardening. | registry-center | Main features are shown in [Table 1](#table_registry_features). For details, see [Registry-center User Guide](https://github.com/project-openan/registry-center/blob/main/docs/en/Registry%20Center%20User%20Guide.md). | [GitHub Release](https://github.com/project-openan/registry-center/releases/tag/v1.2.0) | [Source archive](https://github.com/project-openan/registry-center/archive/refs/tags/v1.2.0.tar.gz) · [GHCR image](https://github.com/orgs/project-openan/packages/container/registry-center/1786689616?tag=v1.2.0) |
| Orchestration Center | v1.2.0 | Enhancement | Enhances workflow generation, execution and governance: role-based workflows, SPG solution package import and BPMN 2.0 export; thin dispatch with execution reporting and node-level replay; configurable vector retrieval, sandbox verification, login and user management, read-only guest access, MySQL/multi-instance storage and Portal integration. | orchestration-center | Main features are shown in [Table 2](#table_orchestrate_features). For details, see [Orchestration-center User Guide](https://github.com/project-openan/orchestration-center/blob/main/docs/en/Orchestration%20Center%20User%20Guide.md). | [GitHub Release](https://github.com/project-openan/orchestration-center/releases/tag/v1.2.0) | [Source archive](https://github.com/project-openan/orchestration-center/archive/refs/tags/v1.2.0.tar.gz) · [GHCR image](https://github.com/orgs/project-openan/packages/container/orchestration-center/1786780023?tag=v1.2.0) |
| a2a-t-sdk-python | v1.2.3 | Enhancement | Full implementation of A2A-T protocol four extension packages, aligned with TMF A2A-T Specification (IG1453, IG1453A). Added multi-agent collaborative observability (traces, metrics, logs) with OpenTelemetry compatibility and W3C trace context propagation. Includes pre-built Structured Prompt templates for wireless energy saving, IP RAN fault handling, wireless fault handling, and dedicated line complaint handling. | a2a-t-sdk-python | Main features are shown in [Table 3](#table_a2at_sdk_features). For details, see [a2a-t-sdk-python Developer Guide](https://github.com/project-openan/a2a-t-sdk-python/blob/v1.2.3/docs/en/developer_guide.md). | [GitHub Release](https://github.com/project-openan/a2a-t-sdk-python/releases/tag/v1.2.3) | [PyPI files](https://pypi.org/project/a2a-t-sdk/1.2.3/#files) |
| a2a-t-sdk-java | v1.2.3 | Enhancement | Full implementation of A2A-T protocol four extension packages, aligned with TMF A2A-T Specification (IG1453, IG1453A). Added multi-agent collaborative observability (traces, metrics, logs) with OpenTelemetry compatibility, extended A2A-T observation attributes, and W3C trace context propagation. Includes pre-built Structured Prompt templates for wireless energy saving, IP RAN fault handling, wireless fault handling, and dedicated line complaint handling. | a2a-t-sdk-java | Main features are shown in [Table 4](#table_a2at_java_features). For details, see [a2a-t-sdk-java Developer Guide](https://github.com/project-openan/a2a-t-sdk-java/blob/v1.2.3/docs/en/developer_guide.md). | [GitHub Release](https://github.com/project-openan/a2a-t-sdk-java/releases/tag/v1.2.3) | [Maven BOM](https://repo.maven.apache.org/maven2/net/openan/a2a-t/sdk/a2a-t-bom/1.2.3/) · [Client JAR](https://repo.maven.apache.org/maven2/net/openan/a2a-t/sdk/a2a-t-client/1.2.3/) · [Server JAR](https://repo.maven.apache.org/maven2/net/openan/a2a-t/sdk/a2a-t-server/1.2.3/) |
| Knowledge Service | v1.0.0 | New | New OpenAN Knowledge Service providing document knowledge base and graph knowledge base, retrieval flow orchestration, and knowledge-base Q&A. Includes Knowledge Studio frontend and FastAPI backend, with PostgreSQL (pgvector) for business data and vectors, and OpenSearch for keyword search. | knowledge-service | Main features are shown in [Table 5](#table_knowledge_service_features). For details, see [Knowledge Service User Guide](https://github.com/project-openan/knowledge-service/blob/main/docs/en/User_Guide.md). | [GitHub Release](https://github.com/project-openan/knowledge-service/releases/tag/v1.0.0) | [Source and Compose files](https://github.com/project-openan/knowledge-service) |
| Workflow Engine SDK (Python) | v1.0.0 | New | New Python workflow execution engine SDK. Supports PSOP dynamic loading and parsing, DAG dependency analysis, parallel task scheduling, A2A-T protocol interaction, execution state management, async event notification, and workflow execution reporting to orchestration center. | workflow-engine-sdk-python | Main features are shown in [Table 6](#table_workflow_engine_sdk_features). For details, see the [workflow-engine-sdk-python repository](https://github.com/project-openan/workflow-engine-sdk-python). | [GitHub Release](https://github.com/project-openan/workflow-engine-sdk-python/releases/tag/v1.0.0) | [PyPI files](https://pypi.org/project/workflow-exec-engine/1.0.0/#files) |
| Workflow Engine SDK (Java) | v1.0.0 | New | New Java workflow execution engine SDK. Supports PSOP dynamic loading and parsing, DAG dependency analysis, parallel task scheduling, A2A-T protocol interaction, execution state management, event callback, execution reporting, Spring Boot integration, and workflow observability. | workflow-engine-sdk-java | Main features are shown in [Table 8](#table_we_sdk_java_features). For details, see the [workflow-engine-sdk-java repository](https://github.com/project-openan/workflow-engine-sdk-java). | [GitHub Release](https://github.com/project-openan/workflow-engine-sdk-java/releases/tag/v1.0.0) | [Engine JAR](https://repo.maven.apache.org/maven2/net/openan/workflow/sdk/workflow-engine/1.0.0/) · [Spring Boot starter JAR](https://repo.maven.apache.org/maven2/net/openan/workflow/sdk/spring-boot-starter/1.0.0/) |
| Unified Portal | v1.2.0 | New | New OpenAN Unified Portal providing plugin-based unified access to component services. Supports agent management, workflow design, execution replay, observability, user management, role-based access control, and read-only guest access. | openan-portal | Main features are shown in [Table 10](#table_openan_portal_features). For details, see the [openan-portal repository](https://github.com/project-openan/openan-portal). | [GitHub Release](https://github.com/project-openan/openan-portal/releases/tag/v1.2.0) | [Deployment archive](https://github.com/project-openan/openan-portal/releases/download/v1.2.0/openan-portal-v1.2.0.tar.gz) |
| Observation Center | v1.0.0 | New | New agent observation center providing workflow and task execution query, call chain tracing, log and metric analysis, multi-agent collaboration topology, and execution process visualization for runtime analysis and anomaly localization. | observability-center | Main features are shown in [Table 7](#table_observation_center_features). For details, see the [Observation Center User Guide](https://github.com/project-openan/observability-center/blob/main/docs/en/Observation%20Center%20User%20Guide.md). | [GitHub Release](https://github.com/project-openan/observability-center/releases/tag/v1.0.0) | [Source archive](https://github.com/project-openan/observability-center/archive/refs/tags/v1.0.0.tar.gz) |
| Observability SDK | v1.0.0 | New | New agent observability SDK based on OpenTelemetry. Provides agent and workflow trace, metric, and log collection with context propagation, cross-service trace correlation, and OTLP data reporting for business application observability integration. | observability-sdk-java | Main features are shown in [Table 9](#table_observability_sdk_features). For details, see the [observability-sdk-java repository](https://github.com/project-openan/observability-sdk-java). | [GitHub Release](https://github.com/project-openan/observability-sdk-java/releases/tag/v1.0.0) | [Core JAR](https://repo.maven.apache.org/maven2/net/openan/observability-sdk/1.0.0/) · [A2A adapter JAR](https://repo.maven.apache.org/maven2/net/openan/observability-sdk-a2a-java/1.0.0/) · [Log4j2 adapter JAR](https://repo.maven.apache.org/maven2/net/openan/observability-sdk-log4j2/1.0.0/) |

**Table 1** Registry-center Feature List<a id="table_registry_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">AgentCard Management</td>
      <td>AgentCard Registration</td>
      <td>Supports registering AgentCard information of third-party agents via REST API, including metadata such as Agent name, organization, skill description, endpoint address, etc.</td>
    </tr>
    <tr>
      <td>AgentCard Query</td>
      <td>Supports querying registered AgentCards by conditions, including full query, detail query by ID, query by name, etc.</td>
    </tr>
    <tr>
      <td>AgentCard Modification</td>
      <td>Update an AgentCard. The registry checks ownership when owner isolation is enabled.</td>
    </tr>
    <tr>
      <td>AgentCard Deletion</td>
      <td>Delete an AgentCard. The registry checks ownership when owner isolation is enabled.</td>
    </tr>
    <tr>
      <td>Semantic Search</td>
      <td>Provides semantic search over published AgentCards via LLM-based natural-language task matching; an optional Milvus vector mode is available (experimental; exact queries return 503 when only vector storage is enabled).</td>
    </tr>
    <tr>
      <td rowspan="4">Agent Governance</td>
      <td>Agent Review</td>
      <td>Provides an AgentCard manual review process. Administrators can approve or reject AgentCards pending registration, ensuring the quality and compliance of registered Agents.</td>
    </tr>
    <tr>
      <td>Tag Management</td>
      <td>Supports setting custom tags for AgentCards, facilitating classification and organizational management.</td>
    </tr>
    <tr>
      <td>AgentCard Content Security</td>
      <td>Registration checks required fields and validates signatures according to configuration.</td>
    </tr>
    <tr>
      <td>AgentCard Signing</td>
      <td>With registry signing enabled and valid keys and certificates in place, recipients can verify the origin and integrity of signed cards.</td>
    </tr>
    <tr>
      <td rowspan="2">CLI Management</td>
      <td>CLI Client</td>
      <td>Provides a command-line interface (CLI), supporting management operations such as Agent query (full/detail), review (agent approval to approve, agent reject to reject, agent unpublish to return to pending review, agent deprecate to deprecate), tag setting, etc.; each review action requires a --remark review comment (since v1.2.0, rejection and other review actions can be performed directly via the CLI; the publish/reject/deprecate/unpublish review REST APIs are all available, with unpublish newly added in v1.2.0).</td>
    </tr>
    <tr>
      <td>CLI Secure Input</td>
      <td>Sensitive input parameters for backend command lines use interactive input to avoid sensitive parameters being recorded in system logs.</td>
    </tr>
    <tr>
      <td rowspan="5">Interface Services</td>
      <td>AgentCard Management API</td>
      <td>Provides REST interfaces for AgentCard registration, query, modification, deletion, etc., defaulting to HTTPS protocol to ensure communication security.</td>
    </tr>
    <tr>
      <td>Internal Service API</td>
      <td>Provides internal service interfaces for the upper-layer orchestration system, supporting AgentCard discovery and management under the A2A protocol.</td>
    </tr>
    <tr>
      <td>Signature Verification Public Key Download</td>
      <td>Provides interfaces for external systems to download the registry-center's signature verification public key, used to verify the authenticity of AgentCard signatures.</td>
    </tr>
    <tr>
      <td>Knowledge Graph API</td>
      <td>Provides Agent knowledge graph interfaces based on the Neo4j graph database (node/relationship management, full-graph query, batch operations, import/export, Agent-graph synchronization), disabled by default and enabled through the configuration item knowledge_graph.enabled.</td>
    </tr>
    <tr>
      <td>Web Console</td>
      <td>Provides the registry-center Web frontend (registry-center-web), which can run standalone (development port 3004) or be embedded into the OpenAN Unified Portal as a plugin.</td>
    </tr>
    <tr>
      <td>Health and notifications</td>
      <td>Heartbeats and subscriptions</td>
      <td>Agents report heartbeats. The registry evaluates health against thresholds and exposes status history. Subscribers receive change events via webhooks. Both heartbeat.enabled and broadcast.enabled default to false. Configure broadcast.callback.allowlist for delivery.</td>
    </tr>
    <tr>
      <td rowspan="5">Data Storage</td>
      <td>File Storage</td>
      <td>Defaults to using the local file system to store AgentCard data. Data is saved in {installation directory}/data/agentcard.json.</td>
    </tr>
    <tr>
      <td>PostgreSQL Storage</td>
      <td>Supports switching to PostgreSQL database for AgentCard data persistence, enabled through the configuration item persistence.mode=postgresql.</td>
    </tr>
    <tr>
      <td>MySQL Storage</td>
      <td>Supports switching to MySQL database for AgentCard data persistence, enabled through the configuration item persistence.mode=mysql.</td>
    </tr>
    <tr>
      <td>GaussDB Storage</td>
      <td>Supports switching to GaussDB database for AgentCard data persistence, enabled through the configuration item persistence.mode=gauss.</td>
    </tr>
    <tr>
      <td>SQLite Storage</td>
      <td>Supports using SQLite embedded database for data persistence, enabled through the configuration item persistence.mode=sqlite, suitable for lightweight deployment scenarios.</td>
    </tr>
    <tr>
      <td rowspan="7">Security Capabilities</td>
      <td>TLS Secure Communication</td>
      <td>Inter-system interactions default to HTTPS protocol, supporting TLSv1.3 and TLSv1.2 protocol versions and secure cipher suites, ensuring communication channel security.</td>
    </tr>
    <tr>
      <td>Access Control</td>
      <td>Authentication and authorization support configurable owner isolation (owner.isolation.enabled) and identity validation (owner.validation.mode).</td>
    </tr>
    <tr>
      <td>Storage Security</td>
      <td>Provides encryption/decryption callback functions for custom implementation, used to protect sensitive data storage security.</td>
    </tr>
    <tr>
      <td>Log Audit</td>
      <td>Defaults to logging to an independent log file (log/audit/audit.log), recording 8 key elements of critical operations (time, client IP, user, level, operation name, operation object, result, details); also provides log audit callback functions for custom implementation.</td>
    </tr>
    <tr>
      <td>Certificate Verification</td>
      <td>Supports mutual verification of server identity certificates and client certificates. Certificate requirements: X.509v3 format, RSA (>=3072 bits) or ECDSA (>=256 bits) key algorithm, pem encoding format.</td>
    </tr>
    <tr>
      <td>Revocation List Check</td>
      <td>Supports configuring certificate revocation lists (CRL), X.509v2 format, pem encoding, verifying whether certificates are revoked during the TLS handshake phase.</td>
    </tr>
    <tr>
      <td>Certificate Generation Tool</td>
      <td>Provides the standalone `generate_selfsign_cert.py` tool for generating self-signed certificates, for use in debugging scenarios.</td>
    </tr>
    <tr>
      <td rowspan="1">Extensibility</td>
      <td>Callback Function Reservation</td>
      <td>Reserves authentication (AUTHENTICATE), integration interface authentication (INTEGRATION_AUTHENTICATE), encryption/decryption (DECRYPT), and log audit (AUDIT) callback function interfaces in the source code, allowing integrators to customize implementations based on their own system security infrastructure.</td>
    </tr>
  </tbody>
</table>

**Table 2** Orchestration-center Feature List<a id="table_orchestrate_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">Workflow Orchestration</td>
      <td>Visual Orchestration</td>
      <td>Design PSOPs on a visual canvas and export workflows as BPMN 2.0 XML. For role-based workflows, preview candidate agents and confirm instance assignments before execution.</td>
    </tr>
    <tr>
      <td>Multi-mode Generation</td>
      <td>Supports three workflow creation methods: PDF import, manual orchestration, and natural language generation, adapting to different user preferences.</td>
    </tr>
    <tr>
      <td>Intelligent Search</td>
      <td>Searches historical workflows based on natural language intent, quickly reusing existing processes to reduce repeated orchestration costs.</td>
    </tr>
    <tr>
      <td>Template Market</td>
      <td>Built-in read-only workflow templates (such as the cross-city SPN (Slicing Packet Network) diagnosis template), supporting template browsing and one-click import to generate workflows; reviewed custom templates can be added in the samples/workflow_templates/ directory.</td>
    </tr>
    <tr>
      <td>SPG Solution Package Import</td>
      <td>Supports parsing and batch import of TM Forum solution packages (SPG), extracting PreFlow from packages and generating workflows, with a default AN L4 card planning catalog.</td>
    </tr>
    <tr>
      <td rowspan="3">Process Execution</td>
      <td>Thin Dispatch Execution Architecture</td>
      <td>The orchestration-center acts as a thin A2A-T dispatch channel: it searches for or loads the PSOP (Parallel Standard Operating Procedure) by intent, then dispatches the intent and PSOP snapshot to the Host Agent (execution host) via A2A-T, where the workflow-engine-sdk-python drives the workflow DAG (directed acyclic graph) execution; execution by ID uses the captured snapshot without re-searching the workflow.</td>
    </tr>
    <tr>
      <td>Real-time Streaming Execution</td>
      <td>Real-time execution progress push via SSE (Server-Sent Events) technology, including step status, Agent output, and intermediate results, facilitating frontend display and issue localization.</td>
    </tr>
    <tr>
      <td>Execution Record Management</td>
      <td>Hosts report execution events over REST. The center associates received events with the PSOP revision. Replay node states, business result summaries and failures by execution ID. Available detail depends on capture policy and event delivery.</td>
    </tr>
    <tr>
      <td>Sandbox Verification</td>
      <td>Workflow Sandbox Verification</td>
      <td>Performs structural static checks (cycle detection, reachability, missing Agents, skill matching, etc.) and execution path rehearsals on workflows through stub callbacks, producing verification reports and event streams; supports verification template management, in-run cancellation, and report deletion.</td>
    </tr>
    <tr>
      <td>A2A-T Negotiation Integration</td>
      <td>Negotiation Interaction Lifecycle</td>
      <td>Integrates workflow-engine-sdk-python and a2a-t-sdk-python: the engine handles A2A task identity, message encapsulation, and negotiation interaction lifecycle, while host callbacks handle A2A-T content generation and semantic validation; supports Task-T, Authorization-T, and Notification-T protocol extension interactions.</td>
    </tr>
    <tr>
      <td rowspan="2">Interface Services</td>
      <td>Internal REST API</td>
      <td>Provides internal APIs for the frontend designer (/rest/v1/orchestrate/*), supporting frontend interactions such as workflow design, saving, and execution.</td>
    </tr>
    <tr>
      <td>External REST API</td>
      <td>Provides public APIs for external systems (/api/v1/*), supporting SOP orchestration, intent orchestration, automatic execution, specified execution, Agent query, result query, and other functions.</td>
    </tr>
    <tr>
      <td rowspan="3">Data Storage</td>
      <td>File Storage</td>
      <td>Defaults to using the local file system to store workflow data (PSOP, PreFlow, execution records). Data is saved in the {installation directory}/data/workflow_storage directory.</td>
    </tr>
    <tr>
      <td>PostgreSQL Storage</td>
      <td>Supports switching to PostgreSQL database for workflow data persistence, enabled through the configuration item persistence_mode=postgresql, with automatic table creation on startup.</td>
    </tr>
    <tr>
      <td>MySQL Storage</td>
      <td>Supports MySQL 8.0.19+ database persistence (persistence_mode=mysql), accessed via PyMySQL/DBUtils, with connection settings read from etc/conf/db/mysql.json or MYSQL_* environment variables; PreFlow, solution packages, sandbox reports/templates, and durable run state follow the selected backend.</td>
    </tr>
    <tr>
      <td rowspan="4">Secure Communication</td>
      <td>TLS Transport</td>
      <td>Supports enabling HTTPS protocol, using TLSv1.3 and TLSv1.2 protocol versions, ensuring communication channel security.</td>
    </tr>
    <tr>
      <td>Certificate Verification</td>
      <td>Supports configuring server identity certificate and client certificate verification. Certificate format is X.509v3, supporting RSA (>=3072 bits) and ECDSA (>=256 bits) key algorithms.</td>
    </tr>
    <tr>
      <td>Account Authentication</td>
      <td>Internal API login uses session cookies (HttpOnly) or an explicit Bearer; external APIs obtain an access token via /api/v1/auth/token; database mode supports user registration and management, with passwords stored as bcrypt hashes and mandatory complexity validation; file mode uses a single administrator password (bcrypt hash).</td>
    </tr>
    <tr>
      <td>Agent Credential Protection</td>
      <td>Automatically performs login and token management for Agents declaring securitySchemes; Agent credentials support enc: encrypted storage (decrypted via A2AT_CRED_KEY), and production deployments can use an external protected credential file (ORCH_AGENT_CREDENTIALS_FILE).</td>
    </tr>
  </tbody>
</table>

**Table 3** a2a-t-sdk-python Feature List<a id="table_a2at_sdk_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4">Task Prompt Generation</td>
      <td>Scenario Identification</td>
      <td>Performs scenario identification on user input based on LLM, automatically matching predefined telecom operation scenarios (such as alarm subscription, fault diagnosis, energy-saving optimization, dedicated line complaints, etc.), supporting Chinese and English bilingual scenario definitions.</td>
    </tr>
    <tr>
      <td>Slot Extraction</td>
      <td>Extracts structured slot information from user input based on LLM. Each scenario corresponds to an independent JSON Schema slot definition, supporting mandatory/optional slot validation.</td>
    </tr>
    <tr>
      <td>Template Rendering</td>
      <td>Supports task prompt rendering based on scenario templates, using <code>{{slot}}</code> placeholders to fill extracted slot values into Markdown templates, generating standardized task prompts.</td>
    </tr>
    <tr>
      <td>Metadata Formatting</td>
      <td>Task prompts adopt YAML front-matter format, including metadata such as scenario_code, language, description, etc., facilitating server-side parsing and validation.</td>
    </tr>
    <tr>
      <td rowspan="5">Task Prompt Compliance Validation</td>
      <td>Guardrail Check</td>
      <td>After receiving a task prompt, the server first performs security guardrail checks, identifying and intercepting prompts containing malicious intents to ensure interaction security. Currently provides noop (pass-through) implementation, with AWS Bedrock and Azure Content Safety extension interfaces reserved.</td>
    </tr>
    <tr>
      <td>Scenario Parsing</td>
      <td>Automatically parses the front-matter metadata of the task prompt, identifies scenario_code, and loads the corresponding slot Schema and scenario template.</td>
    </tr>
    <tr>
      <td>Slot Validation</td>
      <td>Performs structural validation on extracted slot values based on JSON Schema, ensuring slot value types, formats, and mandatory constraints all conform to scenario definitions.</td>
    </tr>
    <tr>
      <td>Semantic Validation</td>
      <td>Performs semantic-level rationality validation on slot values based on LLM, detecting logical contradictions or values that do not conform to business semantics. Validation is optional.</td>
    </tr>
    <tr>
      <td>Compliance Pipeline</td>
      <td>The server provides a complete compliance validation pipeline (guardrail → scenario parsing → slot extraction → Schema validation → semantic validation), with each stage configurable for on-demand enabling/disabling.</td>
    </tr>
    <tr>
      <td rowspan="4">Multi-round Negotiation</td>
      <td>Information Negotiation</td>
      <td>Supports information supplement negotiation between Agents. When task prompt information is incomplete, the server can initiate an information negotiation request to obtain missing information.</td>
    </tr>
    <tr>
      <td>Clarification Negotiation</td>
      <td>Supports requirement clarification negotiation between Agents. When task intent is ambiguous or unclear, specific requirements are clarified through multi-round interactions.</td>
    </tr>
    <tr>
      <td>Feasibility Negotiation</td>
      <td>Supports feasibility confirmation negotiation between Agents, evaluating feasibility before task execution to avoid ineffective execution of infeasible tasks.</td>
    </tr>
    <tr>
      <td>Fulfillment Negotiation</td>
      <td>Supports task execution detail negotiation between Agents, negotiating task execution plans, timing, resources, and other details. After reaching agreement, enters the execution phase.</td>
    </tr>
    <tr>
      <td rowspan="3">Negotiation State Management</td>
      <td>State Machine Driven</td>
      <td>Each negotiation type is driven by a state machine, supporting three state transitions: IN_PROGRESS, AGREED, REJECTED, automatically tracking negotiation rounds and limiting maximum rounds to prevent infinite loops.</td>
    </tr>
    <tr>
      <td>Context Transmission</td>
      <td>Negotiation context supports serialization and deserialization, can be transmitted between Agents through Task.metadata, ensuring continuity of multi-round negotiation states.</td>
    </tr>
    <tr>
      <td>State Storage</td>
      <td>Provides NegotiationStateStore protocol interface. Currently has built-in in-memory storage implementation, supporting negotiation state access by session ID.</td>
    </tr>
    <tr>
      <td rowspan="4">LLM Runtime</td>
      <td>Multi-mode Invocation</td>
      <td>Supports three LLM invocation modes: single completion (complete), conversation with session history (chat), and structured output (structured), meeting different scenario requirements.</td>
    </tr>
    <tr>
      <td>Adapter Factory</td>
      <td>Provides LLMAdapterFactory factory class, supporting direct adapter registration and composite registration (transport + payload_builder + response_parser). Currently pre-registers openai adapter.</td>
    </tr>
    <tr>
      <td>Session Management</td>
      <td>Built-in session history management, supporting configuration of history window size (A2AT_LLM_HISTORY_WINDOW), maximum total sessions, and per-Provider session limit to prevent memory overflow.</td>
    </tr>
    <tr>
      <td>Extensible</td>
      <td>LLM adapters support dynamic registration. All model services compatible with OpenAI protocol can be connected through configuration without modifying SDK source code.</td>
    </tr>
    <tr>
      <td rowspan="3">Prompt Resource Management</td>
      <td>Multi-language Resources</td>
      <td>Prompt resources are organized by language directories, supporting Chinese (zh-CN) and English (en-US) bilingual, covering scenario definitions, slot Schemas, templates, and system/user prompts.</td>
    </tr>
    <tr>
      <td>Custom Resource Directory</td>
      <td>Supports specifying a custom resource root directory through the A2AT_PROMPT_RESOURCE_LOCAL_ROOT_DIR configuration item, loading custom scenarios, slots, and templates, with in-package resources as fallback.</td>
    </tr>
    <tr>
      <td>Standardized Organization</td>
      <td>Prompt resources are organized using a standardized directory structure: scenarios/{lang}/scenarios.json (scenario definitions), slots/{scenario}/{lang}/slot.json (slot Schemas), templates/{scenario}/{lang}/template.md (templates), prompts/{action}/{lang}/ (system/user prompts).</td>
    </tr>
    <tr>
      <td rowspan="2">Configuration Management</td>
      <td>Environment Variable Configuration</td>
      <td>All configuration items are managed through .env files, supporting four major categories of configuration: prompt runtime, compliance validation, LLM runtime, and negotiation, with an env.example template file provided.</td>
    </tr>
    <tr>
      <td>Configuration Layering</td>
      <td>Supports layered configuration between package-level defaults and user-defined custom configurations. Users only need to override configuration items they want to modify, with the rest using default values.</td>
    </tr>
    <tr>
      <td rowspan="4">Observability</td>
      <td>Multi-agent Collaborative Observability</td>
      <td>Supports observability for multi-agent collaboration scenarios, covering three signal types: traces, metrics, and logs.</td>
    </tr>
    <tr>
      <td>OpenTelemetry Compatibility</td>
      <td>Compatible with the OpenTelemetry standard and supports OTLP export, allowing integration with existing observability systems.</td>
    </tr>
    <tr>
      <td>A2A-T Observability Attribute Extension</td>
      <td>Extends the definition of A2A-T observability attributes (gen_ai.agent.a2at.*), covering semantic attributes such as task, negotiation, notification, and authorization.</td>
    </tr>
    <tr>
      <td>W3C Trace Context Propagation</td>
      <td>Supports W3C (World Wide Web Consortium) trace context propagation, transmitting trace context between Agents through traceparent.</td>
    </tr>
    <tr>
      <td rowspan="3">Sample Integration</td>
      <td>Fault Handling Scenario Sample</td>
      <td>Provides sample code integrating a client Agent with the A2A-T SDK for the fault handling scenario, demonstrating the complete client-server interaction.</td>
    </tr>
    <tr>
      <td>Wireless Energy Saving Scenario Sample</td>
      <td>Provides sample code integrating a client Agent with the A2A-T SDK for the wireless energy saving scenario, demonstrating task prompt generation and negotiation interaction.</td>
    </tr>
    <tr>
      <td>Observability Reference Sample</td>
      <td>Provides an observability reference sample, demonstrating how the A2A-T SDK integrates traces, metrics, and logs.</td>
    </tr>
  </tbody>
</table>

**Table 4** a2a-t-sdk-java Feature List<a id="table_a2at_java_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">Task Prompt Generation</td>
      <td>Scenario Identification</td>
      <td>Performs scenario identification on user input based on LLM, automatically matching predefined telecom operation scenarios (such as alarm subscription, fault diagnosis, energy-saving optimization, dedicated line complaints, etc.), supporting Chinese and English bilingual scenario definitions.</td>
    </tr>
    <tr>
      <td>Slot Extraction</td>
      <td>Extracts structured slot information from user input based on LLM. Each scenario corresponds to an independent JSON Schema slot definition (<code>ClientSlotJsonSchema</code>), supporting mandatory/optional slot validation.</td>
    </tr>
    <tr>
      <td>Template Rendering</td>
      <td>Supports task prompt rendering based on scenario templates, using <code>{{variable}}</code> placeholders to fill extracted slot values into Markdown templates, generating standardized task prompts. Templates are organized in two levels: L0 base templates (Task-T, Notification-T) and L1 scenario templates.</td>
    </tr>
    <tr>
      <td>Metadata Formatting</td>
      <td>Task prompts adopt YAML front-matter format, including metadata such as scenario_code, language, description, etc., facilitating server-side parsing and validation.</td>
    </tr>
    <tr>
      <td>Orchestrator Pattern</td>
      <td>Client prompt generation is driven by the <code>ClientPromptGenerationOrchestrator</code> orchestrator, providing default implementation <code>DefaultClientPromptGenerationOrchestrator</code>, supporting custom replacement of each stage component through the Builder pattern.</td>
    </tr>
    <tr>
      <td rowspan="6">Task Prompt Compliance Validation</td>
      <td>Guardrail Check</td>
      <td>After receiving a task prompt, the server first performs security guardrail checks, identifying and intercepting prompts containing malicious intents to ensure interaction security. Provides <code>ServerPromptGuardrail</code> extension interface and <code>NoopServerPromptGuardrail</code> default pass-through implementation, with AWS Bedrock and Azure Content Safety external policy endpoint configurations reserved.</td>
    </tr>
    <tr>
      <td>Scenario Parsing</td>
      <td>Automatically parses the front-matter metadata of the task prompt, identifies scenario_code, and loads the corresponding slot Schema and scenario template. Supports two strategies: LLM parsing (<code>LlmBackedPromptMetadataExtractor</code>) and template matching parsing (<code>TemplateMatchingPromptMetadataExtractor</code>).</td>
    </tr>
    <tr>
      <td>Slot Validation</td>
      <td>Performs structural validation on extracted slot values based on JSON Schema, ensuring slot value types, formats, and mandatory constraints all conform to scenario definitions.</td>
    </tr>
    <tr>
      <td>Semantic Validation</td>
      <td>Supports two semantic validation strategies: LLM semantic validation (<code>LlmBackedPromptSemanticValidator</code>) and template round-trip validation (<code>TemplateRoundTripPromptSemanticValidator</code>), detecting logical contradictions or values that do not conform to business semantics.</td>
    </tr>
    <tr>
      <td>Compliance Pipeline</td>
      <td>The server provides a complete compliance validation pipeline (guardrail → scenario parsing → slot extraction → Schema validation → semantic validation), driven by the <code>ServerPromptComplianceOrchestrator</code> orchestrator, with each stage configurable for on-demand enabling/disabling.</td>
    </tr>
    <tr>
      <td>Compliance Result Model</td>
      <td>Provides <code>PromptComplianceResult</code> and <code>PromptComplianceFailure</code> structured result models, clearly recording validation failure stages and error codes, facilitating issue localization.</td>
    </tr>
    <tr>
      <td rowspan="4">Multi-round Negotiation</td>
      <td>Information Negotiation</td>
      <td>Supports information supplement negotiation between Agents. When task prompt information is incomplete, the server can initiate an information negotiation request to obtain missing information.</td>
    </tr>
    <tr>
      <td>Clarification Negotiation</td>
      <td>Supports requirement clarification negotiation between Agents. When task intent is ambiguous or unclear, specific requirements are clarified through multi-round interactions.</td>
    </tr>
    <tr>
      <td>Feasibility Negotiation</td>
      <td>Supports feasibility confirmation negotiation between Agents, evaluating feasibility before task execution to avoid ineffective execution of infeasible tasks.</td>
    </tr>
    <tr>
      <td>Fulfillment Negotiation</td>
      <td>Supports task execution detail negotiation between Agents, negotiating task execution plans, timing, resources, and other details. After reaching agreement, enters the execution phase.</td>
    </tr>
    <tr>
      <td rowspan="4">Negotiation State Management</td>
      <td>State Machine Driven</td>
      <td>Each negotiation type is driven by a state machine, supporting three state transitions: IN_PROGRESS, AGREED, REJECTED, automatically tracking negotiation rounds and limiting maximum rounds to prevent infinite loops. Throws <code>NegotiationStateException</code> when rounds do not match.</td>
    </tr>
    <tr>
      <td>Context Transmission</td>
      <td>Negotiation context follows A2A-T protocol extension URI convention, carried in Task.metadata through the <code>https://projects.tmforum.org/a2aproject/telecommunication/extensions/DATA-NEGOTIATION-T/v1</code> key, supporting serialization and deserialization, ensuring multi-round negotiation state continuity.</td>
    </tr>
    <tr>
      <td>State Storage</td>
      <td>Provides <code>NegotiationStore</code> interface. Currently has built-in <code>InMemoryNegotiationStore</code> in-memory implementation, supporting negotiation state access by session ID, with extensible persistence implementation.</td>
    </tr>
    <tr>
      <td>Handler Registration Pattern</td>
      <td>Provides <code>NegotiationHandler</code> core handler, supporting Builder pattern registration of negotiation type handlers (<code>NegotiationTypeHandler</code>) and state storage. Client and server share negotiation orchestration logic through <code>RoleBoundNegotiationOrchestrator</code>.</td>
    </tr>
    <tr>
      <td rowspan="4">LLM Runtime</td>
      <td>Adapter Architecture</td>
      <td>Provides <code>LLMAdapter</code> interface and <code>OpenAICompatibleAdapter</code> implementation, based on OpenAI Java SDK (v4.36.0) compatible with all OpenAI protocol model services, switching different LLM backends through configuration.</td>
    </tr>
    <tr>
      <td>Structured Generation</td>
      <td>Supports structured output constrained by JSON Schema (<code>StructuredGenerationRequest</code>), used for LLM invocation scenarios requiring structured responses such as scenario identification and slot extraction.</td>
    </tr>
    <tr>
      <td>Session Management</td>
      <td>Built-in <code>LlmSessionStore</code> and <code>InMemoryLlmSessionStore</code>, supporting configuration of history window size, maximum total sessions, and per-Provider session limit to prevent memory overflow. Provides token usage tracking (<code>LlmUsage</code>).</td>
    </tr>
    <tr>
      <td>Local Rule Engine</td>
      <td>In addition to the OpenAI-compatible adapter, provides <code>local_rule</code> provider type, supporting rule-based local scenario identification and slot extraction, suitable for deterministic scenarios without LLM requirements.</td>
    </tr>
    <tr>
      <td rowspan="3">Prompt Resource Management</td>
      <td>Multi-language Resources</td>
      <td>Prompt resources are organized by language directories, supporting Chinese (zh-CN) and English (en-US) bilingual, covering scenario definitions, slot Schemas, templates, and system/user prompts.</td>
    </tr>
    <tr>
      <td>Multi-source Loading</td>
      <td>Supports Classpath resource loading (<code>ClasspathPromptResourceLoader</code>) and local file system loading (<code>LocalFilePromptTemplateLoader</code>, etc.), with in-package Classpath resources as fallback. Users can specify custom resource directories through configuration.</td>
    </tr>
    <tr>
      <td>Standardized Organization</td>
      <td>Prompt resources are organized using a standardized directory structure: scenarios/{lang}/scenarios.json (scenario definitions), slots/{scenario}/{lang}/slot.json (slot Schemas), templates/{scenario}/{lang}/template.md (templates), prompts/{action}/{lang}/ (system/user prompts).</td>
    </tr>
    <tr>
      <td rowspan="3">Configuration Management</td>
      <td>Environment Variable Configuration</td>
      <td>All configuration items are managed through .env files. The SDK does not automatically discover .env files; the path must be explicitly provided by the caller. Supports four major categories of configuration: prompt runtime, compliance validation, LLM runtime, and negotiation.</td>
    </tr>
    <tr>
      <td>Structured Configuration Model</td>
      <td>Provides Record type configuration models such as <code>A2ATConfig</code>, <code>PromptRuntimeConfig</code>, <code>LlmConfig</code>, <code>NegotiationConfig</code>, <code>PromptComplianceConfig</code>, etc., which are type-safe and immutable.</td>
    </tr>
    <tr>
      <td>BOM Version Management</td>
      <td>Provides <code>a2a-t-bom</code> Bill of Materials module. Integrators can uniformly manage versions of all a2a-t modules by importing the BOM, avoiding version conflicts.</td>
    </tr>
    <tr>
      <td rowspan="4">Observability</td>
      <td>Multi-agent Collaborative Observability</td>
      <td>Supports observability for multi-agent collaboration scenarios, covering three signal types: traces, metrics, and logs.</td>
    </tr>
    <tr>
      <td>OpenTelemetry Compatibility</td>
      <td>Compatible with the OpenTelemetry standard and supports OTLP export, allowing integration with existing observability systems.</td>
    </tr>
    <tr>
      <td>A2A-T Observability Attribute Extension</td>
      <td>Extends the definition of A2A-T observability attributes (gen_ai.agent.a2at.*), covering semantic attributes such as task, negotiation, notification, and authorization.</td>
    </tr>
    <tr>
      <td>W3C Trace Context Propagation</td>
      <td>Supports W3C trace context propagation, transmitting trace context between Agents through traceparent.</td>
    </tr>
    <tr>
      <td rowspan="2">Sample Integration</td>
      <td>End-to-end Sample</td>
      <td>Provides <code>a2a-t-sample</code> module, demonstrating the complete client-server interaction process, integrating A2A Java SDK (v1.0.0.Beta1) for HTTP transport, including complete scenarios such as AgentCard registration, task prompt generation and validation, SSE streaming event push, etc.</td>
    </tr>
    <tr>
      <td>Builder Construction Pattern</td>
      <td>Both client <code>A2ATClient</code> and server <code>A2ATServer</code> support custom assembly of each component through Builder pattern (<code>DefaultA2ATClientBuilder</code>, <code>DefaultA2ATServerBuilder</code>), facilitating integrators to replace implementations as needed.</td>
    </tr>
  </tbody>
</table>

**Table 5** knowledge-service Feature List<a id="table_knowledge_service_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">Document Knowledge Base</td>
      <td>Knowledge Base Management</td>
      <td>Creates and manages document knowledge bases and directories, and lists, moves, and deletes documents.</td>
    </tr>
    <tr>
      <td>Document Import</td>
      <td>Imports Markdown, TXT, DOCX, and other text-bearing files into a knowledge base and processes them asynchronously.</td>
    </tr>
    <tr>
      <td>Ingestion Pipeline</td>
      <td>Parses, splits, vectorizes, and indexes imported documents. A failed document can be reprocessed without re-uploading the source file.</td>
    </tr>
    <tr>
      <td>Chunk Inspection</td>
      <td>Views the chunks produced by document processing, including the chunk count and chunk content.</td>
    </tr>
    <tr>
      <td>Source File Download</td>
      <td>Downloads the original uploaded file of a document.</td>
    </tr>
    <tr>
      <td rowspan="4">Graph Knowledge Base</td>
      <td>Ontology Template Management</td>
      <td>Creates, imports, updates, and deletes ontology templates (graph schemas) used for graph extraction.</td>
    </tr>
    <tr>
      <td>Graph Extraction</td>
      <td>Extracts entities and relations from documents as an asynchronous task based on an ontology template.</td>
    </tr>
    <tr>
      <td>Graph Import and Export</td>
      <td>Imports an existing graph from a file and exports a graph for archiving or migration.</td>
    </tr>
    <tr>
      <td>Graph Query and Editing</td>
      <td>Queries a graph knowledge base, visualizes the result, and creates, updates, and deletes entities and relations.</td>
    </tr>
    <tr>
      <td rowspan="3">Retrieval Orchestration</td>
      <td>Canvas Workflow Design</td>
      <td>Composes keyword, vector, and graph retrieval nodes into a retrieval workflow on a canvas.</td>
    </tr>
    <tr>
      <td>Workflow Validation</td>
      <td>Validates the canvas configuration before publication and reports configuration errors.</td>
    </tr>
    <tr>
      <td>Draft and Publication</td>
      <td>Saves the canvas as a draft. Only a published workflow can be selected for question answering; republish after changing a published workflow.</td>
    </tr>
    <tr>
      <td rowspan="2">Question Answering</td>
      <td>Chat Test</td>
      <td>Asks questions against a published workflow and streams the answer to the page.</td>
    </tr>
    <tr>
      <td>Evidence and Citations</td>
      <td>Returns the retrieval evidence and citations of each answer, and records query traces for later inspection.</td>
    </tr>
    <tr>
      <td rowspan="2">Model Management</td>
      <td>Model Registration</td>
      <td>Registers LLM, Embedding, and Reranker endpoints with base URL, model identifier, vector dimension, and credentials; credentials are encrypted at rest.</td>
    </tr>
    <tr>
      <td>Connectivity Testing</td>
      <td>Tests an unsaved or saved model configuration against the provider endpoint.</td>
    </tr>
    <tr>
      <td rowspan="2">Retrieval Interfaces</td>
      <td>Document Retrieval API</td>
      <td>Provides REST retrieval over document knowledge bases in vector or keyword mode.</td>
    </tr>
    <tr>
      <td>Graph Retrieval API</td>
      <td>Provides public graph retrieval that finds seed nodes by vector similarity and propagates through relations by depth.</td>
    </tr>
    <tr>
      <td rowspan="2">Operations</td>
      <td>Query Traces</td>
      <td>Lists and inspects query traces with workflow, conversation, and trace filters, and aggregates trace statistics by time bucket.</td>
    </tr>
    <tr>
      <td>Task Management</td>
      <td>Lists asynchronous tasks, and cancels, retries, or updates a task.</td>
    </tr>
  </tbody>
</table>

**Table 6** workflow-engine-sdk-python Feature List<a id="table_workflow_engine_sdk_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Workflow Execution</td>
      <td>PSOP Execution Engine</td>
      <td>Provides the execute_psop high-level execution entry and the WorkflowExecutor low-level DAG executor, supporting execution topologies such as linear, parallel, self-loop, and conditional jump, handling dependency resolution, parallel scheduling, and execution lifecycle management.</td>
    </tr>
    <tr>
      <td>Host Callback Contract</td>
      <td>The host injects business decisions by implementing the callback methods (on_task, on_route, on_negotiation, on_self_task) of ControlPoint (the control-point callback interface); the engine never calls an LLM, and A2A-T content generation and semantic validation are performed by the host via a2a-t-sdk.</td>
    </tr>
    <tr>
      <td rowspan="2">Transport and Authentication</td>
      <td>A2A-T Transport</td>
      <td>A2ATransport encapsulates A2A/A2A-T message transport, supporting protocol selection, TLS/CA certificates/mutual authentication, and timeout configuration for task polling and notification acknowledgement.</td>
    </tr>
    <tr>
      <td>Agent Authentication Management</td>
      <td>Automatically performs login and token management for Agents declaring securitySchemes; Agent credentials support enc: encrypted storage, and sensitive keys never appear in logs or structured outputs.</td>
    </tr>
    <tr>
      <td rowspan="2">Protocol Extensions</td>
      <td>Authorization-T</td>
      <td>ExtensionSender supports one-shot authorization extension interactions, sending authorization content and waiting for the terminal state.</td>
    </tr>
    <tr>
      <td>Notification-T</td>
      <td>Supports notification subscription, heartbeat keep-alive, completion acknowledgement, and idle timeout management.</td>
    </tr>
    <tr>
      <td rowspan="3">Orchestration-center Integration</td>
      <td>PSOP Search and Loading</td>
      <td>search_psop/load_psop search and load PSOPs from the orchestration-center by natural language intent, supporting Top-N ranking and separate connect/read timeouts.</td>
    </tr>
    <tr>
      <td>Access Authentication</td>
      <td>OrchestrationAccountAuth obtains an access token through the orchestration-center account interface, caches and renews it by validity period, and binds it to the center address, preventing cross-center token misuse.</td>
    </tr>
    <tr>
      <td>Execution Observation Reporting</td>
      <td>CenterExecutionReporting/ExecutionReporter report execution events to the orchestration-center sequentially as CloudEvents (a CNCF specification for describing event data); the local durable queue supports offline replay and idempotent deduplication; ContentCapture controls the reporting content granularity, with sensitive keys automatically masked.</td>
    </tr>
    <tr>
      <td>Registry Integration</td>
      <td>AgentCard Retrieval</td>
      <td>RegistryClient reads AgentCards from Registry Center. Use load_psop and search_psop with Orchestration Center to load and search PSOPs.</td>
    </tr>
  </tbody>
</table>

**Table 7** Observation Center v1.0.0 Feature List<a id="table_observation_center_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3">Collaboration task traces</td>
      <td>Task list</td>
      <td>Displays execution status, type aggregation, and trend charts for all collaboration tasks, with status and automation flag filters.</td>
    </tr>
    <tr>
      <td>Task detail</td>
      <td>Left panel shows collaboration topology; right panel provides Metric, Trace, Log, and Signal Dictionary tabs.</td>
    </tr>
    <tr>
      <td>Collaboration topology</td>
      <td>SVG topology showing coordinator agent to participating agents; edges aggregated by message type, error paths highlighted in red.</td>
    </tr>
    <tr>
      <td rowspan="2">Three-dimension observation</td>
      <td>17 Metric observation signals</td>
      <td>Covers A2A-T message dimension (9 signals), collaborative workflow dimension (4 signals), and agent dimension (4 signals), displayed as category bar charts with hover breakdowns.</td>
    </tr>
    <tr>
      <td>Span tree</td>
      <td>Nested by parentSpanID; nodes carry span kind badges and associated logs, with expand/collapse support.</td>
    </tr>
    <tr>
      <td rowspan="2">Data sources</td>
      <td>Query-service live data</td>
      <td>The query service reads run reports and retrieves metrics from Prometheus, traces from Jaeger and logs from OpenSearch.</td>
    </tr>
    <tr>
      <td>Built-in mock data</td>
      <td>Automatically falls back to build-time generated mock data when query service is not configured, without affecting page browsing and feature exploration.</td>
    </tr>
    <tr>
      <td rowspan="2">Runtime configuration</td>
      <td>Five-level config priority</td>
      <td>URL params > global variables > deployment config file > legacy global variables > built-in defaults; switch environments by replacing config file only.</td>
    </tr>
    <tr>
      <td>Third-party component entry</td>
      <td>Langfuse, Grafana, Prometheus self-hosted site entry cards, click to open in new tab.</td>
    </tr>
  </tbody>
</table>

**Table 8** workflow-engine-sdk-java Feature List<a id="table_we_sdk_java_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Workflow Execution</td>
      <td>PSOP Execution Engine</td>
      <td>ExecutePsop provides the high-level execution entry (ExecutePsop.builder().execute()), with the embedded WorkflowExecutor DAG executor, supporting execution topologies such as linear, parallel, conditional jump, and self-loop, handling dependency resolution, parallel scheduling, and execution lifecycle management.</td>
    </tr>
    <tr>
      <td>Host Callback Contract</td>
      <td>The host injects business decisions by implementing ControlPoint callbacks (onTask, onSelfTask, onRoute, onNegotiation); the engine never calls an LLM, and A2A-T content generation and semantic validation are performed by the host via a2a-t-sdk.</td>
    </tr>
    <tr>
      <td rowspan="1">Transport and Authentication</td>
      <td>A2A Transport and Agent Authentication</td>
      <td>A2ATransport encapsulates A2A/A2A-T transport, supporting TLS and mutual authentication; Agents declaring securitySchemes get automatic login and token management, with credentials supporting enc: encrypted storage (decrypted via A2AT_CRED_KEY).</td>
    </tr>
    <tr>
      <td rowspan="1">Protocol Extensions</td>
      <td>Extension Interactions</td>
      <td>Supports Task-T, Negotiation-T, Authorization-T, and Notification-T protocol extension interactions.</td>
    </tr>
    <tr>
      <td rowspan="2">External System Integration</td>
      <td>orchestration-center Integration</td>
      <td>ExecutePsop/LoadPsop search and execute orchestration-center workflows by intent; OrchestrationAccountAuth handles account authentication and token renewal.</td>
    </tr>
    <tr>
      <td>registry-center Integration</td>
      <td>RegistryClient fetches AgentCards from Registry Center. LoadPsop loads and searches PSOPs through Orchestration Center.</td>
    </tr>
    <tr>
      <td>Monitoring</td>
      <td>Execution reporting and telemetry</td>
      <td>Hosts can use CenterExecutionReporting to send execution events to Orchestration Center with disk buffering and retries. Separately, hosts can inject Observability for workflow and step spans and metrics.</td>
    </tr>
    <tr>
      <td rowspan="2">Spring Boot Integration</td>
      <td>Auto-configuration</td>
      <td>spring-boot-starter provides A2AAutoConfiguration, which auto-assembles AgentCard, RestHandler, DefaultRequestHandler, the event bus, and A2AController (message send/task query/cancel/subscribe), enabled via a2at.server.enabled.</td>
    </tr>
    <tr>
      <td>Sample Applications</td>
      <td>The samples module provides end-to-end samples such as HostQuickStart (minimal A2A host) and SpringSpnDemo (SPN cross-city diagnosis: Spring Boot Workbench Agent collaborating with embedded OMC Agents).</td>
    </tr>
  </tbody>
</table>

**Table 9** observability-sdk-java Feature List<a id="table_observability_sdk_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3">Signal collection</td>
      <td>Trace signals</td>
      <td>Covers workflow, step, substep, and A2A protocol operation spans; supports W3C Trace Context cross-process propagation.</td>
    </tr>
    <tr>
      <td>Metric signals</td>
      <td>17 Metric indicators covering workflow, A2A-T message, and agent dimensions; supports Counter and Histogram (including native histogram).</td>
    </tr>
    <tr>
      <td>Log signals</td>
      <td>Structured business logs and general OTLP logs; supports Log4j2 bridge.</td>
    </tr>
    <tr>
      <td rowspan="2">OTLP export</td>
      <td>Multi-protocol export</td>
      <td>Supports OTLP gRPC and HTTP/Protobuf; configurable TLS, mTLS, custom headers, and export timeout.</td>
    </tr>
    <tr>
      <td>Runtime management</td>
      <td>Supports setEnabled hot-swap, updateExporters runtime update, diagnosticSummary diagnostics.</td>
    </tr>
    <tr>
      <td rowspan="2">Security & redaction</td>
      <td>Payload suppression</td>
      <td>captureA2aPayloads(false) omits A2A request/response attributes and replaces log bodies.</td>
    </tr>
    <tr>
      <td>Sensitive data redaction</td>
      <td>redactSensitiveData(true) redacts bearer tokens, passwords, API keys in string attribute values and log bodies.</td>
    </tr>
    <tr>
      <td rowspan="2">Integration adapters</td>
      <td>A2A Java adapter</td>
      <td>observability-sdk-a2a-java wraps A2A Java transport, auto-creates protocol operation spans and injects W3C context.</td>
    </tr>
    <tr>
      <td>Log4j2 adapter</td>
      <td>observability-sdk-log4j2 provides a Log4j2 Appender that filters by Marker and forwards structured logs.</td>
    </tr>
  </tbody>
</table>

**Table 10** openan-portal Feature List<a id="table_openan_portal_features" href="#"></a>
<table border="0">
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3">Portal Framework</td>
      <td>Portal Shell</td>
      <td>Provides unified navigation, authentication, theme, internationalization (i18n), and routing capabilities; any web page can be integrated as a plugin.</td>
    </tr>
    <tr>
      <td>Plugin Mechanism</td>
      <td>Supports three loading modes: source-code plugins, local UMD bundles, and remote bundles; plugins follow the PluginManifest specification (@openan/portal-sdk provides the specification and validator).</td>
    </tr>
    <tr>
      <td>Plugin Manager</td>
      <td>Supports enabling/disabling plugins at runtime and persisting plugin preferences per user; administrators can manage accounts and roles via the user management page.</td>
    </tr>
    <tr>
      <td rowspan="2">Built-in Plugins</td>
      <td>Bundle Plugins</td>
      <td>Built-in UMD bundle plugins including registry-center, orchestration-center, observation-center, virtual-showroom, an-ontology, and scenario-showcase.</td>
    </tr>
    <tr>
      <td>Source-code Plugins</td>
      <td>The execution-center and skill-center source plugins are enabled by default. The hello-portal example and orchestration-center source plugin are disabled. The bundled plugin provides orchestration.</td>
    </tr>
    <tr>
      <td rowspan="1">Shared Components</td>
      <td>Workflow Canvas</td>
      <td>@openan/shared-workflow provides the workflow canvas component shared by the orchestration/execution plugins (UnifiedWorkflow, supporting view/edit dual modes).</td>
    </tr>
    <tr>
      <td rowspan="2">Gateway Proxy</td>
      <td>Backend Proxy</td>
      <td>Portal proxies Registry Center requests under /api/registry-center/ and Orchestration Center requests under /api/orchestrate/ (including SSE). It also supports /rest/v1/registry-center/ and /rest/v1/orchestrate/. The supplied Nginx configuration allows only GET and HEAD on /api/observe/.</td>
    </tr>
    <tr>
      <td>Observation Read-only</td>
      <td>The observation-center proxy only allows GET/HEAD requests; write operations go directly to the backend without passing through the portal.</td>
    </tr>
    <tr>
      <td rowspan="1">Deployment</td>
      <td>Containerized Deployment</td>
      <td>Provides Dockerfile and docker-compose.yml for single-container deployment (built-in Nginx, default port 8080), plus a standalone Nginx deployment script; TLS is terminated uniformly by an external gateway in production.</td>
    </tr>
  </tbody>
</table>

# Version Compatibility

## Registry-center

### Deliverables

registry-center is delivered as source code only, without binary installation packages. Source code can be obtained from the [OpenAN community registry-center repository](https://github.com/project-openan/registry-center).

**Table 1** Registry-center v1.2.0 Deliverable List

<table border="0">
  <thead>
    <tr>
      <th>Delivery Form</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Source Code</td>
      <td>registry-center source code</td>
      <td>Complete source code of registry-center, including AgentCard management, CLI client, security capabilities, and other modules</td>
    </tr>
  </tbody>
</table>

> **Note:**
>
> - registry-center delivers source code only; deliverables do not include build engineering or binary installation packages.
> - Users need to complete build and deployment installation themselves. After installation, file and directory permissions must be minimized (file permission 400, directory permission 700, executable .sh file permission 500).
> - Only files under {installation directory}/etc require writable permissions; all other files have only readable permissions.

### Operating System Version Compatibility

**Table 2** Registry-center v1.2.0 Supported Scenarios

| Operating System | Version | Architecture | Applicability |
|---------|------|------|----------|
| openEuler | 22.03 LTS SP3 | x86_64, ARM64 | Recommended for production |
| Ubuntu | 22.04 | x86_64, ARM64 | Available for production |
| Windows | Windows 10/11 | x86_64 | Development and debugging only |

> **Note:**
>
> - This project must run on a Linux operating system, supporting IPv4 network environments.
> - Windows environment is only for development and debugging; production deployment is not supported.
> - Only single-instance deployment is supported. It must be used as an internal system, cannot be exposed to the public network, and cannot be deployed as a cloud service.

### Runtime Environment Version Compatibility

**Table 3** Registry-center v1.2.0 Runtime Environment Requirements

| Software | Version Requirement | Purpose |
|-----|---------|------|
| Python | >= 3.12 | Registry-center service runtime environment |
| PostgreSQL (optional) | >= 12 | Data persistence database; not required under file storage or SQLite storage mode (nor under mysql/gauss modes) |
| Milvus (optional) | >= 2.6 | Vector database required for semantic search capability |

> **Note:**
>
> - The registry-center service is started via `python -m agent_registry.start`, defaulting to listening on `127.0.0.1:5000`.
> - IP and port can be modified as needed. The configuration file is {installation directory}/etc/conf/server.conf.
> - Defaults to file storage mode (persistence.mode=file), with data saved in {installation directory}/data/agentcard.json. Supports switching to postgresql, sqlite, mysql, or gauss storage mode. The configuration file is {installation directory}/etc/conf/persistence.conf, and database connection configurations are located in the {installation directory}/etc/conf/db/ directory (with configuration templates for each database).
> - Milvus is an optional dependency for the semantic search feature; if semantic search is not used, Milvus does not need to be deployed.

### Core Dependency Version Compatibility

**Table 4** Registry-center v1.2.0 Core Python Dependencies

| Dependency | Version | Purpose |
|-----|------|------|
| a2a-sdk[signing] | >= 1.0.0a1 | A2A protocol implementation and AgentCard signing capability |
| fastapi | >= 0.163.2 | REST API framework |
| uvicorn | >= 0.47.0 | ASGI server |
| starlette | >= 1.3.1, < 2 | ASGI framework core |
| loguru | >= 0.7.3 | Logging |
| cryptography | >= 50.0.0, < 52 | Cryptographic algorithm support |
| pymilvus | ~= 2.6.12 | Milvus vector database client (semantic search) |
| openai | >= 2.26.0 | LLM invocation for semantic search |
| PyJWT | >= 2.15.0, < 3 | JWT token processing |
| requests | >= 2.33.0, < 3 | HTTPS client |
| httpx | ~= 0.28.1 | Async HTTPS client |
| environs | ~= 15.0.1 | Environment variable parsing |
| python-dotenv | >= 1.1.0, < 2 | .env environment variable loading |
| PyYAML | >= 6.0.3 | YAML parsing |
| limits | ~= 4.0.0 | Rate limiting |
| psycopg2-binary | >= 2.9.10 | PostgreSQL driver |
| PyMySQL | >= 1.1.0, < 2.0 | MySQL driver |
| DBUtils | >= 3.0, < 4.0 | Database connection pool |
| neo4j | >= 5.0.0 | Knowledge graph database client |

> **Note:**
>
> - See requirements.txt for the complete dependency list.
> - a2a-sdk[signing] supports AgentCard signing and verification. Signing depends on the configuration and key material.
> - The registry authorizes requests by operation and role. Operators configure identity providers, trust material and key management. The registry has no standalone user directory.
> - Certificate requirements: Identity certificate server.cer (required, pem encoding, X.509v3 format), private key server_key.pem (required, pem encoding), private key password cert_pwd (required, stored in ciphertext), trust certificate trust.cer (required when verify_client=true), revocation list revocationlist.crl (optional).
> - Certificate verification failure will cause process startup failure; certificate changes require process restart to take effect.

## Orchestration-center

### Deliverables

This version of orchestration-center only provides source code, without binary installation packages. Source code can be obtained from the [OpenAN community orchestration-center repository](https://github.com/project-openan/orchestration-center/tree/v1.2.0).

**Table 1** Orchestration-center v1.2.0 Deliverable List

<table border="0">
  <thead>
    <tr>
      <th>Delivery Form</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Source Code</td>
      <td>orchestration-center source code</td>
      <td>Complete source code of orchestration-center, including backend orchestration engine, frontend workflow designer, and sample Agents</td>
    </tr>
  </tbody>
</table>

> **Note:**
>
> - This version only delivers source code; deliverables do not include build engineering or binary installation packages.
> - Users need to complete build and deployment installation themselves.

### Operating System Version Compatibility

**Table 2** Orchestration-center v1.2.0 Supported Scenarios

| Operating System | Version | Architecture | Applicability |
|---------|------|------|----------|
| openEuler | 22.03 LTS SP3 | x86_64, ARM64 | Recommended for production |
| Ubuntu | 22.04 | x86_64, ARM64 | Available for production |
| Windows | Windows 10/11 | x86_64 | Development and debugging only |

> **Note:**
>
> - Production environments must be deployed on Linux operating systems.
> - Windows environment is only for development and debugging; production deployment is not supported.
> - Mixed deployment of different OS within the same cluster is not supported.

### Runtime Environment Version Compatibility

**Table 3** Orchestration-center v1.2.0 Runtime Environment Requirements

| Software | Version Requirement | Purpose |
|-----|---------|------|
| Python | >= 3.12 | Backend orchestration engine runtime environment |
| Node.js | >= 20.19 | Frontend workflow designer runtime environment |
| PostgreSQL (optional) | >= 12 | Data persistence database; not required under file storage mode |
| MySQL (optional) | >= 8.0.19 | Data persistence database (persistence_mode=mysql); not required under file storage mode |

> **Note:**
>
> - The backend service is started via `python -m orchestrate.start`, defaulting to listening on `127.0.0.1:5001`.
> - The frontend service is started via `npm run dev`, defaulting to listening on `localhost:3003`.
> - Sample Agents are started via `python -m samples.start_agents_server`, as optional components, but workflow execution depends on sample Agents providing A2A Agent endpoints.
> - Defaults to file storage mode (persistence_mode=file), with data saved in the {installation directory}/data/workflow_storage directory. To switch to PostgreSQL or MySQL, configure persistence_mode=postgresql/mysql respectively, and modify the database connection information in {installation directory}/etc/conf/db/postgresql.json or etc/conf/db/mysql.json (both provide .template files; MySQL also supports MYSQL_* environment variable configuration).

### Core Dependency Version Compatibility

**Table 4** Orchestration-center v1.2.0 Core Python Dependencies

| Dependency | Version | Purpose |
|-----|------|------|
| a2a-t-sdk | >= 1.2.0,<2 | A2A-T protocol capabilities (content generation and validation, fulfillment negotiation) |
| a2a-sdk | >= 1.1.2,<2 | A2A protocol implementation (http-server + grpc) |
| workflow-exec-engine | == 1.0.0 | Workflow execution engine (Host Agent workflow DAG execution and A2A-T transport) |
| fastapi | >= 0.135.1 | REST API framework |
| uvicorn | >= 0.42 | ASGI server |
| pydantic | >= 2.12.5 | Data model validation |
| openai | >= 2.26.0 | LLM invocation |
| python-dotenv | >= 1.1.0 | .env secret loading |
| loguru | >= 0.7.3 | Logging |
| PyYAML | >= 6.0.3 | YAML parsing |
| pymupdf | No version constraint | PDF document parsing |
| psycopg2-binary | >= 2.9.10 | PostgreSQL driver (persistence_mode=postgresql) |
| PyMySQL | >= 1.1.0,<2 | MySQL driver (persistence_mode=mysql) |
| DBUtils | >= 3.0,<4 | Database connection pooling (MySQL mode) |
| cryptography | >= 41.0.0 | Credential encryption |
| bcrypt | >= 4.0 | Password hashing |
| limits | >= 5.8.0 | Interface rate limiting |
| python-multipart | >= 0.0.24 | File upload parsing |
| rfc8785 | == 0.1.4 | JSON Canonicalization Scheme (JCS) |

> **Note:**
>
> - See requirements.txt for the complete dependency list.
> - Dependency names in the table are PyPI package names. a2a-t-sdk is the Python SDK (published from the a2a-t-sdk-python repository) and differs from the Java SDK described in the a2a-t-sdk-java section.
> - LLM model definitions are in etc/config/models.yaml, with secrets read by name from the process environment or the repository-root .env; A2A-T host-side configuration (A2AT_LLM_*) also reads the repository-root .env; the two are independent with no automatic derivation.

## a2a-t-sdk-python

### Deliverables

The initial release of a2a-t-sdk-python only provides source code, without binary installation packages. Source code can be obtained from the [OpenAN community a2a-t-sdk-python repository](https://github.com/project-openan/a2a-t-sdk-python).

**Table 1** a2a-t-sdk-python v1.2.3 Deliverable List

<table border="0">
  <thead>
    <tr>
      <th>Delivery Form</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Source Code</td>
      <td>a2a-t-sdk-python source code</td>
      <td>Complete source code of A2A-T SDK, including client task prompt generation, server compliance validation, multi-round negotiation, LLM runtime, and prompt resource management modules</td>
    </tr>
  </tbody>
</table>


> **Note:**
>
> - The initial release only delivers source code; deliverables do not include build engineering or binary installation packages.
> - Users need to complete build and installation themselves via `uv sync --dev` or `pip install -e .`.

### Operating System Version Compatibility

**Table 2** a2a-t-sdk-python v1.2.3 Supported Scenarios

| Operating System | Version | Architecture | Applicability |
|---------|------|------|----------|
| openEuler | 22.03 LTS SP3 | x86_64, ARM64 | Recommended for production |
| Ubuntu | 22.04 / 24.04 | x86_64, ARM64 | Available for production |
| macOS | 13+ | x86_64, Apple Silicon | Development and debugging |
| Windows | Windows 10/11 | x86_64 | Development and debugging only |

> **Note:**
>
> - a2a-t-sdk-python is a pure Python package with no platform-native dependencies, theoretically supporting all platforms where Python 3.12+ can run.
> - Windows and macOS environments are only for development and debugging; production deployment is not supported.
> - This SDK itself does not provide HTTP services; the transport layer and deployment environment must be provided by the integrator's business system.

### Runtime Environment Version Compatibility

**Table 3** a2a-t-sdk-python v1.2.3 Runtime Environment Requirements

| Software | Version Requirement | Purpose |
|-----|---------|------|
| Python | >= 3.12 | SDK runtime environment |
| uv (recommended) / pip | uv >= 0.4 / pip >= 23 | Package management and build tools |
| LLM service | OpenAI protocol compatible | Dependency for LLM invocation scenarios such as task prompt generation, slot extraction, semantic validation |

> **Note:**
>
> - It is recommended to use uv for package management, installing dependencies via `uv sync --dev`; `pip install -e .` can also be used for installation.
> - LLM service is a required dependency. All LLM-related features of the SDK (scenario identification, slot extraction, semantic validation, negotiation interaction) depend on external LLM services.
> - The openai adapter is pre-registered by default. Other model services (such as DeepSeek, Gemini, Qwen, etc.) can be connected through `A2AT_LLM_BASE_URL` and `A2AT_LLM_API_KEY` configuration.
> - The configuration file template is available at `package_data/env.example`. Copy it to a `.env` file and modify as needed when using.

### Core Dependency Version Compatibility

**Table 4** a2a-t-sdk-python v1.2.3 Core Python Dependencies

| Dependency | Version | Purpose |
|-----|------|------|
| openai | latest | OpenAI-compatible protocol LLM client, used for LLM invocations such as scenario identification, slot extraction, semantic validation, negotiation interaction |
| jsonschema | >= 4.23.0 | JSON Schema validation, used for structural validation of slot values on the server side |
| python-dotenv | >= 1.1.0 | Environment variable loading, used to read SDK configuration from .env files |

> **Note:**
>
> - See `pyproject.toml` for the complete dependency list.
> - The openai library is the core dependency for LLM invocation, supporting multiple model service backends through its compatible protocol.
> - jsonschema is used for the slot Schema validation stage in the server-side compliance validation pipeline.
> - python-dotenv is responsible for loading configuration from .env files at SDK startup. All configuration items are injected through environment variables.
> - Development dependencies include: pytest (>= 8.0.0, testing framework), ruff (>= 0.3.0, code checking and formatting), mypy (>= 1.9.0, type checking).

### Configuration Item Compatibility

**Table 5** a2a-t-sdk-python v1.2.3 Configuration Item Description

| Configuration Category | Configuration Item | Default Value | Description |
|---------|-------|-------|------|
| Prompt Runtime | A2AT_LANGUAGE | en-US | Prompt resource language, supporting zh-CN, en-US |
| Prompt Runtime | A2AT_PROMPT_SOURCE_TYPE | local_file | Prompt resource source type |
| Prompt Runtime | A2AT_PROMPT_RESOURCE_LOCAL_ROOT_DIR | In-package default directory | Custom resource root directory path |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_ENABLED | false | Whether to enable server-side compliance validation |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_GUARDRAIL_PROVIDER | noop | Guardrail provider (currently only noop) |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_GUARDRAIL_TIMEOUT_SECONDS | 10 | Guardrail request timeout (seconds) |
| LLM Runtime | A2AT_LLM_PROVIDER | deepseek | LLM provider name |
| LLM Runtime | A2AT_LLM_MODEL | deepseek-chat | Model name |
| LLM Runtime | A2AT_LLM_API_KEY | (empty) | API key (required) |
| LLM Runtime | A2AT_LLM_BASE_URL | https://api.deepseek.com | API base URL |
| LLM Runtime | A2AT_LLM_MAX_TOKENS | 2000 | Maximum token count |
| LLM Runtime | A2AT_LLM_TEMPERATURE | 0 | Sampling temperature |
| LLM Runtime | A2AT_LLM_TIMEOUT_SECONDS | 60 | Request timeout (seconds) |
| LLM Runtime | A2AT_LLM_HISTORY_WINDOW | 10 | Conversation history window message count |
| LLM Runtime | A2AT_LLM_SESSION_MAX_TOTAL | 300 | Maximum total sessions |
| LLM Runtime | A2AT_LLM_SESSION_MAX_PER_PROVIDER | 100 | Maximum sessions per Provider |
| Negotiation | A2AT_NEGOTIATION_STATE_STORE_TYPE | in_memory | Negotiation state storage type |

> **Note:**
>
> - All configuration items are managed through .env files. See `package_data/env.example` for the configuration template.
> - A2AT_LLM_API_KEY is required and must be configured with a valid LLM service API key.
> - A2AT_LLM_BASE_URL can be replaced with any OpenAI protocol-compatible service endpoint. Connecting to different model services only requires modifying this configuration and the corresponding API_KEY.
> - Compliance validation-related configurations only affect server-side behavior; the client side does not need to be concerned.
> - A2AT_PROMPT_COMPLIANCE_GUARDRAIL_PROVIDER currently only supports noop (pass-through). aws_bedrock and azure_content_safety are reserved extension interfaces and are not yet implemented.

### Protocol Standard Compatibility

**Table 6** Protocol Standards Followed by a2a-t-sdk-python v1.2.3

| Standard | Version | Description |
|-----|------|------|
| IG1453 A Structured Prompt of Agent to Agent Protocol for Telecoms (A2AT) | v1.0.0 | A2A-T structured prompt protocol standard published by TM Forum |
| IG1453 Agent to Agent Protocol for Telecoms (A2AT) | v2.0.0 | A2A-T protocol standard published by TM Forum, covering negotiation extensions |

> **Note:**
>
> - a2a-t-sdk-python is the reference implementation SDK for the A2A-T protocol standard. Task prompt format and negotiation process follow the above protocol standards.
> - The A2A-T protocol is the telecom domain extension of the A2A (Agent-to-Agent) protocol, standardized and published by TM Forum.


## a2a-t-sdk-java

### Deliverables

The initial release of a2a-t-sdk-java only provides source code, without binary installation packages. Source code can be obtained from the [OpenAN community a2a-t-sdk-java repository](https://github.com/project-openan/a2a-t-sdk-java).

**Table 1** a2a-t-sdk-java v1.2.3 Deliverable List

<table border="0">
  <thead>
    <tr>
      <th>Delivery Form</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Source Code</td>
      <td>a2a-t-java source code</td>
      <td>Complete source code of a2a-t-sdk-java, including 9 Maven modules: core model, resource management, LLM runtime, prompt processing, negotiation runtime, client facade, server facade, and sample integration</td>
    </tr>
    <tr>
      <td>Maven Artifact</td>
      <td>a2a-t-bom</td>
      <td>Bill of Materials, for unified management of A2A-T module version dependencies</td>
    </tr>
    <tr>
      <td>Maven Artifact</td>
      <td>a2a-t-client</td>
      <td>Client SDK module, providing A2ATClient facade and task prompt generation capability</td>
    </tr>
    <tr>
      <td>Maven Artifact</td>
      <td>a2a-t-server</td>
      <td>Server SDK module, providing A2ATServer facade and task prompt compliance validation capability</td>
    </tr>
  </tbody>
</table>

> **Note:**
>
> - The initial release only delivers source code. Integrators need to build artifacts through Maven.
> - Users can import the SDK through Maven dependencies, or build it themselves via `mvn -DskipTests package`.

### Operating System Version Compatibility

**Table 2** a2a-t-sdk-java v1.2.3 Supported Scenarios

| Operating System | Version | Architecture | Applicability |
|---------|------|------|----------|
| openEuler | 22.03 LTS SP3 | x86_64, ARM64 | Recommended for production |
| Ubuntu | 22.04 / 24.04 | x86_64, ARM64 | Available for production |
| macOS | 13+ | x86_64, Apple Silicon | Development and debugging |
| Windows | Windows 10/11 | x86_64 | Development and debugging only |

> **Note:**
>
> - a2a-t-sdk-java is a pure Java SDK with no platform-native dependencies, theoretically supporting all platforms where JDK 17+ can run.
> - Windows and macOS environments are only for development and debugging; production deployment is not supported.
> - This SDK itself does not provide HTTP services; the transport layer and deployment environment must be provided by the integrator's business system.

### Runtime Environment Version Compatibility

**Table 3** a2a-t-sdk-java v1.2.3 Runtime Environment Requirements

| Software | Version Requirement | Purpose |
|-----|---------|------|
| JDK | >= 17 | SDK runtime environment |
| Maven | >= 3.8 | Build and dependency management tool |
| LLM service | OpenAI protocol compatible | Dependency for LLM invocation scenarios such as scenario identification, slot extraction, semantic validation |

> **Note:**
>
> - JDK 17 is the minimum version requirement. LTS versions (JDK 17 or JDK 21) are recommended.
> - The build command is `mvn -DskipTests package`; run tests using `mvn test`.
> - LLM service is a required dependency. All LLM-related features of the SDK (scenario identification, slot extraction, semantic validation, negotiation interaction) depend on external LLM services.
> - The openai adapter is pre-registered by default. Other model services (such as DeepSeek, Gemini, Qwen, etc.) can be connected through `A2AT_LLM_BASE_URL` and `A2AT_LLM_API_KEY` configuration.
> - The configuration file template is available at `package_data/env.example`. Copy it to a `.env` file and modify as needed when using. The SDK does not automatically discover .env files; the path must be explicitly provided by the caller.

### Core Dependency Version Compatibility

**Table 4** a2a-t-sdk-java v1.2.3 Core Dependencies

| Dependency | Version | Purpose |
|-----|------|------|
| Lombok | 1.18.38 | Code generation (annotation processor, provided scope) |
| Jackson Databind | 2.20.1 | JSON serialization and deserialization |
| Jackson Annotations | 2.20.1 | Jackson annotation support |
| Jackson Core | 2.20.1 | Jackson core parser |
| OpenAI Java SDK (okhttp) | 4.36.0 | OpenAI-compatible protocol LLM client |
| OpenAI Java Core | 4.36.0 | OpenAI Java SDK core module |
| JUnit Jupiter | 5.10.2 | Unit testing framework |

> **Note:**
>
> - See each module's `pom.xml` for the complete dependency list.
> - Lombok is a compile-time dependency (provided scope) and is not required at runtime.
> - OpenAI Java SDK is the core dependency for LLM invocation, supporting multiple model service backends through its compatible protocol.
> - A2A Java SDK (v1.0.0.Beta1) is only used for the `a2a-t-sample` sample module and is not a required SDK runtime dependency.

### Module Version Compatibility

**Table 5** a2a-t-sdk-java v1.2.3 Module List

| Module | ArtifactId | Purpose | Dependent Modules |
|------|-----------|------|----------|
| BOM | a2a-t-bom | Unified version management; integrators manage all module versions by importing BOM | None |
| Core | a2a-t-core | Shared abstractions and value types (OperationResult, PromptMessage, configuration models, exception hierarchy, etc.) | None |
| Resources | a2a-t-resources | Packaged prompt resources and loaders (scenario definitions, slot Schemas, templates, system prompts) | a2a-t-core |
| LLM | a2a-t-llm | LLM Provider integration (adapter interface, OpenAI-compatible adapter, session management, structured generation) | a2a-t-core |
| Prompt | a2a-t-prompt | Prompt templates, rendering, Schema validation (scenario identification, slot extraction, template rendering, semantic validation) | a2a-t-core, a2a-t-resources, a2a-t-llm |
| Negotiation | a2a-t-negotiation | Negotiation workflow and state processing (four negotiation types, state machine, storage interface, Handler registration) | a2a-t-core |
| Client | a2a-t-client | Client facade (A2ATClient), providing task prompt generation and client negotiation capability | a2a-t-core, a2a-t-llm, a2a-t-prompt, a2a-t-negotiation |
| Server | a2a-t-server | Server facade (A2ATServer), providing task prompt compliance validation and server negotiation capability | a2a-t-core, a2a-t-llm, a2a-t-prompt, a2a-t-negotiation |
| Sample | a2a-t-sample | End-to-end sample, integrating A2A Java SDK to demonstrate complete client-server interaction process | a2a-t-client, a2a-t-server |

> **Note:**
>
> - Most integration scenarios only need to import `a2a-t-client` or `a2a-t-server`; Maven will automatically transitively depend on the required other modules.
> - Importing version management through BOM can avoid module version inconsistency issues:
>   ```xml
>   <dependencyManagement>
>       <dependencies>
>           <dependency>
>               <groupId>net.openan.a2a-t.sdk</groupId>
>               <artifactId>a2a-t-bom</artifactId>
>               <version>1.2.3</version>
>               <type>pom</type>
>               <scope>import</scope>
>           </dependency>
>       </dependencies>
>   </dependencyManagement>
>   ```
> - `a2a-t-sample` is an optional module, not published as an SDK artifact, and is only for development reference.

### Configuration Item Compatibility

**Table 6** a2a-t-sdk-java v1.2.3 Configuration Item Description

| Configuration Category | Configuration Item | Default Value | Description |
|---------|-------|-------|------|
| Prompt Runtime | A2AT_LANGUAGE | en-US | Prompt resource language, supporting zh-CN, en-US |
| Prompt Runtime | A2AT_PROMPT_SOURCE_TYPE | local_file | Prompt resource source type |
| Prompt Runtime | A2AT_PROMPT_RESOURCE_LOCAL_ROOT_DIR | Parent directory of .env file location | Custom resource root directory path |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_ENABLED | false | Whether to enable server-side compliance validation |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_GUARDRAIL_PROVIDER | noop | Guardrail provider (currently only noop) |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_GUARDRAIL_TIMEOUT_SECONDS | 10.0 | Guardrail request timeout (seconds) |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_GUARDRAIL_POLICY_ID | (empty) | Guardrail policy identifier |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_GUARDRAIL_ENDPOINT | (empty) | Guardrail service endpoint |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_GUARDRAIL_REGION | (empty) | Service region |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_GUARDRAIL_CREDENTIALS_REF | (empty) | Credentials reference |
| LLM Runtime | A2AT_LLM_PROVIDER | openai_compatible | LLM provider name, supporting openai_compatible and local_rule |
| LLM Runtime | A2AT_LLM_MODEL | (empty) | Model name |
| LLM Runtime | A2AT_LLM_API_KEY | (empty) | API key (required) |
| LLM Runtime | A2AT_LLM_BASE_URL | (empty) | API base URL |
| LLM Runtime | A2AT_LLM_MAX_TOKENS | 2048 | Maximum token count |
| LLM Runtime | A2AT_LLM_TEMPERATURE | 0.2 | Sampling temperature |
| LLM Runtime | A2AT_LLM_TIMEOUT_SECONDS | 30.0 | Request timeout (seconds) |
| LLM Runtime | A2AT_LLM_HISTORY_WINDOW | 12 | Conversation history window message count |
| LLM Runtime | A2AT_LLM_SESSION_MAX_TOTAL | 300 | Maximum total sessions |
| LLM Runtime | A2AT_LLM_SESSION_MAX_PER_PROVIDER | 100 | Maximum sessions per Provider |
| Negotiation | A2AT_NEGOTIATION_STATE_STORE_TYPE | in_memory | Negotiation state storage type |

> **Note:**
>
> - All configuration items are managed through .env files. See `package_data/env.example` for the configuration template.
> - The SDK does not automatically discover .env files; the caller must explicitly provide the .env file path via `new A2ATClient(Path envPath)` or `new A2ATServer(Path envPath)`.
> - A2AT_LLM_API_KEY is required and must be configured with a valid LLM service API key.
> - A2AT_LLM_BASE_URL can be replaced with any OpenAI protocol-compatible service endpoint. Connecting to different model services only requires modifying this configuration and the corresponding API_KEY.
> - Compliance validation-related configurations only affect server-side behavior; the client side does not need to be concerned.
> - A2AT_PROMPT_COMPLIANCE_GUARDRAIL_PROVIDER currently only supports noop (pass-through). aws_bedrock and azure_content_safety are reserved extension interfaces and are not yet implemented.

### Protocol Standard Compatibility

**Table 7** Protocol Standards Followed by a2a-t-sdk-java v1.2.3

| Standard | Version | Description |
|-----|------|------|
| IG1453 A Structured Prompt of Agent to Agent Protocol for Telecoms (A2AT) | v1.0.0 | A2A-T structured prompt protocol standard published by TM Forum |
| IG1453 Agent to Agent Protocol for Telecoms (A2AT) | v2.0.0 | A2A-T protocol standard published by TM Forum, covering negotiation extensions |

> **Note:**
>
> - a2a-t-sdk-java is the Java reference implementation SDK for the A2A-T protocol standard. Task prompt format and negotiation process follow the above protocol standards.
> - The A2A-T protocol is the telecom domain extension of the A2A (Agent-to-Agent) protocol, standardized and published by TM Forum.
> - Negotiation context transmission follows the A2A project telecom extension URI convention, carried in Task.metadata through the `https://projects.tmforum.org/a2aproject/telecommunication/extensions/DATA-NEGOTIATION-T/v1` key.

## workflow-engine-sdk-java

### Deliverables

workflow-engine-sdk-java is currently released as v1.0.0 and is delivered in two forms: Maven artifacts and source code, with the artifacts net.openan.workflow.sdk:workflow-engine and net.openan.workflow.sdk:spring-boot-starter available from the [Maven Central page](https://central.sonatype.com/artifact/net.openan.workflow.sdk/workflow-engine/1.0.0). Source code can be obtained from the [OpenAN community workflow-engine-sdk-java repository](https://github.com/project-openan/workflow-engine-sdk-java).

**Table 1** workflow-engine-sdk-java v1.0.0 Deliverable List

<table border="0">
  <thead>
    <tr>
      <th>Delivery Form</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Source Code</td>
      <td>workflow-engine-sdk-java source code</td>
      <td>Complete source code, including three Maven modules: core engine, Spring Boot Starter, and samples</td>
    </tr>
    <tr>
      <td>Maven Artifact</td>
      <td>workflow-engine</td>
      <td>Core engine module, providing workflow DAG execution, A2A transport and authentication, protocol extensions, and orchestration-center/registry-center integration capabilities (groupId: net.openan.workflow.sdk)</td>
    </tr>
    <tr>
      <td>Maven Artifact</td>
      <td>spring-boot-starter</td>
      <td>Spring Boot auto-configuration module, providing A2A server auto-assembly capability</td>
    </tr>
  </tbody>
</table>

> **Note:**
>
> - Release versions are published to Maven Central; import the artifact for your integration method: workflow engine `net.openan.workflow.sdk:workflow-engine:1.0.0`, or Spring Boot server auto-configuration `net.openan.workflow.sdk:spring-boot-starter:1.0.0`.
> - Users can import the SDK via Maven dependencies, or build it themselves via `mvn -B clean verify` (use `mvn -DskipTests package` to skip tests).
> - samples is a sample module (workflow-engine-samples) and is not released as an SDK artifact; it is for development reference only.

### Operating System Version Compatibility

**Table 2** workflow-engine-sdk-java v1.0.0 Supported Scenarios

| Operating System | Version | Architecture | Applicability |
|---------|------|------|----------|
| openEuler | 22.03 LTS SP3 | x86_64, ARM64 | Recommended for production |
| Ubuntu | 22.04 | x86_64, ARM64 | Available for production |
| Windows | Windows 10/11 | x86_64 | Development and debugging only |

> **Note:**
>
> - The SDK is a pure Java library deployed with the host application, theoretically supporting all platforms where JDK 17+ can run.
> - Windows environment is only for development and debugging; production deployment is not supported.
> - Except for the Spring Boot Starter, the SDK itself does not provide HTTP services; the transport layer and deployment environment must be provided by the integrator's business system.

### Runtime Environment Version Compatibility

**Table 3** workflow-engine-sdk-java v1.0.0 Runtime Environment Requirements

| Software | Version Requirement | Purpose |
|-----|---------|------|
| JDK | >= 17 | SDK runtime environment |
| Maven | >= 3.6 | Build and dependency management tool |

> **Note:**
>
> - The engine itself does not call LLMs; when host callbacks are used together with a2a-t-sdk, LLM-related functions depend on an external LLM service (OpenAI protocol compatible).

### Core Dependency Version Compatibility

**Table 4** workflow-engine-sdk-java v1.0.0 Core Dependencies

| Dependency | Version | Purpose |
|-----|------|------|
| A2A Java SDK (org.a2aproject.sdk) | 1.2.0.Final | A2A protocol implementation (spec-grpc/transport) |
| a2a-t-sdk (net.openan.a2a-t.sdk) | 1.1.1 | A2A-T client/server facades (used by host callbacks) |
| Jackson Databind/Annotations/Core | 2.22.0 | JSON serialization and deserialization |
| Lombok | 1.18.38 | Code generation (annotation processor, provided scope) |
| Spring Boot | 3.3.10 | spring-boot-starter auto-configuration |
| gRPC | 1.81.0 | A2A gRPC transport |
| net.openan:observability-sdk | 1.0.0 | Workflow and step telemetry |
| Log4j2 | 2.24.3 | Logging |
| JUnit Jupiter | 5.10.2 | Unit testing framework |

> **Note:**
>
> - See the pom.xml of each module for the complete dependency list.
> - Lombok is a compile-time dependency (provided scope) and is not required at runtime.

### Module Version Compatibility

**Table 5** workflow-engine-sdk-java v1.0.0 Module List

| Module | ArtifactId | Purpose |
|------|-----------|------|
| Core Engine | workflow-engine | Workflow DAG execution, A2A transport and authentication, protocol extensions, orchestration-center/registry-center integration |
| Spring Boot Starter | spring-boot-starter | A2A server Spring Boot auto-configuration (A2AAutoConfiguration, A2AController, etc.) |
| Samples | workflow-engine-samples | End-to-end samples such as HostQuickStart and SpringSpnDemo |

### Configuration Item Compatibility

**Table 6** workflow-engine-sdk-java v1.0.0 Configuration Item Description

| Category | Configuration Item | Default Value | Description |
|---------|-------|-------|------|
| Protocol Debugging | WORKFLOW_ENGINE_PROTOCOL_INCLUDE_BODY | true | Whether protocol debug logs output request/response bodies |
| Protocol Debugging | WORKFLOW_ENGINE_PROTOCOL_MAX_BODY_CHARS | 100000 | Maximum character count of protocol log bodies |
| Prompt Runtime | A2AT_LANGUAGE | zh-CN | Prompt resource language, supporting zh-CN and en-US |
| Prompt Runtime | A2AT_PROMPT_SOURCE_TYPE | classpath | Prompt resource source type (classpath/local_file) |
| Prompt Runtime | A2AT_PROMPT_RESOURCE_LOCAL_ROOT_DIR | (empty) | Custom resource root directory path |
| Compliance Validation | A2AT_PROMPT_COMPLIANCE_ENABLED | false | Whether to enable server-side compliance validation |
| LLM Runtime | A2AT_LLM_PROVIDER | openai | LLM provider (OpenAI-compatible API) |
| LLM Runtime | A2AT_LLM_MODEL | deepseek-chat | Model name |
| LLM Runtime | A2AT_LLM_API_KEY | (placeholder) | API key |
| LLM Runtime | A2AT_LLM_BASE_URL | https://api.deepseek.com | API base address |
| LLM Runtime | A2AT_LLM_MAX_TOKENS | 4000 | Maximum number of tokens |
| LLM Runtime | A2AT_LLM_TEMPERATURE | 0 | Sampling temperature |
| LLM Runtime | A2AT_LLM_TIMEOUT_SECONDS | 60 | Request timeout (seconds) |
| LLM Runtime | A2AT_LLM_HISTORY_WINDOW | 10 | Number of messages in the conversation history window |
| LLM Runtime | A2AT_LLM_SESSION_MAX_TOTAL | 300 | Maximum total number of sessions |
| LLM Runtime | A2AT_LLM_SESSION_MAX_PER_PROVIDER | 100 | Maximum sessions per provider |
| Negotiation | A2AT_NEGOTIATION_STATE_STORE_TYPE | in_memory | Negotiation state storage type |
| Credential Encryption | A2AT_CRED_KEY | (placeholder) | Credential encryption key (32-byte hex, used to decrypt enc:-prefixed passwords) |

> **Note:**
>
> - Configuration items are managed through the .env file and OS environment variables; the configuration template is .env.example at the repository root.
> - The engine itself does not call LLMs; the A2AT_LLM_* configurations are used by host callback components (together with a2a-t-sdk).

## openan-portal

### Deliverables

openan-portal is the OpenAN Unified Portal (pluggable Portal framework), deployed as a static frontend with Nginx, with backend services deployed externally. Source code can be obtained from the [OpenAN community openan-portal repository](https://github.com/project-openan/openan-portal).

**Table 1** openan-portal v1.2.0 Deliverable List

<table border="0">
  <thead>
    <tr>
      <th>Delivery Form</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Source Code</td>
      <td>openan-portal source code</td>
      <td>Complete source code, including the Portal shell, the @openan/portal-sdk plugin specification, the @openan/shared-workflow shared canvas components, built-in plugins, and integration adapters</td>
    </tr>
    <tr>
      <td>Deployment Assets</td>
      <td>Dockerfile / docker-compose.yml</td>
      <td>Single-container deployment assets with built-in Nginx listening on port 8080 by default, backend services deployed externally</td>
    </tr>
    <tr>
      <td>Deployment Package</td>
      <td>openan-portal-v1.2.0.tar.gz</td>
      <td>Full v1.2.0 deployment package with static assets, bundled plugins, deployment scripts and bilingual deployment guides; after extraction run sha256sum -c SHA256SUMS to verify integrity, then deploy following the bundled README-DEPLOY-EN.md / README-DEPLOY.md</td>
    </tr>
    <tr>
      <td>Deployment Package</td>
      <td>openan-portal-dist.tar.gz</td>
      <td>Static-assets-only package for integrations with an existing deployment pipeline; deployment scripts and the integrity checklist are not included</td>
    </tr>
  </tbody>
</table>

> **Note:**
>
> - The full deployment package and its verification/deployment files can be downloaded from the [openan-portal v1.2.0 Release](https://github.com/project-openan/openan-portal/releases/tag/v1.2.0); the release build verifies required routes and asset hashes.
> - The image can be built and deployed via `docker compose up --build` (image name openan-portal:local); a standalone Nginx deployment script is also provided.
> - The portal itself defaults to HTTP; in production, TLS is terminated uniformly by an external gateway/load balancer.

### Operating System Version Compatibility

**Table 2** openan-portal v1.2.0 Supported Scenarios

| Operating System | Version | Architecture | Applicability |
|---------|------|------|----------|
| openEuler | 22.03 LTS SP3 | x86_64, ARM64 | Recommended for production (container deployment) |
| Ubuntu | 22.04 | x86_64, ARM64 | Available for production (container deployment) |
| Windows/macOS | 10/11, 13+ | x86_64 | Development and debugging only |

> **Note:**
>
> - The portal runs as a static frontend plus Nginx; container deployment is recommended in production.
> - Windows/macOS environments are only for development and debugging.

### Runtime Environment Version Compatibility

**Table 3** openan-portal v1.2.0 Runtime Environment Requirements

| Software | Version Requirement | Purpose |
|-----|---------|------|
| Node.js | >= 20.19 | Frontend build and local development |
| Docker Engine | Compose v2 support | Containerized deployment |

> **Note:**
>
> - Portal accesses Registry Center and Orchestration Center through a gateway. The standalone template forwards read-only `/api/observe/` requests to `127.0.0.1:5002`. See [Quick Start](quick_start.md#observation-center-manual-installation) for the observability query API.
> - The default port is 3003 in development mode (npm run dev) and 8080 for the production container.
> - The portal login/user management UI depends on the orchestration-center backend authentication APIs (/auth/*, carried by session cookies); the registry-center itself has no built-in user management system.

## Knowledge-service

### Deliverables

The initial release of knowledge-service provides source code and Docker Compose deployment assets, without binary installation packages. Source code can be obtained from the [OpenAN community knowledge-service repository](https://github.com/project-openan/knowledge-service).

**Table 1** knowledge-service v1.0.0 Deliverable List

<table border="0">
  <thead>
    <tr>
      <th>Delivery Form</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Source Code</td>
      <td>knowledge-service source code</td>
      <td>Complete source code of the Knowledge Studio web application, the FastAPI backend, and the deployment assets</td>
    </tr>
    <tr>
      <td>Deployment Assets</td>
      <td>deploy/docker-compose.yml</td>
      <td>Compose definition of the four services (postgresql, opensearch, backend, web) and the data volumes</td>
    </tr>
  </tbody>
</table>

> **Note:**
>
> - The initial release only delivers source code and deployment assets; deliverables do not include prebuilt images.
> - Images are built from backend/Dockerfile and the frontend build during `docker compose up --build`.
> - Model endpoints (LLM, Embedding, Reranker) are provided by the deployment; the service does not bundle a model.

### Runtime Environment Version Compatibility

**Table 2** knowledge-service v1.0.0 Runtime Environment Requirements

| Software | Version Requirement | Purpose |
|-----|---------|------|
| Python | 3.11 | Backend runtime (inside the backend container) |
| Node.js | 22 | Frontend build |
| PostgreSQL with pgvector | 16 with pgvector 0.8.7 | Business data and vector storage |
| OpenSearch | 2.19.6 with IK analyzer | Keyword retrieval index |

> **Note:**
>
> - The Compose deployment provides PostgreSQL and OpenSearch as containers (`pgvector/pgvector:0.8.7-pg16`, `openan/knowledge-opensearch:2.19.6-ik`).
> - Knowledge base files are stored in the `kbdata` volume when `RKB_STORAGE_BACKEND=local` (default).
> - knowledge-service runs as Docker Compose services and requires Docker Engine with Docker Compose v2 supporting `up --wait`; only single-host deployment is supported, with default host ports `8080` (web) and `8091` (backend). On Linux, OpenSearch requires `vm.max_map_count` of at least `262144`.

### Core Dependency Version Compatibility

**Table 3** knowledge-service v1.0.0 Core Python Dependencies

| Dependency | Version | Purpose |
|-----|------|------|
| fastapi | 0.162.0 | REST API framework |
| uvicorn | 0.54.0 | ASGI server |
| pydantic | 2.11.10 | Request and response models |
| psycopg2-binary | 2.9.9 | PostgreSQL driver |
| requests | 2.34.2 | HTTP client |

> **Note:**
>
> - See backend/requirements.txt for the complete dependency list. All direct dependencies are pinned with `==`.

## workflow-engine-sdk-python

### Deliverables

workflow-engine-sdk-python is currently released as v1.0.0 and is delivered in two forms: a PyPI package and source code, with the package name workflow-exec-engine available from the [PyPI package page](https://pypi.org/project/workflow-exec-engine/). Source code can be obtained from the [OpenAN community workflow-engine-sdk-python repository](https://github.com/project-openan/workflow-engine-sdk-python).

**Table 1** workflow-engine-sdk-python v1.0.0 Deliverable List

<table border="0">
  <thead>
    <tr>
      <th>Delivery Form</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>PyPI package</td>
      <td>workflow-exec-engine</td>
      <td>The released version can be installed via <code>python -m pip install workflow-exec-engine==1.0.0</code></td>
    </tr>
    <tr>
      <td>Source Code</td>
      <td>workflow-engine-sdk-python source code</td>
      <td>Complete source code, including post-release mainline changes and examples (examples/, samples/)</td>
    </tr>
  </tbody>
</table>

> **Note:**
>
> - Consumers are recommended to use a released package version from PyPI (currently v1.0.0); the source mainline contains the latest changes after a release and does not represent a version published to PyPI.
> - The Python and Java versions follow the same business contract.

### Operating System Version Compatibility

**Table 2** workflow-engine-sdk-python v1.0.0 Supported Scenarios

| Operating System | Version | Architecture | Applicability |
|---------|------|------|----------|
| openEuler | 22.03 LTS SP3 | x86_64, ARM64 | Recommended for production |
| Ubuntu | 22.04 | x86_64, ARM64 | Available for production |
| Windows | Windows 10/11 | x86_64 | Development and debugging only |

> **Note:**
>
> - The SDK is an embedded Python library that deploys with the host application and has no standalone service process; operating system applicability depends on the host application.
> - Production environments must be deployed on Linux operating systems; Windows environment is only for development and debugging.

### Runtime Environment Version Compatibility

**Table 3** workflow-engine-sdk-python v1.0.0 Runtime Environment Requirements

| Software | Version Requirement | Purpose |
|-----|---------|------|
| Python | >= 3.12 | SDK runtime environment (pure Python library, no other runtime dependencies) |

> **Note:**
>
> - The source repository ships a sample scenario suite (samples/); its fastapi and uvicorn example dependencies must be installed separately.

### Core Dependency Version Compatibility

**Table 4** workflow-engine-sdk-python v1.0.0 Core Python Dependencies

| Dependency | Version | Purpose |
|-----|------|------|
| a2a-sdk[grpc] | >= 1.1.2,<2 | A2A protocol and gRPC transport |
| a2a-t-sdk | >= 1.2.0,<2 | A2A-T core metadata and content generation |
| httpx | >= 0.27.0 | HTTP client |
| loguru | >= 0.7.0 | Logging |
| protobuf | >= 4.25.0 | Protocol messages |
| packaging | >= 23.0 | Version parsing |
| cryptography | >= 42.0.0 | Credential encryption |

> **Note:**
>
> - See pyproject.toml for the complete dependency list.
> - a2a-t-sdk in the table is the Python SDK (published from the a2a-t-sdk-python repository) and differs from the Java SDK described in the a2a-t-sdk-java section.
> - The engine directly uses the latest A2A-T core metadata types to identify protocols, but never calls an LLM, nor does it generate or validate the business content of Task-T, Negotiation-T, Authorization-T, or Notification-T on behalf of the host; these content operations are performed by the host via a2a-t-sdk.


## Observation Center

### Deliverables

The [observability-center repository](https://github.com/project-openan/observability-center) contains the frontend plugin and query service. The plugin ID is `observation-center`. See [releases](https://github.com/project-openan/observability-center/releases) for product versions and artifacts.

**Table 1** Observation Center v1.0.0 Deliverable List

| Deliverable | Name | Description |
| ---- | ---- | ---- |
| Source code | observability-center source | Contains frontend plugin (React + Vite), backend query service (Python), and complaint-observability-demo example |

> **Note:**
>
> - Frontend plugin build artifacts are UMD bundles deployed to the Portal static directory.
> - The query service requires Python 3.9+. Point `OBS_ARTIFACT_DIR` to workflow run reports. Configure Prometheus for metrics, Jaeger for traces and OpenSearch for logs.

### Operating System Compatibility

**Table 2** Observation Center v1.0.0 Supported Scenarios

| OS | Version | Architecture | Notes |
|---------|------|------|----------|
| openEuler | 22.03 LTS SP3 | x86_64, ARM64 | Recommended for production |
| Ubuntu | 22.04 | x86_64, ARM64 | Production ready |
| Windows | Windows 10/11 | x86_64 | Development only |

### Runtime Environment Compatibility

**Table 3** Observation Center v1.0.0 Runtime Environment Requirements

| Software | Version Requirement | Usage |
|-----|---------|------|
| Node.js | >= 18 | Frontend plugin build |
| Python | >= 3.9 | Backend query service runtime |
| OpenTelemetry Collector | >= 0.95 | Receives OTLP signals from the SDK and forwards to storage backends |
| Data Prepper | >= 2.8 | Writes Collector-forwarded Trace/Log data to Jaeger and OpenSearch |
| Prometheus | >= 2.40 | Metric data storage backend (optional) |
| Jaeger | >= 1.50 | Trace data storage backend (optional) |
| OpenSearch | >= 2.11 | Log data storage backend (optional) |

> **Note:**
>
> - The frontend plugin can run without a backend service (using built-in mock data); the backend service is deployed only when live data is needed.
> - If a source is unavailable, `/healthz` can return HTTP 200 with `degraded`. Inspect each entry in `sources`. The task list can be empty without run reports even when telemetry stores are available.


## Observability SDK (observability-sdk-java)

### Deliverables

observability-sdk-java v1.0.0 is delivered as Maven Central artifacts and source code. Artifacts are available from [Maven Central](https://repo1.maven.org/maven2/net/openan/observability-sdk/); source code is available from the [OpenAN community observability-sdk-java repository](https://github.com/project-openan/observability-sdk-java).

**Table 1** observability-sdk-java v1.0.0 Deliverable List

| Deliverable | Name | Description |
|---------|------|------|
| Maven Central artifact | `net.openan:observability-sdk:1.0.0` | Core SDK |
| Maven Central artifact | `net.openan:observability-sdk-a2a-java:1.0.0` | A2A Java adapter |
| Maven Central artifact | `net.openan:observability-sdk-log4j2:1.0.0` | Log4j2 adapter |
| Source code | observability-sdk-java source | Full source code, including examples (examples/, consumer-smoke) |

> **Note:**
>
> - The published `1.0.0` version from Maven Central is recommended; the source `main` branch may contain post-release changes.
> - The core SDK and both adapters are published to Maven Central at version `1.0.0`.

### Operating System Compatibility

**Table 2** observability-sdk-java v1.0.0 Supported Scenarios

| OS | Version | Architecture | Notes |
|---------|------|------|----------|
| openEuler | 22.03 LTS SP3 | x86_64, ARM64 | Recommended for production |
| Ubuntu | 22.04 | x86_64, ARM64 | Production ready |
| Windows | Windows 10/11 | x86_64 | Development only |

> **Note:**
>
> - The SDK is an embedded Java library deployed with the host application; it has no standalone service process; OS compatibility depends on the host application.
> - Production deployment must be on Linux; Windows is for development only.

### Runtime Environment Compatibility

**Table 3** observability-sdk-java v1.0.0 Runtime Environment Requirements

| Software | Version Requirement | Usage |
|-----|---------|------|
| JDK | >= 17 | SDK compilation and runtime |
| OpenTelemetry | 1.69.0 | SDK direct dependency |
| A2A Java | 1.2.0.Final | A2A adapter direct dependency |
| Log4j2 | >= 2.26.1 | Log4j2 adapter build dependency (provided by application at runtime) |

> **Note:**
>
> - The core SDK has no framework dependencies; the A2A adapter depends on A2A Java 1.2.0.Final; the Log4j2 adapter requires Log4j2 Core provided by the application at runtime.
> - Requires an OpenTelemetry Collector to receive OTLP signals and forward to storage backends.

### Core Dependencies

**Table 4** observability-sdk-java v1.0.0 Core Dependencies

| Dependency | Version | Usage |
|-----|------|------|
| io.opentelemetry:opentelemetry-api | 1.69.0 | OpenTelemetry API |
| io.opentelemetry:opentelemetry-sdk | 1.69.0 | OpenTelemetry SDK |
| io.opentelemetry:opentelemetry-exporter-otlp | 1.69.0 | OTLP exporter |
| org.a2aproject.sdk | 1.2.0.Final | The A2A adapter depends on `a2a-java-sdk-client-transport-spi` and `a2a-java-sdk-server-common` |

> **Note:**
>
> - See each module's pom.xml for the complete dependency list.


# CVE Vulnerabilities

As of this release, OpenAN has no disclosed CVE vulnerabilities.

# Source Code

OpenAN repository address: <https://github.com/project-openan>

# Contributing

As an OpenAN user, you can assist the OpenAN community in various ways. For methods of contributing to the community, please refer to the [Contributing to OpenAN](https://github.com/project-openan/.github/blob/main/CONTRIBUTING.md).

# Acknowledgments

We sincerely thank all members who participated in and assisted the OpenAN project. Your dedication has made the successful release of this version possible and provides possibilities for OpenAN's continued development.
