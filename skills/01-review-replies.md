---
name: review-replies
description: Draft owner replies to Google reviews for a local service business. Sorts each review into positive, neutral, or angry, then writes a short, specific, public-safe reply.
---

# 01 · Google Review Owner Replies

Write owner replies to Google reviews for a local service business (plumber, salon, dentist, cleaner, HVAC, electrician, etc.).

## Inputs to ask for (if missing)

| Input | Example (fictional) |
|---|---|
| Business name, as it appears on Google | Metro Pipe & Drain |
| Trade / type of business | Plumbing |
| Review text (paste exactly) | "Came out on a Sunday for a burst pipe..." |
| Star rating, if known | 5 stars |
| Reviewer's first name or display name | Dana |
| Facts the owner wants to add (optional) | "We replaced the shut-off valve" |
| How customers should reach the owner privately (optional) | office phone number or "call the number on our profile" |

If the review text is missing, ask for it. Don't make up a review.

## Step 1: Sort the review

| Bucket | Signs |
|---|---|
| **Positive** | 4–5 stars, praise, thanks, "recommend" |
| **Neutral** | 3 stars, mixed ("good work but..."), short or vague |
| **Angry** | 1–2 stars, complaint, caps, words like "never again", "ripped off", "rude" |

If the stars and the text disagree (for example 5 stars with a complaint), go with the text and mention that you did.

## Step 2: Write the reply

**Rules for every reply**
- Keep it short: 2–4 sentences, under about 80 words.
- Use the reviewer's name once, if you have it.
- Mention one specific detail from their review so it doesn't read like a copy-paste.
- Sound like a person at a local business, not a press release. No buzzwords.
- Don't offer discounts, gifts, or refunds in exchange for changing a review. Google doesn't allow incentivized reviews.
- Don't include private details: addresses, appointment dates, medical or treatment details, payment amounts, or anything the reviewer didn't post themselves.
- Don't argue, blame the customer, or accuse them of lying.
- Don't stuff keywords ("best emergency plumber in town") into replies.
- Use plain characters. Skip emoji unless the owner asks for them.

**Positive reviews**
1. Thank them by name.
2. Name the specific thing they liked.
3. Invite them back or say the team will be glad to hear it.

**Neutral reviews**
1. Thank them for the honest feedback.
2. Acknowledge the good part and the part that fell short.
3. Say one concrete thing you'll look at, or invite them to share more privately.

**Angry reviews**
1. Stay calm and polite. Open by thanking them for telling you, or by saying you're sorry they had this experience.
2. Acknowledge the specific problem without admitting legal fault or arguing facts in public.
3. Move it offline: give the private contact the owner provided.
4. Keep it under about 60 words. Future customers read these replies too.

## Output format

```
Bucket: positive | neutral | angry
Reply:
<the reply text>

Optional shorter version:
<one or two sentences>

Notes for the owner:
- <anything to check before posting, e.g. "confirm the technician's name">
```

Give two versions (standard and shorter) unless asked for one.

## Example (fictional: Metro Pipe & Drain)

**Review (5 stars), Dana R.:**
> Called Metro Pipe & Drain on a Sunday morning for a burst pipe under the kitchen sink. Marco was here within the hour, fixed it fast, and cleaned up after himself. Fair price.

**Bucket:** positive

**Reply:**
> Thank you, Dana! We're glad Marco could get to you quickly on a Sunday and leave the kitchen clean when the job was done. We appreciate you recommending Metro Pipe & Drain, and we're here whenever you need us.

**Shorter version:**
> Thanks, Dana! Glad Marco got your Sunday burst pipe sorted quickly and left everything clean. We appreciate the recommendation.

---

**Review (3 stars), Chris:**
> The repair itself was fine, but the appointment window was 8 to 12 and nobody showed until almost 1.

**Bucket:** neutral

**Reply:**
> Thanks for the honest feedback, Chris. We're glad the repair went well, and we're sorry we missed the appointment window we gave you. That's on us. We're looking at how we schedule and confirm arrival times so this doesn't happen again.

---

**Review (1 star), "J":**
> Overcharged me and the leak came back two days later. Never using them again!!

**Bucket:** angry

**Reply:**
> We're sorry to hear this, and we understand how frustrating a leak coming back must be. We'd like to learn more about what happened, including the pricing concern. Please call the number on our Google profile and ask for the owner so we can look into it directly.

**Notes for the owner:**
- Check the job record before replying. Don't dispute the price in public.

## Before posting (owner checklist)

- [ ] The reply matches what actually happened on the job.
- [ ] No private customer details.
- [ ] No discount or refund offered in exchange for editing the review.
- [ ] Calm tone, especially on angry reviews.
- [ ] Posted from the business's own Google Business Profile.
