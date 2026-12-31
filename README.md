<div align="center">

# Viability

**Adversarial project-viability pipeline: from an empty folder to a deterministic Go / Pivot / No-Go verdict and a self-contained HTML dossier.**

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Version](https://img.shields.io/badge/version-1.0.0-informational)
![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757)
![Skills](https://img.shields.io/badge/skills-6-blueviolet)
![SKILL.md](https://img.shields.io/badge/SKILL.md-compatible-555)

[Pipeline](#pipeline) · [Skills](#skills) · [The verdict](#the-verdict) · [Install](#install) · [Typical run](#typical-run) · [License](#license)

</div>

---

## Pipeline

```mermaid
flowchart LR
    A["scaffold-viability-gate<br/>structure"] --> B["viability-intake<br/>founder interview"]
    B --> C["viability-research<br/>verified market"]
    C --> D["viability-finmodel<br/>xlsx model + QA"]
    D --> E["viability-gate<br/>verdict"]
    E --> F["viability-report<br/>HTML dossier"]
```

All six skills share one contract: the **canonical document manifest** (`00-tesis.md` … `07-gtm.md`). No skill reads another's internal state.

| Doc | Filled by |
|---|---|
| `00-tesis.md` | intake (thesis with falsifiers) |
| `01-identidad-producto.md` | intake |
| `02-cliente-ideal.md` | intake |
| `03-mercado.md` | research |
| `04-modelo-financiero` (`.xlsx` + `.md` summary) | finmodel (pricing hypotheses seeded by intake) |
| `05-stack-arquitectura.md` | intake seeds stack hypotheses |
| `06-plan-ejecucion.md` | intake |
| `07-gtm.md` | intake |

Skeletons for every doc live in [`skills/scaffold-viability-gate/templates/`](skills/scaffold-viability-gate/templates/).

## Skills

| Skill | What it does |
|---|---|
| [`scaffold-viability-gate`](skills/scaffold-viability-gate/SKILL.md) | Lays down the manifest skeletons in any folder. Idempotent, never overwrites. |
| [`viability-intake`](skills/viability-intake/SKILL.md) | Founder interview that fills the docs only the founder knows (00/01/02/06/07) + pricing/stack hypotheses. Harvests extra resources (prior research, prototype code) to shorten the interview to a ratification pass. |
| [`viability-research`](skills/viability-research/SKILL.md) | Verified market research into `03-mercado.md`: dual top-down/bottom-up TAM, named competitors with cited pricing, local reality check. Every load-bearing number needs 2 independent sources. Engine cascade: `/deep-research` → subagent fan-out → sequential web search. |
| [`viability-finmodel`](skills/viability-finmodel/SKILL.md) | Live driver-based unit-economics Excel model (formulas, not pasted values) + mandatory internal QA distilled from Anthropic's financial-analysis plugins. Pre-runs the gate CFO's sensitivity scenarios. |
| [`viability-gate`](skills/viability-gate/SKILL.md) | The verdict. 5 adversarial critics (investor, CFO, CTO, GTM, regulatory) stress the docs (subagents preferred, sequential personas fallback), then deterministic rules compute Go/Pivot/No-Go per segment. Severity rules, no averaging. |
| [`viability-report`](skills/viability-report/SKILL.md) | Self-contained HTML dossier (zero external deps, print-ready) with a mandatory anti-omission completeness checklist. |

## The verdict

`viability-gate` runs six phases in strict order: **ingest → steelman → interrogation → adversarial stress → consensus → synthesis**. Five critics attack the docs, each with its own brief in [`skills/viability-gate/references/`](skills/viability-gate/references/):

| Critic | Brief |
|---|---|
| Investor | [`critic-investor.md`](skills/viability-gate/references/critic-investor.md) |
| CFO | [`critic-cfo.md`](skills/viability-gate/references/critic-cfo.md) |
| CTO | [`critic-cto.md`](skills/viability-gate/references/critic-cto.md) |
| GTM operator | [`critic-gtm.md`](skills/viability-gate/references/critic-gtm.md) |
| Regulatory lawyer | [`critic-regulatory.md`](skills/viability-gate/references/critic-regulatory.md) |

Findings are scored per segment (**Mercado, Finanzas, Técnico, Ejecución**) as a red / yellow / green traffic light, and the global verdict follows fixed rules:

| Verdict | Rule |
|---|---|
| 🟢 **GO** | 0 reds and ≤3 yellows |
| 🟡 **PIVOT** | 1–2 reds with an identified resolution path, or 0 reds + 4 yellows |
| 🔴 **NO-GO** | ≥1 fatal finding with no identifiable resolution, or ≥3 reds |

Contradictions between critics are confronted explicitly and never averaged away. Each run writes `veredicto-YYYY-MM-DD.md` to the project folder without overwriting earlier verdicts; `viability-report` then renders `reporte-YYYY-MM-DD.html`.

## Install

**Claude Code:**

```bash
claude plugin marketplace add alanvaa06/viability
claude plugin install viability@viability
```

**Claude Cowork:** add the marketplace `alanvaa06/viability` from plugin management, then enable the `viability` plugin.

**Codex / Gemini CLI / other SKILL.md-compatible harnesses:** clone the repo and point your harness at `skills/`. Each skill is a plain `SKILL.md` folder with progressive-disclosure references. No plugin layer required.

> [!TIP]
> Skills degrade gracefully by design: no subagent tool → sequential critics; no deep-research skill → own web-search fan-out; every capability cascade is declared in the skill itself.

## Typical run

```
mkdir my-project && cd my-project
> "scaffold viability"          # structure
> "intake de my-project"        # interview (bring a prototype/notes to shorten it)
> "investiga el mercado"        # research plan → your approval → verified 03
> "corre el modelo financiero"  # drivers → xlsx + QA
> "corre el gate"               # steelman → interrogation → 5 critics → verdict
> "genera el reporte"           # HTML dossier
```

## Repository layout

```
├── .claude-plugin/     # plugin.json + marketplace.json (the repo doubles as its own marketplace)
└── skills/
    ├── scaffold-viability-gate/   # + templates/ (00-tesis … 07-gtm)
    ├── viability-intake/          # + references/interview-guide.md
    ├── viability-research/        # + references/research-protocol.md
    ├── viability-finmodel/        # + references/ (model spec, Excel standards, QA)
    ├── viability-gate/            # + references/ (5 critics, manifest, question bank, report template)
    └── viability-report/          # + references/report-template.html
```

## License

[MIT](LICENSE)

---

<div align="center">

Built by **Alan Vazquez, CFA** · [@alanvaa06](https://github.com/alanvaa06)

</div>
