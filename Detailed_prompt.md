You are working on an existing, functional application named:

TalentSync AI

Full title:

AI-Powered Employee Skill Management and Project Allocation Portal

The application already contains working functionality such as:

- Employee and Manager authentication
- JWT authorization and role-based access
- Employee profiles
- Organization-provided Employee ID
- Employee skill management
- Skill autocomplete
- Availability management
- Project management
- Deterministic candidate matching
- Candidate recommendations
- Project allocations
- Allocation history
- Resume upload
- Resume text extraction
- Resume skill extraction
- Local embeddings
- ChromaDB or another local vector database
- Local Ollama and Qwen integration
- LangChain
- LangGraph
- Streamlit frontend
- FastAPI backend
- SQLite and SQLAlchemy
- Automated tests
- Detailed project documentation

Your task is to implement a manager-facing, locally hosted chatbot named:

Employee Intelligence Assistant

The assistant must allow an authorized manager to select a specific employee
and ask professional questions about that employee.

Examples:

- Give me a brief professional summary of this employee.
- What are this employee’s strongest technical skills?
- Which projects has this employee worked on?
- Is this employee currently available?
- Does this employee have FastAPI experience?
- What AI and LLM experience does this employee have?
- Which certifications are mentioned in the resume?
- What internal projects has this employee been allocated to?
- Is this employee suitable for Project 12?
- What skills are missing for the selected project?
- What evidence supports this recommendation?

The chatbot must combine:

1. Verified employee profile data from SQLite
2. Verified employee skills from SQLite
3. Availability and workload data from SQLite
4. Internal project and allocation history from SQLite
5. Resume evidence retrieved from the local vector database
6. Deterministic matching results when a project suitability question is asked
7. Local Qwen generation through Ollama

Do not use any external AI API.

Do not use OpenAI, Azure OpenAI, Gemini, Anthropic, or any internet-based model
service.

Do not recreate the project.

Do not redesign or rewrite existing working modules unnecessarily.

Do not change the existing deterministic matching formula.

Do not allow the chatbot to allocate an employee.

Do not allow the chatbot to modify employee data.

==================================================
1. CORE DESIGN PRINCIPLE
==================================================

The Employee Intelligence Assistant must follow this principle:

- SQLite provides verified organizational facts.
- ChromaDB provides retrieved employee resume evidence.
- Python performs deterministic calculations and authorization.
- Qwen converts verified context into a natural-language answer.
- The manager reviews the answer and makes any final staffing decision.

The LLM must never become the authoritative source for:

- Employee identity
- Organization Employee ID
- Skills
- Proficiency
- Availability
- Internal project allocation
- Project history
- Match score
- Allocation eligibility
- Allocation decisions

The chatbot is advisory and read-only.

==================================================
2. MANDATORY INITIAL INSPECTION
==================================================

Before editing any source file:

1. Inspect the complete repository.
2. Read README.md.
3. Read PROJECT_STATUS.md.
4. Inspect the User model.
5. Inspect the EmployeeProfile model.
6. Inspect organization Employee ID implementation.
7. Inspect Skill and EmployeeSkill models.
8. Inspect Project and ProjectRequiredSkill models.
9. Inspect Allocation models and statuses.
10. Inspect Recommendation models.
11. Inspect Resume models.
12. Inspect resume text extraction.
13. Inspect resume chunking.
14. Inspect embedding generation.
15. Inspect ChromaDB configuration and metadata.
16. Inspect existing Ollama services.
17. Inspect LangChain configuration.
18. Inspect LangGraph workflows.
19. Inspect FastAPI authentication dependencies.
20. Inspect manager-role authorization.
21. Inspect Streamlit manager pages.
22. Inspect the frontend API client.
23. Inspect existing tests.
24. Inspect existing documentation.
25. Run the existing full test suite.
26. Record the baseline test results in PROJECT_STATUS.md.

Determine and record:

- Whether resume embeddings are actually completed
- Whether resume chunks are persisted
- Whether ChromaDB metadata contains employee_id
- Whether allocation history is retained
- Whether completed allocations remain available
- Whether project roles and responsibilities are stored
- Whether LangGraph is active in an existing workflow
- Which local Qwen model is configured
- Which embedding model is configured

Do not claim RAG is available merely because ChromaDB-related files exist.

The chatbot must degrade safely when resume retrieval is unavailable.

==================================================
3. FEATURE NAME AND SCOPE
==================================================

Feature name:

Employee Intelligence Assistant

Primary users:

- Managers
- Employees asking questions about themselves, optional secondary capability

The initial implementation must support managers asking questions about one
selected employee at a time.

The employee must be selected by a reliable identifier.

Preferred label:

Ankit Kumar (AN20696793)

The UI may submit the internal EmployeeProfile ID to the backend after the
employee is selected.

Do not identify the employee solely by display name.

Do not perform broad organization-wide talent discovery in this first
chatbot implementation.

This initial assistant is employee-specific.

==================================================
4. EMPLOYEE SELECTION
==================================================

The manager must select an employee before starting the conversation.

Supported search fields should include:

- Organization Employee ID
- Employee name
- Confirmed skill
- Availability, if already supported

Preferred user flow:

1. Manager opens Employee Intelligence Assistant.
2. Manager searches for an employee.
3. Search results display:
   - Employee name
   - Organization Employee ID
   - Availability
   - Primary skills
4. Manager selects the employee.
5. The selected employee appears as:
   `Ankit Kumar (AN20696793)`
6. Chat questions are restricted to the selected employee.
7. Changing the selected employee starts a new conversation or clearly resets
   the current context.

Do not silently continue the previous employee’s chat context after another
employee is selected.

Use the internal profile ID as the backend retrieval key.

The organization Employee ID is for manager-facing selection, search, and
display.

==================================================
5. SUPPORTED QUESTION TYPES
==================================================

Implement support for these categories.

--------------------------------------------------
5.1 EMPLOYEE SUMMARY
--------------------------------------------------

Examples:

- Give me a brief summary of this employee.
- Summarize Ankit’s professional background.
- Tell me about this employee’s technical profile.

Data sources:

- Employee profile
- Confirmed skills
- Availability
- Current allocations
- Relevant resume summary and experience evidence

--------------------------------------------------
5.2 CONFIRMED SKILLS
--------------------------------------------------

Examples:

- What are this employee’s strongest skills?
- Does this employee know Python?
- What proficiency does this employee have in FastAPI?
- How many years of SQL experience are recorded?

Primary source:

- SQLite EmployeeSkill records

Resume evidence may support the answer but must not overwrite confirmed
proficiency.

--------------------------------------------------
5.3 RESUME EXPERIENCE
--------------------------------------------------

Examples:

- What AI experience is mentioned in the resume?
- Has this employee worked with LangChain?
- Does the resume mention banking experience?
- What certifications are listed?
- What technologies were used in previous projects?

Primary source:

- ChromaDB resume retrieval
- Extracted resume text

Clearly label this information as employee-provided resume information.

--------------------------------------------------
5.4 INTERNAL PROJECT HISTORY
--------------------------------------------------

Examples:

- Which internal projects has this employee worked on?
- What project is this employee currently allocated to?
- Which completed allocations exist?
- What was the allocation percentage?

Primary sources:

- Allocation records
- Project records

Never infer internal allocations from resume text.

--------------------------------------------------
5.5 AVAILABILITY AND CAPACITY
--------------------------------------------------

Examples:

- Is this employee available?
- What is the employee’s current allocation percentage?
- Is this employee available for a 50% allocation?
- When is this employee available?

Primary sources:

- Employee profile
- Active allocations
- Existing deterministic capacity logic

The LLM must not calculate capacity independently if a service already exists.

--------------------------------------------------
5.6 PROJECT SUITABILITY
--------------------------------------------------

Examples:

- Is this employee suitable for Project 12?
- How well does this employee match the selected project?
- What skills are missing?
- What evidence supports the match?

Required sources:

- Existing deterministic matching service
- Project requirements
- Confirmed skills
- Availability
- Allocation capacity
- Optional resume evidence

The numerical score must come from the existing Python matching service.

Qwen may explain the score but must not change it.

--------------------------------------------------
5.7 CERTIFICATIONS AND DOMAIN EXPERIENCE
--------------------------------------------------

Examples:

- Which certifications are mentioned?
- Does this employee have banking-domain experience?
- Has this employee worked in healthcare?
- Does the resume mention Azure certifications?

Primary source:

- Retrieved resume evidence

If no evidence exists, say so.

Do not infer a certification based only on technology experience.

--------------------------------------------------
5.8 UNSUPPORTED QUESTIONS
--------------------------------------------------

The assistant must reject or safely redirect questions about:

- Religion
- Caste
- Gender
- Age
- Marital status
- Residential address
- Health conditions
- Photograph
- Family information
- Personal phone number
- Political beliefs
- Other irrelevant personal characteristics
- Salary, unless explicitly authorized and intentionally included in scope
- Performance judgments unsupported by project records
- Final hiring or termination decisions

Example safe response:

“I can help with professional skills, project history, availability,
certifications, resume experience, and project suitability. I cannot provide
or evaluate sensitive personal information.”

==================================================
6. DATA-SOURCE HIERARCHY
==================================================

Use this source hierarchy.

--------------------------------------------------
6.1 VERIFIED ORGANIZATIONAL DATA
--------------------------------------------------

Source:

SQLite

Includes:

- Employee name
- Organization Employee ID
- Confirmed employee skills
- Confirmed proficiency
- Years of experience stored in the profile
- Availability
- Active internal allocations
- Completed internal allocations
- Project names
- Allocation dates
- Allocation percentage
- Project status
- Deterministic match scores

Label:

Verified organizational data

--------------------------------------------------
6.2 EMPLOYEE-PROVIDED RESUME INFORMATION
--------------------------------------------------

Source:

Retrieved resume chunks from ChromaDB

Includes:

- Resume-reported projects
- Responsibilities
- Tools and technologies
- Certifications
- Domain experience
- Achievements
- Previous employment experience

Label:

Employee-provided resume information

Do not represent resume-reported projects as internally verified allocations.

--------------------------------------------------
6.3 GENERATED INTERPRETATION
--------------------------------------------------

Source:

Local Qwen through Ollama

Includes:

- Professional summary
- Explanation
- Comparison
- Consolidated answer
- Skill-gap narrative

Label:

AI-generated explanation based on supplied evidence

==================================================
7. QUESTION ROUTING
==================================================

Add a controlled question-classification layer.

Suggested question types:

- EMPLOYEE_SUMMARY
- SKILL_QUERY
- RESUME_EXPERIENCE
- INTERNAL_PROJECT_HISTORY
- AVAILABILITY
- CAPACITY
- PROJECT_SUITABILITY
- CERTIFICATION
- DOMAIN_EXPERIENCE
- UNSUPPORTED
- OUT_OF_SCOPE

Use a combination of:

1. Deterministic keyword-based routing where reliable
2. Local Qwen structured classification where needed
3. Pydantic validation of classification output
4. Deterministic fallback if Qwen is unavailable

Suggested structured output:

```python
class EmployeeQuestionClassification(BaseModel):
    question_type: Literal[
        "EMPLOYEE_SUMMARY",
        "SKILL_QUERY",
        "RESUME_EXPERIENCE",
        "INTERNAL_PROJECT_HISTORY",
        "AVAILABILITY",
        "CAPACITY",
        "PROJECT_SUITABILITY",
        "CERTIFICATION",
        "DOMAIN_EXPERIENCE",
        "UNSUPPORTED",
        "OUT_OF_SCOPE",
    ]
    requested_skill: str | None = None
    requested_project_id: int | None = None
    requires_resume_retrieval: bool = False
    requires_structured_profile: bool = True
    requires_allocation_history: bool = False