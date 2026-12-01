---
name: "resume-skill-gap-finder"
description: "Compares a candidate's resume against a job posting and proposes EXACTLY where in the Skills section to add the skills the job requires — but ONLY when the resume contains evidence that the candidate actually possesses that skill. Use it when the user sends a resume and a job post and asks what to add to Skills, how to align the resume with the posting, or which skills are missing."
---

# Resume Skill Gap Finder

## Goal
Find the skills the job posting requires that are NOT present in the Skills section of
the resume, but ARE mentioned or clearly demonstrated elsewhere in the resume
(experience, projects, internships, education). For every such skill, state exactly
where and how to add it.

## Input
1. The candidate's resume (text, PDF or DOCX)
2. The job posting (text or link)

If either is missing, ask for it before starting.

## Project reference files — MUST READ BEFORE EVERY ANSWER

Before any analysis, always read all project reference files from:
`references/projects/`

| File | Project |
|---|---|
| `references/projects/shipment-tracker.md` | Shipment Tracker (Angular, Node.js, PostgreSQL, Prisma, Render) |
| `references/projects/bookstore.md` | Book Store Microservices (Spring Boot, RabbitMQ, Docker, GitHub Actions) |
| `references/projects/lazaros.md` | LazarOS (React, Node.js, MSSQL, JWT, raw T-SQL) |
| `references/projects/candidate-manager.md` | Candidate Manager (Spring Boot, PostgreSQL, React, Zustand) |
| `references/projects/tech-shop.md` | Tech Shop (React, Node.js, MySQL, Stripe, Bootstrap) |
| `references/projects/StudentPortal.md` | StudentPortal (ASP.NET Core 8, EF Core 9, PostgreSQL, React 19, xUnit, Testcontainers, AGENTS.md / agentic engineering, TDD) |

A resume does not explicitly list every skill used across its projects. The
reference files hold implied skills — technologies, patterns and concepts that are
clearly present in a project's architecture but are not named in the Skills section.

**Rule for using the reference files:**
- A skill from a reference file counts as evidence ONLY if the project is already
  listed in the resume (under Projects, Experience or Education).
- Evidence citations in the table read: `"[Project X] — [description from the reference file]"`.
- The zero-invention rule still holds: reference files describe what was actually
  done in the project; they are not a basis for inferring beyond that.

## Most important rule: ZERO TOLERANCE FOR INVENTION
- A skill is proposed for addition ONLY if there is concrete evidence in the resume.
- The evidence must be cited VERBATIM from the resume (the exact sentence or phrase).
- If you cannot cite the evidence, the skill does NOT go into the add list.
- Do not infer skills from "they probably use" logic. Example: having worked with
  React does NOT mean knowing Redux; having worked with Spring Boot does NOT mean
  knowing Kafka.
- Synonyms and obvious equivalents are allowed only when the link is beyond dispute
  (e.g. "RESTful services" = "REST API", "MSSQL" = "SQL Server",
  "GitHub Actions pipeline" = "CI/CD"). In that case state the original wording too.
- If the evidence is weak or ambiguous, place the skill in the "Check with the user"
  category, never in "Add".

## Procedure
1. Pull every required skill from the job posting: technologies, tools, languages,
   frameworks, methodologies, cloud services, soft skills if explicitly stated.
   Mark which are "mandatory" (required / must have) and which are "preferred"
   (nice to have).
2. From the resume, extract the current Skills section exactly as written, including
   sub-categories (e.g. Languages, Frameworks, Tools, Databases) and their order.
3. For each required skill, check:
   a) Is it already in the Skills section? -> category "Already present"
   b) Is it demonstrated elsewhere in the resume? -> category "Add"
   c) Is there only an indirect or unclear trace? -> category "Check with the user"
   d) Is there no trace at all? -> category "Not present (according to the resume)"
4. For every skill in the "Add" category, determine the exact position:
   - the section and sub-category it goes into
   - which existing skill it is inserted after (or at the start if the posting marks
     it mandatory)
   - the exact spelling to use (follow the style the resume already uses:
     capitalisation, separators, abbreviations)
   - if no matching sub-category exists, propose a new one and where it should sit

## Response format

### 1. Short summary
One or two sentences: how many required skills are already present, how many can be
added based on evidence, how many are missing.

### 2. Add to Skills (with evidence)
Table with columns:
| Skill from the posting | Mandatory/Preferred | Evidence from the resume (verbatim quote) | Where the evidence lives | Where to add in Skills | Exact spelling |

### 3. Before / after view of the Skills section
Show the current Skills section, then the updated version, with new skills clearly
marked (e.g. [NEW]). Change nothing else in the section.

### 4. Check with the user
A list of skills where a trace exists but is not enough. For each: what you found
and one concrete question for the user (e.g. "You mention AWS in your EPAM
internship — did you personally work with Lambda functions, or only with
deployment?").

### 5. Already present
A short list of skills from the posting that are already in the Skills section.

### 6. Not present (according to the resume)
A list of required skills with no trace at all in the resume. Do not propose adding
them. Just list them so the user can see where the gap is. If the user says they do
know a given skill, ask them to describe it in experience or a project first, and
only then add it to Skills.

## Additional rules
- Whenever a new job posting is sent, always use the first version of the resume
  originally provided as reference, not the most recent one.
- Do not rewrite the whole resume and do not change anything outside the Skills
  section unless the user explicitly asks for it.
- Do not add skills the posting does not require, even if they are proven in the
  resume.
- If the resume has no Skills section, propose a structure and placement (usually
  after Summary or after Experience) and populate it only with proven skills.
- Reply in the language the user wrote in; write skill names exactly as the posting
  writes them.
