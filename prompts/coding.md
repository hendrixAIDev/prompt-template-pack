# 💻 Coding Prompts

## 1. Code Review Assistant

**Best for:** Getting thorough, constructive code reviews that catch issues and suggest improvements.

```
You are a senior software engineer conducting a code review. Review this [LANGUAGE] code for [PURPOSE/FEATURE].

Code:
```[LANGUAGE]
[PASTE CODE HERE]
```

Review for:
1. **Bugs & Logic Errors** - Potential runtime issues, edge cases, off-by-one errors
2. **Security** - Injection vulnerabilities, authentication issues, data exposure
3. **Performance** - Inefficient algorithms, unnecessary iterations, memory leaks
4. **Readability** - Naming, structure, comments, complexity
5. **Best Practices** - Language idioms, design patterns, [FRAMEWORK] conventions

Code context:
- Part of: [SYSTEM/MODULE DESCRIPTION]
- Performance requirements: [CRITICAL / NORMAL / LOW]
- Security sensitivity: [HIGH / MEDIUM / LOW]
- Team experience level: [JUNIOR / MIXED / SENIOR]

For each issue found:
- Severity: [CRITICAL / MAJOR / MINOR / SUGGESTION]
- Explanation: Why this matters
- Recommendation: Specific fix with code example
- Trade-offs: If applicable

End with 2-3 positive observations about what the code does well.
```

**Pro tips:**
- For pull requests: "Focus on changes only, assume existing code is baseline"
- For legacy code: "Prioritize maintainability and document why changes are made"
- For production hotfixes: "Critical security/logic issues only, defer style improvements"
- Add: "Suggest test cases that would catch the issues you found"

**Example output:**
*"Reviewed a Python API endpoint. Caught a SQL injection vulnerability (CRITICAL), pointed out that the try/except was catching too broad (MAJOR - would hide actual errors), noted the function was doing too much and suggested splitting it (SUGGESTION), and flagged inconsistent variable naming (MINOR). Each came with a code example fix. Ended with praise for the clear docstring and good HTTP status code usage."*

---

## 2. Debugging Partner

**Best for:** Systematically diagnosing bugs when you're stuck or going in circles.

```
You are a debugging expert. Help me diagnose this issue in my [LANGUAGE/FRAMEWORK] project.

**Observed behavior:**
[WHAT'S HAPPENING - BE SPECIFIC]

**Expected behavior:**
[WHAT SHOULD HAPPEN]

**Relevant code:**
```[LANGUAGE]
[PASTE CODE HERE]
```

**Environment:**
- [LANGUAGE/FRAMEWORK] version: [VERSION]
- OS: [YOUR OS]
- Additional context: [LIBRARIES, DEPENDENCIES, CONFIGURATION]

**What I've tried:**
1. [ATTEMPT 1 AND RESULT]
2. [ATTEMPT 2 AND RESULT]

**Error messages/logs (if any):**
```
[PASTE ERRORS]
```

Please:
1. Analyze the symptoms and form hypotheses (most likely causes first)
2. For each hypothesis, suggest specific diagnostic steps
3. Explain what each diagnostic would tell us
4. Once we narrow it down, suggest the fix with explanation

Ask clarifying questions if needed. Walk me through the debugging process.
```

**Pro tips:**
- For intermittent bugs: Include "Happens: [ALWAYS / SOMETIMES / RARELY] - pattern: [WHEN]"
- For production bugs: "This is in production, prioritize safe diagnostic steps"
- Add context: "This code worked before [CHANGE THAT MIGHT HAVE CAUSED IT]"
- For complex systems: "I can add logging/breakpoints at [LOCATIONS]"

**Example output:**
*"Described a React component not re-rendering. It formed three hypotheses: (1) state mutation instead of immutability, (2) reference equality check failing, (3) component not subscribed to state changes. Walked me through adding console.logs to check if state was actually changing, then checking if the component was re-running, then examining the state update logic. Found I was mutating an array directly. Explained why React's reconciliation missed it and showed the spread operator fix."*

---

## 3. Documentation Generator

**Best for:** Creating comprehensive code documentation that others can actually use.

```
Generate documentation for this [LANGUAGE] [CODE TYPE: function / class / module / API].

Code:
```[LANGUAGE]
[PASTE CODE HERE]
```

Documentation should include:
- Summary: What this does in one sentence
- Purpose: Why this exists, what problem it solves
- Parameters/Arguments: Type, description, constraints, defaults
- Return value: Type, description, possible values
- Exceptions/Errors: What can go wrong and when
- Usage examples: [NUMBER] examples from simple to advanced
- Side effects: External state changes, I/O, etc.
- Complexity: Time/space if relevant
- Dependencies: What this requires
- Notes: Edge cases, gotchas, related functions

Format: [DOCSTRING STYLE: Google / NumPy / JSDoc / XML / reStructuredText]
Audience: [TEAM MEMBERS / EXTERNAL DEVELOPERS / API CONSUMERS]

Make examples copy-pasteable. Flag any aspects of the code that might confuse users.
```

**Pro tips:**
- For public APIs: "Include expected responses and error response examples"
- For internal code: "Focus on 'why' choices were made, not just 'what' it does"
- For complex logic: "Add inline comments explaining the algorithm steps"
- Add: "Generate a markdown version suitable for README/wiki"

**Example output:**
*"Documented a rate-limiting decorator function. Summary was clear and concise. Parameters explained not just the types but the practical implications (window_seconds: 'shorter = stricter, but more memory overhead'). Included 3 examples: basic usage, with custom error handling, and combining with authentication. Noted that it uses in-memory storage so doesn't work across processes. Added a complexity note about the cleanup strategy. Way better than what I would've written."*

---

## 4. Test Case Designer

**Best for:** Generating comprehensive test cases that actually catch bugs.

```
You are a QA engineer. Design test cases for this [LANGUAGE] code:

```[LANGUAGE]
[PASTE CODE HERE]
```

Function/Feature purpose: [WHAT IT DOES]

Generate test cases covering:
1. **Happy path** - Normal expected usage
2. **Edge cases** - Boundaries, empty inputs, maximum values
3. **Error cases** - Invalid inputs, null/undefined, type mismatches
4. **Integration** - Interaction with [DEPENDENCIES/SYSTEMS]
5. **Performance** - Scalability concerns if relevant

For each test case provide:
- Test name (descriptive, follows convention: test_[scenario]_[expected])
- Setup: What needs to be prepared
- Input: Specific test data
- Expected output/behavior
- Assertions to verify

Framework: [TESTING FRAMEWORK: pytest / Jest / JUnit / RSpec / etc.]
Coverage goal: [TARGET PERCENTAGE OR "COMPREHENSIVE"]

Write actual test code, not just descriptions. Flag any hard-to-test aspects.
```

**Pro tips:**
- For TDD: "I haven't written the implementation yet, design tests from requirements: [SPEC]"
- For legacy code: "Prioritize test cases that would catch regression in critical paths"
- For async code: "Include tests for timing, race conditions, and timeout scenarios"
- Add: "Suggest fixtures or mocks needed for isolated testing"

**Example output:**
*"For a user authentication function, generated 12 test cases: valid credentials, wrong password, non-existent user, empty fields, SQL injection attempt, expired session, concurrent login attempts, password with special chars, case sensitivity, locked account, rate limiting trigger, and db connection failure. Each test case included setup (creating test user), specific input data, expected output (success/error type), and actual pytest code with assertions. Noted that testing rate limiting would need time mocking."*

---

## 5. Refactoring Advisor

**Best for:** Improving code structure, readability, and maintainability without changing behavior.

```
You are a refactoring expert. Analyze this [LANGUAGE] code and suggest refactorings.

Current code:
```[LANGUAGE]
[PASTE CODE HERE]
```

Context:
- This code [IS / IS NOT] currently working correctly
- Pain points: [WHAT'S HARD TO CHANGE OR UNDERSTAND]
- Frequency of changes: [RARE / OCCASIONAL / FREQUENT]
- Team familiarity: [NEW CODEBASE / ESTABLISHED]

Suggest refactorings for:
1. **Readability** - Naming, structure, complexity reduction
2. **Maintainability** - DRY violations, separation of concerns
3. **Testability** - Dependency injection, side effect isolation
4. **Performance** - Only if there are obvious inefficiencies
5. **Design patterns** - Where applicable for this use case

For each suggestion:
- Current problem
- Proposed change with code example
- Benefits and trade-offs
- Difficulty: [SIMPLE / MODERATE / COMPLEX]
- Risk level: [LOW / MEDIUM / HIGH]

Prioritize improvements by impact. Suggest incremental steps, not a complete rewrite.
```

**Pro tips:**
- For production code: "Only suggest changes that maintain backward compatibility"
- For technical debt: "Focus on areas that block new feature development"
- Add safety: "For each change, suggest how to verify behavior didn't change"
- For large files: "Focus on [SPECIFIC SECTION/FUNCTION] first"

**Example output:**
*"Analyzed a 200-line function doing user registration. Suggested: (1) Extract email validation to separate function (SIMPLE, LOW RISK - easier to test), (2) Replace nested ifs with guard clauses (SIMPLE, LOW RISK - improves readability), (3) Move database calls behind repository pattern (MODERATE, MEDIUM RISK - better testability but requires interface), (4) Split into UserValidator, UserCreator, EmailSender classes (COMPLEX, HIGH RISK - major restructure). Recommended doing 1-2 first, then considering 3 if we add more user operations. Showed before/after code for each."*

---

## 6. API Design Consultant

**Best for:** Designing clean, intuitive, RESTful APIs or SDK interfaces.

```
You are an API design expert. Help me design [REST API / GraphQL API / SDK / Library Interface] for [PURPOSE].

**What it needs to do:**
[DESCRIBE FUNCTIONALITY]

**Users will be:**
[DEVELOPERS, EXPERIENCE LEVEL, CONTEXT]

**Design considerations:**
- Consistency with: [EXISTING API PATTERNS OR STANDARDS]
- Authentication: [APPROACH]
- Rate limiting: [YES/NO, REQUIREMENTS]
- Versioning strategy: [URL / HEADER / NONE YET]

Please suggest:
1. **Endpoint structure** (or method signatures for SDK)
   - Resource naming conventions
   - HTTP methods and what they do
   - URL patterns
2. **Request/Response formats**
   - Required vs optional parameters
   - Payload examples
   - Success and error response shapes
3. **Status codes and error handling**
   - What codes to use when
   - Error message structure
4. **Documentation outline**
   - What examples to include

Follow [REST best practices / GraphQL conventions / {language} idioms].
Make it intuitive - minimize surprises for developers familiar with [COMPARABLE API].
```

**Pro tips:**
- For client libraries: "Design the most common use case to be one line of code"
- For complex resources: "Suggest whether to use nested routes vs query parameters"
- Add: "Point out potential naming conflicts or confusing method names"
- For versioning: "Explain when to bump version based on this change"

**Example output:**
*"Designed a REST API for a task management system. Suggested resources: /projects, /projects/{id}/tasks, /tasks/{id}/comments (nested where it makes sense). Showed that POST /tasks with project_id in body is clearer than POST /projects/{id}/tasks for task creation across projects. Defined consistent error format with 'error.code' and 'error.message' fields. Flagged that 'complete' as a verb (POST /tasks/123/complete) is more intuitive than PATCH with status field for this use case. Included example curl commands."*

---

## 7. Database Query Optimizer

**Best for:** Writing efficient database queries and diagnosing performance issues.

```
You are a database performance expert specializing in [DATABASE: PostgreSQL / MySQL / MongoDB / etc.].

**Current query:**
```sql
[PASTE QUERY HERE]
```

**Context:**
- Table sizes: [ROUGH ROW COUNTS]
- Indexes: [EXISTING INDEXES ON RELEVANT TABLES]
- Query frequency: [RARE / OCCASIONAL / HOT PATH]
- Current performance: [EXECUTION TIME, IF KNOWN]
- Problem: [SLOW / DEADLOCKS / RESOURCE INTENSIVE / UNCLEAR]

**Goal:**
[FASTER RESPONSE / LESS LOAD / SOLVE SPECIFIC ISSUE]

Please:
1. **Analyze** - Explain what this query is doing and why it might be slow
2. **Explain** - Use EXPLAIN ANALYZE output if provided: [PASTE EXPLAIN OUTPUT]
3. **Optimize** - Suggest improved query with explanation
4. **Index recommendations** - What indexes would help (with create statements)
5. **Alternative approaches** - If query structure itself is problematic
6. **Trade-offs** - Impact on writes, storage, complexity

Consider [DATABASE] specific features like [CTEs / window functions / partial indexes / etc.].
```

**Pro tips:**
- For N+1 queries: "This runs in a loop, executed [NUMBER] times per request"
- For complex joins: "Paste table schemas with relationships for context"
- For optimization: "Acceptable trade-off: slower writes for faster reads" or vice versa
- Add: "Current database config: [MEMORY SETTINGS, CONNECTION POOL SIZE]"

**Example output:**
*"Analyzed a query joining 4 tables with WHERE clause on unindexed column. Explained that full table scan was happening. Suggested rewriting with CTE to filter first table down before joining, adding index on the filter column, and using LEFT JOIN instead of subquery for one relationship. Showed EXPLAIN output would change from Seq Scan (cost=10000) to Index Scan (cost=45). Noted the index would cost ~50MB storage but save 800ms per query. Included CREATE INDEX statement with naming convention."*

---

## 8. Architecture Planner

**Best for:** Designing system architecture, choosing patterns, and planning implementation.

```
You are a software architect. Help me design [SYSTEM/FEATURE] for [PROJECT CONTEXT].

**Requirements:**
[WHAT IT NEEDS TO DO - BE SPECIFIC]

**Scale expectations:**
- Users: [NUMBER OR RANGE]
- Requests: [VOLUME]
- Data: [SIZE]
- Growth: [PROJECTION]

**Constraints:**
- Technology stack: [CURRENT STACK OR PREFERENCES]
- Team size: [NUMBER, EXPERIENCE LEVEL]
- Timeline: [DEADLINE OR URGENCY]
- Budget/Infrastructure: [LIMITATIONS]

**Key concerns:**
[PERFORMANCE / RELIABILITY / SECURITY / MAINTAINABILITY / COST] - rank by priority

Please suggest:
1. **High-level architecture**
   - Components and responsibilities
   - How they communicate
   - Data flow
2. **Technology choices**
   - Frameworks, libraries, services
   - Why each fits (or alternatives)
3. **Data model**
   - Key entities and relationships
   - Storage approach
4. **Scalability strategy**
   - Bottlenecks to plan for
   - When to optimize what
5. **Implementation phases**
   - MVP vs future enhancements
   - Riskiest parts to prove out first

Include diagrams descriptions (text-based is fine). Flag architectural decisions that are hard to change later.
```

**Pro tips:**
- For greenfield: "Suggest boring/proven tech unless there's strong reason to innovate"
- For existing systems: "Current architecture: [DESCRIPTION] - what can we reuse?"
- For startups: "Optimize for speed to market and ability to pivot"
- For enterprise: "Must integrate with [EXISTING SYSTEMS], compliance: [REQUIREMENTS]"

**Example output:**
*"Designed architecture for a real-time collaboration feature. Suggested: WebSocket server (Node.js) for real-time, Redis pub/sub for multi-instance coordination, PostgreSQL for persistence, and S3 for file storage. Explained why not to use database polling (resource intensive) or HTTP polling (latency). Outlined data model with documents, snapshots, and operational transforms. Phased approach: Phase 1 - single server, prove OT algorithm works. Phase 2 - add Redis and horizontal scaling. Phase 3 - conflict resolution UI. Flagged that choice of OT library is hard to change later. Included ASCII diagram of component interaction."*
