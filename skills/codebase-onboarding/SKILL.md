---
name: codebase-onboarding
description: Codebase onboarding. Writes a first-pass docs/ONBOARDING.md (tool stack, folder structure, Mermaid architecture chart) for a repo you are opening for the first time.
disable-model-invocation: true
---

# Codebase onboarding

Write `docs/ONBOARDING.md` for the repo you are opening: a first-pass map of its tool stack, folder structure, and architecture, with one Mermaid chart. Each claim cites the path it came from, so a newcomer can check it against the code.

## Steps

1. **Check for an existing file.** If `docs/ONBOARDING.md` already exists, stop and ask before overwriting it. Done when the file is absent or the user approves overwriting.

2. **Take the snapshot.** The target root is the git top level of the working directory, or the working directory itself outside git. Record the short HEAD SHA, today's date, and whether anything is uncommitted (staged, unstaged, or untracked). Outside git, the snapshot line keeps only the date. Done when every header value is recorded.

3. **Detect the stack.** Check every row of Stack hints against the target root, with one row per technology found. Add a row for each framework, build tool, and test runner that the manifest's dependencies show. If the target root is a monorepo, apply the monorepo bullet under Rules. Done when every hint row has been checked and every technology has a row citing its config path.

4. **Map the folders.** List the target root and one level below. Group siblings that share a purpose into one row, and leave out generated, vendored, and git-ignored directories (for example `node_modules/`, `dist/`, `.venv/`). Label a purpose only when a file you read makes it evident; otherwise write `unknown — verify`. Done when every entry at both levels is mapped, grouped, or left out.

5. **Trace the architecture.** Find the entry points (for example `main` or `index` files, route or page directories, CLI or handler files). Follow their imports and calls to the modules they load and the external services they reach. Draw one `flowchart LR` from entry points through modules to external services, with at most 12 nodes. Add a `Deployment` subgraph only when deployment files exist (container, orchestration, IaC, or CD pipeline files). Done when every node and edge traces to a path you read.
   - **Mermaid syntax note**: Define all nodes first, then edges. Use parentheses for directory paths in labels (e.g., `(src/pages/)`) instead of forward slashes alone, as this improves rendering in previews. Avoid inline complex paths in node definitions.

6. **Draft the file** from the output template. Done when the header and the four sections appear in template order with no placeholders left.

7. **Audit the draft.** Check every table row, folder entry, and chart node against the path it cites. Confirm the file contains no secret values or hardcoded-secret findings, the chart has at most 12 nodes, the architecture has at most 5 bullets, and the file runs under 120 lines. Fix each failure, then audit the whole draft again. Done when one full audit finds no failures.
   - **Line count validation**: Use `view` with `view_range` on the final file to verify line count stays under 120. If over, consolidate bullets or remove edge cases.
   - **Secret scan**: Search for patterns like `key:`, `secret`, `password`, `token`, `credential`, `api_key` in `.js`, `.ts`, `.mjs`, `.astro` files. Report all matches with file paths in step 9.

8. **Write the file** to `docs/ONBOARDING.md` under the target root, creating `docs/` if it is missing. Leave it uncommitted. Done when the file exists at that path, uncommitted.
   - **Directory creation**: If `docs/` doesn't exist and the `create` tool fails, ask the user to create it via shell (`mkdir -p docs/`) before retrying.

9. **Report in chat.** Give the file path, the number of `unknown — verify` markers, and the paths of files with hardcoded secrets (paths only, or `none`). Done when all three appear in the reply.

## Rules

- Cite every claim: name the path it came from in backticks. A claim you cannot trace gets `unknown — verify`.
- Take env var names only from templates such as `.env.example`.
- Report hardcoded secrets by path in step 9 only; the file omits them.
- The file describes structure and purpose. It carries no security assessment.
- Monorepo (workspace config such as `pnpm-workspace.yaml`, `go.work`, `lerna.json`, `nx.json`, `turbo.json`, or `workspaces` in `package.json`): one stack row per technology, with each package's config path as evidence; one folder row and one chart node per package; past 12 nodes, group packages by parent folder.

## Stack hints

| Look for | Technology | Version source |
|---|---|---|
| `package.json` | Node.js runtime | `engines.node`, `.nvmrc` |
| `tsconfig.json` | TypeScript | — |
| `pyproject.toml`, `setup.py`, `requirements*.txt` | Python runtime | `requires-python`, `.python-version` |
| `go.mod` | Go runtime | `go` directive |
| `Cargo.toml` | Rust runtime | `rust-toolchain.toml`, `rust-version` |
| `pom.xml`, `build.gradle*` | JVM runtime (Java or Kotlin) | compiler release or toolchain setting |
| `*.csproj`, `*.sln` | .NET runtime | `TargetFramework` |
| `Gemfile` | Ruby runtime | `.ruby-version` |
| `composer.json` | PHP runtime | `require.php` |
| `Makefile` | Make | — |
| `Dockerfile`, `docker-compose*.yml` | Docker | — |
| `Chart.yaml` | Helm | — |
| `kustomization.yaml`, `k8s/` | Kubernetes | — |
| `*.tf` | Terraform | `required_version` |
| `.github/workflows/`, `azure-pipelines*.yml`, `.gitlab-ci.yml`, `Jenkinsfile` | CI/CD system | — |

## Output template

````markdown
# Onboarding: <repo name>

> First-pass orientation, not a complete architecture reference. Verify claims before relying on them.
> Snapshot: HEAD `<short SHA>` · <YYYY-MM-DD> · uncommitted changes: <yes|no>

## Purpose

<One paragraph from the README or manifest description, then its source path. Use `unknown — verify` if neither states the purpose.>

## Tool stack

| Technology | Role | Version | Evidence |
|---|---|---|---|
| <name> | <runtime, framework, build, test, container, CI/CD, or IaC> | <version for runtimes and major frameworks; otherwise —> | `<config path>` |

## Folder structure

| Path | Purpose | Evidence |
|---|---|---|
| `<dir>/` | <purpose> | `<file that shows it>` |

## Architecture

```mermaid
flowchart LR
  node1["label<br/>(path/)"]
  node2["label<br/>(path/)"]
  node1 --> node2
```

- <up to 5 bullets: how the parts connect, or where to start reading; each ends with its cited path>
````
