# OpenAI Structured Outputs Schema

Drop-in `response_format` schema for using prompt 02 (bullet rewrite) with OpenAI's structured outputs feature.

## Usage (Python)

```python
from openai import OpenAI
import json

client = OpenAI()
schema = json.load(open("prompts/openai-structured-outputs.json"))

resp = client.chat.completions.create(
    model="gpt-4o-2024-08-06",
    messages=[
        {"role": "system", "content": open("prompts/02-humanize-experience-bullet.md").read()},
        {"role": "user", "content": "..."}
    ],
    response_format={"type": "json_schema", "json_schema": schema},
)
```

## Schema source

[`openai-structured-outputs.json`](openai-structured-outputs.json)

## See also

- [Prompt 02 — Humanize experience bullet](02-humanize-experience-bullet.md)
- [JSON versions of all 5 prompts](json/)
- [XML versions of all 5 prompts](xml/)
