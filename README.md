# solr-on-kubernetes

An agent skill for operating Apache Solr on Kubernetes with the [Solr Operator](https://solr.apache.org/operator/), with or without the [Solr MCP server](https://github.com/apache/solr-mcp).

It gives an agent (Claude Code, Claude Desktop, or any host that supports skills) the procedures the Solr Operator does not put in tool descriptions: what to check before acting, which layer a change belongs to, how to upgrade or scale without query gaps, and how to triage a broken cluster.

## How it works

- **`SKILL.md`** is the router: mandatory preflight, a routing table (infrastructure → `kubectl` on the CR; data → Solr API), safety rules, and an index.
- **`scripts/preflight.sh`** prints the kube context, a `SolrCloud` spec/status summary, and a *capability map* saying whether each operation is served by an solr-mcp tool, by `scripts/solr-api.sh` (curl inside a Solr pod, password on stdin), or by `kubectl`.
- **`references/runbooks/`** — bootstrap, connect-mcp, rolling-upgrade, scale, backup-restore, reindex, incident. Each step names a capability, so the same runbook works with a full solr-mcp, an older one, or none.
- **`references/`** — CRD fields, status jsonpaths, naming conventions, gotchas, and a direct-mode API cheatsheet.
- **`assets/`** — `SolrCloud` / `SolrBackup` templates, a plain solr-mcp Deployment, and Security API payloads for a least-privilege `solr-mcp` user.

Field names and resource names were checked against the operator's CRDs and source on `main` (2026-09). Defaults that exist only in the reference guide are labelled "documented".

## Install

This skill uses the open [Agent Skills](https://agentskills.io/specification) format (a folder with `SKILL.md`), which all major coding agents read. They just look in different folders.

### One command, any agent (recommended)

[`npx skills`](https://github.com/vercel-labs/skills) (Node 22.20+) detects the agents you have installed and links one copy into each agent's folder:

```bash
npx skills add adityamparikh/solr-on-kubernetes-skill -g
```

Drop `-g` to install into the current project only. Use `-a claude-code -a codex …` to choose agents, and `npx skills update` to pull new versions.

### Manual install with git

Codex, GitHub Copilot (CLI and cloud agent), Cursor, Gemini CLI, Junie, OpenCode, Goose, Amp, Cline, Roo Code and Devin Desktop read the shared `~/.agents/skills/` folder:

```bash
git clone https://github.com/adityamparikh/solr-on-kubernetes-skill ~/.agents/skills/solr-on-kubernetes
```

Claude Code and Kiro don't read `~/.agents/skills/`, so link the same copy into their folders:

```bash
mkdir -p ~/.claude/skills && ln -s ~/.agents/skills/solr-on-kubernetes ~/.claude/skills/solr-on-kubernetes
```

```bash
mkdir -p ~/.kiro/skills && ln -s ~/.agents/skills/solr-on-kubernetes ~/.kiro/skills/solr-on-kubernetes
```

For a single project, clone into the project's `.agents/skills/solr-on-kubernetes` folder (or `.claude/skills/solr-on-kubernetes` for Claude Code). Update with `git -C ~/.agents/skills/solr-on-kubernetes pull`. Keep the folder named `solr-on-kubernetes`: VS Code Copilot, Cursor, Kiro, Cline and Roo Code require it to match the skill's `name`.

### Claude Code plugin

```text
/plugin marketplace add adityamparikh/solr-on-kubernetes-skill
/plugin install solr-on-kubernetes@solr-on-kubernetes
```

Installed as a plugin, the skill is namespaced as `/solr-on-kubernetes:solr-on-kubernetes`.

## Status

Scripts are shellcheck-clean and tested against a stubbed `kubectl` and MCP server. The runbooks have **not** yet been run end to end against a real cluster; `evals/evals.json` lists the scenarios to validate on a `kind` cluster with the operator installed.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
