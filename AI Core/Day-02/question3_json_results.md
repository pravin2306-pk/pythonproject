
# Question 3: JSON prompt template

Model: `llama3.2:latest (Ollama)`
Fixed settings: `temperature=0`, `top_p=1`, `max_tokens=120`
Run date: 2026-12-06 14:14 India Standard Time

The zero-shot classification prompt was adapted to return a JSON object, then run on the same five tickets.

```text
Classify the support ticket into exactly one category from this list:
Billing, Technical Support, Account Access, Cancellation, Feature Request.
Choose the single best category based on the customer's main request.
Return one JSON object only, with exactly this schema:
{"category": "one category from the list above"}
Do not include markdown fences or extra keys.
Ticket: <ticket text>
```

Valid JSON responses: **5/5**

| ID | Expected | Raw response | Valid JSON? | Parsed category | Correct? |
|---|---|---|---|---|---|
| T1 | Billing | {"category": "Billing"} | Yes | Billing | Yes |
| T2 | Technical Support | {"category": "Technical Support"} | Yes | Technical Support | Yes |
| T3 | Account Access | {"category": "Technical Support"} | Yes | Technical Support | No |
| T4 | Cancellation | {"category": "Cancellation"} | Yes | Cancellation | Yes |
| T5 | Feature Request | {"category": "Feature Request"} | Yes | Feature Request | Yes |