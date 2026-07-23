# Viability

Adversarial project-viability pipeline. From an empty folder to a deterministic
**Go / Pivot / No-Go** verdict and a self-contained HTML dossier.

```
scaffold-viability-gate → viability-intake → viability-research → viability-finmodel → viability-gate → viability-report
      (structure)         (founder interview)   (verified market)     (xlsx model + QA)     (verdict)       (HTML dossier)
```

All six skills share one contract: the **canonical document manifest**
(`00-tesis.md` … `07-gtm.md`). No skill reads another's internal state.

## Skills

| Skill | What it does |
|---|---|
| `scaffold-viability-gate` | Lays down the manifest skeletons in any folder. Idempotent, never overwrites. |
| `viability-intake` | Founder interview that fills the docs only the founder knows (00/01/02/06/07) + pricing/stack hypotheses. Harvests extra resources (prior research, prototype code) to shorten the interview to a ratification pass. |
| `viability-research` | Verified market research into `03-mercado.md`: dual top-down/bottom-up TAM, named competitors with cited pricing, local reality check. Every load-bearing number needs 2 independent sources. Engine cascade: `/deep-research` → subagent fan-out → sequential web search. |
| `viability-finmodel` | Live driver-based unit-economics Excel model (formulas, not pasted values) + mandatory internal QA distilled from Anthropic's financial-analysis plugins. Pre-runs the gate CFO's sensitivity scenarios. |
| `viability-gate` | The verdict. 5 adversarial critics (investor, CFO, CTO, GTM, regulatory) stress the docs — subagents preferred, sequential personas fallback — then deterministic rules compute Go/Pivot/No-Go per segment. Severity rules, no averaging. |
| `viability-report` | Self-contained HTML dossier (zero external deps, print-ready) with a mandatory anti-omission completeness checklist. |

## Install

**Claude Code:**

```bash
claude plugin marketplace add alanvaa06/viability
claude plugin install viability@viability
```

**Claude Cowork:** add the marketplace `alanvaa06/viability` from plugin
management, then enable the `viability` plugin.

**Codex / Gemini CLI / other SKILL.md-compatible harnesses:** clone the repo
and point your harness at `skills/` — each skill is a plain `SKILL.md` folder
with progressive-disclosure references. No plugin layer required.

Skills degrade gracefully by design: no subagent tool → sequential critics;
no deep-research skill → own web-search fan-out; every capability cascade is
declared in the skill itself.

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

## License

MIT
