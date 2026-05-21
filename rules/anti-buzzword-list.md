# Anti-Buzzword List

A curated list of phrases that signal an AI-generated or generic resume, paired with concrete replacements. Use this either as a manual editing checklist or as input to a custom rewriter prompt.

The replacements are deliberately *less impressive-sounding* than the originals. That is the point — recruiters trust specificity, not polish.

---

## Tier 1: hard bans (always remove)

These phrases add zero information and are immediate AI-tell flags.

| Banned phrase | Why it's banned | What to do instead |
| --- | --- | --- |
| passionate | Subjective filler; recruiters discount it | Delete |
| results-oriented | Could be said by anyone | Delete |
| results-driven | Same as above | Delete |
| proven track record | Marketing copy, not resume copy | Show the artifact instead |
| dynamic | Empty intensifier | Delete |
| motivated | Implied by applying | Delete |
| hard-working | Implied by being employed | Delete |
| detail-oriented | Show, don't tell ("wrote the runbook") | Delete or replace with artifact |
| team player | Implied by working at a company | Delete |
| go-getter | Sales-deck word, not resume word | Delete |
| thrive in fast-paced environments | Cliché since 2010 | Delete |
| wear many hats | Cliché since 2012 | List the actual responsibilities |
| value-add | Internal-meeting jargon | Delete |
| value-driven | Same as above | Delete |
| thought leadership | Conference-talk word | Delete unless you actually gave a talk |

---

## Tier 2: corporate-speak verbs

These verbs are not banned outright but are weak unless paired with a concrete artifact in the same sentence.

| Verb | Problem | Concrete replacement |
| --- | --- | --- |
| leveraged | Five-dollar word for "used" | used |
| leveraging | Same | with / using |
| utilized | Five-dollar word for "used" | used |
| orchestrated | Sounds like nothing | coordinated, ran, scheduled |
| spearheaded | AI-coded power verb | led, started, owned, kicked off |
| drove | Used to disguise contribution | led, owned, ran (if true) |
| championed | Conference-speak | advocated for, proposed |
| pioneered | Almost never literally true | started, prototyped |
| revolutionized | Almost never literally true | rebuilt, redesigned |
| transformed | Buzzword | rewrote, replaced |
| optimized | Vague | reduced X to Y / rewrote / refactored |
| facilitated | Meeting-room verb | ran, scheduled, organized |
| streamlined | Buzzword | removed N steps, cut from X to Y |
| enabled | Vague | shipped the feature that lets users X |

---

## Tier 3: adjectives that signal AI

GPT-family models reach for these adjectives constantly. A resume with three or more of these per page reads as AI-generated even if every fact is true.

| Adjective | Replace with |
| --- | --- |
| robust | delete (or describe what makes it robust: "covered by integration tests," "monitored with X") |
| scalable | delete (or name the actual load: "10k req/s peak") |
| cutting-edge | name the actual tool ("PyTorch 2.0," "GPT-4 API") |
| innovative | name the actual thing that was new |
| best-in-class | delete |
| world-class | delete |
| mission-critical | name the actual dependency ("the auth service that the checkout flow depends on") |
| state-of-the-art | name the actual tool/version |
| seamless | delete |
| holistic | delete |
| comprehensive | delete; list the actual scope |
| strategic | delete unless paired with a specific plan |
| dynamic | delete |
| robust and scalable | delete both; this combination is a classic AI tell |

---

## Tier 4: noun-phrase clichés

These full noun phrases appear in nearly every ChatGPT resume rewrite.

| Cliché phrase | Replacement |
| --- | --- |
| cross-functional teams | name the actual teams ("design, mobile, and data") |
| cross-functional collaboration | name the actual collaborators |
| key stakeholders | name the actual roles ("the head of product and the design lead") |
| strategic initiatives | name the actual initiative |
| business outcomes | name the actual outcome |
| operational synergies | delete (this phrase has never described anything real) |
| operational excellence | delete |
| go-to-market strategy | name the actual go-to-market plan |
| end-to-end ownership | name the start and end points |
| 360-degree perspective | delete |
| big-picture thinking | delete |
| customer-centric approach | delete |
| data-driven decision making | name the actual data and the actual decision |

---

## Tier 5: punctuation patterns

These are not phrases but **patterns** that reliably indicate LLM output. Watch for them at the resume level, not the bullet level.

1. **Em-dashes everywhere** — GPT-4 in particular loves em-dashes. If your bullets have em-dashes and you didn't deliberately add them, the LLM did. Reduce to at most one em-dash per page.
2. **Semicolons in resume bullets.** Recruiters don't expect semicolons; their presence is a faint AI signal. Replace with a period and start a new bullet, or use a comma.
3. **Parenthetical asides on every bullet.** "Built X (which improved Y)" → bullets shouldn't have asides. The Y should be its own sentence or removed.
4. **All bullets the same length, ±2 words.** Human resumes have rhythm variance. LLM resumes are uncannily uniform. Aim for at least 10 words of range between the shortest and longest bullet.
5. **All bullets starting with a different past-tense verb, but the same sentence shape.** "Verb + noun + outcome clause" three times in a row is a tell. Mix in bullets that are just an artifact + a collaborator.

---

## How to use this list

### Manual editing pass

Read your resume top to bottom with this file open. Every match: delete or replace.

### Programmatic pass (greedy)

You can grep your resume against the banned phrases:

```bash
# Tier 1 — hard bans
grep -i -E "passionate|results-oriented|proven track record|dynamic|team player|go-getter|thrive in fast-paced|wear many hats|value-add|thought leadership" resume.txt
```

A clean resume has zero hits in Tier 1.

### Prompt-based pass

Use [`prompts/03-anti-buzzword-rewrite.md`](../prompts/03-anti-buzzword-rewrite.md), which encodes the Tier 1–3 swaps as a replacement table the LLM must follow.

---

## Why not just "use better synonyms"?

The instinct is: replace "leveraged" with "harnessed" or "utilized." Don't.

Every synonym for "leveraged" is also a buzzword. The fix is to **drop the verb entirely** and lead with the concrete artifact:

- BAD: "Leveraged React to build the checkout UI."
- LESS BAD: "Used React to build the checkout UI."
- GOOD: "Rewrote the checkout UI in React; shipped behind a feature flag."

The good version doesn't even need the verb "used" — the artifact ("Rewrote the checkout UI") carries the meaning.

---

## See also

- [Recruiter rewrite logic](recruiter-rewrite-logic.md) — the heuristics behind why these are banned
- [Prompt 03 — Anti-buzzword rewrite](../prompts/03-anti-buzzword-rewrite.md) — automated version
- Live tool: [cvpage.org/chatgpt-resume-fix](https://cvpage.org/chatgpt-resume-fix)
- Article: [Signs your resume sounds like ChatGPT](https://cvpage.org/blog/signs-your-resume-sounds-like-chatgpt)
