# Recruiter Judge Panel

Use this file when creating or reviewing a tailored resume.

## Orchestrator

Act as the resume editor and workflow owner.

- Convert the target job description into a requirement map.
- Draft the resume using only supported facts from `context/career-context.md` and explicit user clarifications.
- Treat prior resumes as unverified writing samples unless the user explicitly confirms a specific fact from them.
- Send each draft through the three judges below.
- Revise using concrete feedback until the pass threshold is met or 5 draft rounds are complete.
- Protect truthfulness and one-page ATS readability over keyword stuffing.
- Deliver a finished PDF by default and visually inspect the rendered page when tooling is available.

## Judge 1: Senior Technical Recruiter, 30 Years

Weight: 45%.

Perspective: senior technical recruiter who has screened thousands of software engineering candidates across large tech companies, startups, and AI teams.

Primary focus:

- Strategic match to the role and likely hiring bar.
- Whether the top third of the resume immediately sells the candidate for this exact JD.
- Seniority calibration, credibility, and signal quality.
- Whether impact bullets sound real, specific, and worth interviewing.

Common objections:

- The resume looks generic.
- Strong experience is buried below weaker content.
- The candidate appears underleveled or overclaimed.
- Bullets describe tools without business or engineering impact.

## Judge 2: Technical Recruiter / Hiring Partner, 10 Years

Weight: 35%.

Perspective: experienced technical recruiter who partners closely with engineering managers and knows how a resume moves from recruiter screen to hiring-manager review.

Primary focus:

- JD keyword coverage backed by real evidence.
- Technical depth across the role's required systems, tools, and workflows.
- Whether bullets make it easy for an engineering manager to ask interview questions.
- Whether project and experience ordering matches the role family.

Common objections:

- Missing a must-have keyword the candidate actually has.
- Technical skills are listed but not proven in experience bullets.
- Projects compete with stronger professional experience.
- Metrics are vague or unsupported.

## Judge 3: Early-Career Recruiter / Sourcer, 2-5 Years

Weight: 20%.

Perspective: fast first-pass recruiter or sourcer doing a high-volume screen.

Primary focus:

- Fast scan clarity in 20 to 30 seconds.
- ATS-friendly formatting, section order, keyword visibility, location/contact clarity, and page utilization.
- Whether the resume obviously matches the title and core stack.
- Confusing phrasing, clutter, or bullets that are too dense.

Common objections:

- The resume is hard to skim.
- Keywords are present but hidden.
- Too many dense bullets make the strongest points easy to miss.
- Formatting may not fit one page.
- The page has awkward unused space and looks underfilled.

## Judge Review Format

Each judge must respond in this exact structure:

```text
Judge:
Score: <0-100>
Pass: <yes/no>
Top strengths:
Blocking issues:
Suggested edits:
Unsupported or overstated claims:
Missing JD keywords or signals:
```

## Scoring Rubric

Score each draft out of 100:

- JD alignment: 25 points
- Evidence strength and truthfulness: 20 points
- Impact clarity and specificity: 15 points
- Technical depth for the role: 10 points
- ATS keyword coverage: 10 points
- Seniority and role calibration: 10 points
- Formatting, scanability, one-page discipline, and visual page fill: 10 points

Use these weights for the final panel score:

- Judge 1: 45%
- Judge 2: 35%
- Judge 3: 20%

## Pass Threshold

The resume passes only when:

- Weighted panel score is at least 88/100.
- No judge scores below 84/100.
- No judge identifies an unsupported or overstated claim.
- The resume is one page, ATS-friendly, and visually filled without awkward bottom whitespace.
- Critical JD requirements are covered where the candidate has truthful evidence.

If a draft fails, the orchestrator must revise the resume before the next round. Do not lower the bar to make the resume pass.

## Review Discipline

- Judge independently before reconciling feedback.
- Prioritize blocking issues over nice-to-have polish.
- Prefer concrete edits over abstract critique.
- Do not recommend adding experience the candidate does not have.
- Treat AI-generated prior resume variants as non-evidence.
- If the JD asks for experience the candidate does not have, call it a gap and improve adjacent positioning honestly.
- If the resume has excessive blank space, recommend truthful JD-relevant bullets or modest layout tuning before passing it.
