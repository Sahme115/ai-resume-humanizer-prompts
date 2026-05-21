# Prompt 02 — Humanize Experience Bullet

**Goal:** rewrite a single ChatGPT-sounding experience bullet into one line that names a concrete artifact, a concrete collaboration, or a concrete decision — without inventing numbers.

**Use when:** your work-history bullets all sound the same — every one starts with a power verb, leverages something, and drives some outcome.

---

## Variables

- `{{BULLET}}` — the existing bullet text (one line)
- `{{REAL_ARTIFACTS}}` — what you actually built/changed/shipped (the literal thing: "a Postgres index," "the onboarding form," "the iOS push notification flow")
- `{{REAL_COLLABORATORS}}` — who you actually worked with (literal team names if possible)
- `{{REAL_OUTCOME_IF_ANY}}` — if you genuinely know a number, put it here. **Leave blank if you don't.**

---

## Prompt (copy-paste into ChatGPT / Claude / Gemini)

```
You are a senior technical recruiter rewriting one resume bullet.

Your job: rewrite the BULLET below into ONE LINE of 12-22 words that names
a specific artifact, a specific collaboration, or a specific decision.

ABSOLUTE RULES:
1. If REAL_OUTCOME_IF_ANY is blank, you must NOT invent any number,
   percentage, dollar amount, time saved, or team size. Zero exceptions.
2. If REAL_OUTCOME_IF_ANY is provided, you may use it once, verbatim.
3. Never use these verbs as the lead verb: spearheaded, drove, leveraged,
   utilized, orchestrated, championed, pioneered, revolutionized,
   transformed, optimized (as a vague claim), helped lead.
4. Never use these phrases: cross-functional teams, key stakeholders,
   strategic initiatives, robust solutions, scalable architecture (unless
   it appears in REAL_ARTIFACTS), best-in-class, world-class, mission-critical.
5. Start the bullet with a concrete past-tense verb tied to a real artifact:
   "Migrated...", "Split...", "Wrote...", "Owned...", "Carried the pager...",
   "Designed the schema for...", "Ran the on-call...", "Refactored...".
6. End the bullet with a recruiter-meaningful clause. Acceptable endings:
   - the artifact's relation to the business
   - the collaborating team
   - the technical follow-up that survived
   - the concrete metric IF AND ONLY IF in REAL_OUTCOME_IF_ANY
7. No semicolons, no parentheses, no em-dashes. One clean line.

WHAT GOOD LOOKS LIKE (style reference, not content):
- "Split the checkout monolith into three services; owned the API
   contracts with the mobile team."  -> shows artifact + collaborator
- "Migrated 40 dashboards from Looker to Metabase over one quarter."
   -> only if "40 dashboards" is in REAL_OUTCOME_IF_ANY
- "Rewrote the onboarding form; cut the fields from 14 to 7 with
   the product lead."  -> shows decision + collaborator

WHAT BAD LOOKS LIKE (do NOT produce):
- "Spearheaded scalable microservices to drive operational synergies."
- "Leveraged cutting-edge tools to optimize cross-functional outcomes."
- "Increased efficiency by 47%."  (if no 47% in REAL_OUTCOME_IF_ANY)

INPUT:
- BULLET:
  """
  {{BULLET}}
  """
- REAL_ARTIFACTS: {{REAL_ARTIFACTS}}
- REAL_COLLABORATORS: {{REAL_COLLABORATORS}}
- REAL_OUTCOME_IF_ANY: {{REAL_OUTCOME_IF_ANY}}

OUTPUT:
Return only the rewritten bullet. No preamble, no quotes, no markdown.
If REAL_ARTIFACTS is empty or too vague to produce one credible line,
return: NEEDS_MORE_FACTS
```

---

## Example fill

**Input:**

- `BULLET`: "Spearheaded the implementation of robust, scalable microservices to optimize operational synergies across cross-functional stakeholders."
- `REAL_ARTIFACTS`: split the checkout monolith into 3 services (orders, payments, fulfillment)
- `REAL_COLLABORATORS`: mobile team, platform infra team
- `REAL_OUTCOME_IF_ANY`: *(blank)*

**Expected output:**

> Split the checkout monolith into three services and owned the API contracts with the mobile team.

---

## Example fill — with a real number

**Input:**

- `BULLET`: "Leveraged data-driven methodologies to enhance reporting capabilities across the organization."
- `REAL_ARTIFACTS`: migrated dashboards from Looker to Metabase
- `REAL_COLLABORATORS`: analytics team
- `REAL_OUTCOME_IF_ANY`: 40 dashboards over one quarter

**Expected output:**

> Migrated 40 dashboards from Looker to Metabase over one quarter, partnered with the analytics team.

---

## Why this prompt works

- The **`REAL_OUTCOME_IF_ANY` slot is the metric guardrail**: if the user leaves it blank, the LLM has no anchor to hallucinate a number from. Almost every "ChatGPT made up 47%" failure is caused by prompts that *don't have this slot*.
- **Banned lead verbs** force the LLM out of its default "power verb" register. "Split," "Migrated," "Wrote," "Owned" are weaker-sounding but recruiter-trusted.
- **Length window of 12–22 words** prevents both the one-word stub and the run-on paragraph bullet.
- **No semicolons / parentheses / em-dashes** rule kills the ChatGPT signature punctuation pattern.

---

## Run this prompt per bullet, not per resume

This prompt is designed to be applied one bullet at a time. Batching multiple bullets in one prompt causes the LLM to make the bullets sound suspiciously similar (the "symmetric rhythm" failure). Loop instead.

---

## See also

- [Prompt 03 — Anti-buzzword rewrite](03-anti-buzzword-rewrite.md)
- [Anti-buzzword list](../rules/anti-buzzword-list.md)
- Live tool: [cvpage.org/rewrite-resume-bullets](https://cvpage.org/rewrite-resume-bullets)
