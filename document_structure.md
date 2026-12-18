# Document Structure

## Introduction

This document describes the production workflow and repository structure of OpenAN documentation, and provides the specific location of each manual within the documentation repository.

- Document Production:
    - OpenAN documentation is produced in the [OpenAN/docs repository](https://github.com/project-openan/docs) and the documentation directories of individual code repositories.
    - Project-level documentation: Quick Start, Release Notes, Security Technical White Paper, etc., are stored in the [OpenAN/docs repository](https://github.com/project-openan/docs) and maintained by the docs project team.
    - Module documentation: e.g., registry-center, orchestration-center, etc. The respective project teams own and maintain these documents, which are stored in the documentation directory of each module's code repository.

```text
├─docs     
│  ├─en    <!-- English documentation -->
│  └─zh    <!-- Chinese documentation -->
```

## Document Locations

OpenAN documentation is stored in the [OpenAN/docs](https://github.com/project-openan/docs) repository and the source code repositories of each module project team. The table below lists the specific location of each manual.

| Document | Repository | Location |
| ---- | ---- | ---- |
| Quick Start, Security Technical White Paper, Release Notes | docs | [English](https://github.com/project-openan/docs/tree/main/en) \u00b7 [Chinese](https://github.com/project-openan/docs/tree/main/zh) |
| Registry Center User Guide, Development Guide, API Reference, GCP Containerized Deployment Guide, Security Capability Guide | registry-center | [English](https://github.com/project-openan/registry-center/tree/main/docs/en) \u00b7 [Chinese](https://github.com/project-openan/registry-center/tree/main/docs/zh) |
| Orchestration Center User Guide, Development Guide, API Reference, GCP Containerized Deployment Guide | orchestration-center | [English](https://github.com/project-openan/orchestration-center/tree/main/docs/en) \u00b7 [Chinese](https://github.com/project-openan/orchestration-center/tree/main/docs/zh) |
| Python Workflow Engine Developer Guide | workflow-engine-sdk-python | [English](https://github.com/project-openan/workflow-engine-sdk-python/blob/main/docs/DEVELOPER_GUIDE.md) · [中文](https://github.com/project-openan/workflow-engine-sdk-python/blob/main/docs/DEVELOPER_GUIDE_zh.md) |
| Java Workflow Engine Integration Guide | workflow-engine-sdk-java | [English](https://github.com/project-openan/workflow-engine-sdk-java/blob/main/docs/en/INTEGRATION_GUIDE.md) · [中文](https://github.com/project-openan/workflow-engine-sdk-java/blob/main/docs/zh/INTEGRATION_GUIDE.md) |
| Portal Deployment Guide | openan-portal | [English](https://github.com/project-openan/openan-portal/blob/main/scripts/README-DEPLOY-EN.md) · [中文](https://github.com/project-openan/openan-portal/blob/main/scripts/README-DEPLOY.md) |
| Observation Center User Guide | observability-center | [English](https://github.com/project-openan/observability-center/blob/main/docs/en/Observation%20Center%20User%20Guide.md) · [中文](https://github.com/project-openan/observability-center/blob/main/docs/zh/用户指南.md) |
| Java Observability SDK Development Guide | observability-sdk-java | [English](https://github.com/project-openan/observability-sdk-java/blob/main/doc/en/development-guide.md) · [中文](https://github.com/project-openan/observability-sdk-java/blob/main/doc/zh/开发指南.md) |
| a2a-t-sdk-python User Guide, Development Guide | a2a-t-sdk-python | [English](https://github.com/project-openan/a2a-t-sdk-python/tree/main/docs/en) \u00b7 [Chinese](https://github.com/project-openan/a2a-t-sdk-python/tree/main/docs/zh) |
| a2a-t-sdk-java User Guide, Development Guide | a2a-t-sdk-java | [English](https://github.com/project-openan/a2a-t-sdk-java/tree/main/docs/en) \u00b7 [Chinese](https://github.com/project-openan/a2a-t-sdk-java/tree/main/docs/zh) |
| Knowledge Service User Guide, Development Guide, API Reference | knowledge-service | [English](https://github.com/project-openan/knowledge-service/tree/main/docs/en) \u00b7 [Chinese](https://github.com/project-openan/knowledge-service/tree/main/docs/zh) |
