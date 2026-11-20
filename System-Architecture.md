Relevant source files

- [docs/architecture.md](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1)
- [docs/free-deployment.md](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/free-deployment.md?plain=1)
- [server.ts](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts)
- [src/App.tsx](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/src/App.tsx)

## Purpose and Scope

This page details the end-to-end system architecture of VOID Repo Docs, covering the execution flow from a user interface request through `/api/generate`, GitHub repo context collection (`server/repository.ts`), grounding rules and audit/repair (`server/grounding.ts`), AI provider routing (`server/ai.ts`), markdown compilation, and editor/export workflows. It also documents the client/server split and the dual-target build pipeline (`vite` + `esbuild`).

Sources: [docs/architecture.md1-8](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L1-L8)[server.ts1-11](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L1-L11)

## Overall System Flow & Runtime Architecture

VOID operates as a two-process-shaped application implemented within a single Node.js server [docs/architecture.md3-4](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L3-L4) The client runs as a React application inside browsers or Capacitor Android WebViews [docs/architecture.md7](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L7-L7) communicating with an Express backend defined in `server.ts`[docs/architecture.md5](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L5-L5)

### Diagram: System Runtime & Code Mapping

<img width="543" height="523" alt="image" src="https://github.com/user-attachments/assets/9aa4c0a9-2237-448f-9b58-2008b20f64b3" />

Sources: [docs/architecture.md13-28](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L13-L28)[server.ts12-88](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L12-L88)[server.ts91-191](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L91-L191)

## End-to-End Generation & Grounding Pipeline

When a document generation request is submitted, it traverses a structured sequence of validation, repository context gathering, grounding checks, and AI routing.

### Diagram: Natural Language Space to Code Entity Space (Pipeline)

<img width="1198" height="335" alt="image" src="https://github.com/user-attachments/assets/c8c0b875-1cea-4ff2-b6fe-97e5f8661fc9" />

Sources: [server.ts61-91](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L61-L91)[server.ts9](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L9-L9)[server.ts10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L10-L10)[docs/architecture.md93-122](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L93-L122)

## Generation Data Flow

The sequence below illustrates how requests flow through the Express server to external providers and back to the React client state manager.

### Diagram: Generation Sequence Flow

<img width="933" height="516" alt="image" src="https://github.com/user-attachments/assets/c4841ce2-1726-4cc0-b919-ed39d74d155b" />

Sources: [docs/architecture.md95-118](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L95-L118)[server.ts58-191](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L58-L191)

For non-repository targets, GitHub fetching failures degrade gracefully to manual application context [docs/architecture.md120-121](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L120-L121) For repository targets, invalid or inaccessible GitHub data aborts the request [docs/architecture.md121-122](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L121-L122)

Sources: [docs/architecture.md93-122](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L93-L122)[server.ts58-191](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L58-L191)

## Client/Server Split

### Frontend Architecture

The frontend is built with React and located in `src/`[docs/architecture.md7](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L7-L7)`src/main.tsx` serves as the entry point [docs/architecture.md50](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L50-L50) mounting `src/App.tsx` which manages generation settings, provider configurations, draft state, editing modes, and export actions [docs/architecture.md55-67](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L55-L67) Communication with the backend is managed by an Axios instance configured in `src/api.ts`[docs/architecture.md84-89](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L84-L89)

Sources: [docs/architecture.md46-91](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L46-L91)

### Backend Architecture

The backend is centralized in `server.ts` and modularized in `server/`[docs/architecture.md32](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L32-L32) It configures exact-origin CORS, JSON request parsing (`express.json({ limit: "2mb" })`), and Bearer token verification (`VOID_API_TOKEN`) [server.ts15-48](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L15-L48) Request bodies are validated against the `genSchema` Zod object [server.ts58-88](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L58-L88)

Sources: [server.ts1-88](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server.ts#L1-L88)[docs/architecture.md32-41](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L32-L41)

## Dual-Target Build Pipeline

VOID uses a dual-target build pipeline defined in project scripts:

1. **Development Mode**: Vite is mounted as middleware inside the Express server (`server.ts`), allowing real-time hot module replacement for the React SPA [docs/architecture.md6](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L6-L6)
2. **Production Web Build (`npm run build:web`)**: Executes `vite build` followed by build preparation scripts to bundle static assets into `dist/client/`[docs/free-deployment.md20](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/free-deployment.md?plain=1#L20-L20)
3. **Server Bundle Build (`npm run build`)**: Uses `esbuild` to bundle `server.ts` into CommonJS (`dist/server.cjs`), keeping node modules external [docs/architecture.md43-45](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L43-L45)
4. **Android Capacitor Shell (`npm run android:build`)**: Synchronizes web assets into the native Android project via Capacitor sync commands and invokes Gradle scripts to assemble APK or AAB packages [docs/free-deployment.md32-35](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/free-deployment.md?plain=1#L32-L35)

Sources: [docs/architecture.md3-8](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L3-L8)[docs/architecture.md43-45](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L43-L45)[docs/free-deployment.md20-35](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/free-deployment.md?plain=1#L20-L35)

## Persistence & Draft Model

The frontend maintains parallel state arrays: `versions` (editable current drafts) and `originalVersions` (immutable generated baselines) [docs/architecture.md125-128](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L125-L128) Persistence relies entirely on browser `localStorage`[docs/architecture.md10-11](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/architecture.md?plain=1#L10-L11) without server-side database storage:

| Storage Key              | Contents                                                             |
| ------------------------ | -------------------------------------------------------------------- |
| `void_editor_draft`      | Markdown, originals, versions, active index, and generation settings |
| `void_custom_keys`       | User-entered provider keys as plain JSON                             |
| `void_selected_provider` | Last selected AI provider                                            |
| `void_notion_token`      | Notion integration token                                             |
| `void_notion_page_id`    | Last parent page ID                                                  |

Sources: [docs/architecture.md123-149