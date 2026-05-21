# Before / After — Software Engineering

Paired examples for backend, frontend, and platform engineering roles. Each example shows the ChatGPT-default output, the humanized version, and a short explanation of what changed and why.

---

## Example 1 — Backend bullet, monolith split

**Before (ChatGPT default):**

> Spearheaded the implementation of a robust, scalable microservices architecture, driving operational excellence and optimizing system performance for cross-functional stakeholders.

**After:**

> Split the checkout monolith into three services (orders, payments, fulfillment); owned the API contract with the mobile team.

**What changed:**

- "Spearheaded" → "Split." Honest verb, concrete action.
- Removed "robust," "scalable," "operational excellence," "cross-functional stakeholders."
- Named the three services. A recruiter can now ask "what were the orders-service boundaries?"
- Named the mobile team as the real collaborator.
- Length: 28 words → 21 words.

---

## Example 2 — Backend summary

**Before:**

> Highly motivated and results-driven software engineer with a proven track record of leveraging cutting-edge technologies to deliver innovative, scalable solutions in dynamic, fast-paced environments.

**After:**

> Backend engineer, 5 years. Java + Spring Boot on Postgres. Last 2 years on the payments team at a Series B fintech.

**What changed:**

- Removed every adjective in the original (zero of them survived the rewrite).
- Named the actual stack and the actual industry.
- Length: 26 words → 21 words.
- The new version is verifiable on LinkedIn. The old version is unverifiable everywhere.

---

## Example 3 — Frontend bullet

**Before:**

> Leveraged React and other modern frontend frameworks to deliver world-class user experiences across multiple high-impact product surfaces.

**After:**

> Rewrote the dashboard's table view in React; replaced the legacy Backbone code path used by 40k weekly active users.

**What changed:**

- "Leveraged React" → "Rewrote ... in React." The verb is now tied to a specific artifact.
- "Other modern frontend frameworks" — deleted. (You either used them or you didn't. Vague references hurt credibility.)
- "World-class user experiences" → named the actual screen (the dashboard's table view).
- The 40k user count is acceptable *only* if the candidate can pull up the analytics dashboard. If not, drop it.

---

## Example 4 — Platform / DevOps bullet

**Before:**

> Drove the optimization of CI/CD pipelines, resulting in significantly reduced deployment times and enhanced overall engineering velocity across the organization.

**After:**

> Cut CI from 22 minutes to 7 by parallelizing the integration test suite. Wrote the runbook the rest of the platform team adopted.

**What changed:**

- "Significantly reduced" → "22 minutes to 7" (acceptable *only* if true — verifiable against the CI dashboard).
- "Enhanced overall engineering velocity" → deleted; replaced with the concrete artifact (the runbook).
- "Drove" → "Cut" + "Wrote."
- Two-claim structure replaced the one mega-claim — but each is independently verifiable.

---

## Example 5 — Junior engineer bullet (the most-faked role)

Junior engineers are most tempted to inflate, because their actual scope is genuinely small. Don't inflate. Concrete is better than impressive.

**Before:**

> Played a key role in driving the development of innovative, scalable solutions while collaborating with cross-functional teams to deliver impactful business outcomes.

**After:**

> Implemented the email verification flow as part of the auth team's Q2 epic; wrote the integration tests for it.

**What changed:**

- "Played a key role" → "Implemented." A junior engineer implementing one flow is a real, respectable thing.
- "Driving development" → named the actual feature (email verification).
- "Cross-functional teams" → "the auth team" (the team you were actually on).
- The candidate now has something they can talk about in interview for 10 minutes.

---

## Example 6 — Senior / staff bullet (resist the "transformed" temptation)

Senior engineers often inflate via verbs like "transformed," "architected," "revolutionized." Recruiters know these verbs.

**Before:**

> Architected and transformed the legacy data infrastructure into a modern, scalable, cloud-native platform that revolutionized engineering productivity.

**After:**

> Designed the migration from on-prem MySQL to Aurora, ran it over three releases with the data team. Survived two production incidents during cutover.

**What changed:**

- "Architected and transformed" → "Designed the migration." More accurate, less inflated.
- Named the actual systems (on-prem MySQL → Aurora).
- "Revolutionized engineering productivity" → deleted.
- Added "Survived two production incidents during cutover" — this is the kind of *unflattering specific* detail that recruiters massively trust. If you can describe a thing that went wrong on your watch, you sound like you actually did it.

---

## Pattern summary for engineering

The single most powerful move for engineering resumes is **naming the system**. Every other heuristic is downstream of that.

- Don't say "improved performance." Say "rewrote the N+1 query in the orders endpoint."
- Don't say "led architecture." Say "wrote the design doc for the v2 events pipeline."
- Don't say "scalable systems." Say "the system that handled the Black Friday spike."

A backend engineer naming Postgres + Redis + the specific service they own is more credible than one claiming to have transformed the data architecture.

---

## See also

- [Example 02 — Product management](02-product-management.md)
- [Anti-buzzword list](../../rules/anti-buzzword-list.md)
- [Prompt 02 — Humanize experience bullet](../../prompts/02-humanize-experience-bullet.md)
- Live tool: [cvpage.org/resume-humanizer](https://cvpage.org/resume-humanizer)
