# AI-JasperReports-Generator

**BI pipeline automation for JasperReports Server, driven by Claude Code.** A working reference that pairs a statewide Texas PostGIS geocoder with a JasperReports 7 report suite and a full server-automation toolkit — the `jasper-deploy` Claude Code skill (49 scripts) plus a self-service web wizard.

Built by the Actian SE team. Licensed Apache 2.0.

## Start here (pick your path)

### I want to demo or evaluate Jaspersoft automation
- Install the skill straight into Claude Code — no clone needed: see [Install as a Claude Code plugin](https://github.com/robertgorsuch/AI-JasperReports-Generator#install-as-a-claude-code-plugin) in the README
- Browse what the toolkit automates: [SKILL.md capability map](https://github.com/robertgorsuch/AI-JasperReports-Generator/blob/main/.claude/skills/jasper-deploy/SKILL.md)
- Planning a JasperReports Server upgrade? Go straight to the **[Upgrade and Migration Hub](Upgrade-and-Migration-Hub)**

### I want to run the project locally
- 10-minute orientation: [ONBOARDING.md](https://github.com/robertgorsuch/AI-JasperReports-Generator/blob/main/ONBOARDING.md)
- Full operational reference (build order, gotchas, script index): [RUNBOOK.md](https://github.com/robertgorsuch/AI-JasperReports-Generator/blob/main/RUNBOOK.md)
- Something failing? Check the **[Troubleshooting FAQ](Troubleshooting-FAQ)** first

### I want to contribute
- [Contribution guidelines](https://github.com/robertgorsuch/AI-JasperReports-Generator/blob/main/.claude/skills/jasper-deploy/CONTRIBUTING.md) — conventions, testing gates, and per-change-type definition-of-done checklists
- Issues use tailored [bug report](https://github.com/robertgorsuch/AI-JasperReports-Generator/issues/new?template=bug_report.md) and [feature request](https://github.com/robertgorsuch/AI-JasperReports-Generator/issues/new?template=feature_request.md) templates
- The tooling backlog worth picking up: **[Roadmap: Upgrade Automation Toolchain](Roadmap-Upgrade-Automation-Toolchain)**

## What's in the box

| Piece | What it is |
|---|---|
| **Texas geocoder** | PostgreSQL 14 + PostGIS 3.4, all 254 counties via TIGER — 5.7M edges, 5M feature names, 2.7M address ranges |
| **Report suite** | JasperReports 7 templates: a 317-page density report, charts, crosstabs, drill-downs, dashboards |
| **jasper-deploy skill** | 49 PowerShell/Python scripts automating the whole JRS lifecycle over REST v2: scaffold jrxml from SQL, lint, compile, deploy, dashboards, Domains, OLAP, themes, scheduling, permissions, STAGE→PROD promotion |
| **Reference library** | Doc-derived, page-cited references covering JRS **4.7 through 10.1**: version deltas, platform cliffs, vendor EOL dates, and a cross-version [upgrade/migration playbook](https://github.com/robertgorsuch/AI-JasperReports-Generator/blob/main/.claude/skills/jasper-deploy/references/upgrade-migration-playbook.md) |
| **Web wizard** | Jakarta servlet WAR putting the skill behind a browser UI for business users |

## How the pieces fit

```mermaid
flowchart LR
    PG[(PostgreSQL + PostGIS)] --> SK[jasper-deploy skill<br/>49 scripts]
    SK -->|REST v2| JRS[JasperReports Server 10]
    WW[Web wizard WAR] -->|bundles the scripts| JRS
    CC[Claude Code] -->|drives| SK
    SK --> REF[References 4.7-10.1<br/>playbook, gotchas, version matrix]
```

---

*This wiki summarizes; the repository is canonical. Every fact here is maintained in a tracked file — follow the links.*
