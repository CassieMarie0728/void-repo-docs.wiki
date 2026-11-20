Relevant source files

- [.env.example](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example)
- [.idx/dev.nix](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.idx/dev.nix)
- [docs/getting-started.md](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/getting-started.md?plain=1)
- [package-lock.json](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package-lock.json)
- [package.json](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json)
- [render.yaml](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/render.yaml)
- [server/ai.test.ts](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server/ai.test.ts)
- [server/ai.ts](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server/ai.ts)
- [src/api.ts](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/src/api.ts)
- [src/components/NotionExportDialog.tsx](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/src/components/NotionExportDialog.tsx)
- [src/vite-env.d.ts](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/src/vite-env.d.ts)
- [vite.config.ts](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts)

## Purpose and scope

This page covers installing dependencies, configuring environment variables, running the available npm scripts, using the Nix development environment, and understanding the Vite build configuration. The repository also has a short getting-started guide that points readers to deployment and self-hosting documentation. [package.json1-23](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L1-L23)[docs/getting-started.md1-5](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/getting-started.md?plain=1#L1-L5)[.idx/dev.nix1-27](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.idx/dev.nix#L1-L27)[vite.config.ts1-24](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L1-L24)

Sources: `package.json:1-23`, `docs/getting-started.md:1-6`, `.idx/dev.nix:1-27`, `vite.config.ts:1-24`

---

## 1. Installation

From a checkout of the repository, install dependencies using npm. The manifest defines the project scripts and dependencies; `package-lock.json` records the dependency lockfile. [package.json1-23](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L1-L23)[package-lock.json1-9](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package-lock.json#L1-L9)

| Step                     | Command or file                                            | Purpose                                                                                                                                                                                                                                                                                   |
| ------------------------ | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Get the repository       | Clone the project repository                               | Obtain the source tree.                                                                                                                                                                                                                                                                   |
| Install dependencies     | `npm install`                                              | Install packages specified by the project manifest and lockfile. [package.json24-62](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L24-L62)[package-lock.json1-9](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package-lock.json#L1-L9) |
| Configure local settings | Copy `.env.example` to `.env` and fill in values as needed | Use the environment-variable template as a starting point. [.env.example1-24](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L1-L24)                                                                                                                        |

The dependencies include React, React DOM, Vite, Express, TypeScript tooling, `tsx`, `esbuild`, and Capacitor packages. [package.json24-62](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L24-L62) The supplied Nix environment specifies Node.js 20; the available project manifest and lockfile excerpts do not establish a separate minimum Node.js version. [.idx/dev.nix1-5](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.idx/dev.nix#L1-L5)[package-lock.json1-9](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package-lock.json#L1-L9)

Sources: `package.json:1-23`, `package.json:24-62`, `package-lock.json:1-9`, `.idx/dev.nix:1-5`, `.env.example:1-25`

---

## 2. Environment Variables Configuration

`.env.example` documents settings for AI providers, an optional self-hosted endpoint, repository access, server configuration, and a client API-base-URL override. [.env.example1-24](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L1-L24) Copy it to `.env` for local configuration; keep real credentials out of source control. The template itself recommends using a real OpenRouter key in `.env` or a hosting provider’s secret settings. [.env.example1-2](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L1-L2)

### Setting up `.env`

Use `.env.example` as the local configuration template and populate only the values relevant to your setup. [.env.example1-24](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L1-L24)

### AI provider and endpoint settings

| Variable                           | Role and notes                                                                                                                                                                                     |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OPENROUTER_API_KEY`               | OpenRouter credential; the template describes OpenRouter Free as the default. [.env.example1-3](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L1-L3)                |
| `OPENROUTER_MODEL`                 | OpenRouter model setting; the template default is `openrouter/free`. [.env.example1-3](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L1-L3)                         |
| `AI_BASE_URL`                      | Optional self-hosted API endpoint; the example points to a local OpenAI-compatible endpoint. [.env.example5-8](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L5-L8) |
| `AI_MODEL`                         | Model used with the self-hosted endpoint; the example is `llama3.2:3b`. [.env.example6-8](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L6-L8)                      |
| `AI_API_KEY`                       | Optional key for the self-hosted endpoint. [.env.example6-8](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L6-L8)                                                   |
| `AI_TIMEOUT_MS`                    | AI request timeout setting; the example is `120000` milliseconds. [.env.example9-10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L9-L10)                          |
| `AI_MAX_TOKENS`                    | AI output-token allowance; the example is `16384`. [.env.example9-10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L9-L10)                                         |
| `MISTRAL_API_KEY`, `MISTRAL_MODEL` | Optional Mistral credential and model setting. [.env.example12-14](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L12-L14)                                           |
| `GROQ_API_KEY`, `GROQ_MODEL`       | Optional Groq credential and model setting. [.env.example12-16](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L12-L16)                                              |

The AI module defines the provider choices `auto`, `selfhosted`, `mistral`, `groq`, and `openrouter`; its routing schema defaults to OpenRouter and disables cloud fallback unless explicitly enabled. [server/ai.ts4-15](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server/ai.ts#L4-L15) For `auto`, the engine selection returns only the self-hosted engine unless cloud fallback is enabled. [server/ai.ts26-49](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server/ai.ts#L26-L49) The tests also verify that default routing does not attempt a paid-provider fallback after an OpenRouter failure. [server/ai.test.ts81-116](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server/ai.test.ts#L81-L116)

### Server and client settings

| Variable            | Role and notes                                                                                                                                                                                            |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GITHUB_TOKEN`      | Optional GitHub token listed in the environment template. [.env.example18-20](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L18-L20)                                       |
| `PORT`              | Server port setting; the example value is `3000`. [.env.example18-20](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L18-L20)                                               |
| `APP_URL`           | Application URL setting; the example is `http://localhost:3000`. [.env.example18-20](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L18-L20)                                |
| `VOID_API_TOKEN`    | Access token setting. The template advises setting a strong token before exposing the backend. [.env.example21-22](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L21-L22)  |
| `VITE_API_BASE_URL` | Optional client build-time API base URL, described in the template as an Android build default. [.env.example23-24](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L23-L24) |

The frontend reads and trims `VITE_API_BASE_URL` when initializing its configured API URL. [src/api.ts1-5](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/src/api.ts#L1-L5)`getServerUrl()` prefers the URL saved in local storage, then the configured build-time URL, then an empty string. [src/api.ts22-24](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/src/api.ts#L22-L24)

Sources: `.env.example:1-25`, `server/ai.ts:4-15`, `server/ai.ts:26-49`, `server/ai.test.ts:81-116`, `src/api.ts:1-5`, `src/api.ts:22-24`

---

## 3. Development & Production Scripts

The npm scripts define the development entry point, production build, start command, type-check, test runner, web build, and Android-related tasks. [package.json6-23](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L6-L23)

| Command             | Behavior                                                                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm run dev`       | Runs `tsx server.ts`. [package.json6-8](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L6-L8)                                                           |
| `npm run build`     | Runs the web build, then bundles `server.ts` with esbuild as `dist/server.cjs`. [package.json6-9](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L6-L9) |
| `npm start`         | Runs `node dist/server.cjs`. [package.json8-10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L8-L10)                                                  |
| `npm run clean`     | Removes the `dist` directory. [package.json9-11](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L9-L11)                                                 |
| `npm run lint`      | Runs `tsc --noEmit`. [package.json10-12](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L10-L12)                                                        |
| `npm test`          | Runs `tsx --test server/*.test.ts`. [package.json20-22](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L20-L22)                                         |
| `npm run build:web` | Runs `vite build`, followed by `scripts/prepare-web.mjs`. [package.json20-23](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L20-L23)                   |
| `npm run cap:sync`  | Runs Capacitor sync for Android. [package.json11-14](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L11-L14)                                            |
| `npm run cap:copy`  | Runs Capacitor copy for Android. [package.json11-14](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L11-L14)                                            |

### Development workflow

Start the development entry point with `npm run dev`; the script invokes `tsx server.ts`. [package.json6-8](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L6-L8) The supplied files do not show the implementation of `server.ts`, so this page does not infer its listener, routing, or frontend-serving behavior.

### Production build and run

`npm run build` first invokes `build:web`, then invokes esbuild on `server.ts` with Node platform and CommonJS output, writing `dist/server.cjs`. [package.json6-9](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L6-L9)`npm start` launches that generated bundle with Node. [package.json8-10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L8-L10) The web build writes its Vite output to `dist/client`, as configured in `vite.config.ts`. [vite.config.ts6-10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L6-L10)

### Tests and type-checking

Run `npm test` to execute the server test files through `tsx --test`; run `npm run lint` for TypeScript checking without emitting output. [package.json10-12](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L10-L12)[package.json20-22](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L20-L22)

Sources: `package.json:6-23`, `vite.config.ts:6-10`

---

## 4. Nix Development Environment: `.idx/dev.nix`

The IDX Nix configuration selects the `stable-24.05` channel and includes `pkgs.nodejs_20`. [.idx/dev.nix1-5](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.idx/dev.nix#L1-L5) It also configures a web preview that invokes `npm run dev`, passes `$PORT`, and binds the command to `0.0.0.0`. [.idx/dev.nix10-25](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.idx/dev.nix#L10-L25)

The configuration lists the VS Code extensions `svelte.svelte-vscode` and `vue.volar`. [.idx/dev.nix6-9](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.idx/dev.nix#L6-L9)

Sources: `.idx/dev.nix:1-27`

---

## 5. Vite Configuration (`vite.config.ts`)

Vite’s configuration loads the React and Tailwind CSS plugins, sets the build output directory to `dist/client`, and defines an `@` alias that resolves to the repository root. [vite.config.ts1-15](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L1-L15)

| Setting         | Effect                                                                                                                                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `base: './'`    | Uses relative asset paths in the built output. [vite.config.ts6-10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L6-L10)                                                               |
| `plugins`       | Enables the React and Tailwind CSS Vite plugins. [vite.config.ts1-10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L1-L10)                                                             |
| `build.outDir`  | Places the client build in `dist/client`. [vite.config.ts6-10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L6-L10)                                                                    |
| `resolve.alias` | Maps `@` to the repository root. [vite.config.ts11-15](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L11-L15)                                                                           |
| `server.hmr`    | Disables HMR when `DISABLE_HMR` equals `true`. [vite.config.ts16-21](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L16-L21)                                                             |
| `server.watch`  | Sets the watcher to `null` when `DISABLE_HMR` equals `true`; otherwise uses the configured watcher object. [vite.config.ts16-22](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L16-L22) |

The Vite config’s development-server settings concern Vite’s server configuration; the npm `dev` script itself is defined separately as `tsx server.ts`. [vite.config.ts16-22](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L16-L22)[package.json6-8](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L6-L8)

Sources: `vite.config.ts:1-24`, `package.json:6-8`

---

## 6. Environment and Script Execution Flow

This diagram connects environment configuration and npm commands to the code entities that consume or execute them. The AI routing module reads provider configuration from its environment argument (defaulting to `process.env`), while `src/api.ts` reads the Vite client override. [server/ai.ts26-41](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server/ai.ts#L26-L41)[src/api.ts1-5](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/src/api.ts#L1-L5)

**Diagram: Environment variables and build/run flow**

<img width="962" height="245" alt="image" src="https://github.com/user-attachments/assets/483c99fc-936e-4f1a-9b3a-65a2076d4a63" />

Sources: `package.json:6-10`, `package.json:20-23`, `.env.example:1-25`, `server/ai.ts:26-41`, `src/api.ts:1-5`, `vite.config.ts:6-10`

---

## 7. Mapping Natural Language Concepts to Code Entities

### Concepts to npm scripts and build artifacts

The script names in `package.json` map setup actions to specific tools and output paths: `dev` invokes `tsx`, `build:web` invokes Vite and the web preparation script, and `build` bundles the server with esbuild. [package.json6-23](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L6-L23)

**Diagram: Setup actions mapped to executable code entities**

[![](chrome-extension://annlhfjgbkfmbbejkbdpgbmpbcjnehbb/images/saveicon.png) Save]()[]()

Sources: `package.json:6-23`, `vite.config.ts:6-10`

### Environment variables mapped to functional roles

The environment template names the settings, while the AI routing module and client API module show how selected settings enter their respective configuration paths. [.env.example1-24](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L1-L24)[server/ai.ts26-49](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/server/ai.ts#L26-L49)[src/api.ts1-5](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/src/api.ts#L1-L5)[src/api.ts22-34](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/src/api.ts#L22-L34)

**Diagram: Environment variables mapped to consumers**

<img width="1037" height="306" alt="image" src="https://github.com/user-attachments/assets/009e39ea-73cc-4c3c-a7fc-51516487c04e" />

Sources: `.env.example:1-25`, `server/ai.ts:26-49`, `src/api.ts:1-5`, `src/api.ts:22-34`

---

## 8. Getting-started documentation

`docs/getting-started.md` directs readers first to `free-deployment.md` for OpenRouter Free, Render, and Android builds, and then to `self-hosting.md` for optional local inference. [docs/getting-started.md1-5](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/getting-started.md?plain=1#L1-L5) The contents of a root-level `GETTING_STARTED.md` were not included in the provided files, so its instructions cannot be documented here.

Sources: `docs/getting-started.md:1-6`

---

## Summary

- Install dependencies with npm using the project manifest and lockfile. [package.json24-62](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L24-L62)[package-lock.json1-9](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package-lock.json#L1-L9)
- Use `.env.example` as the configuration template for AI providers, server settings, and the optional client API URL. [.env.example1-24](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.env.example#L1-L24)
- `npm run dev` invokes `tsx server.ts`; `npm run build` builds the web client and bundles the server; `npm start` runs the resulting bundle. [package.json6-10](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L6-L10)
- Run `npm test` for the server test files and `npm run lint` for TypeScript checking. [package.json10-12](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L10-L12)[package.json20-22](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/package.json#L20-L22)
- `.idx/dev.nix` specifies Node.js 20 and configures an IDX web preview. [.idx/dev.nix1-25](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/.idx/dev.nix#L1-L25)
- Vite writes client assets to `dist/client`, uses React and Tailwind plugins, and supports `DISABLE_HMR`. [vite.config.ts1-22](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/vite.config.ts#L1-L22)
- The getting-started guide links to the free-deployment and self-hosting guides. [docs/getting-started.md1-5](https://github.com/CassieMarie0728/void-repo-docs/blob/cd0fc0c4/docs/getting-started.md?plain=1#L1-L5)

Sources: `package.json:6-23`, `package.json:24-62`, `package-lock.json:1-9`, `.env.example:1-25`, `.idx/dev.nix:1-25`, `vite.config.ts:1-24`, `docs/getting-started.md:1-6`