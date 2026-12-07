# Question 2: Zero-shot vs few-shot

Model: `llama3.2:latest (Ollama)`
Fixed settings: `temperature=0`, `top_p=1`, `max_tokens=120`
Run date: 2026-12-06 14:14 India Standard Time

The same five tickets were run with the same model and settings for both prompts.

## Zero-shot prompt

```text
Classify the support ticket into exactly one category from this list:
Billing, Technical Support, Account Access, Cancellation, Feature Request.
Choose the single best category based on the customer's main request. Reply with only the category name.

Ticket: <ticket text>
```

Routing score: **4/5**

| ID | Expected | Model output | Correct? |
|---|---|---|---|
| T1 | Billing | Billing | Yes |
| T2 | Technical Support | Technical Support | Yes |
| T3 | Account Access | Technical Support | No |
| T4 | Cancellation | Cancellation | Yes |
| T5 | Feature Request | Feature Request | Yes |

## Few-shot prompt

```text
Classify the support ticket into exactly one category from this list:
Billing, Technical Support, Account Access, Cancellation, Feature Request.
Choose the single best category based on the customer's main request. Reply with only the category name.

Examples:
Ticket: "My invoice includes a fee I don't recognize."
Category: Billing
Ticket: "The app shows an error whenever I upload a file."
Category: Technical Support
Ticket: "I cannot sign in because my verification code never arrives."
Category: Account Access
Ticket: "Please end my subscription today."
Category: Cancellation
Ticket: "Please add dark mode to the dashboard."
Category: Feature Request

Ticket: <ticket text>
```

Routing score: **5/5**

| ID | Expected | Model output | Correct? |
|---|---|---|---|
| T1 | Billing | Billing | Yes |
| T2 | Technical Support | Technical Support | Yes |
| T3 | Account Access | Account Access | Yes |
| T4 | Cancellation | Cancellation | Yes |
| T5 | Feature Request | Feature Request | Yes |