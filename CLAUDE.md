# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Educational repository with Jupyter notebooks on Pydantic (v2). The material is organized as a progressive learning path in numbered chapter directories under `src/`; each chapter builds on the previous ones.

## Environment Setup

This project uses **uv** as the package manager (not pip or conda). Python >= 3.14 (see `.python-version` and `pyproject.toml`). Dependencies: `pydantic>=2.14`, `ipykernel`.

```bash
source .venv/bin/activate   # activate the virtual environment
uv sync                     # install dependencies
jupyter notebook            # run notebooks (alternativ: Kernel in PyCharm/VS Code)
```

## Repository Structure

Chapter directories in `src/` (Namen und Reihenfolge folgen dem Original-Kurs, `fbaptiste/pydantic-essentials` auf GitHub). Notebooks heißen `NN - Titel.ipynb`; die Nummerierung beginnt in jedem Kapitel bei `02`. Lokal vorhanden ist bisher das komplette Kapitel `02 - Basics` (Notebooks 02 bis 12) sowie aus `03 - Model Configuration` das Notebook `02 - Handling Extra Fields`; die übrigen Notebooks sind im Original-Kurs vorgesehen:

| Kapitel | Notebooks (Original-Kurs) |
|---|---|
| `02 - Basics` | 02 Creating a Pydantic Model, 03 Deserialization, 04 Serialization, 05 Type Coercion, 06 Required vs Optional Fields, 07 Nullable Fields, 08 Combining Nullable and Optional, 09 Inspecting Fields, 10 JSON Schema Generation, 11 Project, 12 Project Solution |
| `03 - Model Configuration` | 02 Handling Extra Fields, 03 Strict and Lax Type Coercion, 04 Validating Default Values, 05 Validating Assignments, 06 Mutability, 07 Coercing Numbers to Strings, 08 Standardizing Strings, 09 Handling Python Enums, 10 Project, 11 Project Solution |
| `04 - Field Aliasing, Serialization and Deserialization` | 02 Field Aliases and Default Values, 03 Alias Generator Functions, 04 Deserializing by Field Name or Alias, 05 Serialization Aliases, 06 Validation Aliases, 07 Custom Serializers, 08 Project, 09 Project Solution |
| `05 - Specialized Pydantic Types` | 01 Pydantic Types Documentation Links, 02 PositiveInt, 03 Constrained Lists, 04 UUID, 05 Date Related Types, 06 Network Types, 07 Project, 08 Project Solution |
| `06 - Additional Field Features` | 02 Numerical Constraints, 03 String Constraints, 04 Default Factories, 05 Additional Field Configurations, 06 Project, 07 Project Solution |
| `07 - Annotated Types` | 02 Pydantic and Annotated Types, 03 Annotated Types and Type Variables, 04 String Constraints, 05 Project, 06 Project Solution |
| `08 - Custom Validators` | 02 After Validators, 03 Before Validators, 04 Before and After Validators, 05 Custom Validators using Annotations, 06 Dependent Field Validations, 07 Project, 08 Project Solution |
| `09 - Properties and Computed Fields` | 02 Properties, 03 Computed Fields, 04 Project, 05 Project Solution |
| `10 - Custom Serializers using Annotated Types` | 02 Custom Serializers, 03 Project, 04 Project Solution |
| `11 - Complex Models` | 02 Model Composition, 03 Model Inheritance, 04 Project, 05 Project with Solution, 06 Project Final Solution |
| `12 - Applications` | 02 Consuming a REST API, 03 Ingesting a CSV File, 04 Validating Function Arguments, 05 Model Code Generators |

Verweise auf das nächste Notebook folgen dieser Reihenfolge (z. B. nach `03 - Deserialization` kommt `04 - Serialization`).

## Working with Notebooks

- Each notebook is self-contained and demonstrates concepts through executable examples.
  - Minimal external dependencies (standard library and Pydantic).
  - Examples progress from simple to complex; introspection (`model_fields`, `model_dump()`, `model_json_schema()`, `ValidationError.errors()`) is used to show Pydantic internals instead of just stating them.
  - Include both what works and what fails (`try`/`except ValidationError`).
  - Use the Pydantic v2 API only (`model_dump`, `model_validate`, `field_validator`, `ConfigDict` …), no deprecated v1 names (`.dict()`, `@validator`, `class Config`).
  - Access `model_fields` and `model_computed_fields` on the class, not on an instance (deprecated since Pydantic 2.11, removed in V3).
- Notebooks are committed **without** outputs: `nbstripout` (dev dependency) entfernt sie beim Commit als Git-Filter. Einmalig pro Klon einrichten mit `uv run nbstripout --install`; lokal bleiben die Outputs im Notebook erhalten.

## Styleguide für Lehr-Notebooks und Dokumentation (Deutsch)

Sprache, Ansprache, Erklärstil, Notebook-Aufbau, Code-Erklärungen und technische Regeln stehen in `STYLEGUIDE.md`:

@STYLEGUIDE.md
