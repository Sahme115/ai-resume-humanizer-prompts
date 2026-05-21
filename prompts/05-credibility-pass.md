# Prompt 05 — Credibility Pass

**Goal:** the final safety net. Run this prompt over the *completed* resume to flag invented metrics, fabricated claims, scope inflation, and lines that won't survive an interview question.

**Use when:** the resume is fully rewritten and you're about to submit it. This is the **"would I get caught?"** check.

---

## What this prompt does (and does NOT do)

This is a **detection prompt**, not a rewriting prompt. It returns a list of flags, not a new resume. You then decide what to fix.

Designed to catch four failure modes:

1. **Invented metrics** — numbers that look concrete but have no source
2. **Scope inflation** — "led" when reality was "contributed to"
3. **Phantom artifacts** — a project or system named that the candidate didn't actually own
4. **Unsurvivable claims** — bullets that collapse the moment a recruiter asks one follow-up

---

## Variables

- `{{RESUME_TEXT}}` — the full resume text after passes 01–04
- `{{GROUND_TRUTH}}` — a candid list of what the candidate *actually* did. **The user writes this in plain English, off-resume.** Example:
  ```
  - Was on the payments team for 18 months, junior eng for the first 6.
  - Did not lead the monolith split — was one of 3 engineers; the staff eng led it. I owned the orders service.
  - The 47% latency drop in the original draft was my guess; never measured.
  - On-call rotation is real: 1 week / month for the last year.
  ```

---

## Prompt (copy-paste into ChatGPT / Claude / Gemini)

```
You are a senior recruiter doing a credibility audit on a resume before
the candidate submits it. You have ground-truth notes from the candidate
about what they actually did.

Your job: go bullet-by-bullet through RESUME_TEXT and flag every claim
that fails ANY of these four checks. Do NOT rewrite. Only flag.

CHECK 1 - INVENTED METRIC
A claim contains a number (%, $, x, count) and that exact number is
NOT supported by GROUND_TRUTH.
Example flag:
  "Increased conversion by 47%" -> INVENTED METRIC (47% not in
  GROUND_TRUTH).

CHECK 2 - SCOPE INFLATION
The claim uses an ownership verb ("led", "owned", "designed", "drove",
"architected") but GROUND_TRUTH says the candidate contributed without
owning.
Example flag:
  "Led the migration of the checkout monolith" -> SCOPE INFLATION
  (GROUND_TRUTH says candidate was one of 3 engs, did not lead).

CHECK 3 - PHANTOM ARTIFACT
The claim names a project, system, tool, or initiative that does not
appear anywhere in GROUND_TRUTH.
Example flag:
  "Built the v2 analytics platform" -> PHANTOM ARTIFACT (no v2
  analytics platform in GROUND_TRUTH).

CHECK 4 - UNSURVIVABLE CLAIM
The claim is so vague that it would collapse under one follow-up
question ("which feature? what was the metric? when?"). Even if
GROUND_TRUTH supports it loosely, a recruiter probe would expose it.
Example flag:
  "Drove key product initiatives across the organization."
  -> UNSURVIVABLE CLAIM (no concrete feature, no recruiter-askable
  noun).

ABSOLUTE RULES:
1. Do not rewrite anything. Output flags only.
2. If a bullet is fine, do not list it. Silence = approved.
3. Be specific. Always quote the offending bullet verbatim.
4. Do not invent new ground truth. If you are uncertain, prefer
   to flag (false positives are cheaper than a missed lie).

INPUT:
- GROUND_TRUTH (candidate-written, off-resume):
  """
  {{GROUND_TRUTH}}
  """
- RESUME_TEXT (the full resume after rewriting):
  """
  {{RESUME_TEXT}}
  """

OUTPUT FORMAT:

INVENTED METRICS:
- "<bullet verbatim>" — <which number is unsupported, and why>

SCOPE INFLATION:
- "<bullet verbatim>" — <which verb is too strong, and what GROUND_TRUTH
  actually says>

PHANTOM ARTIFACTS:
- "<bullet verbatim>" — <which artifact is unsupported>

UNSURVIVABLE CLAIMS:
- "<bullet verbatim>" — <what follow-up question would expose it>

SUMMARY:
<one paragraph, plain English, on overall credibility risk>

If a section has no flags, write "None." under it.
```

---

## Example fill

**Input:**

- `GROUND_TRUTH`:
  ```
  - Backend engineer 2 years, junior the first 18 months.
  - Was on the payments team. Did NOT lead the monolith split — was one of 3 engs. The staff eng led it. I owned the orders service.
  - On-call: 1 week / month for the last year. Real.
  - "47% latency drop" was my guess. Never measured.
  - "Saved $200k" was made up.
  ```

- `RESUME_TEXT`:
  ```
  - Led the migration of the checkout monolith to a microservices architecture, reducing latency by 47%.
  - Owned the orders service end-to-end, partnered with the platform team.
  - Carried the pager 1 week per month for the last year.
  - Architected the v2 fraud detection pipeline, saving $200k in operational costs.
  ```

**Expected output:**

```
INVENTED METRICS:
- "Led the migration of the checkout monolith to a microservices
  architecture, reducing latency by 47%." — 47% is not supported by
  GROUND_TRUTH; candidate admits it was a guess and was never measured.
- "Architected the v2 fraud detection pipeline, saving $200k in
  operational costs." — $200k is not supported by GROUND_TRUTH; candidate
  admits it was made up.

SCOPE INFLATION:
- "Led the migration of the checkout monolith to a microservices
  architecture..." — verb "Led" is too strong. GROUND_TRUTH says the
  staff eng led it and the candidate was one of three engineers on it.

PHANTOM ARTIFACTS:
- "Architected the v2 fraud detection pipeline, saving $200k in
  operational costs." — no "fraud detection pipeline" appears in
  GROUND_TRUTH at all.

UNSURVIVABLE CLAIMS:
None.

SUMMARY:
Significant credibility risk. Two of four bullets contain invented
metrics and one names an artifact the candidate did not work on.
Recommend rewriting bullet #1 as "Contributed to the checkout monolith
split as one of three engineers; owned the orders service." Delete
bullet #4 entirely or rewrite based on a real project.
```

---

## Why this prompt works

- **`GROUND_TRUTH` slot is the entire mechanism.** Most credibility-check prompts fail because they have no allowlist — so the LLM hallucinates that fabricated content is fine. Hardcoding ground truth flips the burden of proof.
- **Four named failure modes with examples** prevents the LLM from collapsing all flags into one fuzzy category.
- **"Silence = approved"** keeps the output focused. The model doesn't waste tokens describing what's fine.
- **"Prefer to flag" rule** biases toward false positives, which is correct: a flagged-then-cleared bullet costs the candidate nothing; a missed lie costs them an interview.

---

## When to run this

Run this prompt **once, at the very end**, after Prompts 01–04. If you re-edit after the credibility pass, run it again.

This prompt is also the most powerful **standalone audit** — even if you don't use Prompts 01–04, you can run this against any existing resume to find inflation risks.

---

## See also

- [Prompt 04 — Recruiter tone pass](04-recruiter-tone-pass.md)
- [Recruiter rewrite logic](../rules/recruiter-rewrite-logic.md)
- Live tool: [cvpage.org/resume-credibility-checker](https://cvpage.org/resume-credibility-checker)
- Article: [Resume credibility signals](https://cvpage.org/blog/resume-credibility-signals)
- Article: [How recruiters spot fake resumes](https://cvpage.org/blog/how-recruiters-spot-fake-resumes)
