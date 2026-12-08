---
name: missed-call-textback
description: Write short, polite text-back messages for local service businesses to send after a missed inbound call, plus a simple follow-up sequence. For one-to-one replies to people who called, not bulk texting.
---

# 02 · Missed-Call / Speed-to-Lead Text-Back

When a local service business misses a call, a quick, friendly text can keep that caller from ringing the next business on the list. This skill writes those texts.

## Scope

- **For:** replying to someone who just called the business and didn't get through.
- **Not for:** bulk or marketing texts, cold outreach, or bought lead lists. Don't use this skill to write mass messages.

## Inputs to ask for (if missing)

| Input | Example (fictional) |
|---|---|
| Business name | Metro Pipe & Drain |
| Trade | Plumber / salon / dentist / other |
| Caller's first name, if known | Sam |
| What the call was likely about, if known | "water heater", "haircut", "cleaning" |
| How they can book or reach you | "reply to this text", booking link, office number |
| Business hours | Mon–Fri 8am–6pm, Sat 9am–1pm |
| Anything urgent the trade handles | burst pipe, no heat, severe tooth pain |

## Rules for the texts

- **Short:** under about 160 characters where possible, so it fits in one SMS.
- **Identify the business** in the first line. Unknown numbers get ignored.
- **One easy question** so the caller can reply with a word or two.
- **Friendly, not pushy.** No "LAST CHANCE", no fake urgency, no all caps.
- **Don't promise** arrival times, prices, or results the business hasn't confirmed.
- **Respect opt-outs.** If someone says stop, don't text again. Include "Reply STOP to opt out" on follow-ups if the business wants it.
- **Emergencies:** if the trade handles urgent problems, give the caller a clear way to reach a person now. For medical or dental emergencies, don't give medical advice in a text; point them to the office or emergency services.
- Texting rules vary by country and carrier. The business is responsible for consent and compliance. This skill only writes the wording.

## Sequence

| Step | When | Goal |
|---|---|---|
| 1. Instant text-back | As soon as the missed call is noticed | Let them know you saw it and make replying easy |
| 2. Follow-up | Later the same day, if no reply | One gentle nudge with a booking option |
| 3. Close the loop | Next business day, if still no reply | Polite last check-in, then stop |

Send at most these three. Stop as soon as they reply or opt out.

## Templates by trade (fictional examples)

### Plumber: Metro Pipe & Drain

1. **Instant:**
   > Hi, this is Metro Pipe & Drain. Sorry we missed your call! What can we help with? Reply here and we'll get back to you shortly.
2. **Follow-up (same day):**
   > Hi again from Metro Pipe & Drain. Still need a plumber? Reply with a good time to talk, or tell us what's going on.
3. **Close the loop (next day):**
   > Hi, Metro Pipe & Drain here. Just checking in one last time. If you still need help, reply to this text. If not, no worries.

**Urgent variant (burst pipe, flooding):**
> Hi, this is Metro Pipe & Drain. Sorry we missed your call. If this is urgent, like an active leak, call us back at [office number] so we can help right away.

### Salon: Willow & Comb Salon (fictional)

1. **Instant:**
   > Hi, this is Willow & Comb Salon. Sorry we missed your call! Looking to book? Reply with the service and a day that works for you.
2. **Follow-up (same day):**
   > Hi from Willow & Comb Salon. Want us to check appointment times for you? Just reply with the service you'd like.
3. **Close the loop (next day):**
   > Hi, Willow & Comb Salon here. Checking in once more in case you still want to book. Reply anytime.

### Dentist: Brightleaf Family Dental (fictional)

1. **Instant:**
   > Hi, this is Brightleaf Family Dental. Sorry we missed your call. Would you like to book or change an appointment? Reply here and our front desk will follow up.
2. **Follow-up (same day):**
   > Hi again from Brightleaf Family Dental. Is there a day or time that works best for you? Reply and we'll check the schedule.
3. **Close the loop (next day):**
   > Hi, Brightleaf Family Dental here. Just checking in one last time about your call. Reply if you'd like help booking.

**Urgent variant:**
> Hi, this is Brightleaf Family Dental. Sorry we missed your call. If you're in severe pain or it's an emergency, please call our office at [office number] or seek emergency care.

## Output format

```
Trade: <plumber | salon | dentist | other>
Caller: <name or "unknown">

1. Instant text-back:
<text>   (characters: N)

2. Follow-up (same day):
<text>   (characters: N)

3. Close the loop (next day):
<text>   (characters: N)

Notes for the business:
- <placeholders to fill, e.g. office number>
```

Leave clear placeholders like `[office number]` instead of inventing phone numbers, links, prices, or hours.
