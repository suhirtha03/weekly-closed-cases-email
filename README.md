# Weekly closed cases email

An n8n workflow that emails each salesperson every Monday with a short summary of their own customers' closed Salesforce support cases from last week, unhappiest customers first.

![Sample email](email.png)

## Why

Sales teams often don't know which of their customers had a bad support experience. This gives each salesperson one short email a week, in plain English, so they know before their next call.

## How it works

![The workflow in n8n](workflow.png)

```
Every Monday 9am → Get closed cases → Summarize and rate mood → Build email per owner → Email account owner
```

| Step | What it does |
|---|---|
| Every Monday 9am | Starts the workflow on a schedule |
| Get closed cases | Queries Salesforce for the cases closed last week, with each customer's account owner |
| Summarize and rate mood | Uses an AI model to summarize each case in English and rate the mood red, yellow or green |
| Build email per owner | Groups the cases by account owner and customer, sorts customers by mood and builds one HTML table per owner |
| Email account owner | Sends each owner their own email through Gmail |

### Mood ratings

| Mood | Meaning |
|---|---|
| Red | Angry, or may leave |
| Yellow | Frustrated or worried |
| Green | Calm or happy |

## Design choices

- **Each salesperson sees only their own customers.** The recipient is the Salesforce account owner, so there is no address list to maintain.
- **One email per person, not one per case.** Their cases go into a single table, so nobody is spammed.
- **One row per customer.** If a customer had several cases, the mood comes from the newest one, with a note such as "earlier: RED" if they were unhappier before. All their cases are still listed.
- **Closed cases only.** Open cases are still with support, and sharing them would feel like micromanaging.
- **No overlapping weeks.** The query uses `LAST_WEEK`, not the last 7 days, so each weekly run covers a separate week.
- **Any language in, English out.** Tested with English, Spanish and Japanese cases.
- **No guessing.** The prompt tells the AI to use only what the case says.

## Setup

1. Import `workflow.json` into n8n.
2. Connect your own Salesforce, AI model and Gmail credentials.
3. In `Build email per owner`, change `FALLBACK` from `you@example.com` to a real inbox. Cases with no account go there.
4. The workflow is set to `Asia/Kolkata`. Change it in the workflow settings if needed, and set the same timezone on the Salesforce user account, because `LAST_WEEK` depends on that one.
5. To test with cases closed today, temporarily change `LAST_WEEK` to `LAST_N_DAYS:7`.
6. Publish the workflow.

If you rename `Get closed cases`, check that the code in `Build email per owner` uses the new name too.

## Limitations

- Tested with four made-up cases and two account owners in a Salesforce Developer Edition org, not with real customer data.
- The summary uses only the case subject and description, not the comments or the resolution. If a customer's mood changes inside one case, it won't show.
- A happy newer case doesn't prove an older, unrelated issue was settled, so read both summaries.
- A case that is reopened and closed again in a later week will appear again.
- Mood is the AI's judgement, so check the case before acting on it.

## Ideas for later

- Slack alert for red cases
- Include case comments in the summary
