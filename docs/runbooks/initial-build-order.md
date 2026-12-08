# Runbook: initial build order (historical)

Moved out of CLAUDE.md (section 9). This was the order for building the library from scratch from CLAUDE.md and PRD.md. The repo is past this stage; it is kept for reference and for bootstrapping a sibling shield package. The file list reflects the original v0.1 plan, so check `src/` for what exists today.

When this file and PRD.md are provided, build in this order:

1. **pyproject.toml** - Package config with all dependencies and entry points
2. **src/ogentic_shield/models.py** - All dataclasses and enums exactly as specified in PRD §3
3. **src/ogentic_shield/recognizers/base.py** - Base recognizer extending Presidio
4. **src/ogentic_shield/recognizers/legal.py** - All 10 legal recognizers
5. **src/ogentic_shield/recognizers/therapy.py** - All 10 therapy recognizers
6. **src/ogentic_shield/recognizers/finance.py** - All 10 finance recognizers
7. **src/ogentic_shield/profiles/base.py** - ShieldProfile loader
8. **src/ogentic_shield/profiles/legal.py** - shield-legal profile
9. **src/ogentic_shield/profiles/therapy.py** - shield-therapy profile
10. **src/ogentic_shield/profiles/finance.py** - shield-finance profile
11. **src/ogentic_shield/layers/regex_ner.py** - Layer 1 implementation
12. **src/ogentic_shield/layers/rules.py** - Layer 2 implementation
13. **src/ogentic_shield/layers/llm.py** - Layer 3 stub (raises NotImplementedError if called without ollama)
14. **src/ogentic_shield/scoring.py** - Score calculation, level, routing suggestion
15. **src/ogentic_shield/pipeline.py** - Orchestrates layers in order
16. **src/ogentic_shield/config.py** - YAML config loading
17. **src/ogentic_shield/shield.py** - Shield class (main entry point, delegates to pipeline)
18. **src/ogentic_shield/__init__.py** - Public API exports
19. **src/ogentic_shield/cli/main.py** - Click CLI entry point
20. **src/ogentic_shield/cli/analyze.py** - analyze command
21. **src/ogentic_shield/cli/profiles_cmd.py** - profiles command
22. **src/ogentic_shield/cli/formatters.py** - Output formatters (JSON, table, summary)
23. **tests/conftest.py** - Fixtures
24. **tests/recognizers/test_legal.py** - Legal recognizer tests
25. **tests/recognizers/test_therapy.py** - Therapy recognizer tests
26. **tests/recognizers/test_finance.py** - Finance recognizer tests
27. **tests/test_shield.py** - Integration tests
28. **tests/test_scoring.py** - Scoring tests
29. **tests/cli/test_cli.py** - CLI tests
30. **README.md** - Install, usage, examples
31. **LICENSE** - Apache 2.0
32. **ogentic-shield.yaml** - Default config

Run `ruff check` and `pytest` after building. Fix any issues.
