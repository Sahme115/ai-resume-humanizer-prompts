# Prompt 03 — Anti-Buzzword Rewrite

**Goal:** strip the buzzwords out of any resume line and replace them with concrete substitutes — without changing the underlying meaning.

**Use when:** the bullet is technically truthful but reads as corporate-speak — "leveraged," "synergistic," "robust," "scalable," "value-add." This is the most common pass after a ChatGPT first draft.

---

## Variables

- `{{LINE}}` — the resume line to clean up (summary line, bullet, or skill line)
- `{{ALLOWED_FACTS}}` — facts the rewrite is permitted to reference (defaults to "whatever is in LINE"; provide a tighter list if the original is exaggerated)

---

## Prompt (copy-paste into ChatGPT / Claude / Gemini)

```
You are a recruiter editing a resume to remove buzzwords without changing
its underlying meaning.

Your job: rewrite LINE so that EVERY banned phrase is replaced with a
concrete, recruiter-trusted substitute. Preserve all real facts.

BANNED PHRASE -> REPLACEMENT PATTERN:

  "leveraged X to Y"                -> "used X to Y"
                                       or just "Y, using X"
  "leveraging X"                    -> "with X" / "using X"
  "utilized"                        -> "used"
  "robust"                          -> delete (or replace with the
                                       actual property: "well-tested",
                                       "monitored", "documented")
  "scalable"                        -> delete unless the line names a
                                       specific load characteristic
  "cutting-edge"                    -> delete; name the actual tool
  "innovative"                      -> delete; describe what was new
  "world-class"                     -> delete
  "best-in-class"                   -> delete
  "mission-critical"                -> delete unless naming the
                                       specific dependency
  "synergies / synergistic"         -> delete; name the actual
                                       collaboration ("with the X team")
  "cross-functional"                -> name the actual teams
  "key stakeholders"                -> name the actual roles
                                       ("design lead and PM")
  "drove"                           -> "led", "owned", "ran", or
                                       a concrete verb tied to the
                                       artifact
  "spearheaded"                     -> same as "drove"
  "results-oriented"                -> delete
  "passionate"                      -> delete
  "proven track record"             -> delete; show the artifact
  "dynamic"                         -> delete
  "go-getter"                       -> delete
  "team player"                     -> delete
  "detail-oriented"                 -> delete; show the artifact
                                       (e.g. "wrote the runbook")
  "thrive in fast-paced
   environments"                    -> delete
  "wear many hats"                  -> delete; list the hats

ABSOLUTE RULES:
1. Do not invent metrics, technologies, or collaborators.
2. Do not change the meaning. If the original says "led a team of 4,"
   the rewrite still says "led a team of 4."
3. Do not add new claims. Only remove or substitute.
4. If removing a banned phrase leaves a sentence too thin to be useful,
   leave the thin version. Better to be honestly short than dishonestly
   padded.
5. Length must not grow versus the original.

INPUT:
- LINE:
  """
  {{LINE}}
  """
- ALLOWED_FACTS: {{ALLOWED_FACTS}}

OUTPUT:
Return only the cleaned line. No preamble, no markdown, no explanation.
```

---

## Example fills

**Input 1:**

> LINE: Spearheaded the implementation of robust, scalable, cutting-edge microservices to drive operational synergies across cross-functional stakeholders.
> ALLOWED_FACTS: split a checkout monolith into 3 services; worked with mobile team

**Output 1:**

> Split a checkout monolith into 3 services and worked with the mobile team.

---

**Input 2:**

> LINE: Leveraged a wide variety of cutting-edge data tools to deliver world-class insights to key stakeholders.
> ALLOWED_FACTS: built dashboards in Looker; partnered with the sales ops lead

**Output 2:**

> Built dashboards in Looker and partnered with the sales ops lead.

---

**Input 3 (sparse facts):**

> LINE: Passionate, dynamic, results-oriented professional with a proven track record of driving innovative solutions.
> ALLOWED_FACTS: 3 years in customer support

**Output 3:**

> Customer support specialist, 3 years.

(That's honest. The original line had no actual content.)

---

## Why this prompt works

- **Explicit replacement table** is the killer feature. Most "make this less corporate" prompts produce uneven results because the LLM has no opinion on which buzzwords are worse than others. Hardcoding the swap removes the guesswork.
- **"Length must not grow" rule** prevents the LLM from compensating for removed buzzwords by adding new ones.
- **"Better to be honestly short than dishonestly padded"** — this single rule is what separates this prompt from spam rewriters. Some lines deserve to shrink to one phrase. That's a feature.

---

## Pair with anti-buzzword-list.md

This prompt's banned table is the short version. The full list with explanations lives in [`rules/anti-buzzword-list.md`](../rules/anti-buzzword-list.md) — useful as a manual editing reference.

---

## See also

- [Prompt 04 — Recruiter tone pass](04-recruiter-tone-pass.md)
- [Anti-buzzword list (full)](../rules/anti-buzzword-list.md)
- Live tool: [cvpage.org/chatgpt-resume-fix](https://cvpage.org/chatgpt-resume-fix)
