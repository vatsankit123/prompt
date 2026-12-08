You are a senior Python full-stack engineer and AI application architect.

Build a complete, runnable hackathon project inside the currently opened folder.

PROJECT NAME
TalentSync AI

PROJECT TITLE
AI-Powered Employee Skill Management and Project Allocation Portal

IMPORTANT WORKING INSTRUCTIONS

1. Work autonomously inside the current folder.
2. First inspect the folder and preserve any existing files.
3. Do not delete or overwrite working files without a clear reason.
4. Do not stop after creating only a plan, specification, README, skeleton, or placeholder files.
5. Implement the actual working application.
6. Complete one phase at a time and test it before moving to the next phase.
7. Fix errors found during testing before proceeding.
8. Do not repeatedly ask me for confirmation for normal implementation decisions.
9. Use sensible defaults when a minor detail is unspecified.
10. Do not use any paid or external AI API.
11. Do not use OpenAI, Azure OpenAI, Gemini, Anthropic, or any internet-based model API.
12. The AI integration must work locally using Ollama.
13. Do not hardcode machine-specific Windows paths.
14. Put machine-specific configuration in environment variables.
15. Do not commit secrets, databases, uploaded resumes, vector-store data, virtual environments, or Ollama model files.
16. Use synthetic demo data only.
17. Maintain a progress file named PROJECT_STATUS.md.
18. Update PROJECT_STATUS.md after each completed phase with:
    - completed work
    - files created or changed
    - tests executed
    - test results
    - remaining work
    - known issues
19. Keep the application runnable even when Ollama is unavailable.
20. The deterministic business workflow must not depend entirely on the LLM.

==================================================
1. BUSINESS PROBLEM
==================================================

Organizations often store employee skills, availability, project requirements, and allocations in spreadsheets or separate systems.

Managers face difficulty identifying:

- Employees possessing required skills
- Employees meeting the necessary proficiency level
- Employees currently available for allocation
- Employees already committed to other projects
- Skill gaps between a project and a candidate
- Evidence supporting a particular recommendation

TalentSync AI must provide a centralized portal where:

EMPLOYEES can:

- Register and log in
- Manage their profile
- Add, update, and remove skills
- Specify proficiency for each skill
- Specify years of experience
- Set availability
- View their project allocations
- Optionally upload a resume when the resume module is implemented

MANAGERS can:

- Log in
- View employees
- Search employees by skill, proficiency, experience, and availability
- Create and manage projects
- Specify required project skills
- Enter project requirements in natural language
- Generate ranked employee recommendations
- View match scores and skill gaps
- View locally generated AI explanations
- Allocate employees to projects
- View and manage existing allocations

The final allocation must always be made by a manager.

The AI must never silently allocate an employee.

==================================================
2. FINAL TECHNOLOGY STACK
==================================================

Use the following stack:

Backend:
- Python
- FastAPI
- SQLAlchemy
- Pydantic
- SQLite
- JWT authentication
- Passlib or another maintained secure password-hashing implementation
- Uvicorn

Frontend:
- Streamlit
- Requests or HTTPX for communication with FastAPI

AI:
- Ollama running locally
- A locally installed Qwen model
- LangChain for local LLM integration
- LangGraph for the conditional talent-recommendation workflow

Testing:
- pytest
- FastAPI TestClient or HTTPX test client

Optional resume RAG module:
- PDF and DOCX resume upload
- PyMuPDF for PDF extraction
- python-docx for DOCX extraction
- Local embedding model through Ollama
- ChromaDB as the local persistent vector database
- LangChain retriever integration

Do not use Docker unless the base application is completed and Docker support can be added without destabilizing it.

Do not use microservices. Use a clean modular monolith.

==================================================
3. REQUIRED ARCHITECTURE
==================================================

Use the following logical architecture:

Streamlit frontend
        |
        | HTTP/REST
        v
FastAPI backend
        |
        +-- Authentication and RBAC
        +-- Employee profile service
        +-- Skill management service
        +-- Project management service
        +-- Deterministic matching service
        +-- Allocation service
        +-- Local AI service
        +-- Optional resume RAG service
        |
        +-- SQLite through SQLAlchemy
        +-- Ollama through LangChain
        +-- LangGraph recommendation workflow
        +-- Optional ChromaDB resume index

Use layered separation:

routers
    -> services
        -> repositories
            -> database

Keep AI orchestration separate from normal business logic.

Suggested structure:

talentsync-ai/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── employee.py
│   │   ├── skill.py
│   │   ├── project.py
│   │   ├── allocation.py
│   │   ├── recommendation.py
│   │   └── resume.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── user.py
│   │   ├── employee.py
│   │   ├── skill.py
│   │   ├── project.py
│   │   ├── allocation.py
│   │   ├── recommendation.py
│   │   └── resume.py
│   │
│   ├── repositories/
│   │   ├── __init__.py
│   │   ├── user_repository.py
│   │   ├── employee_repository.py
│   │   ├── project_repository.py
│   │   └── allocation_repository.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── auth_service.py
│   │   ├── employee_service.py
│   │   ├── project_service.py
│   │   ├── matching_service.py
│   │   ├── allocation_service.py
│   │   ├── llm_service.py
│   │   └── resume_rag_service.py
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── employees.py
│   │   ├── skills.py
│   │   ├── projects.py
│   │   ├── recommendations.py
│   │   ├── allocations.py
│   │   └── resumes.py
│   │
│   ├── ai/
│   │   ├── __init__.py
│   │   ├── prompts.py
│   │   ├── state.py
│   │   ├── nodes.py
│   │   ├── graph.py
│   │   └── output_models.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── security.py
│   │   ├── dependencies.py
│   │   ├── exceptions.py
│   │   └── logging_config.py
│   │
│   ├── scripts/
│   │   ├── __init__.py
│   │   ├── init_db.py
│   │   └── seed.py
│   │
│   └── uploads/
│       └── .gitkeep
│
├── frontend/
│   ├── streamlit_app.py
│   ├── api_client.py
│   ├── auth_state.py
│   └── pages/
│       ├── employee_dashboard.py
│       ├── manager_dashboard.py
│       ├── employee_profile.py
│       ├── projects.py
│       ├── recommendations.py
│       └── allocations.py
│
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_employees.py
│   ├── test_skills.py
│   ├── test_projects.py
│   ├── test_matching.py
│   ├── test_allocations.py
│   ├── test_ai_fallback.py
│   └── test_resumes.py
│
├── data/
│   └── .gitkeep
│
├── chroma_db/
│   └── .gitkeep
│
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
├── PROJECT_STATUS.md
└── run instructions or scripts where useful

You may adjust this structure when necessary, but retain clean separation of concerns.

==================================================
4. DATABASE DESIGN
==================================================

Implement SQLAlchemy models for the following entities.

USER

Fields:
- id
- name
- email
- password_hash
- role
- is_active
- created_at
- updated_at

Allowed roles:
- EMPLOYEE
- MANAGER

EMPLOYEE PROFILE

Fields:
- id
- user_id
- availability_status
- available_from
- allocation_percentage
- profile_summary
- created_at
- updated_at

Availability values:
- AVAILABLE
- PARTIALLY_AVAILABLE
- NOT_AVAILABLE

SKILL

Fields:
- id
- name
- normalized_name
- description
- created_at

EMPLOYEE SKILL

Fields:
- id
- employee_id
- skill_id
- proficiency
- years_of_experience
- last_used_date
- created_at
- updated_at

Proficiency values:
- BEGINNER
- INTERMEDIATE
- EXPERT

Prevent duplicate employee-skill combinations.

PROJECT

Fields:
- id
- name
- description
- start_date
- end_date
- required_headcount
- status
- created_by
- created_at
- updated_at

Project statuses:
- DRAFT
- OPEN
- STAFFED
- IN_PROGRESS
- COMPLETED
- CANCELLED

PROJECT REQUIRED SKILL

Fields:
- id
- project_id
- skill_id
- minimum_proficiency
- mandatory
- weight

ALLOCATION

Fields:
- id
- project_id
- employee_id
- allocation_percentage
- start_date
- end_date
- status
- allocated_by
- created_at
- updated_at

RECOMMENDATION

Fields:
- id
- project_id
- employee_id
- match_score
- structured_score_details
- matched_skills
- missing_skills
- explanation
- model_name
- ai_available
- created_at

RESUME

This table may be added during the optional RAG phase.

Fields:
- id
- employee_id
- original_file_name
- stored_file_path
- file_type
- file_hash
- upload_status
- embedding_status
- is_active
- uploaded_at
- updated_at

Create relationships, indexes, uniqueness constraints, enums, and cascading behavior carefully.

==================================================
5. AUTHENTICATION AND AUTHORIZATION
==================================================

Implement:

- Employee registration
- Manager registration for demo purposes
- Login
- JWT token generation
- Password hashing
- Current-user endpoint
- Role-based endpoint protection

Required behavior:

- Employees may update only their own profile and skills.
- Employees may view only their own allocations.
- Managers may create and manage projects.
- Managers may view and search employees.
- Managers may generate recommendations.
- Managers may allocate employees.
- Unauthorized users must receive 401.
- Users with the wrong role must receive 403.
- Passwords must never be returned through the API.
- Do not store plain-text passwords.

==================================================
6. REQUIRED API ENDPOINTS
==================================================

Implement at least the following endpoints.

AUTHENTICATION

POST /api/auth/register
POST /api/auth/login
GET  /api/auth/me

EMPLOYEES

GET   /api/employees/me
PUT   /api/employees/me
PATCH /api/employees/me/availability
GET   /api/employees
GET   /api/employees/{employee_id}
GET   /api/employees/search

SKILLS

GET    /api/skills
POST   /api/employees/me/skills
GET    /api/employees/me/skills
PUT    /api/employees/me/skills/{employee_skill_id}
DELETE /api/employees/me/skills/{employee_skill_id}

PROJECTS

POST /api/projects
GET  /api/projects
GET  /api/projects/{project_id}
PUT  /api/projects/{project_id}
DELETE or status-change endpoint for projects where appropriate

AI REQUIREMENT EXTRACTION

POST /api/ai/extract-requirements

RECOMMENDATIONS

POST /api/projects/{project_id}/recommendations
GET  /api/projects/{project_id}/recommendations
POST /api/projects/{project_id}/recommendations/revise

ALLOCATIONS

POST   /api/projects/{project_id}/allocations
GET    /api/projects/{project_id}/allocations
GET    /api/employees/me/allocations
GET    /api/employees/{employee_id}/allocations
DELETE or deactivate /api/allocations/{allocation_id}

OPTIONAL RESUME ENDPOINTS

POST   /api/employees/me/resume
GET    /api/employees/me/resume
DELETE /api/employees/me/resume
POST   /api/employees/me/resume/reindex

Use appropriate HTTP status codes and consistent error responses.

==================================================
7. DETERMINISTIC MATCHING ENGINE
==================================================

The authoritative candidate score must be calculated by Python.

Do not ask the LLM to invent or decide the numerical score.

Use the initial scoring formula:

- Skill coverage: 45%
- Proficiency alignment: 25%
- Availability: 20%
- Current workload/capacity: 10%

Total: 100%

Proficiency mapping:

- BEGINNER = 1
- INTERMEDIATE = 2
- EXPERT = 3

Rules:

1. Compare skill names using normalized values.
2. Clearly distinguish mandatory and optional skills.
3. Identify matched skills.
4. Identify missing mandatory skills.
5. Identify missing optional skills.
6. Score proficiency against the minimum required proficiency.
7. Give full availability score only to eligible employees.
8. Reduce the capacity score according to existing allocations.
9. Do not recommend employees whose overlapping allocation exceeds 100%.
10. Keep score details explainable.
11. Return the complete score breakdown.
12. Sort candidates by score descending.
13. Use deterministic tie-breaking, such as employee ID or name.
14. The manager must still approve the final allocation.

The service should work without Ollama.

Example output:

{
  "employee_id": 12,
  "employee_name": "Demo Employee",
  "match_score": 84.0,
  "score_breakdown": {
    "skill_coverage": 36.0,
    "proficiency_alignment": 20.0,
    "availability": 20.0,
    "capacity": 8.0
  },
  "matched_skills": ["Python", "FastAPI", "PostgreSQL", "Azure"],
  "missing_mandatory_skills": ["Docker"],
  "missing_optional_skills": [],
  "eligible_for_allocation": true
}

==================================================
8. LOCAL OLLAMA AND QWEN INTEGRATION
==================================================

Use Ollama only.

Configuration must come from environment variables:

OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=<locally-installed-qwen-model>
OLLAMA_EMBEDDING_MODEL=<local-embedding-model>
OLLAMA_REQUEST_TIMEOUT=120

Do not assume the exact Qwen tag in source code.

Read the model name from OLLAMA_MODEL.

If practical, detect available models through the local Ollama endpoint, but do not automatically download large models without permission.

Use LangChain for:

- Connecting to Ollama
- Prompt templates
- Structured output
- Requirement extraction
- Candidate explanations
- Skill-gap recommendations

Use temperature 0 or the nearest deterministic setting supported by the selected model.

REQUIREMENT EXTRACTION

Given a natural-language project description, return validated structured data:

- required skills
- minimum proficiency
- mandatory or optional status
- required headcount
- preferred domain, if explicitly stated
- availability requirement
- clarification questions if required information is missing

Use a Pydantic model for validation.

Do not save extracted requirements directly without allowing manager review.

CANDIDATE EXPLANATION

The model must receive only:

- Verified project information
- Verified employee information retrieved from the database
- Python-calculated score
- Python-calculated skill gaps
- Optional retrieved resume evidence

The prompt must instruct the model:

- Use only supplied information.
- Do not invent employees.
- Do not invent skills.
- Do not invent proficiency.
- Do not invent experience.
- Do not change the Python-calculated score.
- Do not allocate an employee.
- Explicitly state when information is insufficient.
- Produce a concise, professional explanation.

OLLAMA FALLBACK

If Ollama is not installed, not running, the model is missing, or a request times out:

- Do not crash the API.
- Continue using deterministic candidate ranking.
- Set ai_available to false.
- Return a rule-based explanation.
- Display a clear non-blocking message.
- Log the error without exposing secrets.

Example fallback message:

"Candidate ranking was generated using the deterministic matching engine. The local AI explanation service is unavailable."

==================================================
9. LANGGRAPH WORKFLOW
==================================================

Use LangGraph only where conditional workflow and state management add value.

Implement a practical graph with the following state:

- project_id
- project_description
- extracted_requirements
- clarification_required
- clarification_questions
- eligible_employees
- ranked_candidates
- explanations
- selected_employee_id
- manager_approved
- errors

Suggested nodes:

1. extract_requirements
2. validate_requirements
3. retrieve_eligible_employees
4. calculate_deterministic_scores
5. retrieve_resume_evidence, only when RAG is available
6. generate_explanations
7. prepare_manager_review
8. validate_allocation
9. create_allocation

Suggested conditional routes:

- Incomplete requirements -> return clarification questions
- No eligible employee -> return near matches and skill gaps
- Ollama unavailable -> use deterministic fallback
- Resume unavailable -> continue without resume evidence
- Manager has not approved -> do not allocate
- Allocation validation fails -> return validation error
- Manager approves and validation passes -> create allocation

Do not create unnecessary multiple agents.

Do not let LangGraph bypass service-layer validation.

The allocation endpoint must require an explicit manager action rather than automatically allocating during recommendation generation.

==================================================
10. STREAMLIT FRONTEND
==================================================

Build a clean and usable Streamlit interface.

Required screens:

LOGIN AND REGISTRATION

- Name
- Email
- Password
- Role
- Register
- Login
- Clear validation messages

EMPLOYEE DASHBOARD

- Profile summary
- Current availability
- Skills and proficiency
- Add skill
- Edit skill
- Remove skill
- Years of experience
- Current allocations
- Resume upload section only when the resume phase is implemented

MANAGER DASHBOARD

Display useful summary cards:

- Total employees
- Available employees
- Open projects
- Active allocations

PROJECT MANAGEMENT

- Create project
- Edit project
- List projects
- Enter project description
- Extract requirements using local AI
- Review and edit extracted requirements
- Save approved project requirements

EMPLOYEE SEARCH

Filters:

- Skill
- Multiple skills
- Proficiency
- Availability
- Minimum years of experience

RECOMMENDATIONS

Display:

- Candidate name
- Match score
- Score breakdown
- Matched skills
- Missing mandatory skills
- Missing optional skills
- Availability
- Current workload
- AI explanation or fallback explanation
- Allocate button

ALLOCATION

- Selected employee
- Selected project
- Allocation percentage
- Start date
- End date
- Validation summary
- Explicit confirmation button

The frontend must use the FastAPI endpoints. Do not directly manipulate SQLite from Streamlit.

Store the token safely in Streamlit session state for the demo.

Show user-friendly errors when FastAPI or Ollama is unavailable.

==================================================
11. OPTIONAL RESUME RAG PHASE
==================================================

Do not begin this phase until:

- Authentication works
- Employee profile works
- Skill CRUD works
- Availability works
- Project management works
- Deterministic matching works
- Allocation works
- Core tests pass
- Local LLM integration or its fallback works

Once those conditions are met, implement resume upload and local RAG if time and environment permit.

RESUME RULES

- Support PDF and DOCX.
- Maximum file size: 5 MB.
- Use safe generated storage names.
- Do not trust the original filename as a disk path.
- Permit only one active resume per employee.
- Validate extension and content type.
- Reject empty or unreadable files.
- Keep uploaded resumes out of Git.
- Store only local files.
- Do not use external parsing APIs.

INGESTION PIPELINE

Employee uploads resume
    -> Validate file
    -> Store locally
    -> Extract text
    -> Divide text into logical sections or chunks
    -> Generate local embeddings
    -> Store embeddings and metadata in ChromaDB
    -> Mark indexing successful

Prefer section-aware chunking:

- Professional Summary
- Technical Skills
- Work Experience
- Projects
- Certifications
- Education

If section-aware chunking is not reliable, use approximately:

- 600 to 800 tokens per chunk
- 80 to 120 tokens overlap

Metadata must include:

- employee_id
- resume_id
- original_file_name
- section_name
- chunk_index

When a resume is replaced:

- Mark the old resume inactive.
- Delete old ChromaDB documents.
- Store and index the new resume.
- Prevent stale chunks from being retrieved.

HYBRID RETRIEVAL

Do not use vector search as the first filter.

Correct sequence:

1. Use SQLite to identify eligible employees.
2. Calculate deterministic structured scores.
3. Shortlist candidates.
4. Retrieve relevant resume evidence only for shortlisted candidates.
5. Use Qwen to explain the structured match and retrieved evidence.

An employee without a resume must remain eligible based on structured profile data.

Do not allow resume RAG to override verified structured data.

If the profile says Beginner but the resume mentions the skill, show both facts rather than silently changing the proficiency.

Do not rank candidates using irrelevant personal attributes contained in resumes.

Ignore and do not use:

- Age
- Gender
- Photograph
- Religion
- Marital status
- Address
- Other personal characteristics unrelated to project suitability

RAG must be an enhancement, not a dependency for core matching.

==================================================
12. SECURITY AND VALIDATION
==================================================

Implement:

- Secure password hashing
- JWT expiration
- Role validation
- Input validation
- Unique email validation
- Duplicate skill prevention
- Safe error handling
- CORS limited to required local development origins
- Secure file handling
- No secrets in code
- No stack traces returned to frontend users
- Authorization checks at backend level

Project validation:

- End date must be after start date.
- Required headcount must be greater than zero.
- At least one required skill must exist before recommendation generation.
- Only a manager can create or modify a project.

Allocation validation:

- Employee exists.
- Project exists.
- Project status allows allocation.
- Employee is sufficiently available.
- Dates do not conflict.
- Total concurrent allocation does not exceed 100%.
- Employee is not already allocated to the same project.
- Allocation percentage is between 1 and 100.
- Final allocation requires manager approval.

==================================================
13. CONFIGURATION AND PORTABILITY
==================================================

Use pydantic-settings or an equivalent maintained configuration approach.

Create .env.example containing at least:

APP_NAME=TalentSync AI
ENVIRONMENT=development

DATABASE_URL=sqlite:///./talentsync.db

SECRET_KEY=replace_with_a_secure_local_value
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=replace_with_installed_qwen_tag
OLLAMA_EMBEDDING_MODEL=replace_with_installed_embedding_model
OLLAMA_REQUEST_TIMEOUT=120

BACKEND_URL=http://127.0.0.1:8000
FRONTEND_URL=http://localhost:8501

UPLOAD_DIR=./app/uploads
CHROMA_PERSIST_DIR=./chroma_db
MAX_RESUME_SIZE_MB=5

The same source code must work on a personal laptop and an office laptop by changing only .env values.

Do not hardcode:

- User directories
- Desktop paths
- Drive letters
- Laptop-specific IP addresses
- Ollama model tags
- Secrets

==================================================
14. GITIGNORE
==================================================

Create a complete .gitignore.

It must exclude at least:

.env
.env.*
!.env.example

.venv/
venv/
env/

__pycache__/
*.py[cod]
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/

*.db
*.db-journal
*.sqlite
*.sqlite3

app/uploads/*
!app/uploads/.gitkeep

data/*
!data/.gitkeep

chroma_db/*
!chroma_db/.gitkeep

logs/
*.log

.vscode/
.idea/
.DS_Store
Thumbs.db

Do not ignore source code, migrations, tests, README, or .env.example.

==================================================
15. SYNTHETIC SEED DATA
==================================================

Create a repeatable and idempotent seed script.

The script should create synthetic demo accounts and data.

Example users:

Manager:
- manager@talentsync.local
- Role: MANAGER

Employees:
- employee1@talentsync.local
- employee2@talentsync.local
- employee3@talentsync.local
- employee4@talentsync.local

Use a clearly documented demo password.

Create varied employee profiles:

Employee 1:
- Python Expert
- FastAPI Intermediate
- PostgreSQL Intermediate
- Azure Beginner
- Available

Employee 2:
- Java Expert
- Spring Boot Expert
- React Intermediate
- SQL Expert
- Available

Employee 3:
- Python Intermediate
- Django Expert
- Docker Intermediate
- AWS Intermediate
- Not available

Employee 4:
- Python Expert
- FastAPI Expert
- Docker Intermediate
- Azure Intermediate
- Available

Create at least one sample project requiring:

- Python
- FastAPI
- PostgreSQL
- Docker
- Azure

Seed data must not duplicate records when run more than once.

==================================================
16. TESTING REQUIREMENTS
==================================================

Write meaningful tests.

Required test areas:

AUTHENTICATION

- Register employee
- Register manager
- Login success
- Invalid login
- Protected endpoint without token
- Employee denied manager endpoint
- Manager allowed manager endpoint

SKILLS

- Add skill
- Update skill
- Delete skill
- Prevent duplicate employee skill
- Reject invalid proficiency

PROJECTS

- Manager creates project
- Employee cannot create project
- Reject invalid dates
- Reject invalid headcount

MATCHING

- Correct skill coverage
- Correct proficiency score
- Correct availability score
- Correct workload score
- Missing mandatory skill reported
- Candidates sorted consistently
- Same inputs produce same score

ALLOCATIONS

- Successful allocation
- Reject unavailable employee
- Reject duplicate allocation
- Reject allocation over 100%
- Reject conflicting dates
- Employee can view own allocation

AI FALLBACK

- Recommendation works when Ollama is unavailable
- Deterministic score is unchanged by LLM output
- Invalid structured model output is handled safely

OPTIONAL RAG

- Reject invalid resume format
- Extract resume text
- Replace existing resume
- Delete stale vector documents
- Continue recommendation when resume is missing

Use an isolated test database.

Run the complete test suite before declaring the project complete.

==================================================
17. DOCUMENTATION
==================================================

Create a detailed README.md containing:

1. Project overview
2. Business problem
3. Main features
4. Architecture
5. Technology stack
6. Folder structure
7. Prerequisites
8. Personal-laptop setup
9. Office-laptop setup after Git pull
10. Virtual-environment commands for Windows PowerShell
11. Dependency installation
12. .env setup
13. Ollama configuration
14. How to view installed Ollama models
15. How to initialize the database
16. How to run the seed script
17. How to run FastAPI
18. How to run Streamlit
19. How to open Swagger
20. Demo credentials
21. How to run tests
22. How AI fallback works
23. RAG status and setup, if implemented
24. Troubleshooting
25. Known limitations
26. Future enhancements

Include exact Windows PowerShell examples such as:

python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python -m app.scripts.init_db
python -m app.scripts.seed
uvicorn app.main:app --reload
streamlit run frontend/streamlit_app.py
pytest

Document that Ollama models are not transferred through Git.

==================================================
18. EXECUTION PHASES
==================================================

Follow this order strictly.

PHASE 0: DISCOVERY

- Inspect the current folder.
- Identify existing files.
- Create PROJECT_STATUS.md.
- Record assumptions.
- Create the base project structure.

PHASE 1: FOUNDATION

- Configuration
- Database connection
- Base models
- Exception handling
- Logging
- FastAPI startup
- Health endpoint
- Initial tests

Acceptance condition:
- FastAPI starts.
- Health endpoint works.
- Tests for foundation pass.

PHASE 2: AUTHENTICATION AND RBAC

- User model
- Registration
- Login
- JWT
- Password hashing
- Role dependencies
- Tests

Acceptance condition:
- Employee and manager can log in.
- Protected endpoints enforce roles.
- Tests pass.

PHASE 3: EMPLOYEE PROFILE AND SKILLS

- Employee profile
- Availability
- Skill catalog
- Employee skill CRUD
- Search
- Tests

Acceptance condition:
- An employee can manage their profile and skills.
- Manager can search employees.
- Tests pass.

PHASE 4: PROJECTS AND ALLOCATION

- Project CRUD
- Required project skills
- Allocation rules
- Allocation endpoints
- Tests

Acceptance condition:
- Manager can create a project and allocate an eligible employee.
- Invalid allocation is rejected.
- Tests pass.

PHASE 5: DETERMINISTIC MATCHING

- Matching formula
- Score breakdown
- Candidate ranking
- Missing skill detection
- Tests

Acceptance condition:
- Ranking works completely without Ollama.
- Scores are deterministic.
- Tests pass.

PHASE 6: LOCAL AI

- Ollama health handling
- Configurable Qwen model
- LangChain integration
- Requirement extraction
- Candidate explanation
- Fallback mode
- Tests

Acceptance condition:
- System works with Ollama.
- System still works without Ollama.
- AI cannot modify deterministic scores.
- Tests pass.

PHASE 7: LANGGRAPH

- State model
- Nodes
- Conditional routing
- No-match path
- Clarification path
- AI fallback path
- Manager-approval state

Acceptance condition:
- Recommendation flow executes correctly.
- No automatic allocation occurs.
- Tests pass.

PHASE 8: STREAMLIT

- Authentication UI
- Employee dashboard
- Manager dashboard
- Project management
- Employee search
- Recommendations
- Allocation

Acceptance condition:
- Core workflows can be completed using the UI.
- UI uses APIs rather than direct database access.

PHASE 9: OPTIONAL RESUME RAG

Begin only after Phases 1 to 8 are stable.

- Resume upload
- Secure storage
- Text extraction
- Local embeddings
- ChromaDB
- Resume replacement
- Hybrid retrieval
- Evidence-backed explanations
- Tests

If this phase cannot be completed reliably, leave it clearly documented as a future enhancement rather than breaking the core application.

PHASE 10: FINAL VERIFICATION

- Run tests
- Run seed script
- Start FastAPI
- Verify Swagger
- Start Streamlit
- Verify employee flow
- Verify manager flow
- Verify deterministic recommendation
- Verify AI fallback
- Verify local AI if Ollama is available
- Verify portability configuration
- Complete README
- Complete PROJECT_STATUS.md

==================================================
19. DEFINITION OF DONE
==================================================

Do not declare the project complete unless:

- The application source code is implemented.
- FastAPI starts successfully.
- Streamlit starts successfully.
- SQLite initialization works.
- Seed data works.
- Authentication works.
- RBAC works.
- Employee skill management works.
- Availability works.
- Project creation works.
- Employee search works.
- Deterministic matching works.
- Allocation validation works.
- Ollama integration has a safe fallback.
- LangGraph does not automatically allocate employees.
- Tests have been executed.
- Test results are recorded.
- README contains exact setup instructions.
- .env.example exists.
- .gitignore protects local and sensitive files.
- PROJECT_STATUS.md accurately records the final state.

RAG is not mandatory for declaring the core application complete.

If resume RAG is not implemented, document it as Phase 2/future work.

==================================================
20. FINAL REPORT
==================================================

At the end, provide a precise report containing:

1. What was implemented
2. What remains optional or incomplete
3. Final folder structure
4. Tests executed
5. Test result summary
6. Exact setup commands
7. Exact run commands
8. Demo credentials
9. Ollama configuration required
10. Whether RAG was implemented
11. Known limitations
12. Recommended next step

Do not claim a feature is complete unless it was implemented and tested.

Start now by inspecting the current folder, creating PROJECT_STATUS.md, and implementing Phase 1.