# Runbook: add a detector (recognizer, profile, tests)

Moved out of CLAUDE.md (sections 4.1 to 4.3). Also see CONTRIBUTING.md "Adding a New Recognizer" and `examples/recognizer_template.py`. The rules below still apply; CLAUDE.md keeps the one-line version.

## 1. Recognizer Pattern

Every recognizer follows this structure:

```python
# src/ogentic_shield/recognizers/legal.py

from presidio_analyzer import Pattern, PatternRecognizer

class CounselCommunicationRecognizer(PatternRecognizer):
    """Detects references to communications with legal counsel."""

    PATTERNS = [
        Pattern(
            name="outside_counsel",
            regex=r"\b(outside|external|legal|in-house)\s+counsel\b",
            score=0.93,
        ),
        Pattern(
            name="attorney_client",
            regex=r"\battorney[\s-]client\b",
            score=0.95,
        ),
    ]

    CONTEXT_WORDS = ["privileged", "confidential", "advice", "legal"]

    def __init__(self):
        super().__init__(
            supported_entity="COUNSEL_COMMUNICATION",
            patterns=self.PATTERNS,
            context=self.CONTEXT_WORDS,
            supported_language="en",
        )
```

Rules:
- One class per logical recognizer (can have multiple patterns)
- Class name = entity type + "Recognizer" in PascalCase
- PATTERNS as class-level constant
- CONTEXT_WORDS as class-level constant (Presidio uses these to boost scores)
- Constructor calls super() with supported_entity, patterns, context
- Docstring on the class explaining what it detects

## 2. Profile Pattern

```python
# src/ogentic_shield/profiles/legal.py

from ogentic_shield.models import ShieldProfile, CategoryGroup, Rule
from ogentic_shield.recognizers.legal import (
    CounselCommunicationRecognizer,
    PrivilegeMarkerRecognizer,
    WorkProductRecognizer,
    # ... all legal recognizers
)

PROFILE_ID = "shield-legal"
PROFILE_VERSION = "0.1.0"

RECOGNIZERS = [
    CounselCommunicationRecognizer(),
    PrivilegeMarkerRecognizer(),
    WorkProductRecognizer(),
    # ...
]

RULES = [
    Rule(
        id="legal-privilege-context-boost",
        name="Privilege Context Boost",
        description="Boost confidence when privilege markers co-occur with counsel references",
        pattern=r"\bprivileged?\b",
        flags=re.IGNORECASE,
        category="PRIVILEGE_MARKER",
        category_group=CategoryGroup.PRIVILEGE,
        confidence=0.97,
        context_patterns=["counsel", "attorney", "legal advice"],
        context_window=300,
        context_confidence_boost=0.08,
    ),
    # ...
]

SCORING_WEIGHTS = {
    CategoryGroup.PRIVILEGE: 30,
    CategoryGroup.PII: 15,
    CategoryGroup.CONFIDENTIAL: 10,
}


def create_profile() -> ShieldProfile:
    return ShieldProfile(
        id=PROFILE_ID,
        name="Legal Privilege Protection",
        version=PROFILE_VERSION,
        description="Detects attorney-client privilege, work product, and litigation-sensitive content.",
        recognizers=RECOGNIZERS,
        rules=RULES,
        scoring_weights=SCORING_WEIGHTS,
        supported_entities=[r.supported_entities[0] for r in RECOGNIZERS],
    )
```

## 3. Test Pattern

```python
# tests/recognizers/test_legal.py

import pytest
from ogentic_shield import Shield

@pytest.fixture
def legal_shield():
    return Shield(profiles=["shield-legal"])


class TestCounselCommunicationRecognizer:
    """Tests for COUNSEL_COMMUNICATION detection."""

    # ── True Positives ──────────────────────────────────

    def test_detects_outside_counsel(self, legal_shield):
        result = legal_shield.analyze("We spoke with outside counsel about the matter.")
        entities = [e for e in result.entities if e.category == "COUNSEL_COMMUNICATION"]
        assert len(entities) >= 1
        assert entities[0].text == "outside counsel"
        assert entities[0].confidence >= 0.90

    def test_detects_legal_counsel(self, legal_shield):
        result = legal_shield.analyze("Legal counsel advised against disclosure.")
        entities = [e for e in result.entities if e.category == "COUNSEL_COMMUNICATION"]
        assert len(entities) >= 1

    def test_detects_in_house_counsel(self, legal_shield):
        result = legal_shield.analyze("In-house counsel reviewed the contract.")
        entities = [e for e in result.entities if e.category == "COUNSEL_COMMUNICATION"]
        assert len(entities) >= 1

    # ── True Negatives ──────────────────────────────────

    def test_ignores_general_counsel_word(self, legal_shield):
        """'counsel' alone without legal context should not match at high confidence."""
        result = legal_shield.analyze("I counsel my students to study hard.")
        privilege_entities = [e for e in result.entities if e.category_group.value == "PRIVILEGE"]
        assert len(privilege_entities) == 0

    def test_ignores_unrelated_text(self, legal_shield):
        result = legal_shield.analyze("The weather is nice today.")
        assert result.score < 10
        assert result.routing_suggestion == "CLOUD_OK"

    # ── Edge Cases ──────────────────────────────────────

    def test_handles_mixed_case(self, legal_shield):
        result = legal_shield.analyze("OUTSIDE COUNSEL confirmed the timeline.")
        entities = [e for e in result.entities if e.category == "COUNSEL_COMMUNICATION"]
        assert len(entities) >= 1
```

Rules:
- One test class per recognizer
- Class name = `Test` + recognizer class name
- Methods grouped: true positives, true negatives, edge cases
- Each test is self-contained (no test ordering dependencies)
- Assert on specific entity category, not just entity count
- Assert confidence ranges, not exact values (recognizer tuning should not break tests)
