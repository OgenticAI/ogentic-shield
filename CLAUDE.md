# ogentic-shield: Architecture & Conventions (CLAUDE.md)

Read the code for layout, dependencies, and commands. This file holds only the rules and decisions the code cannot tell you.

---

## 1. Layout and commands

- Layout: see `src/ogentic_shield/` (layers/, profiles/, recognizers/, cli/, mcp/) and `tests/`, which mirrors it.
- Commands: see `pyproject.toml` and `.github/workflows/ci.yml`. Gotcha: Presidio NER needs `python -m spacy download en_core_web_lg` after install.

---

## 2. Naming Conventions

- Package `ogentic_shield`; CLI `ogentic-shield`; classes PascalCase, functions snake_case, constants UPPER_SNAKE, private methods `_underscore`.
- Tests: `test_` prefix, descriptive names.
- Entity categories: UPPER_SNAKE_CASE, domain-prefixed (`LEGAL_`, `THERAPY_`, `FINANCE_`) when ambiguous. Presidio built-ins keep their names (`PERSON`, `PHONE_NUMBER`, `EMAIL_ADDRESS`).
- Profile IDs: hyphenated lowercase (`shield-legal`); `shield-` prefix encouraged for custom profiles.
- Recognizer IDs: hyphenated, domain-prefixed (`legal-privilege-marker`).

---

## 3. Architecture Decisions

### AD-01: Presidio as Foundation, Not Wrapper
We extend Presidio, not wrap it. Our recognizers implement `presidio_analyzer.EntityRecognizer`. Our analyzer IS a `presidio_analyzer.AnalyzerEngine` with custom recognizers added. This means:
- All Presidio built-in recognizers (50+ PII types) are available by default
- Our custom recognizers are first-class citizens in the Presidio pipeline
- We inherit Presidio's deduplication, scoring, and NER infrastructure
- Any tool that integrates with Presidio can use our recognizers

### AD-02: Profiles Are Python Modules, Not Just YAML
Each shield profile (`legal.py`, `therapy.py`, `finance.py`) is a Python module that:
- Defines recognizer instances with their patterns
- Defines rule instances with context patterns
- Defines scoring weights
- Exports a `create_profile() -> ShieldProfile` function

External custom profiles CAN be YAML (for non-developers), but the built-in profiles are code because:
- Recognizers sometimes need logic beyond regex (e.g., NER post-processing)
- Code is testable; YAML patterns are not directly testable
- IDE support, type checking, refactoring work on code

### AD-03: Layers Are Strictly Ordered
Layer 1 (regex + NER) always runs first. Layer 2 (rules) always runs second and can modify Layer 1 results (boost confidence, add context). Layer 3 (LLM) runs last and only if enabled + score is in the ambiguous range. A layer never depends on a later layer's output.

### AD-04: Entities Are Immutable After Creation
Once a `DetectedEntity` is created, its fields don't change. If the rules engine boosts confidence, it creates a new entity replacing the old one. This makes debugging straightforward - you can trace exactly which layer produced which entity.

### AD-05: Scoring Is Profile-Driven, Not Hardcoded
The score algorithm uses weights from the active profiles. If `shield-legal` weights PRIVILEGE at 30 and `shield-finance` weights MNPI at 30, both are applied. When profiles conflict on a weight for the same category group, the higher weight wins (max, not sum).

### AD-06: Routing Suggestions Are Advisory
`ogentic-shield` suggests a routing decision but does NOT enforce it. The consumer (Sotto, ogentic-router, or a custom app) makes the actual routing call. This separation of concerns means shield can be used in contexts where routing means something different.

### AD-07: No Network Calls in Default Mode
Layers 1 and 2 are fully offline. Layer 3 (LLM) calls localhost Ollama only - never an external API. The default config has LLM disabled. A user must explicitly opt in. This means `ogentic-shield` can run in air-gapped environments by default.

### AD-08: Click for CLI, Rich for Output
CLI uses Click (standard, well-tested, auto-generates --help). Output formatting uses Rich for the table format (colored, boxed tables in terminal). JSON and summary formats are plain stdout for piping.

---

## 4. Patterns & Conventions

Adding a recognizer, profile, or tests: follow [`docs/runbooks/add-a-detector.md`](docs/runbooks/add-a-detector.md) (full examples) and CONTRIBUTING.md.

- One recognizer class per logical recognizer, named entity type + `Recognizer`; `PATTERNS` and `CONTEXT_WORDS` as class constants; docstring says what it detects.
- Profiles export `create_profile() -> ShieldProfile`.
- One test class per recognizer (`Test` + class name), grouped true positives, true negatives, edge cases. Tests are self-contained, assert on a specific entity category, and assert confidence ranges, never exact values.
- Never raise generic exceptions. Use the `ShieldError` subclasses in `models.py` and put the available options in the message.
- Use `logging` with logger name = module path. No `print()` anywhere, ever. CLI output goes through `click.echo()` or the Rich console.

---

## 5. Dependency Rules

- **No transitive cloud dependencies.** Nothing that phones home by default.
- **Presidio is the only heavy dependency** (pulls spaCy + a language model, about 500MB). Accepted because it is the industry standard for PII detection.
- **Optional deps are truly optional.** The core library + CLI work without FastAPI, MCP, or Ollama installed. Import guards at the top of optional modules.

---

## 6. Security Constraints

- **No secrets in code.** No API keys, tokens, or credentials anywhere in the repo.
- **No network calls in default mode.** Layers 1 and 2 are fully offline.
- **No telemetry.** No usage tracking, no analytics, no phone-home behavior.
- **No eval() or exec().** Regex patterns are compiled, never evaluated as code.
- **Input sanitization.** Text input is treated as untrusted. No injection vectors through entity text or config values.
- **YAML safe loading.** Always use `yaml.safe_load()`, never `yaml.load()`.

---

## 7. Git Conventions

- **Branch naming**: `feat/`, `fix/`, `docs/`, `test/`, `refactor/` prefixes
- **Commit messages**: Conventional Commits
- **PR requirements**: All tests pass, ruff lint clean, mypy clean, coverage >= 85%
- **No force pushes to main.**
- **Tag releases**: `v0.1.0`, `v0.2.0` etc. (steps in RELEASING.md)

---

## 8. Historical build order

The from-scratch build order lives in [`docs/runbooks/initial-build-order.md`](docs/runbooks/initial-build-order.md). Not needed for normal work.
