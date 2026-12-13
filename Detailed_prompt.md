You are a senior Python AI engineer, RAG specialist, and deployment engineer.

You are working on my existing project:

TalentSync AI
AI-Powered Employee Skill Management and Project Allocation Portal

CURRENT APPLICATION:

Frontend:
Streamlit, deployed on Streamlit Community Cloud

Backend:
Python FastAPI, deployed on Render

Database:
SQLite with SQLAlchemy

Vector Database:
ChromaDB

AI:
Ollama
Qwen
LangChain
LangGraph

Existing features:
- Authentication and RBAC
- Employee profiles
- Organization Employee ID
- Skill management
- Project management
- Employee matching
- Allocation management
- Resume upload
- Resume text extraction
- Resume skill extraction
- Resume embeddings
- Employee Intelligence Assistant
- RAG-based employee questions

The application is already developed.

DO NOT rebuild the project.

DO NOT change existing business logic unnecessarily.

DO NOT modify the deterministic matching formula.

DO NOT delete existing employee data, resumes, projects,
allocations, or recommendations.

==================================================
1. OBJECTIVE
==================================================

Upgrade the AI model configuration to:

ANSWERING MODEL:

qwen3:8b

EMBEDDING MODEL:

qwen3-embedding:4b

Use qwen3-embedding:4b for:

1. Employee resume embeddings
2. Manager question embeddings
3. Semantic resume retrieval
4. Employee Intelligence Assistant retrieval

Use qwen3:8b for:

1. Project requirement extraction
2. Resume skill extraction
3. Employee summaries
4. Candidate explanations
5. Skill-gap analysis
6. Employee Intelligence Assistant responses
7. RAG-grounded answers

Both models must run through Ollama.

Do not use external commercial AI APIs.

==================================================
2. FIRST INSPECT THE EXISTING PROJECT
==================================================

Before making changes:

1. Inspect the complete repository.
2. Read README.md.
3. Read PROJECT_STATUS.md.
4. Inspect .env.example.
5. Inspect configuration files.
6. Inspect Ollama integration.
7. Inspect LangChain services.
8. Inspect LangGraph workflows.
9. Inspect resume embedding services.
10. Inspect ChromaDB configuration.
11. Inspect resume reindexing endpoints.
12. Inspect chatbot retrieval.
13. Inspect the FastAPI deployment configuration.
14. Inspect Render configuration files, if present.
15. Inspect Streamlit backend URL configuration.
16. Inspect the existing test suite.

Determine:

- Current answering model
- Current embedding model
- Current Ollama URL
- Whether Ollama is running locally
- Whether the backend can reach Ollama
- Whether embeddings are currently skipped
- Whether ChromaDB contains existing resume vectors
- Whether vector collections are associated with a model version

Record findings in PROJECT_STATUS.md.

==================================================
3. LOCAL OLLAMA VERIFICATION
==================================================

Check whether Ollama is installed.

Run:

ollama --version

Then:

ollama list

If Ollama is unavailable, report the problem.

Do not silently install system-level software without permission.

If the required models are missing, download them using:

ollama pull qwen3:8b

ollama pull qwen3-embedding:4b

These downloads may be several gigabytes.

Before downloading:

- Check available disk space.
- Check available system memory.
- Check whether the commands can access the Ollama registry.
- Avoid downloading duplicate models.

If downloading is possible, proceed.

If downloading is blocked, report the exact error.

Do not substitute an external AI API.

==================================================
4. TEST ANSWERING MODEL
==================================================

After installation, verify:

ollama run qwen3:8b

Test with:

"Explain how RAG helps managers understand employee
project experience using resume evidence."

Confirm that the model responds successfully.

Also test the model through the existing Python
LangChain integration.

Verify:

- Model invocation
- Timeout handling
- Structured output
- JSON parsing
- Error handling
- Response generation

Do not assume the model works simply because it appears
in ollama list.

==================================================
5. TEST EMBEDDING MODEL
==================================================

Verify that:

qwen3-embedding:4b

is installed and available.

Use the existing Ollama embedding client.

Generate embeddings for a sample text:

"Developed Python FastAPI applications with PostgreSQL
and Docker for enterprise projects."

Verify:

- Embedding request succeeds.
- Returned embedding is non-empty.
- Vector contains valid numeric values.
- Vector dimension is consistent.
- No invalid or missing values are returned.

Do not assume the embedding model works merely because
the model was downloaded.

==================================================
6. CONFIGURATION UPDATE
==================================================

Update the local environment configuration.

Required values:

OLLAMA_BASE_URL=http://localhost:11434

OLLAMA_MODEL=qwen3:8b

OLLAMA_EMBEDDING_MODEL=qwen3-embedding:4b

Preserve all unrelated environment variables.

Update .env.example with the new recommended models.

Do not commit the actual .env file.

Do not hardcode model names inside services.

The model names must come from the existing settings system.

==================================================
7. LANGCHAIN INTEGRATION
==================================================

Inspect existing LangChain code.

Ensure the answering model uses:

qwen3:8b

Ensure the embedding service uses:

qwen3-embedding:4b

Use the existing Ollama integration libraries.

Do not introduce unnecessary new dependencies.

Ensure:

- Prompt templates remain compatible.
- Pydantic structured output works.
- Model timeouts are handled.
- Invalid JSON is handled safely.
- Existing AI fallback behavior remains available.

Do not change the deterministic employee matching algorithm.

==================================================
8. EMBEDDING MODEL CONSISTENCY
==================================================

IMPORTANT:

The same embedding model must be used for:

1. Resume document embeddings
2. Manager question embeddings

Do not use qwen3-embedding:4b for resume chunks
and nomic-embed-text for questions.

This would create incompatible vector representations.

Ensure both document indexing and query retrieval use:

OLLAMA_EMBEDDING_MODEL

==================================================
9. CHROMADB MIGRATION
==================================================

Changing embedding models requires reindexing existing
resume documents.

Do not mix embeddings generated by different models.

Inspect the current ChromaDB collections.

Determine:

- Existing embedding model
- Existing vector dimensions
- Existing collection names
- Existing resume metadata
- Existing employee_id filters
- Existing resume_id filters

Create a safe migration strategy.

Preferred approach:

1. Preserve existing resume records.
2. Preserve existing resume files.
3. Create a new versioned ChromaDB collection.
4. Configure the new collection for qwen3-embedding:4b.
5. Re-extract resume text only if necessary.
6. Recreate chunks using the existing chunking strategy.
7. Generate new embeddings.
8. Store new vectors.
9. Verify successful retrieval.
10. Switch retrieval to the new collection.
11. Retain the old collection until migration is verified.

Do not delete old vector data before successful verification.

If the existing implementation cannot support versioned collections,
implement the smallest safe alternative.

Do not delete the SQLite database.

==================================================
10. RESUME REINDEXING
==================================================

Inspect the existing Re-index Resume functionality.

Ensure it:

1. Identifies the authenticated employee.
2. Finds the active resume.
3. Loads the extracted resume text.
4. Splits text into chunks.
5. Generates embeddings using qwen3-embedding:4b.
6. Stores embeddings in ChromaDB.
7. Uses the internal employee/profile ID in metadata.
8. Uses the active resume ID in metadata.
9. Prevents duplicate vector records.
10. Updates embedding status accurately.

Expected successful status:

Embedding Status: COMPLETED

If the embedding model is unavailable:

Embedding Status: MODEL_UNAVAILABLE

If the vector database fails:

Embedding Status: VECTOR_STORE_UNAVAILABLE

Do not incorrectly mark failed indexing as COMPLETED.

==================================================
11. RAG RETRIEVAL VERIFICATION
==================================================

After reindexing, test retrieval.

Example employee resume content:

"Developed REST APIs using Python and FastAPI.
Worked with PostgreSQL, Docker, and local AI models."

Example question:

"What Python backend experience does this employee have?"

Verify:

- Relevant chunks are retrieved.
- Retrieval uses qwen3-embedding:4b.
- Employee ID filtering works.
- Resume ID filtering works.
- Chunks from other employees are excluded.
- Source metadata is preserved.

Test at least three different queries.

Do not claim RAG works unless actual retrieval succeeds.

==================================================
12. EMPLOYEE INTELLIGENCE ASSISTANT
==================================================

Test the chatbot using the upgraded models.

Example questions:

1. Give me a professional summary of this employee.
2. What projects has this employee worked on?
3. Does this employee have FastAPI experience?
4. What certifications are mentioned?
5. Is this employee suitable for the selected project?

Verify:

- SQLite provides verified profile information.
- ChromaDB provides resume evidence.
- Qwen3 8B generates grounded answers.
- The chatbot does not invent employee information.
- The chatbot distinguishes internal projects from resume projects.
- Match scores remain Python-calculated.
- Manager authorization remains enforced.
- The chatbot cannot allocate employees.

==================================================
13. DEPLOYMENT ARCHITECTURE INVESTIGATION
==================================================

CURRENT DEPLOYMENT:

Streamlit Community Cloud
        |
        v
Render FastAPI Backend
        |
        v
Ollama + Qwen
        |
        v
ChromaDB

IMPORTANT:

Do not assume that Ollama running on my personal laptop
is accessible from Render.

Do not assume that setting:

OLLAMA_BASE_URL=http://localhost:11434

on Render connects to my personal laptop.

Inspect the actual deployment configuration.

Determine:

1. Where Ollama currently runs.
2. Whether Render can access that Ollama instance.
3. Whether the required models are installed there.
4. Whether the Ollama endpoint requires authentication.
5. Whether the inference environment has sufficient RAM.
6. Whether the inference environment has sufficient storage.
7. Whether ChromaDB data is persistent.
8. Whether uploaded resumes survive backend restarts.
9. Whether SQLite data survives backend restarts.

Do not modify the deployed configuration until these
questions are resolved.

==================================================
14. RENDER ENVIRONMENT VARIABLES
==================================================

Prepare the required Render configuration:

OLLAMA_MODEL=qwen3:8b

OLLAMA_EMBEDDING_MODEL=qwen3-embedding:4b

OLLAMA_BASE_URL=<reachable-secure-ollama-endpoint>

Do not automatically use localhost unless Ollama
actually runs inside the same Render service.

Do not invent an Ollama server URL.

Do not expose an unauthenticated Ollama API publicly.

Do not place secrets in source code.

If Render cannot reach the configured Ollama server,
report the exact limitation.

==================================================
15. DEPLOYMENT OPTIONS
==================================================

Evaluate the existing infrastructure.

Option A:

Run Ollama on a separate inference server.

Option B:

Use a securely connected local Ollama instance
for a temporary hackathon demonstration.

Option C:

Use a compatible hosted environment with sufficient
resources for the selected local models.

Compare:

- Cost
- Memory requirements
- Network accessibility
- Security
- Reliability
- Setup complexity
- Demo suitability

Do not migrate the application automatically.

Recommend the safest practical deployment approach.

Do not purchase cloud resources.

Do not activate paid services without permission.

==================================================
16. STREAMLIT COMPATIBILITY
==================================================

Preserve the existing Streamlit deployment.

Verify:

- Login
- Employee dashboard
- Manager dashboard
- Skill management
- Resume upload
- Resume indexing
- Project creation
- Candidate recommendations
- Employee Intelligence Assistant

Ensure the frontend communicates with the configured
FastAPI backend.

Do not introduce direct browser connections to Ollama.

All AI requests must go through the backend.

==================================================
17. FALLBACK BEHAVIOR
==================================================

If qwen3:8b is unavailable:

- Do not crash the application.
- Preserve deterministic matching.
- Return rule-based explanations.
- Display an AI-unavailable message.

If qwen3-embedding:4b is unavailable:

- Resume upload should still work.
- Resume text extraction should still work.
- Structured skill extraction should still work.
- Resume indexing should report the actual failure.
- Chatbot should answer using structured SQLite data.

Do not silently switch to a different embedding model
for an existing vector collection.

==================================================
18. PERFORMANCE
==================================================

Measure local model performance.

Record:

- Model initialization time
- Embedding generation time
- Resume indexing time
- Chatbot response time
- Memory consumption where measurable
- Timeout behavior

Do not invent benchmark results.

If qwen3:8b or qwen3-embedding:4b is too slow,
report the measurements.

Suggest a smaller fallback configuration:

OLLAMA_MODEL=qwen3:4b

OLLAMA_EMBEDDING_MODEL=qwen3-embedding:0.6b

Do not automatically downgrade without reporting it.

==================================================
19. TESTING
==================================================

Run the existing test suite.

Add tests for:

1. Correct answering model configuration.
2. Correct embedding model configuration.
3. Resume and question embedding consistency.
4. Successful embedding generation.
5. Missing embedding model.
6. Ollama connection failure.
7. ChromaDB persistence.
8. Resume reindexing.
9. Duplicate vector prevention.
10. Employee-specific retrieval.
11. Cross-employee retrieval isolation.
12. Grounded chatbot answers.
13. Deterministic matching remains unchanged.
14. AI fallback behavior.
15. Invalid model responses.
16. Model timeout.
17. Deployment configuration validation.

Use mocked Ollama responses for automated tests.

Do not require live Ollama for the full regression suite.

Create separate optional integration tests for live models.

==================================================
20. DOCUMENTATION
==================================================

Update:

README.md
PROJECT_STATUS.md
.env.example

Also update existing AI documentation covering:

- Ollama configuration
- Qwen3 8B
- Qwen3 Embedding 4B
- LangChain
- Resume indexing
- ChromaDB
- RAG retrieval
- Employee Intelligence Assistant
- Model migration
- Render deployment
- Streamlit deployment
- AI fallback

Include exact local commands:

ollama pull qwen3:8b

ollama pull qwen3-embedding:4b

ollama list

Explain that downloading models locally does not
automatically make them available on Render.

==================================================
21. IMPLEMENTATION ORDER
==================================================

PHASE 1:
Inspect existing project and run baseline tests.

PHASE 2:
Verify Ollama installation and system resources.

PHASE 3:
Download missing models locally.

PHASE 4:
Test qwen3:8b.

PHASE 5:
Test qwen3-embedding:4b.

PHASE 6:
Update local configuration.

PHASE 7:
Verify LangChain integration.

PHASE 8:
Create safe ChromaDB reindexing strategy.

PHASE 9:
Reindex one synthetic resume.

PHASE 10:
Verify resume retrieval.

PHASE 11:
Test Employee Intelligence Assistant.

PHASE 12:
Run complete regression tests.

PHASE 13:
Inspect Render deployment architecture.

PHASE 14:
Prepare Render configuration without deploying
unverified settings.

PHASE 15:
Update documentation and report findings.

==================================================
22. DEFINITION OF DONE
==================================================

The local model upgrade is complete only when:

1. qwen3:8b is installed.
2. qwen3-embedding:4b is installed.
3. Both models respond successfully.
4. LangChain uses the configured models.
5. Resume embeddings use qwen3-embedding:4b.
6. Question embeddings use qwen3-embedding:4b.
7. Resume reindexing succeeds.
8. ChromaDB retrieval succeeds.
9. Employee filtering works.
10. Chatbot answers are grounded.
11. Existing matching remains unchanged.
12. Existing tests pass.
13. New tests pass.
14. Fallback behavior works.
15. Documentation is updated.

The Render deployment is complete only when:

1. Render can reach the inference server.
2. The inference server has both models.
3. Authentication and network access are secure.
4. Resume indexing works from the deployed application.
5. ChromaDB persistence is verified.
6. The deployed chatbot works.
7. The Streamlit link works from another device.

Do not claim deployment completion based only on
successful local tests.

==================================================
23. FINAL REPORT
==================================================

At completion, report:

1. Existing models found
2. New models installed
3. Model sizes
4. Available system resources
5. Configuration changes
6. Files modified
7. Resume reindexing results
8. ChromaDB retrieval results
9. Chatbot test results
10. Test counts
11. Performance observations
12. Render connectivity status
13. Deployment limitations
14. Recommended inference hosting approach
15. Exact remaining deployment steps

Do not claim an action succeeded unless it was
actually executed and verified.

Start by inspecting the existing project and checking
Ollama availability.

Preserve all existing working functionality.