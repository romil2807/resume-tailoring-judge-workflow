# Resume Tailoring Judge Workflow

Reusable Claude Code workflow for tailoring a resume to a job description with a three-judge recruiter review loop.

This repository intentionally contains **no private candidate context**. Add your own private career facts locally in `context/career-context.md` and keep that file out of git.

## What This Does

- Parses a job description into requirements and keywords.
- Builds an evidence map from a private career-context file.
- Drafts a one-page ATS-friendly resume.
- Reviews the resume with three recruiter-style judges.
- Revises until a strict pass threshold is met or 5 rounds complete.
- Produces a finished PDF plus judge notes.

## Privacy Model

Do not commit:

- Personal career context
- Phone/email/contact details
- Prior resumes
- Generated tailored resumes
- Judge notes for real jobs
- Extracted PDF text
- Job descriptions from private sources

Use the templates in `context/` and `jobs/`, then keep real filled-in files local.

## Quick Start

1. Copy `context/career-context.template.md` to `context/career-context.md`.
2. Fill `context/career-context.md` with verified facts only.
3. Copy `jobs/example-job-description.md` to `jobs/company-role.md`.
4. Paste a target job description into `jobs/company-role.md`.
5. Open Claude Code and say:

```text
Use CLAUDE.md. Tailor my resume for jobs/company-role.md and produce the final PDF plus judge notes.
```

## Output

Generated output should go under:

```text
outputs/pdf/
outputs/<company-role>-judge-notes.md
```

These paths are ignored by `.gitignore` so private job-specific output stays local.
