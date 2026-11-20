
<img width="1200" height="375" alt="void-repo-docs-banner-1200 (1)" src="https://github.com/user-attachments/assets/802e2ca5-1554-4259-b8f5-e820ff18e125" />

# VOID Repo Docs

> **Voice of Intense Disdain** — document the void, mock the chaos, and ship repo docs that do not look like they were assembled during a caffeine-induced hostage situation.

[![Repository](https://img.shields.io/badge/GitHub-CassieMarie0728%2Fvoid--repo--docs-181717?logo=github)](https://github.com/CassieMarie0728/void-repo-docs)

---

## Overview

**VOID Repo Docs** is a full-stack, AI-assisted documentation platform for generating repository documentation, legal agreements, and compliance policy drafts. It analyzes repository metadata such as `package.json`, `README.md`, license files, and project structure, then uses that context to create cleaner, more relevant documentation drafts.

The application is built with a **React 19** frontend, an **Express** backend, and a **Capacitor** shell for Android deployment. It supports multiple document classes and tone profiles, including a developer-friendly humor mode for documentation that needs a little bite instead of another corporate beige coma.

> [!WARNING]
> **Legal Reality Check**  
> VOID can generate legal-style documents and policy drafts, but generated legal text is a starting point, not legal advice. Always get qualified legal review before publishing anything that affects real users, contracts, compliance, privacy, or liability.

---

## Key Capabilities

| Capability | What it does |
|---|---|
| **Codebase Awareness** | Injects repository metadata, file structure, and existing documentation into LLM prompts for better contextual accuracy. |
| **Multi-Draft Generation** | Generates up to five draft variations so users can compare tone, structure, and coverage before choosing a final version. |
| **Integrated Workspace** | Provides Preview, Edit, Split, and Diff modes, plus AI-assisted refinement and local compliance checks. |
| **Flexible Export** | Exports generated content as Markdown, Word-compatible HTML, PDF, or directly to Notion pages. |
| **Cross-Platform Support** | Runs as a responsive web app and can be packaged as a native Android app through Capacitor. |

---

## High-Level System Architecture

VOID Repo Docs connects a React user interface, an Express API layer, shared TypeScript types, and external AI providers into one documentation-generation workflow.

<p align="center">
  <img width="882" height="529" alt="VOID system relationship diagram" src="https://github.com/user-attachments/assets/5ae6f97c-7f50-4dfb-9b56-4894b4318c72" />
</p>

### Architecture flow

1. **User selects a target** — repository, web app, Android app, or another supported project type.
2. **App gathers context** — metadata, repo structure, existing docs, licenses, and configuration files.
3. **Backend prepares prompts** — prompt templates combine user intent, document type, project metadata, and tone settings.
4. **AI provider generates drafts** — selected providers return structured content variations.
5. **Workspace refines output** — the user reviews, edits, compares, audits, and exports the finished document.

---

## Core Technology Stack

VOID uses a modern TypeScript-first stack to keep the frontend, backend, and shared interfaces aligned.

<p align="center">
  <img width="550" height="193" alt="VOID core technology stack" src="https://github.com/user-attachments/assets/83ebeb20-0efe-4ff9-8d46-3b01c746074e" />
</p>

| Layer | Technology |
|---|---|
| **Frontend** | React 19, TypeScript, responsive UI components |
| **Backend** | Express API server |
| **Validation / Types** | Shared TypeScript interfaces and Zod validation |
| **Mobile Shell** | Capacitor Android project |
| **AI Layer** | Configurable provider selection and prompt templates |
| **Export Layer** | Markdown, HTML, PDF, and Notion-compatible output |

---

## Document Generation Pipeline

VOID turns raw repository context into usable documentation through a staged generation pipeline.

<p align="center">
  <img width="1196" height="250" alt="VOID document generation pipeline" src="https://github.com/user-attachments/assets/500e5e9e-a790-4581-ab57-52f72a7c8084" />
</p>

### Pipeline stages

| Stage | Purpose |
|---|---|
| **Repository Intake** | Reads project metadata, file structure, README content, licenses, and config files. |
| **Context Assembly** | Converts raw repo details into structured prompt-ready project context. |
| **Document Type Selection** | Applies the correct generation strategy for docs, policies, legal drafts, guides, or compliance content. |
| **Tone + Variation Control** | Adjusts output style and produces draft alternatives where supported. |
| **Draft Generation** | Sends the assembled prompt to the selected AI provider. |
| **Review + Refinement** | Lets users compare, edit, audit, and improve generated drafts. |
| **Export** | Saves or publishes the finished document in the desired format. |

---

## Wiki Navigation

Use this wiki as the map for the full VOID Repo Docs system. Start with setup if you are installing it, or jump straight into architecture if you are trying to understand how the beast is wired together.

### Foundation

| Page | Purpose |
|---|---|
| [Overview](1-void-repo-docs-overview) | High-level project summary, capabilities, architecture, and navigation. |
| [Getting Started](1.1-getting-started) | Setup requirements, environment configuration, API keys, and local development. |
| [User Guide](1.2-user-guide) | Walkthrough of the workspace, document generation, draft comparison, and export flow. |

### Architecture

| Page | Purpose |
|---|---|
| [Architecture](2-architecture) | System-level architecture and how the major pieces fit together. |
| [Backend — Express API Server](2.1-backend-express-api-server) | Express routes, request handling, validation, and generation endpoints. |
| [Frontend — React Application](2.2-frontend-react-application) | React app structure, UI behavior, state management, and workspace flow. |
| [Data Types and Shared Interfaces](2.3-data-types-and-shared-interfaces) | Shared contracts between the frontend, backend, and document pipeline. |
| [Persistence and State Model](2.4-persistence-and-state-model) | Local state, saved drafts, and data flow expectations. |

### AI + Prompting

| Page | Purpose |
|---|---|
| [AI Providers and Document Generation](3-ai-providers-and-document-generation) | Provider logic, generation pipeline, and document creation flow. |
| [Provider Configuration and Selection](3.1-provider-configuration-and-selection) | API key setup, provider switching, and selection rules. |
| [Prompt Engineering and Document Types](3.2-prompt-engineering-and-document-types) | Prompt templates, supported document types, and tone profiles. |

### Android

| Page | Purpose |
|---|---|
| [Android Mobile Application](4-android-mobile-application) | Capacitor wrapper and Android deployment overview. |
| [Android Build System](4.1-android-build-system) | Gradle setup, build files, and Android packaging behavior. |
| [Android Native Project Structure](4.2-android-native-project-structure) | Native Android folders, generated files, and project layout. |

### Deployment + Operations

| Page | Purpose |
|---|---|
| [Deployment and Operations](5-deployment-and-operations) | Production readiness and operational considerations. |
| [Production Deployment](5.1-production-deployment) | Build process, hosting expectations, and deployment checklist. |
| [Security and Privacy](5.2-security-and-privacy) | API key handling, privacy concerns, and prompt data safety. |
| [Troubleshooting](5.3-troubleshooting) | Common errors, setup problems, and debugging notes. |

### Governance

| Page | Purpose |
|---|---|
| [Contributing and Repository Governance](6-contributing-and-repository-governance) | Contribution expectations and project standards. |
| [Contribution Workflow and Standards](6.1-contribution-workflow-and-standards) | Pull request flow, code standards, and documentation requirements. |
| [CI/CD and Automated Security Checks](6.2-cicd-and-automated-security-checks) | Automation, validation, checks, and security scanning. |
| [Glossary](7-glossary) | Project terminology and definitions. |

---

## Relevant Source Files

| File | Why it matters |
|---|---|
| [`README.md`](https://github.com/CassieMarie0728/void-repo-docs/blob/6f3e6daa/README.md?plain=1) | Primary project description, feature list, stack summary, and warnings. |
| [`AGENTS.md`](https://github.com/CassieMarie0728/void-repo-docs/blob/6f3e6daa/AGENTS.md?plain=1) | Agent behavior, project instructions, and automation context. |
| [`docs/README.md`](https://github.com/CassieMarie0728/void-repo-docs/blob/6f3e6daa/docs/README.md?plain=1) | Documentation structure and supporting docs context. |
| [`android/app/build.gradle`](https://github.com/CassieMarie0728/void-repo-docs/blob/6f3e6daa/android/app/build.gradle) | Android application build configuration. |
| [`android/app/capacitor.build.gradle`](https://github.com/CassieMarie0728/void-repo-docs/blob/6f3e6daa/android/app/capacitor.build.gradle) | Capacitor-specific Android build integration. |
| [`android/app/proguard-rules.pro`](https://github.com/CassieMarie0728/void-repo-docs/blob/6f3e6daa/android/app/proguard-rules.pro) | Android release optimization and obfuscation rules. |
| [`assets/void-repo-docs-banner-1200.png`](https://github.com/CassieMarie0728/void-repo-docs/blob/6f3e6daa/assets/void-repo-docs-banner-1200.png) | Primary wide banner asset. |
| [`assets/void-repo-docs-banner.png`](https://github.com/CassieMarie0728/void-repo-docs/blob/6f3e6daa/assets/void-repo-docs-banner.png) | Alternate banner asset. |
| [`assets/showcase/void-repo-docs-showcase.webm`](https://github.com/CassieMarie0728/void-repo-docs/blob/6f3e6daa/assets/showcase/void-repo-docs-showcase.webm) | Showcase/demo media. |

---

## Suggested Reading Path

1. **New users:** [Getting Started](1.1-getting-started) → [User Guide](1.2-user-guide) → [Troubleshooting](5.3-troubleshooting)
2. **Developers:** [Architecture](2-architecture) → [Backend](2.1-backend-express-api-server) → [Frontend](2.2-frontend-react-application)
3. **AI/prompt nerds:** [AI Providers and Document Generation](3-ai-providers-and-document-generation) → [Prompt Engineering and Document Types](3.2-prompt-engineering-and-document-types)
4. **Android builders:** [Android Mobile Application](4-android-mobile-application) → [Android Build System](4.1-android-build-system)
5. **Production prep:** [Deployment and Operations](5-deployment-and-operations) → [Security and Privacy](5.2-security-and-privacy)

---

## Repository

**GitHub:** [CassieMarie0728/void-repo-docs](https://github.com/CassieMarie0728/void-repo-docs)
