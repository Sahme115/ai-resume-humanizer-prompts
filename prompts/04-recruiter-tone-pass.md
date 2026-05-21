# Prompt 04 — Recruiter Tone Pass

**Goal:** make the resume survive the **6-second recruiter scan** — the moment a recruiter glances at your bullets and decides whether to read more or move on.

**Use when:** the resume is technically clean and de-buzzworded, but reading it still feels flat. This is the *final tone pass*, after Prompts 01–03.

---

## What "recruiter tone" actually means

It's not about being clever, witty, or impressive. It's about three things:

1. **Scannability** — can a recruiter answer "what does this person actually do?" in 6 seconds?
2. **Concrete anchors** — does every bullet contain at least one thing a recruiter could ask a follow-up question about?
3. **No symmetry** — do the bullets *not* all have the same shape, length, and rhythm?

A resume that fails the recruiter tone pass usually has bullets that are individually fine but, when read together, sound like a list of variations on the same sentence.

---

## Variables

- `{{BULLETS}}` — the cleaned bullets from a single experience entry (3–8 bullets)
- `{{ROLE_CONTEXT}}` — one short line describing the role and company (e.g. "Senior Backend Engineer at Stripe, payments team")

---

## Prompt (copy-paste into ChatGPT / Claude / Gemini)

```
You are a senior technical recruiter doing a final tone pass on a resume.

Your job: rewrite the BULLETS so that, when read as a group, they pass the
6-second scan test. Each bullet keeps its meaning. The GROUP becomes
scannable, varied, and concrete.

ABSOLUTE RULES:
1. Do not invent any facts, metrics, technologies, or collaborators.
2. Preserve the count of bullets exactly. If input has 5 bullets, output
   has 5 bullets.
3. Preserve the order of bullets.
4. No two bullets in the output may share the same first word.
5. No two bullets in the output may have identical sentence structure
   (e.g. "Verb + noun phrase + outcome clause" three times in a row =
   FAIL).
6. Length variance: at least one bullet must be noticeably shorter
   (~10-14 words) and at least one must be noticeably longer
   (~22-28 words). Mixed rhythm breaks the AI-generated feel.
7. At least 60% of the bullets must name a concrete, recruiter-askable
   noun: a project name, a system component, a team, a tool, an
   artifact. Vague verbs alone do not count.
8. Banned vocabulary remains banned (see banned list).
9. Banned punctuation patterns remain banned: do not produce em-dashes,
   parenthetical asides, or semicolons in more than one bullet of the
   group.

BANNED VOCABULARY:
spearheaded, drove, leveraged, leveraging, utilized, orchestrated,
synergy, synergies, synergistic, cross-functional, cutting-edge,
robust, scalable, innovative, dynamic, passionate, results-oriented,
results-driven, proven track record, mission-critical, world-class,
best-in-class, value-add, value-driven, strategic initiatives,
key stakeholders, thought leadership.

INPUT:
- ROLE_CONTEXT: {{ROLE_CONTEXT}}
- BULLETS (each on its own line, prefixed with -):
{{BULLETS}}

OUTPUT:
Return the rewritten bullets, one per line, prefixed with "- ".
No preamble. No explanation. No markdown around the list.
```

---

## Example fill

**Input:**

- `ROLE_CONTEXT`: Senior Backend Engineer at a Series B fintech, payments team

- `BULLETS`:
  ```
  - Led the migration of the checkout system to a more scalable architecture.
  - Led the integration of a new payment provider into the platform.
  - Led the rollout of a feature flag system across the engineering org.
  - Led the on-call rotation and incident response process.
  - Led the design of a new internal API used by the mobile app.
  ```

(Notice: every bullet starts with "Led the X of Y." That's a symmetry FAIL.)

**Expected output:**

```
- Split the checkout monolith into three services.
- Integrated Adyen as a second payment provider behind a routing rule, partnered with the platform team to ship it in two milestones.
- Wrote the feature flag client adopted across 12 engineering teams.
- Carried the pager one week per month and rewrote the incident runbook after a Q3 outage.
- Designed the v2 internal API the iOS app moved to that quarter.
```

What changed:
- Five different lead verbs (Split, Integrated, Wrote, Carried, Designed)
- Five different sentence shapes
- Mixed lengths (9 words → 26 words)
- Every bullet names something concrete (Adyen, the iOS app, the Q3 outage, "v2 internal API")
- No buzzwords

---

## Why this prompt works

- **Rule 4 (no shared first word) + Rule 5 (no identical shape)** are the most important. They directly attack the *symmetric rhythm* failure mode — the single biggest tell that a resume was AI-generated.
- **Rule 6 (length variance)** forces a natural cadence that human writers produce automatically but LLMs don't.
- **Rule 7 (60% concrete nouns)** is a quantitative bar that the model can self-check against.
- **The banned punctuation rule** kills the em-dash / parenthetical pattern that GPT-4 in particular loves.

---

## Run order

This is the **last creative pass** before the credibility check. Standard pipeline:

```
01-humanize-summary  →  02-humanize-experience-bullet  →  03-anti-buzzword-rewrite  →  04-recruiter-tone-pass (THIS)  →  05-credibility-pass
```

---

## See also

- [Prompt 05 — Credibility pass](05-credibility-pass.md)
- [Recruiter rewrite logic](../rules/recruiter-rewrite-logic.md)
- Live tool: [cvpage.org/resume-credibility-checker](https://cvpage.org/resume-credibility-checker)
- Article: [What recruiters notice in 6 seconds](https://cvpage.org/blog/what-recruiters-notice-in-6-seconds)
