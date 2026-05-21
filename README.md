# AI Resume Humanizer Prompts

> Prompts that rewrite robotic, ChatGPT-sounding resume text into clear, recruiter-friendly language — **without inventing metrics or fabricating achievements**.

A reusable prompt library for fixing the most common failure modes of AI-generated resumes: buzzword stacks, symmetrical bullet rhythm, vague ownership, and summary lines that fit any role in any industry.

These prompts work with **ChatGPT (GPT-4 / GPT-4o)**, **Claude (3.5 Sonnet / Opus)**, and **Gemini (1.5 / 2.0 Pro)**. They are the same heuristics used in production by [cvpage.org](https://cvpage.org) — open-sourced here so you can adapt them yourself.

## Downloads

- [Anti-buzzword blacklist (PDF)](downloads/anti-buzzword-blacklist.pdf) — printable Tier 1–5 reference
- [Anti-buzzword blacklist (Markdown source)](downloads/anti-buzzword-blacklist.md)

## Live tool preview

The same logic in this repo powers [cvpage.org](https://cvpage.org):

![Homepage — Fix Resumes That Sound AI-Generated](screenshots/homepage-hero.png)

![Resume Humanizer — paste-and-fix workflow](screenshots/humanizer-empty.png)

| Tool | Screenshot |
| --- | --- |
| ChatGPT Resume Fix | ![chatgpt resume fix](screenshots/chatgpt-fix.png) |
| Bullet Rewriter | ![bullet rewriter](screenshots/bullet-rewriter.png) |
| Resume Sounds AI-Generated guide | ![ai-generated landing page](screenshots/ai-generated-detail.png) |

---

## Why most AI resume rewrites fail

If you've ever pasted a bullet into ChatGPT and asked "make this sound more professional," you got something like this:

> Spearheaded the implementation of robust, scalable microservices to optimize operational synergies across cross-functional stakeholders.

That sentence has zero recruiter value. It's symmetrical, jargon-stacked, and survives no follow-up question. Recruiters scan it for six seconds and skip.

The prompts in this repo were designed against five concrete failure modes:

1. **Buzzword stacks** — "leveraged synergistic solutions"
2. **Symmetric rhythm** — every bullet starts with the same verb shape and ends in a colorless impact clause
3. **Vague ownership** — "drove," "spearheaded," "helped lead" with no concrete artifact
4. **Universal summaries** — phrases that could apply to a marketer, an engineer, or a barista
5. **Invented metrics** — "increased efficiency by 47%" with no source

Each prompt below targets at least one of those.

---

## Hero examples

### 1. Summary (before → after)

**Before (ChatGPT default):**

> Passionate, results-oriented professional with a proven track record of leveraging cutting-edge technologies to drive innovative solutions and deliver exceptional value across cross-functional teams.

**After (humanizer prompt applied):**

> Software engineer, 5 years. Backend focus on Java services and Postgres. Last role: payments team at a Series B fintech.

What changed: the new line **names something specific** (Java, Postgres, payments, Series B) that a recruiter can verify and ask about. No invented numbers.

---

### 2. Experience bullet (before → after)

**Before:**

> Spearheaded the implementation of robust, scalable microservices to optimize operational synergies across cross-functional stakeholders.

**After:**

> Split the checkout monolith into three services; owned the API contracts with the mobile team.

What changed: the action is concrete (split a monolith), the artifact is named (API contracts), and the collaboration is real (mobile team). It survives the follow-up question *"what were the three services?"*

---

### 3. Skills line (before → after)

**Before:**

> Proficient in a wide variety of cutting-edge technologies, frameworks, and methodologies including but not limited to cloud architecture and modern development practices.

**After:**

> AWS (Lambda, RDS, SQS), Python, Terraform, on-call rotation for the data platform.

What changed: every item is searchable, ATS-parseable, and answers *"can you actually do this on day one?"*

---

## Repository layout

```
ai-resume-humanizer-prompts/
├── prompts/
│   ├── 01-humanize-summary.md           # Rewrite the top-of-resume summary
│   ├── 02-humanize-experience-bullet.md # Rewrite one bullet at a time
│   ├── 03-anti-buzzword-rewrite.md      # Strip jargon, keep substance
│   ├── 04-recruiter-tone-pass.md        # Make it survive a 6-second scan
│   └── 05-credibility-pass.md           # No invented metrics, no inflation
├── examples/
│   └── before-after/                    # 12 paired examples across 6 roles
├── rules/
│   ├── anti-buzzword-list.md            # 60+ banned phrases + replacements
│   └── recruiter-rewrite-logic.md       # The heuristics every prompt uses
├── LICENSE
└── README.md
```

---

## How to use this repo

### Option A — copy a prompt into ChatGPT / Claude / Gemini

1. Open the prompt file that matches your task (e.g. [`prompts/02-humanize-experience-bullet.md`](prompts/02-humanize-experience-bullet.md)).
2. Replace the `{{...}}` variables with your real text.
3. Paste into your LLM of choice.

Each prompt is **self-contained** — no chaining required.

### Option B — chain the full pipeline

For a recruiter-grade rewrite, run them in this order:

```
01-humanize-summary  →  02-humanize-experience-bullet (per bullet)
                     →  03-anti-buzzword-rewrite
                     →  04-recruiter-tone-pass
                     →  05-credibility-pass (final check)
```

This is roughly the same staged pipeline used in production at [cvpage.org](https://cvpage.org/resume-humanizer).

### Option C — use the rules as a checklist

If you'd rather rewrite by hand, [`rules/anti-buzzword-list.md`](rules/anti-buzzword-list.md) and [`rules/recruiter-rewrite-logic.md`](rules/recruiter-rewrite-logic.md) are usable as standalone editing checklists.

---

## The five prompts

| Prompt | What it does | Best for |
| --- | --- | --- |
| [01 — Humanize summary](prompts/01-humanize-summary.md) | Rewrites the top-of-resume summary into 2–3 lines that name something specific | Profile / summary blocks |
| [02 — Humanize experience bullet](prompts/02-humanize-experience-bullet.md) | Rewrites one bullet at a time; preserves all real facts | Work-history bullets |
| [03 — Anti-buzzword rewrite](prompts/03-anti-buzzword-rewrite.md) | Strips jargon and replaces it with concrete artifacts | Any over-polished line |
| [04 — Recruiter tone pass](prompts/04-recruiter-tone-pass.md) | Makes the resume survive the 6-second recruiter scan | Final tone pass |
| [05 — Credibility pass](prompts/05-credibility-pass.md) | Flags invented metrics, fabricated claims, and inflation risks | Last step before submission |

### Machine-readable formats

The same 5 prompts in formats that drop into LLM API code:

- [`prompts/json/`](prompts/json) — JSON objects with `system`, `user_template`, `variables`, `banned_vocab`, `output_schema`
- [`prompts/xml/`](prompts/xml) — Claude-style XML structured prompts
- [`prompts/openai-structured-outputs.json`](prompts/openai-structured-outputs.json) — `response_format` schema for OpenAI structured outputs ([docs](prompts/openai-structured-outputs.md))

### Dataset for eval / fine-tuning

- [`datasets/bad-vs-good-rewrites.jsonl`](datasets/bad-vs-good-rewrites.jsonl) — 25 paired before/after rewrites across 9 role families. See [`datasets/README.md`](datasets/README.md) for schema.

---

## Design principles

Every prompt in this repo follows these rules:

1. **Never invent metrics.** If the user didn't say "increased X by 30%", the prompt won't write one.
2. **Never inflate scope.** "Helped on" stays "helped on" — it does not become "led."
3. **Always preserve the user's real artifacts.** Project names, technologies, team sizes are kept as-is.
4. **Cap length growth at ~10%.** If a rewrite balloons the bullet, it's wrong.
5. **Favor concrete nouns over abstract verbs.** "Refactored auth flow" beats "drove security initiatives."

These are the same principles documented in cvpage.org's [`/about`](https://cvpage.org/about) and [`/ai-usage-disclosure`](https://cvpage.org/ai-usage-disclosure).

---

## Who this is for

- **Job seekers** who drafted their resume with ChatGPT and now sound robotic
- **Recruiters and resume writers** who want a fast rewrite pass before sending to a client
- **Career coaches** building their own prompt toolkits
- **Developers** building resume tools who want a starting point that isn't keyword-stuffed garbage

---

## Limitations & what this is NOT

- **Not an AI detector bypass.** These prompts make resumes *clearer*, not harder to detect. They will not help you misrepresent your background.
- **Not a metric inventor.** If your raw text has no numbers, the rewrite won't have numbers either.
- **Not a translator.** Prompts are English-only. Multilingual support is on the roadmap.
- **Not a magic wand.** A weak underlying experience still reads weak after rewriting. Garbage in, slightly less garbage out.

---

## Roadmap

- [ ] Role-specific prompt packs (engineering, product, sales, design)
- [ ] Multilingual prompts (Spanish, German, French)
- [ ] A small CLI runner that pipes a resume through all 5 prompts in order
- [ ] More worked examples (currently 12, target 50)

PRs welcome — see contributing notes at the bottom.

<!-- ===== SHARED FOOTER — copy verbatim into the bottom of every repo README ===== -->

---

## Related repositories

Part of an open resource set for resume credibility, ATS, and recruiter-grade rewriting:

- [ai-resume-humanizer-prompts](https://github.com/Sahme115/ai-resume-humanizer-prompts) — prompt library for rewriting AI-sounding resumes
- [chatgpt-resume-before-after-examples](https://github.com/Sahme115/chatgpt-resume-before-after-examples) — annotated bad-vs-improved resume samples
- [recruiter-resume-audit-framework](https://github.com/Sahme115/recruiter-resume-audit-framework) — 5-step framework recruiters actually use
- [ats-resume-keyword-dataset](https://github.com/Sahme115/ats-resume-keyword-dataset) — structured ATS keyword dataset by role
- [awesome-ai-resume-resources](https://github.com/Sahme115/awesome-ai-resume-resources) — curated list of prompts, tools, and recruiter resources

## Live tool

Try the full recruiter-grade audit pipeline (Analyze → Critique → Rewrite, no fabricated metrics):

**[https://cvpage.org](https://cvpage.org)**

Specific tools:

- [Resume Humanizer](https://cvpage.org/resume-humanizer) — rewrite ChatGPT-sounding bullets
- [ATS Resume Checker](https://cvpage.org/ats-resume-checker) — keyword + parse audit
- [Resume Credibility Checker](https://cvpage.org/resume-credibility-checker) — recruiter-style audit
- [ChatGPT Resume Fix](https://cvpage.org/chatgpt-resume-fix) — fix AI-generated drafts
- [Rewrite Resume Bullets](https://cvpage.org/rewrite-resume-bullets) — line-by-line rewriter

## Further reading

Deep-dive articles that pair with this repository:

- [Why recruiters hate AI-generated resumes](https://cvpage.org/blog/why-recruiters-hate-ai-generated-resumes)
- [Signs your resume sounds like ChatGPT](https://cvpage.org/blog/signs-your-resume-sounds-like-chatgpt)
- [How recruiters spot fake resumes](https://cvpage.org/blog/how-recruiters-spot-fake-resumes)
- [What recruiters notice in 6 seconds](https://cvpage.org/blog/what-recruiters-notice-in-6-seconds)
- [How ATS actually works](https://cvpage.org/blog/how-ats-actually-works)
- [How to rewrite weak bullet points](https://cvpage.org/blog/how-to-rewrite-weak-bullet-points)
- [Resume credibility signals](https://cvpage.org/blog/resume-credibility-signals)

## License

[MIT](./LICENSE) — free to fork, adapt, and use commercially. Attribution appreciated but not required.

## Contributing

Issues and PRs welcome. Please keep the quality bar high: examples must be realistic, prompts must be tested, and no keyword-stuffed contributions.
