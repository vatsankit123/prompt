You are working on an existing, functional Python application named:

TalentSync AI

Full title:

AI-Powered Employee Skill Management and Project Allocation Portal

The application already contains working functionality such as:

- Employee and Manager authentication
- JWT-based authorization
- Employee profiles
- Skill management
- Skill autocomplete
- Employee availability
- Project management
- Candidate recommendations
- Deterministic matching
- Allocations
- Resume upload
- Resume text extraction
- Resume-based skill extraction
- Local Ollama and Qwen integration
- LangChain
- LangGraph
- ChromaDB or a local vector-storage workflow
- Streamlit frontend
- FastAPI backend
- SQLite and SQLAlchemy

Your task is to add an organization-provided Employee ID to the existing employee profile workflow.

Do not recreate the application.

Do not redesign the entire repository.

Do not delete the existing database.

Do not automatically generate values such as EMP-00001.

Do not replace working modules unnecessarily.

Inspect the existing implementation first and make the smallest safe changes required to add this functionality.

==================================================
1. BUSINESS REQUIREMENT
==================================================

In the organization, every employee already receives an Employee ID before
using TalentSync AI.

The employee must enter this existing organization-provided Employee ID while
creating or updating their TalentSync AI profile.

Example:

Registered employee name:

Ankit Kumar

Organization-provided Employee ID:

AN20696793

The Employee ID must follow this format:

- First two alphabetic characters of the registered employee name
- Followed by exactly eight numeric digits

Therefore:

Ankit Kumar -> AN########
Vivek Kumar -> VI########
Divya Y -> DI########
Sangeetha A -> SA########
Prashant Pai -> PR########

Valid examples:

AN20696793
VI12345678
DI45892106
SA78451239
PR65432109

The employee enters this ID manually because it has already been issued by
the organization.

TalentSync AI must validate, normalize, store, display, and search this ID.

==================================================
2. CRITICAL DISTINCTION BETWEEN IDENTIFIERS
==================================================

The application must maintain two different concepts:

1. Internal database ID
2. Organization-provided Employee ID

The internal database ID is used by SQLAlchemy relationships and application
internals.

Examples:

User.id
EmployeeProfile.id
Allocation.employee_id

The organization-provided Employee ID is the business-facing identifier shown
to employees and managers.

Suggested field name:

employee_code

Do not replace the existing internal database IDs.

Do not rename existing employee_id foreign-key columns unless absolutely
necessary.

Do not use the Employee ID as a database primary key.

The relationship should remain conceptually:

EmployeeProfile.id
    -> Internal database primary key

EmployeeProfile.employee_code
    -> Organization-issued Employee ID such as AN20696793

==================================================
3. MANDATORY INITIAL INSPECTION
==================================================

Before editing any source file:

1. Inspect the complete repository structure.
2. Read README.md.
3. Read PROJECT_STATUS.md, if present.
4. Inspect the User SQLAlchemy model.
5. Inspect the EmployeeProfile SQLAlchemy model.
6. Inspect all employee-related Pydantic schemas.
7. Inspect employee profile routers.
8. Inspect employee services and repositories.
9. Inspect the registration and login workflow.
10. Inspect `/api/auth/me`.
11. Inspect `/api/employees/me`.
12. Inspect the employee profile update endpoint.
13. Inspect manager employee-search functionality.
14. Inspect candidate recommendation responses.
15. Inspect allocation requests and responses.
16. Inspect resume records and vector metadata.
17. Inspect Streamlit employee profile and skills pages.
18. Inspect manager employee-list and search pages.
19. Inspect the seed script.
20. Inspect test fixtures.
21. Inspect database migration support.
22. Run the existing automated test suite.
23. Record the initial test result in PROJECT_STATUS.md.

Determine whether an equivalent field already exists, such as:

- employee_code
- employee_number
- organization_employee_id
- staff_id
- corporate_id

If a suitable field already exists, reuse it rather than creating a duplicate.

Do not change existing behavior until the current implementation is understood.

==================================================
4. EMPLOYEE ID FORMAT
==================================================

The Employee ID must contain exactly:

- Two uppercase alphabetic characters
- Followed by exactly eight numeric digits

Total length:

10 characters

Basic format:

LL########

Where:

L = uppercase letter
# = digit

Basic regular expression:

^[A-Z]{2}[0-9]{8}$

However, regex validation alone is insufficient.

The first two letters must match the first two alphabetic characters of the
employee’s registered name.

Example:

Registered name:

Ankit Kumar

Expected prefix:

AN

Valid ID:

AN20696793

Invalid ID:

VI20696793

The second ID has the correct structural format but an incorrect employee-name
prefix.

==================================================
5. NAME PREFIX CALCULATION
==================================================

Calculate the required prefix from the employee’s authoritative registered
name.

Use the name stored in the authenticated User record unless the application
has another clearly authoritative profile-name field.

Do not trust a separate name submitted solely for Employee ID validation when
a verified or authenticated name already exists.

Calculate the prefix using the first two alphabetic characters after ignoring:

- Spaces
- Hyphens
- Periods
- Apostrophes
- Numbers
- Other non-alphabetic characters

Conceptual algorithm:

1. Retrieve the registered employee name.
2. Keep alphabetic characters only.
3. Convert them to uppercase.
4. Take the first two characters.

Examples:

Ankit Kumar -> AN
Vivek Kumar -> VI
Divya Y -> DI
A. Kumar -> AK
M K Singh -> MK
Jean-Paul -> JE
O'Neil -> ON

Use Unicode-aware alphabetic checks if supported by the current validation
stack.

If the registered name contains fewer than two alphabetic characters, reject
the Employee ID submission with this type of message:

"Your registered name must contain at least two alphabetic characters before
an Employee ID can be added."

Do not invent or automatically change the registered name.

==================================================
6. NORMALIZATION
==================================================

Normalize the submitted Employee ID before validation and storage.

Normalization rules:

1. Remove leading whitespace.
2. Remove trailing whitespace.
3. Convert the alphabetic prefix to uppercase.
4. Do not remove or alter valid digits.
5. Do not allow spaces inside the Employee ID.
6. Do not allow special characters.

Examples:

" an20696793 " -> "AN20696793"
"vi12345678" -> "VI12345678"
" AN20696793" -> "AN20696793"

The following must be rejected:

"AN 20696793"
"AN-20696793"
"AN_20696793"
"AN20A96793"
"AN2069 6793"
"AN@20696793"
"<script>"
"AN2069679"
"AN206967930"

Store only the normalized uppercase Employee ID.

==================================================
7. DATA MODEL CHANGES
==================================================

Inspect the existing EmployeeProfile model.

If no equivalent organization Employee ID field exists, add:

employee_code

Required properties:

- String
- Maximum length 10
- Unique
- Indexed
- Nullable initially for existing employee profiles
- Stored in uppercase
- Used as a business-facing identifier
- Included in employee response schemas
- Supported by created_at and updated_at behavior
- Separate from all existing internal IDs and foreign keys

Conceptual SQLAlchemy definition:

```python
employee_code = Column(
    String(10),
    unique=True,
    nullable=True,
    index=True,
)