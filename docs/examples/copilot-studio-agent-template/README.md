# Copilot Studio agent workbook template

Reusable Excel shell for documenting a Copilot Studio agent and its Test pane cases.

| File | Role |
|---|---|
| `copilot-studio-agent-template.xlsx` | Blank template (copy per agent) |
| `../it-inbox-triage/IT-inbox-priority-test-cases.xlsx` | Filled example (IT inbox priority + team) — **do not overwrite** |

## Sheets

1. **How to use** — workflow
2. **Agent setup** — checklist, label glossary, Instructions to paste/Save
3. **Test cases** — baseline + pressure rows with paste-ready prompts

Yellow cells are inputs. Rename **Expected field 1 / 2** to match your JSON keys.

## Related local-only tooling (gitignored under `explore/`)

For the IT inbox agent: `explore/exec-triage-demo/` (`instructions.txt`, `gold.json`, `run_tests.py`).
