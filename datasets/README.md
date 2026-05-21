# Datasets

## bad-vs-good-rewrites.jsonl

25 paired before/after resume bullets across 9 role families. Schema (one JSON object per line):

```json
{"role": "software-engineer", "level": "senior", "before": "...", "after": "...", "why_changed": "..."}
```

### Fields

| Field | Description |
| --- | --- |
| `role` | Slug from the [ATS keyword dataset](https://github.com/Sahme115/ats-resume-keyword-dataset) |
| `level` | junior · mid · senior · staff · or sub-role (growth, sdr, fpa, etc.) |
| `before` | ChatGPT-default output (real samples) |
| `after` | Recruiter-grade rewrite, no invented metrics |
| `why_changed` | One-line explanation of the credibility rules applied |

### Uses

- Eval set for resume-rewriting LLM benchmarks
- Few-shot examples for a custom GPT or Claude system prompt
- Fine-tuning data (small but high quality)
- Manual study reference

### Quality bar

Every `after` line passes the credibility rules in [`rules/recruiter-rewrite-logic.md`](../rules/recruiter-rewrite-logic.md):

- Names a concrete artifact, collaborator, or decision
- Uses only trusted verbs
- Contains no banned vocabulary
- Has no invented metrics (numbers are honest illustrative examples)

### License

Same MIT license as the parent repo. Use freely; attribution appreciated.

### Loading example

```python
import json
pairs = [json.loads(l) for l in open("bad-vs-good-rewrites.jsonl")]
sw = [p for p in pairs if p["role"] == "software-engineer"]
```
