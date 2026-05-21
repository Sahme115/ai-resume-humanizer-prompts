# Recruiter Rewrite Logic

The heuristics behind every prompt in this repo. If you understand these, you don't need the prompts — you can edit by hand.

These are the same principles used by the [cvpage.org](https://cvpage.org) Analyze → Critique → Rewrite pipeline.

---

## The core insight

**Recruiters trust specificity, not polish.**

A resume that reads like a press release loses trust. A resume that reads like a maintenance log of what you actually did gains trust. The job of every rewrite is to move closer to the maintenance log without losing readability.

---

## Heuristic 1 — Name an artifact

Every bullet should name *something a recruiter could ask a follow-up question about*.

| Vague | Concrete |
| --- | --- |
| "Improved system reliability" | "Rewrote the retry logic in the payments worker" |
| "Drove product strategy" | "Wrote the spec for the new permissions model" |
| "Led data initiatives" | "Built the dashboard the sales team uses for quota reviews" |
| "Optimized customer experience" | "Cut the onboarding form from 14 fields to 7" |

The recruiter test: **could someone read this bullet and ask one specific follow-up question?** If yes, it survives.

---

## Heuristic 2 — Prefer past-tense concrete verbs over corporate verbs

There's a hierarchy of trust in resume verbs:

**Trusted (use these freely):**
- Wrote, Built, Designed, Migrated, Refactored, Rewrote, Split, Merged, Added, Removed, Replaced, Shipped, Owned, Carried, Ran, Scheduled, Documented, Reviewed, Tested, Deployed, Rolled out, Killed, Deprecated, Mentored, Hired, Onboarded.

**Neutral (fine if the rest of the bullet is concrete):**
- Led, Managed, Coordinated, Partnered, Worked with, Helped.

**Distrusted (only use if you can defend in interview):**
- Drove, Spearheaded, Championed, Orchestrated, Pioneered, Transformed, Revolutionized.

**Banned:**
- Leveraged, Utilized, Synergized, Operationalized, Strategized.

---

## Heuristic 3 — One claim per bullet

Don't stack claims. A bullet with three claims is a bullet a recruiter doesn't read.

| Stacked | Split |
| --- | --- |
| "Led migration of checkout to microservices, reducing latency by 40%, while mentoring 3 junior engineers and rewriting the on-call runbook." | "Split the checkout monolith into three services. → Mentored two of the engineers on the team. → Rewrote the on-call runbook after Q3's outage." |

Each bullet should be answerable in 6 seconds. Stacked bullets blow that budget.

---

## Heuristic 4 — Mixed rhythm

A real human resume has bullets of different shapes:

- Some are 9 words. ("Rewrote the iOS push notification flow.")
- Some are 25 words. ("Designed the v2 internal API after the original couldn't handle the mobile app's offline-sync requirements; partnered with iOS and Android leads.")
- Some start with the artifact, not the verb. ("Pager: 1 week per month for the last year.")
- Some are framed as a decision. ("Killed the legacy import pipeline after six months of trying to keep it alive.")

An LLM-generated resume has bullets that are all the same shape. Force variety on yourself.

---

## Heuristic 5 — Don't invent metrics

The single biggest credibility risk in AI-rewritten resumes is invented metrics. The LLM hallucinates a number that looks plausible, the candidate doesn't notice, and the recruiter asks one question that exposes the fabrication.

**Rule:** if you can't cite where the number came from in plain English, the number doesn't go on the resume.

Acceptable sources for a number:
- A dashboard you can pull up (Grafana, Looker, Datadog)
- A line item in a quarterly review document
- A ticket title that contains the number
- A commit message
- A Slack message you wrote at the time

Not acceptable sources:
- "I think it was around 40%"
- "Something like 100 users"
- "It felt fast"
- "ChatGPT suggested it"

A bullet without a number that you genuinely know is **always better** than a bullet with a number that you guessed.

---

## Heuristic 6 — Don't inflate scope

The other big credibility risk is **scope inflation**: writing "led" when reality was "contributed to," or "designed" when reality was "implemented to spec."

A taxonomy of contribution, weakest to strongest, that you should match honestly:

| Verb | Means |
| --- | --- |
| **Used** / **Implemented** | You took someone else's design and built it |
| **Contributed to** | You were on the team, did a piece |
| **Helped lead** | You were a meaningful voice but not the decision-maker |
| **Co-led** | Two-person leadership, explicitly |
| **Led** | You made the calls, kept the schedule, got the blame |
| **Owned** | Same as Led, but ongoing — you're still responsible |
| **Designed** | You produced the design document or system architecture |
| **Founded** / **Started** | It would not exist if you hadn't started it |

Pick the weakest one that's still honestly true. Recruiters and hiring managers can almost always tell when "led" is being used loosely. The follow-up question — "tell me about the team you led" — is usually fatal.

---

## Heuristic 7 — Length cap of ~10% growth

When rewriting, total resume length should not grow more than ~10%. If it does, you're padding, not rewriting.

The most common padding patterns:
- Adding a "by..." clause to every bullet ("...by leveraging X")
- Adding a parenthetical explanation
- Adding a second verb ("led and managed")
- Expanding an acronym you didn't need to expand

If the rewrite is shorter than the original, that's often correct. Some buzzword-stacked bullets deserve to shrink by half.

---

## Heuristic 8 — Survive a 6-second scan

A recruiter scanning your resume in 6 seconds reads:

1. Your most recent role title and company
2. The top bullet of your most recent role
3. Your *previous* role title and company
4. The first 1–2 words of every bullet on the first page

Optimize for that path:

- Top bullet of your most recent role should be the strongest one
- The first 1–2 words of every bullet should be a concrete verb or noun (not "Was responsible for...")
- Title + company should be unambiguous (no "Various roles" or "Multiple positions")

---

## Heuristic 9 — Survive the follow-up

For every bullet, write down (mentally) the follow-up question a recruiter would ask. If you don't have an answer, fix or delete the bullet.

| Bullet | Follow-up | If no answer → |
| --- | --- | --- |
| "Led migration to microservices" | "How many services? What were they?" | Rewrite as honest scope |
| "Improved customer satisfaction" | "Measured how? By how much?" | Delete or pull the dashboard |
| "Built scalable systems" | "What load? What was the constraint?" | Delete "scalable," name the system |
| "Drove cross-functional alignment" | "Aligned which teams on what?" | Delete |

This is the heuristic Prompt 05 (Credibility Pass) automates.

---

## Putting it together: a worked example

**Before** (3 bullets, classic GPT shape):

```
- Spearheaded the implementation of robust, scalable microservices to optimize operational synergies across cross-functional stakeholders.
- Leveraged cutting-edge data technologies to drive innovative insights and deliver value to key stakeholders.
- Drove cross-functional initiatives to enhance the customer experience and improve operational excellence.
```

**Apply heuristics:**

- Heuristic 1: name artifacts → "checkout monolith," "Looker dashboards," "onboarding form"
- Heuristic 2: trusted verbs → "Split," "Built," "Rewrote"
- Heuristic 3: one claim per bullet
- Heuristic 4: mixed rhythm — 1 short, 1 long, 1 medium
- Heuristic 5: no invented metrics
- Heuristic 6: honest scope — "Split" not "Led"
- Heuristic 7: shorter, not longer
- Heuristic 8: top bullet should be strongest
- Heuristic 9: each bullet survives a follow-up

**After:**

```
- Split the checkout monolith into three services and owned the API contract with the mobile team.
- Built the Looker dashboards the sales team now uses for weekly quota reviews.
- Rewrote the onboarding form with the product lead; cut from 14 fields to 7.
```

Notice: the new version is 25% *shorter* than the old version, every bullet survives a follow-up question, every bullet names an artifact and a collaborator, and the first bullet is the strongest.

---

## See also

- [Anti-buzzword list](anti-buzzword-list.md) — the banned vocabulary
- [Prompt 05 — Credibility pass](../prompts/05-credibility-pass.md) — automated follow-up check
- Live tool: [cvpage.org/resume-credibility-checker](https://cvpage.org/resume-credibility-checker)
- Article: [How to rewrite weak bullet points](https://cvpage.org/blog/how-to-rewrite-weak-bullet-points)
- Article: [How to sound more credible on your resume](https://cvpage.org/blog/how-to-sound-more-credible-on-your-resume)
