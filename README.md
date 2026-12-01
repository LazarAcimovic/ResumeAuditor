# Resume Skill Gap Finder

A **Claude Code Skill** that reviews a resume against a specific job posting and
tells the candidate — with zero invention — exactly which skills to add to the
**Skills** section, where to add them, and what evidence from the resume itself
justifies each addition.

It exists because most "AI resume helpers" quietly fabricate experience. This one
refuses to: a skill is only ever suggested when it can be backed by a verbatim
quote from the candidate's own resume or project READMEs.

---

## What it does

Given two inputs — a resume (text, PDF or DOCX) and a job posting (text or URL) —
the skill:

1. **Extracts every required skill from the posting**, split into *mandatory*
   (required / must have) and *preferred* (nice to have).
2. **Reads the current Skills section** of the resume as-is (sub-categories,
   ordering, capitalisation, separators).
3. **Loads the project reference files** in `references/projects/` — full README
   summaries of every project listed on the resume — and treats their contents as
   valid evidence *only when the project itself appears in the resume*.
4. **Classifies every required skill** into one of four buckets:
   - **Already present** in Skills
   - **Add** (provable from the resume body or from a referenced project)
   - **Check with the user** (weak or ambiguous trace)
   - **Not present** (no trace anywhere — never suggested for addition)
5. **Returns a surgical edit**: for each "Add" skill, the exact sub-category, the
   skill it should be inserted after, and the exact spelling to use so the
   section's existing style is preserved.

The output includes a **before / after** view of the Skills section with new
entries marked `[NEW]`, plus a verbatim-evidence table recruiters or the
candidate can verify at a glance.

---

## Why the zero-invention rule matters

The skill never infers skills from adjacency ("they used React, so they must know
Redux"). It only recognises synonyms when the equivalence is beyond dispute
(`RESTful services` = `REST API`, `MSSQL` = `SQL Server`,
`GitHub Actions pipeline` = `CI/CD`), and when it does it names both forms.

If evidence is weak, the skill asks the candidate a concrete question instead of
guessing. If evidence is absent, the skill says so explicitly — a honest gap is
more useful than a fabricated match that collapses at the first interview.

---

## Repository layout

```
.
├── SKILL.md                               ← the skill definition Claude Code reads
├── README.md                              ← this file
└── references/
    └── projects/                          ← full README per project on the resume
        ├── StudentPortal.md               (ASP.NET Core 8, EF Core 9, PostgreSQL, React 19, xUnit, Testcontainers)
        ├── bookstore.md                   (Spring Boot microservices, RabbitMQ, Docker, GitHub Actions)
        ├── candidate-manager.md           (Spring Boot, PostgreSQL, React, Zustand)
        ├── lazaros.md                     (React, Node.js, MS SQL Server, raw T-SQL, JWT)
        ├── shipment-tracker.md            (Angular 17, Node.js, Express, PostgreSQL, Prisma, Vitest)
        └── tech-shop.md                   (React, Node.js, Express, MySQL, Stripe)
```

The project READMEs are what make the "evidence" step precise: the Skills on the
resume are a surface, and the project files describe what was actually built.

---

## Running the skill

The skill is designed for [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).
Place the folder into your Claude Code skills directory (or point Claude Code at
this repo), then invoke it with either of:

```
/resume-skill-gap-finder
```

or simply paste a resume and a job posting with a question like
*"what should I add to my Skills section for this role?"* — the skill's trigger
description covers that wording.

---

## Design notes

- **Format of the "Add" table is fixed** — skill, mandatory/preferred, verbatim
  evidence, where the evidence lives, where to place it in Skills, exact spelling.
  Recruiters can audit every row in seconds.
- **The Skills section is the only part of the resume that gets changed.** The
  skill refuses to rewrite experience bullets, summaries or education.
- **The first resume version is the reference.** When a new posting arrives
  later, the skill re-reads the original resume rather than any version it may
  have previously proposed.
- **Language-matching.** Replies in the language the user wrote in; skill names
  are spelled exactly as the posting spells them.
