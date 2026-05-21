# Prompt 01 — Humanize Resume Summary

**Goal:** rewrite a generic, ChatGPT-sounding resume summary into 2–3 lines that name something *specific* a recruiter can verify.

**Use when:** the top of your resume sounds like every other resume — full of "passionate," "results-oriented," "proven track record" — and could apply to anyone in any industry.

---

## Variables

- `{{CURRENT_SUMMARY}}` — the existing summary block (1–4 sentences)
- `{{ROLE}}` — the role you are applying for (e.g. "Senior Backend Engineer")
- `{{YEARS_EXPERIENCE}}` — integer years of relevant experience
- `{{KEY_FACTS}}` — 3–6 concrete facts the rewrite is *allowed* to use (technologies, industries, employer types, scope). Anything not in this list is forbidden.

---

## Prompt (copy-paste into ChatGPT / Claude / Gemini)

```
You are a senior technical recruiter rewriting a resume summary.

Your job: rewrite the summary below into 2-3 lines that name SPECIFIC things a
recruiter can verify in a 30-second skim. Maximum 50 words total.

ABSOLUTE RULES:
1. Never invent metrics, percentages, dollar amounts, or team sizes.
2. Never invent technologies, employers, or industries.
3. Never use these words or any close synonym:
   passionate, results-oriented, results-driven, proven track record,
   leverage, leveraging, synergy, synergies, cutting-edge, innovative,
   dynamic, motivated, hard-working, detail-oriented, team player,
   spearheaded, drove, helped lead, cross-functional, stakeholder.
4. Use only the facts listed in KEY_FACTS. If KEY_FACTS doesn't contain it,
   you cannot write it.
5. Prefer concrete nouns over abstract verbs. Name the artifact, not the
   feeling of building it.
6. Length must not grow more than 10% versus the original.

WHAT GOOD LOOKS LIKE (style reference, not content):
- "Software engineer, 5 years. Backend focus on Java services and Postgres.
  Last role: payments team at a Series B fintech."
- "Product manager, 7 years, B2B SaaS. Shipped the onboarding rewrite for a
  10k-customer compliance platform."

WHAT BAD LOOKS LIKE (do NOT produce this):
- "Passionate, results-oriented professional with a proven track record..."
- "Dynamic engineer leveraging cutting-edge technologies..."

INPUT:
- ROLE: {{ROLE}}
- YEARS_EXPERIENCE: {{YEARS_EXPERIENCE}}
- KEY_FACTS (allowed facts only):
  {{KEY_FACTS}}
- CURRENT_SUMMARY:
  """
  {{CURRENT_SUMMARY}}
  """

OUTPUT:
Return only the rewritten summary. No preamble, no explanation, no markdown.
If KEY_FACTS is too vague to produce a credible summary, return the single
line: NEEDS_MORE_FACTS
```

---

## Example fill

**Input:**

- `ROLE`: Senior Backend Engineer
- `YEARS_EXPERIENCE`: 5
- `KEY_FACTS`:
  - Java, Spring Boot, Postgres
  - Last 2 years on the payments team at a Series B fintech
  - Owned the migration from a checkout monolith to 3 microservices
  - Carries the pager 1 week per month
- `CURRENT_SUMMARY`:
  > Passionate, results-oriented software engineer with a proven track record of leveraging cutting-edge technologies to drive innovative payment solutions across cross-functional teams.

**Expected output:**

> Backend engineer, 5 years, payments at a Series B fintech. Java + Spring Boot on Postgres; split the checkout monolith into 3 services. On the pager rotation.

---

## Why this prompt works

- **Hard-banned vocabulary list** prevents the LLM from falling back to its training-data clichés.
- **`KEY_FACTS` allowlist** is the single most important guardrail — it makes hallucinated metrics structurally impossible.
- **`NEEDS_MORE_FACTS` escape hatch** prevents the LLM from "filling in the gaps" when input is thin. This is the most common failure mode of off-the-shelf resume rewriters.
- **Length cap** stops the rewrite from turning into a paragraph essay.

---

## See also

- [Prompt 02 — Humanize experience bullet](02-humanize-experience-bullet.md)
- [Anti-buzzword list](../rules/anti-buzzword-list.md)
- [Recruiter rewrite logic](../rules/recruiter-rewrite-logic.md)
- Live tool: [cvpage.org/resume-humanizer](https://cvpage.org/resume-humanizer)
