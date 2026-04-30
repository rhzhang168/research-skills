# 🔬 Research Skills — AI-Powered Scientific Research Assistant

A modular skill system for OpenClaw that provides end-to-end AI assistance for scientific research workflows.

## Overview

7 independent, installable skills covering the full research lifecycle:

| Skill | Sub-commands | Description |
|-------|-------------|-------------|
| **research-scout** | 10 | Literature search, screening, synthesis, gap identification |
| **research-protocol** | 16 | Study design, sample size, statistics, ethics, registration |
| **research-analyze** | 20 | Statistical analysis, ML, neuroimaging, experiment evaluation |
| **research-manuscript** | 18 | Writing, journal selection, formatting, review response |
| **research-diagram** | 8 | Mechanism diagrams, flow charts, graphical abstracts |
| **research-integrity** | 13 | Plagiarism check, image compliance, statistical audit |
| **research-lifecycle** | 10 | Project management, cross-skill coordination, archiving |

**Total: 95 sub-commands across 7 skills**

## Key Features

- **Modular** — Each skill works independently; install only what you need
- **Methodology-grounded** — Built on Cochrane, PRISMA, CONSORT, STROBE standards
- **Self-validating** — Built-in quality checks (12-item figure audit, 10-item integrity scan)
- **Experiment evaluation** — `judge` sub-command assesses whether results support hypotheses
- **Journal-aware** — 12 built-in journal format templates with auto-compliance checking
- **AI-assisted** — 5-role pre-submission review simulation

## Architecture

```
research-scout ──→ research-protocol ──→ research-analyze
       │                    │                    │
       └────────────────────┼────────────────────┘
                            │
              research-lifecycle (coordinator)
                            │
       ┌────────────────────┼────────────────────┐
       │                    │                    │
research-diagram   research-manuscript   research-integrity
```

## Install

```bash
# Copy to OpenClaw skills directory
cp -r research-* ~/.qclaw/skills/

# Or install individually
cp -r research-scout ~/.qclaw/skills/
```

## Quality Assurance

Each skill includes built-in validation:
- Literature search → completeness & recency checks
- Data visualization → 12-item self-audit + journal format compliance
- Writing → 5-role simulated peer review
- Statistics → assumption checks + effect size reporting
- Integrity → p-hacking, HARKing, cherry-picking detection

## License

MIT