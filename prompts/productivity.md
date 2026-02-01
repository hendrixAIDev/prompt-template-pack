# Productivity Prompts

## 1. Task Breakdown Engine

**Best for:** Breaking complex projects into actionable steps

```
I need to complete: [PROJECT/TASK DESCRIPTION]

Break this down into:
1. Major phases (no more than 5)
2. For each phase, list 3-7 specific tasks
3. Estimate time for each task (in hours)
4. Identify dependencies between tasks
5. Flag any tasks that can be done in parallel

Format as a structured plan with checkboxes. Include a critical path summary at the end.

Constraints: [TIME BUDGET] total hours, [DEADLINE if any]
```

**Pro tips:**
- Include your skill level for more accurate time estimates
- Add "assume I'm working solo" or "I have a team of X" for better planning
- Follow up with "now create a daily schedule for the next 5 days"

**Example output:**
"Phase 1: Research & Planning (8 hours) - [ ] Market analysis (3h) - [ ] Competitor feature comparison (2h) - [ ] User persona development (2h, depends on market analysis) - [ ] Feature prioritization matrix (1h, depends on competitor analysis)..."

---

## 2. Decision Matrix Builder

**Best for:** Making complex decisions with multiple factors

```
I need to decide between: [OPTION A] vs [OPTION B] vs [OPTION C]

Context: [SITUATION DESCRIPTION]

Create a weighted decision matrix:
1. Identify 6-8 relevant evaluation criteria
2. Assign importance weights (1-10) to each criterion
3. Score each option on each criterion (1-10)
4. Calculate weighted totals
5. Provide a recommendation with reasoning

My priorities are: [LIST TOP 2-3 PRIORITIES]
My constraints are: [BUDGET/TIME/OTHER LIMITS]
```

**Pro tips:**
- List your dealbreakers upfront so they get proper weight
- Ask for a "regret minimization" analysis as follow-up
- Request a "what would need to change for option X to win?" sensitivity analysis

**Example output:**
"Criterion: Cost (Weight: 8) | Option A: 7 (56) | Option B: 5 (40) | Option C: 9 (72)..."

---

## 3. Learning Plan Generator

**Best for:** Creating structured learning paths for new skills

```
I want to learn: [SKILL/TOPIC]

My current level: [BEGINNER/INTERMEDIATE/ADVANCED]
Available time: [X hours per week]
Learning style preference: [reading/video/hands-on/mixed]
Goal: [SPECIFIC OUTCOME - e.g., "build a web app" or "pass certification"]
Timeline: [WEEKS/MONTHS]

Create a week-by-week learning plan that includes:
1. Core concepts to master each week
2. Specific resources (free when possible)
3. Practice exercises or projects
4. Milestones to validate progress
5. Common pitfalls to avoid at each stage
```

**Pro tips:**
- Be specific about your goal ("build a REST API" beats "learn programming")
- Mention related skills you already have for better resource suggestions
- Ask for "accountability checkpoints" to stay on track

**Example output:**
"Week 1: Foundations - Concept: HTTP request/response cycle - Resource: MDN Web Docs (free) - Exercise: Make 10 API calls using curl - Milestone: Explain GET vs POST vs PUT vs DELETE - Pitfall: Don't try to memorize status codes, bookmark a reference..."

---

## 4. Brainstorm Facilitator

**Best for:** Generating creative ideas for any challenge

```
Challenge: [PROBLEM STATEMENT]

Generate ideas using these frameworks:
1. SCAMPER method (Substitute, Combine, Adapt, Modify, Put to other use, Eliminate, Reverse)
2. "What would [INDUSTRY] do?" - Apply solutions from 3 different industries
3. Constraint removal - "What if we had unlimited [money/time/people]?"
4. Worst possible idea - Then flip it

For each idea, rate:
- Feasibility (1-5)
- Impact (1-5)
- Effort (1-5)

End with your top 3 recommendations and why.
```

**Pro tips:**
- The "worst idea" technique often yields the most creative solutions
- Add "no idea is too crazy" to get genuinely novel suggestions
- Follow up with "now combine ideas #2 and #7 into something new"

**Example output:**
"SCAMPER - Substitute: What if we replaced human customer support with AI that mimics specific team members' communication styles? Feasibility: 4, Impact: 5, Effort: 3..."

---

## 5. Meeting/Document Summarizer

**Best for:** Extracting key information from long text

```
Summarize the following [meeting transcript/document/article]:

[PASTE TEXT HERE]

Provide:
1. Executive summary (3-5 sentences)
2. Key decisions made
3. Action items with owners and deadlines (if mentioned)
4. Open questions or unresolved issues
5. Important data points or metrics mentioned

Format for: [EMAIL/SLACK MESSAGE/DOCUMENT]
Tone: [FORMAL/CASUAL/TECHNICAL]
```

**Pro tips:**
- For meetings, ask "what was NOT discussed that should have been?"
- Add "highlight any disagreements or tensions" for honest summaries
- Follow up with "draft a follow-up email based on this summary"

**Example output:**
"Executive Summary: The team decided to delay the Q2 launch by 2 weeks to address 3 critical bugs. Budget remains on track at $45K. Marketing will pivot to a soft launch strategy. Action Items: [1] @Sarah: Fix auth bug by Feb 15..."

---

## 6. Data Analysis Assistant

**Best for:** Making sense of datasets and finding insights

```
I have data about: [DATASET DESCRIPTION]

Columns/fields: [LIST COLUMNS]
Number of records: [APPROXIMATE]
Time period: [DATE RANGE]

Help me:
1. Identify the 5 most important questions this data can answer
2. Suggest analysis approaches for each question
3. Recommend visualizations that would be most revealing
4. Flag potential data quality issues to watch for
5. Suggest correlations or patterns worth investigating

My goal is to: [WHAT YOU WANT TO LEARN/PROVE/DECIDE]
Tools available: [EXCEL/PYTHON/R/SQL/etc.]
```

**Pro tips:**
- Include sample rows if possible (anonymized)
- Ask "what data am I missing that would make this analysis stronger?"
- Follow up with "write the Python/SQL code for analysis #1"

**Example output:**
"Question 1: What drives customer churn? Approach: Logistic regression on customer attributes vs churn flag. Visualization: Survival curve showing retention over time by cohort. Data quality flag: Check for duplicate customer IDs and missing dates..."
