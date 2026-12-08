# Local Business Skill Pack

Free, plain-Markdown skills for local service businesses: **Google review replies**, **missed-call text-backs**, a **Google Business Profile checklist**, and a **post-job review request**. Plus a tiny demo page that runs in your browser.

No sign-up. No API keys. No paid tools. No build step.

## What's inside

| File | What it does |
|---|---|
| [`skills/01-review-replies.md`](skills/01-review-replies.md) | Drafts owner replies to Google reviews, sorted into **positive**, **neutral**, and **angry** |
| [`skills/02-missed-call-textback.md`](skills/02-missed-call-textback.md) | Writes a short text-back after a missed inbound call, plus a gentle 3-step follow-up, with plumber, salon, and dentist examples |
| [`skills/03-gbp-checklist.md`](skills/03-gbp-checklist.md) | A manual, audit-style Google Business Profile checklist (27 items) with a simple score and top fixes |
| [`skills/04-review-request.md`](skills/04-review-request.md) | *(optional)* A polite post-job message asking a customer for an honest Google review |
| [`demo/index.html`](demo/index.html) | A single static page: paste a review and generate example reply templates, browse missed-call text-back templates, and tick through the checklist |
| [`examples/`](examples/) | Sample reviews (good / meh / angry) and missed-call scenarios to try, all fictional |

## Demo page

Open [`demo/index.html`](demo/index.html) in any browser (double-click the file, no server needed).

- **Review replies:** paste a customer review, or load one of the fictional samples. Click **Generate reply**. The page guesses whether the review is positive, neutral, or angry from its wording and star rating, then fills in example reply templates (standard and shorter). You can override the tone.
- **Missed-call text-back:** pick plumber, salon, or dentist to see the instant text, the same-day follow-up, and the next-day close-the-loop.
- **GBP checklist:** tick items as you check your profile and watch the score update.

The demo fills in **fixed templates**. It doesn't call an AI model or any online service, and it works offline. For replies tailored to the exact wording of a review, use the skill files with an AI chat (below).

## How to use the skills

### With any AI chat (copy-paste)

1. Open a skill file and copy all of it.
2. Paste it into any AI chat and add: *"Follow this skill."*
3. Paste the review, missed-call details, or your checklist answers.
4. Check the draft before you post or send it.

### As agent skills

Each file in [`skills/`](skills/) starts with a small header (`name` and `description`), the common format for AI agent skills.

- Copy the skill files into the skills folder your agent tool uses (often a folder like `skills/`, one subfolder per skill). Check your tool's docs for the exact location.
- Or attach the Markdown files to your agent's instructions.

No cloud agents are required. A normal chat window is enough.

## Example prompt

```
Follow the attached skill (01-review-replies).

Business: Metro Pipe & Drain (plumber)
Review (2 stars): "Showed up late, left a mess under the sink, and nobody called me back."
Reviewer name: Alex

Give me a standard and a shorter reply.
```

## Honest notes

- **Free.** Everything here is free and MIT licensed.
- **Fictional examples.** "Metro Pipe & Drain", "Willow & Comb Salon", "Brightleaf Family Dental", and all sample reviews and customers are made up for illustration.
- **No income promises.** This pack helps you write messages and check your profile. It doesn't promise more reviews, better rankings, more calls, or revenue.
- **You post and send.** Nothing here posts to Google or sends texts for you. Review every draft before using it.
- **Policies.** Follow Google's review policies (no incentives, no review gating) and your local rules on texting customers. The skills include short reminders, but they aren't legal advice.
- **One-to-one only.** The text-back and review-request skills are for replying to people who contacted you or were your customers, not bulk messaging.
- Not affiliated with or endorsed by Google.

## License

[MIT](LICENSE) © 2026 WealthWeave AI
