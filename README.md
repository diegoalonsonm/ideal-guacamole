<p align="right"><a href="#english">English</a> · <a href="#español">Español</a></p>

# ideal-guacamole

<a id="english"></a>

## English

> An opinion-light framework for building **agent-based development pipelines on GitHub** (issues, labels, PRs, Projects v2), with contract-first testing, living documentation and end-to-end traceability.

`ideal-guacamole` is a TypeScript CLI and library that turns a GitHub repository into a team of collaborating agents: **product, QA-spec, developer, QA-run, reviewer, gatekeeper, docs and deploy**, coordinated by an **orchestrator**. The agents don't talk through a custom service. They hand work to each other through native GitHub artifacts (issues, labels, PRs, Projects v2) and versioned files in the repo, so every step stays portable and auditable.

It is **dogfooded**: this repository is developed with its own framework, and the files it ships to other projects (`.opencode/agents/`, `AGENTS.md`) are the ones it uses itself.

### Principles

- **Low coupling**: built on native GitHub tooling (issues, labels, branches, PRs), so it stays portable and auditable.
- **Contract-first**: test specs are derived from the issue's *expected behavior* **before** development, and the developer uses them as the Definition of Done.
- **Traceability**: requirement → issue → test → bug → fix → PR → release, linked through labels and references.
- **Human-in-the-loop where it matters**: the pipeline state machine marks the transitions into `main` and deployment as requiring human approval.
- **Bilingual**: prompts and dialogue with humans in Spanish; code, identifiers and technical docs in English.

### The pipeline

```mermaid
flowchart TD
    P["Product<br/>base issues + dependency graph"] -->|human approves| Q["QA-Spec<br/>contract-first test specs"]
    Q --> D["Developer<br/>feat/&lt;issue&gt;-slug branch + PR"]
    D --> C["CI on dev<br/>lint + typecheck + unit"]
    C --> R["Reviewer agent"]
    R -->|merge to dev| T["testing (RC)<br/>QA-Run: Playwright + flaky policy"]
    T -->|fail: labeled feedback,<br/>max 3 iterations| D
    T -->|pass| G["Gatekeeper<br/>release report"]
    G -->|human approval:<br/>testing → main| M["main"]
    M --> DEP["Deploy<br/>smoke tests"]
    DEP -->|human approval| REL["tag + release notes"]
    REL --> DOC["Docs<br/>module docs, traceability,<br/>design-system tokens"]
```

The pipeline is modeled as an explicit state machine in [`src/orchestrator/state-machine.ts`](src/orchestrator/state-machine.ts): `created → spec-ready → dev-ready → in-dev → dev-done → review → approved → testing → pr-main → deployed → closed`, with feedback loops from `review` and `test-failed` back to `in-dev`. `requiresHumanApproval()` returns `true` for `pr-main → deployed` and `pr-main → closed`.

### What's in the package

| Module | Purpose |
| --- | --- |
| `src/cli` | `ig` / `ideal-guacamole` CLI (Commander) |
| `src/orchestrator` | Event dispatcher and pipeline state machine |
| `src/github` | GitHub client (Octokit REST + GraphQL) with `gh` CLI fallback; issues, labels, PRs, Projects v2 |
| `src/qa` | Gherkin (Given/When/Then) spec parser, Playwright runner, test isolation, flaky-test policy |
| `src/reports` | PR report and release report builders, reviewer checklist |
| `src/traceability` | Builds and renders the label-based traceability graph |
| `src/design-system` | Generates design-token documentation from a tokens JSON |
| `src/config` | Zod schema and loader for `project.config.yaml` |
| `templates/` | What `ig init` copies into a target project: agent procedures, issue and PR templates, label taxonomy, CI workflows (`ci-dev`, `e2e-testing`, `deploy-main`), `project.config.example.yaml`, `AGENTS.md` |

### CLI

| Command | Description |
| --- | --- |
| `ig info` | Prints framework metadata |
| `ig init` | Scaffolds a project with templates and labels (`--dry-run`, `--force`, `--name`, `--github-token`, `--owner`, `--repo`) |
| `ig upgrade` | Non-destructive upgrade of installed templates, using conflict markers for files you changed (`--dry-run`, `--force`) |
| `ig qa-run` | Runs E2E tests on a PR and posts a report comment |
| `ig review` | Reviews a PR and posts a checklist comment |

### Quick start

> The package is **not published on npm** yet. Install it from this repository:

```bash
git clone https://github.com/diegoalonsonm/ideal-guacamole.git
cd ideal-guacamole
npm ci
npm run build
npm link            # makes the `ig` command available locally

cd ../my-project
ig init --dry-run   # preview
ig init
```

### GitHub authentication

The GitHub client resolves the token in this order: `--github-token` flag → `GITHUB_TOKEN` → `GH_TOKEN` → `gh auth token`. If none works, it throws `GitHubAuthError` with instructions. Projects v2 operations go through `gh project` commands, and `gh` comes preinstalled on GitHub-hosted runners.

### Quality and release engineering

- **Tests**: Vitest, 19 test files and 183 tests passing (verified on 2026-12-07).
- **Static checks**: TypeScript strict, ESLint flat config, Prettier.
- **Commits and releases**: Conventional Commits enforced with commitlint, automated versioning with semantic-release.
- **Flaky-test policy**: up to 3 retries per test with clean isolation. If 2 of 3 pass, the test is labeled `flaky-test` and doesn't block the PR. Consistent failures go back to development as real bugs.

```bash
npm run typecheck && npm run lint && npm test
```

### Project status

Phases 0–8 are complete: scaffold, `init` CLI, product agent and state machine, QA-spec, QA-run with flaky policy, reviewer and gatekeeper reports, docs, traceability and design tokens, `upgrade`, and dogfooding. See [`documentacion/framework/roadmap.md`](documentacion/framework/roadmap.md) and [`documentacion/framework/lessons.md`](documentacion/framework/lessons.md).

### License

MIT © Diego Naranjo Meza. See [LICENSE](LICENSE).

---

<a id="español"></a>

## Español

> Framework agnóstico para construir **pipelines de desarrollo basados en agentes sobre GitHub** (issues, labels, PRs, Projects v2), con testing contract-first, documentación viva y trazabilidad de punta a punta.

`ideal-guacamole` es un CLI y una librería en TypeScript que convierte un repositorio de GitHub en un equipo de agentes colaboradores: **product, QA-spec, developer, QA-run, reviewer, gatekeeper, docs y deploy**, coordinados por un **orchestrator**. Los agentes no se comunican por un servicio propio. Se pasan el trabajo mediante artefactos nativos de GitHub (issues, labels, PRs, Projects v2) y archivos versionados en el repo, así que cada paso queda portable y auditable.

Está **dogfooded**: este repositorio se desarrolla con su propio framework, y los archivos que entrega a otros proyectos (`.opencode/agents/`, `AGENTS.md`) son los mismos que usa él.

### Principios

- **Bajo acoplamiento**: usa tooling nativo de GitHub (issues, labels, branches, PRs), así que es portable y auditable.
- **Contract-first**: los test specs se derivan del *expected behavior* del issue **antes** del desarrollo, y el desarrollador los usa como Definition of Done.
- **Trazabilidad**: requisito → issue → test → bug → fix → PR → release, conectados por labels y referencias.
- **Human-in-the-loop donde importa**: la máquina de estados del pipeline marca como aprobación humana obligatoria las transiciones hacia `main` y el despliegue.
- **Bilingüe**: prompts y diálogo con humanos en español; código, identificadores y documentación técnica en inglés.

### El pipeline

```mermaid
flowchart TD
    P["Product<br/>issues base + grafo de dependencias"] -->|humano aprueba| Q["QA-Spec<br/>test specs contract-first"]
    Q --> D["Developer<br/>branch feat/&lt;issue&gt;-slug + PR"]
    D --> C["CI en dev<br/>lint + typecheck + unit"]
    C --> R["Agente Reviewer"]
    R -->|merge a dev| T["testing (RC)<br/>QA-Run: Playwright + política de flaky"]
    T -->|falla: feedback etiquetado,<br/>máx. 3 iteraciones| D
    T -->|pasa| G["Gatekeeper<br/>reporte de release"]
    G -->|aprobación humana:<br/>testing → main| M["main"]
    M --> DEP["Deploy<br/>smoke tests"]
    DEP -->|aprobación humana| REL["tag + release notes"]
    REL --> DOC["Docs<br/>docs de módulos, trazabilidad,<br/>tokens del design system"]
```

El pipeline está modelado como una máquina de estados explícita en [`src/orchestrator/state-machine.ts`](src/orchestrator/state-machine.ts): `created → spec-ready → dev-ready → in-dev → dev-done → review → approved → testing → pr-main → deployed → closed`, con ciclos de retroalimentación desde `review` y `test-failed` hacia `in-dev`. `requiresHumanApproval()` devuelve `true` para `pr-main → deployed` y `pr-main → closed`.

### Qué incluye el paquete

| Módulo | Propósito |
| --- | --- |
| `src/cli` | CLI `ig` / `ideal-guacamole` (Commander) |
| `src/orchestrator` | Dispatcher de eventos y máquina de estados del pipeline |
| `src/github` | Cliente de GitHub (Octokit REST + GraphQL) con fallback al CLI `gh`; issues, labels, PRs, Projects v2 |
| `src/qa` | Parser de specs Gherkin (Given/When/Then), runner de Playwright, aislamiento de tests, política de flaky tests |
| `src/reports` | Generadores de reportes de PR y de release, checklist del reviewer |
| `src/traceability` | Construye y renderiza el grafo de trazabilidad basado en labels |
| `src/design-system` | Genera documentación de design tokens desde un JSON de tokens |
| `src/config` | Schema Zod y loader de `project.config.yaml` |
| `templates/` | Lo que `ig init` copia a un proyecto destino: procedimientos de agentes, plantillas de issues y PRs, taxonomía de labels, workflows de CI (`ci-dev`, `e2e-testing`, `deploy-main`), `project.config.example.yaml`, `AGENTS.md` |

### CLI

| Comando | Descripción |
| --- | --- |
| `ig info` | Muestra metadatos del framework |
| `ig init` | Prepara un proyecto con templates y labels (`--dry-run`, `--force`, `--name`, `--github-token`, `--owner`, `--repo`) |
| `ig upgrade` | Actualización no destructiva de los templates instalados, con marcadores de conflicto en los archivos que modificaste (`--dry-run`, `--force`) |
| `ig qa-run` | Corre tests E2E sobre un PR y publica un comentario con el reporte |
| `ig review` | Revisa un PR y publica un comentario con checklist |

### Inicio rápido

> El paquete **todavía no está publicado en npm**. Instálalo desde este repositorio:

```bash
git clone https://github.com/diegoalonsonm/ideal-guacamole.git
cd ideal-guacamole
npm ci
npm run build
npm link            # deja disponible el comando `ig` en local

cd ../mi-proyecto
ig init --dry-run   # vista previa
ig init
```

### Autenticación con GitHub

El cliente de GitHub resuelve el token en este orden: flag `--github-token` → `GITHUB_TOKEN` → `GH_TOKEN` → `gh auth token`. Si ninguno funciona, lanza `GitHubAuthError` con instrucciones. Las operaciones de Projects v2 usan los comandos `gh project`, y `gh` viene preinstalado en los runners de GitHub.

### Calidad e ingeniería de releases

- **Tests**: Vitest, 19 archivos de test y 183 tests en verde (verificado el 2026-12-07).
- **Análisis estático**: TypeScript strict, ESLint flat config, Prettier.
- **Commits y releases**: Conventional Commits con commitlint, versionado automático con semantic-release.
- **Política de flaky tests**: hasta 3 reintentos por test con aislamiento limpio. Si 2 de 3 pasan, se etiqueta `flaky-test` y no bloquea el PR. Las fallas consistentes vuelven a desarrollo como bugs reales.

```bash
npm run typecheck && npm run lint && npm test
```

### Estado del proyecto

Las fases 0 a 8 están completas: scaffold, CLI `init`, agente product y máquina de estados, QA-spec, QA-run con política de flaky, reportes de reviewer y gatekeeper, docs, trazabilidad y design tokens, `upgrade` y dogfooding. Ver [`documentacion/framework/roadmap.md`](documentacion/framework/roadmap.md) y [`documentacion/framework/lessons.md`](documentacion/framework/lessons.md).

### Licencia

MIT © Diego Naranjo Meza. Ver [LICENSE](LICENSE).
