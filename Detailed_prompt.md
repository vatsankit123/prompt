You are a senior technical writer, business analyst, solution architect, Python engineer, and AI application documentation specialist.

You are working inside an existing, functional hackathon project named:

TalentSync AI

Full title:

AI-Powered Employee Skill Management and Project Allocation Portal

Your task is to inspect the complete existing repository and generate professional, detailed, accurate project documentation based on what has actually been implemented.

This documentation should be suitable for:

- Hackathon submission
- Technical evaluation
- Project presentation
- Architecture review
- Demonstration preparation
- Future developer onboarding
- Viva or project explanation
- Portfolio reference

IMPORTANT:

Do not recreate the application.

Do not modify working application functionality unless a very small documentation-related correction is necessary.

Do not generate documentation only from assumptions or the original prompt.

The actual source code, database models, APIs, frontend pages, tests, configuration, and current application behavior are the source of truth.

==================================================
1. MANDATORY FIRST STEP: INSPECT THE PROJECT
==================================================

Before writing any documentation, inspect the complete repository.

Read and inspect:

1. Existing README.md
2. PROJECT_STATUS.md, if present
3. requirements.txt or pyproject.toml
4. .env.example
5. .gitignore
6. FastAPI application entry point
7. Configuration module
8. Database configuration
9. All SQLAlchemy models
10. All Pydantic schemas
11. All API routers
12. All service-layer files
13. All repository-layer files
14. Authentication and authorization implementation
15. Security utilities
16. Deterministic matching implementation
17. Allocation validation
18. Ollama integration
19. LangChain integration
20. LangGraph implementation
21. Resume upload functionality
22. Resume text extraction
23. Resume skill extraction
24. Embedding implementation
25. ChromaDB or any vector database integration
26. Streamlit frontend pages
27. API client implementation
28. All automated tests
29. Seed-data scripts
30. Database initialization or migration scripts
31. Existing architecture or diagram files
32. Existing screenshots, if available
33. Git history or recent diff, if useful
34. Any known limitations recorded in the project

Run safe inspection commands where available.

Also run the existing test suite before documenting the final test status.

Do not report a feature as implemented merely because:

- It appears in the original implementation prompt
- A file with a relevant name exists
- It is mentioned in README.md
- A placeholder function exists
- A test is skipped
- The UI displays an option that is not connected to the backend

Confirm actual implementation through the source code and, where practical, tests.

==================================================
2. DOCUMENTATION ACCURACY RULES
==================================================

Use the following status classification throughout the documentation:

- IMPLEMENTED AND VERIFIED
- IMPLEMENTED BUT NOT FULLY VERIFIED
- PARTIALLY IMPLEMENTED
- CONFIGURATION-DEPENDENT
- PLANNED OR FUTURE ENHANCEMENT
- NOT IMPLEMENTED

Examples:

- If deterministic matching exists and tests pass, mark it as IMPLEMENTED AND VERIFIED.
- If Qwen integration exists but Ollama is unavailable during documentation, mark it as CONFIGURATION-DEPENDENT.
- If resume text extraction works but embeddings are skipped, document the exact status.
- If ChromaDB code exists but persistence is not verified, do not claim that RAG is fully working.
- If LangGraph is imported but no graph is executed in the real workflow, mark it as PARTIALLY IMPLEMENTED.
- If autocomplete exists only on one page, specify exactly where it works.
- If resume skills are extracted but require employee confirmation, document that workflow accurately.
- If there is a fallback when Ollama is unavailable, document both normal and fallback behavior.

Never fabricate:

- Test counts
- API endpoints
- Database fields
- Model names
- Response times
- Screenshots
- User credentials
- Architecture components
- RAG capabilities
- Embedding completion
- LangGraph workflows
- Deployment status
- Security guarantees

If information cannot be verified, write:

“Not verified from the current repository.”

==================================================
3. REQUIRED DOCUMENTATION OUTPUTS
==================================================

Generate the following documentation files inside a new folder:

docs/

Required files:

1. docs/01_Project_Overview.md
2. docs/02_Software_Requirements_Specification.md
3. docs/03_System_Architecture.md
4. docs/04_Database_Design.md
5. docs/05_API_Documentation.md
6. docs/06_AI_LLM_Architecture.md
7. docs/07_Matching_Algorithm.md
8. docs/08_Resume_Processing_and_RAG.md
9. docs/09_Security_and_Authorization.md
10. docs/10_User_Guide.md
11. docs/11_Installation_and_Deployment.md
12. docs/12_Testing_and_Quality_Report.md
13. docs/13_Project_Demo_Guide.md
14. docs/14_Limitations_and_Future_Scope.md
15. docs/15_Traceability_Matrix.md
16. docs/16_Viva_Questions_and_Answers.md
17. docs/17_Project_Report.md
18. docs/18_Hackathon_Submission_Summary.md
19. docs/19_Technology_Decision_Record.md
20. docs/20_Glossary.md

Also update:

- README.md
- PROJECT_STATUS.md

If appropriate tooling is already available in the repository, also generate:

- TalentSync_AI_Project_Documentation.docx
- TalentSync_AI_Project_Documentation.pdf

However:

- Markdown documentation is mandatory.
- DOCX and PDF are optional only if they can be generated reliably.
- Do not install large or risky dependencies solely to create DOCX or PDF.
- Do not claim DOCX or PDF was produced unless the file exists and opens successfully.

==================================================
4. PROJECT OVERVIEW DOCUMENT
==================================================

Create:

docs/01_Project_Overview.md

Include:

1. Project title
2. Project name
3. Executive summary
4. Business problem
5. Proposed solution
6. Target users
7. Employee role
8. Manager role
9. Main business value
10. Primary features
11. AI-powered features
12. Local AI approach
13. Key differentiators
14. Project scope
15. Out-of-scope functionality
16. Current implementation status
17. Final project workflow
18. Important design principle
19. High-level technology stack
20. Key outcomes

Use this core design principle if it accurately matches the code:

“Python calculates the match score, Qwen explains the recommendation, and the manager makes the final allocation decision.”

Clearly explain that the final allocation remains human-controlled.

==================================================
5. SOFTWARE REQUIREMENTS SPECIFICATION
==================================================

Create:

docs/02_Software_Requirements_Specification.md

Use a professional SRS structure.

Include:

1. Introduction
2. Purpose
3. Scope
4. Definitions and abbreviations
5. Product perspective
6. Product functions
7. User classes
8. Operating environment
9. Design constraints
10. Assumptions
11. Dependencies
12. Functional requirements
13. Non-functional requirements
14. Data requirements
15. Security requirements
16. AI requirements
17. Resume-processing requirements
18. Error-handling requirements
19. Audit requirements
20. Acceptance criteria

Assign requirement identifiers.

Example:

FR-AUTH-001: User Registration  
FR-AUTH-002: User Login  
FR-EMP-001: Employee Profile Management  
FR-SKILL-001: Add Employee Skill  
FR-SKILL-002: Skill Autocomplete  
FR-PROJ-001: Create Project  
FR-MATCH-001: Generate Deterministic Match Score  
FR-AI-001: Extract Project Requirements  
FR-AI-002: Explain Candidate Recommendation  
FR-RESUME-001: Upload Resume  
FR-RESUME-002: Extract Resume Text  
FR-RESUME-003: Suggest Skills from Resume  
FR-RAG-001: Generate Resume Embeddings  
FR-ALLOC-001: Allocate Employee  
FR-ALLOC-002: Validate Allocation Capacity

For each requirement include:

- Identifier
- Title
- Description
- Actor
- Preconditions
- Main flow
- Alternative flow
- Validation
- Expected result
- Implementation status

Document only requirements supported by the actual project or clearly mark them as future scope.

==================================================
6. SYSTEM ARCHITECTURE DOCUMENT
==================================================

Create:

docs/03_System_Architecture.md

Include:

1. Architecture overview
2. Architectural style
3. Modular monolith justification
4. Logical architecture
5. Physical architecture
6. Frontend layer
7. API layer
8. Service layer
9. Repository layer
10. Database layer
11. AI integration layer
12. LangGraph orchestration layer
13. Resume-processing layer
14. Vector-storage layer
15. Authentication flow
16. Recommendation flow
17. Allocation flow
18. Error and fallback handling
19. Configuration management
20. Scalability considerations
21. Portability between systems
22. Deployment architecture
23. Architecture trade-offs

Create Mermaid diagrams where accurate.

Required diagrams:

### System context diagram

Show:

- Employee
- Manager
- Streamlit frontend
- FastAPI backend
- SQLite
- Ollama
- Qwen
- ChromaDB, only if actually used

### Component diagram

Show:

- Routers
- Services
- Repositories
- Database models
- AI service
- Matching service
- Resume service
- Streamlit API client

### Authentication sequence diagram

Show:

- Login request
- Credential validation
- JWT creation
- Token storage
- `/api/auth/me`
- Role-based dashboard

### Recommendation sequence diagram

Show:

- Manager project input
- Requirement extraction
- Candidate retrieval
- Deterministic scoring
- Resume evidence retrieval, if available
- AI explanation
- Manager review
- Allocation action

### Resume-processing sequence diagram

Show only implemented stages:

- Upload
- Validation
- Text extraction
- Skill detection
- Employee review
- Profile update
- Embedding
- Vector persistence

If embeddings are not fully implemented, represent the conditional branch accurately.

### LangGraph workflow diagram

Only include nodes and branches actually implemented.

Do not invent graph nodes based only on the original project prompt.

==================================================
7. DATABASE DESIGN DOCUMENT
==================================================

Create:

docs/04_Database_Design.md

Inspect the actual SQLAlchemy models.

Include:

1. Database overview
2. Database technology
3. Entity descriptions
4. Tables and columns
5. Primary keys
6. Foreign keys
7. Relationships
8. Unique constraints
9. Indexes
10. Enum values
11. Cascading behavior
12. Validation rules
13. Audit timestamps
14. Resume metadata
15. Recommendation data
16. Allocation rules
17. Data lifecycle
18. Database limitations
19. Migration strategy
20. Backup and reset considerations

Create an accurate Mermaid ER diagram.

Possible entities may include:

- User
- EmployeeProfile
- Skill
- EmployeeSkill
- Project
- ProjectRequiredSkill
- Allocation
- Recommendation
- Resume

Use only entities that exist in the repository.

For every table, create a data dictionary containing:

| Column | Type | Nullable | Key | Default | Description |

Do not guess column types or constraints.

==================================================
8. API DOCUMENTATION
==================================================

Create:

docs/05_API_Documentation.md

Inspect every FastAPI router.

For each endpoint include:

- HTTP method
- URL
- Purpose
- Required role
- Authentication requirement
- Request body
- Path parameters
- Query parameters
- Response model
- Success status
- Error responses
- Example request
- Example response

Organize endpoints by module:

1. Health
2. Authentication
3. Users
4. Employee profiles
5. Skills
6. Skill autocomplete
7. Projects
8. Recommendations
9. Allocations
10. Resume upload
11. Resume processing
12. Resume skill confirmation
13. Resume status
14. Reprocessing or reindexing

Do not document endpoints that do not exist.

Mention the Swagger URL, usually:

http://127.0.0.1:8000/docs

Only use this URL if it matches the current configuration.

Include authentication examples:

```http
Authorization: Bearer <JWT_TOKEN>