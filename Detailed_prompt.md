You are working on an existing, functional Python project named TalentSync AI.

The application already contains most of the required functionality and is working correctly. Do not recreate the project, restructure the entire repository, replace working modules, reset the database, or rewrite functioning code unnecessarily.

Your task is to inspect the existing implementation and add the enhancements described below while preserving all current behavior.

==================================================
PRIMARY OBJECTIVE
==================================================

Add the following three enhancements to the existing TalentSync AI project:

1. Skill autocomplete and search suggestions
2. Automatic skill extraction from uploaded resumes
3. Proper local embedding generation and clear resume-processing status

The new functionality must integrate into the existing:

- FastAPI backend
- Streamlit frontend
- SQLite and SQLAlchemy database
- Employee profile workflow
- Resume upload workflow
- Ollama integration
- LangChain integration
- ChromaDB or existing vector-store integration
- Authentication and role-based authorization

Do not use any external AI API.

Use only locally available models through Ollama.

Do not modify the existing working workflow except where required to add these enhancements.

==================================================
MANDATORY FIRST STEP: INSPECT THE EXISTING PROJECT
==================================================

Before editing any file:

1. Inspect the complete repository structure.
2. Read PROJECT_STATUS.md, if present.
3. Read README.md.
4. Inspect the existing database models.
5. Inspect the employee and skill routers.
6. Inspect the employee and skill services.
7. Inspect the resume router and resume service.
8. Inspect the Streamlit employee profile page.
9. Inspect existing Ollama and LangChain configuration.
10. Inspect existing vector-store or ChromaDB integration.
11. Inspect existing tests.
12. Determine why the current UI displays:

   Active resume: Ankit_Resume.pdf
   Uploaded: TEXT_EXTRACTED
   Embeddings: SKIPPED

Do not assume the reason for `SKIPPED`.

Find the actual logic that assigns that status.

Possible causes may include:

- Embedding model is not configured.
- The configured embedding model is unavailable in Ollama.
- ChromaDB is disabled.
- Vector-store initialization failed.
- Resume indexing is treated as an optional feature.
- Text extraction completed, but indexing was never invoked.
- An exception was caught and incorrectly converted to `SKIPPED`.
- The environment variable for the embedding model is missing.
- The resume contains no indexable text.
- The existing workflow intentionally skips embeddings.

Report the actual cause in PROJECT_STATUS.md before changing the behavior.

Preserve all existing endpoints and working features.

==================================================
ENHANCEMENT 1: SKILL AUTOCOMPLETE
==================================================

Add an autocomplete or searchable suggestion feature wherever an employee or manager selects or enters a skill.

Example expected behavior:

- User enters `P`
- Suggestions appear:
  - Python
  - PostgreSQL
  - PyTorch
  - Pandas
  - Power BI
  - PHP

If the user enters `Py`, suggestions narrow to:

- Python
- PyTorch
- PySpark
- Pytest

If the user enters `Fast`, suggestions may show:

- FastAPI

This feature should be available in at least:

1. Employee profile skill management
2. Project required-skill selection
3. Manager employee-search filters
4. Extracted-skill review screen, if applicable

--------------------------------------------------
1.1 DATABASE-BACKED SKILL CATALOG
--------------------------------------------------

Use the existing Skill table as the primary source of truth.

If the Skill model has fields similar to:

- id
- name
- normalized_name
- description

reuse them.

Do not create a duplicate skill table.

Ensure that:

- Skill names are searchable case-insensitively.
- Whitespace is trimmed.
- Duplicate skills are prevented using normalized names.
- `Python`, `python`, and ` PYTHON ` are treated as the same skill.
- Results are sorted in a predictable order.
- Suggestions are limited to a reasonable size, such as 10 or 20 results.
- Empty queries do not return an unnecessarily large catalog.
- Very short queries are handled safely.

Use a normalization function similar in purpose to:

```python
def normalize_skill_name(value: str) -> str:
    return " ".join(value.strip().lower().split())