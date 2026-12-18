# Part 7 — School, sorted

> *"First lesson cancelled? My son's alarm already knows. And lets him sleep in."*

▶️ **Watch:** Part 7 on YouTube *(link follows after the release)*

School info used to come from **five different places**: the substitution plan app, the parents'
portal, the school holidays, football games and training. Now it comes from **one** — Home Assistant.
The code fetches all of it.

He gets the extra sleep. I get the credit.

## How it works

- **Substitution plan** — on school days the code checks it **every 15 minutes**, from 6:45 until the
  last lesson ends. Nights, weekends and holidays stay quiet.
- **Tests and school dates** from the parents' portal go straight into his **timetable calendar** —
  a calendar he can read, but can't break (it's read-only for him).
- **Holidays** come from a public holiday API, **football games and training** from the club's
  association data.
- **Every evening at 7:35 pm** the code looks at tomorrow's first lesson:

  | Tomorrow | Alarm |
  |---|---|
  | 1st lesson on | **6:45** |
  | 1st lesson cancelled | **7:20** |
  | 1st and 2nd cancelled | **8:15** |
  | No school | **no alarm** — with a party emoji 🎉 |

  His phone tells him the evening before.

**Three of those connections didn't exist yet.** So I built them — with the help of AI — and they're
open source now:

- [DSB substitution plans](https://github.com/workFLOw42/DSB_Mobile_Api) — merges the timetable with
  the substitution plan, fetches only when you ask
- [Parents' portal](https://github.com/workFLOw42/Elternportal_API) — tests and school dates
- [German school holidays](https://github.com/workFLOw42/ha-deutsche-ferien) — holidays and public
  holidays per state

**No AI runs in my home.** Just code — written with the help of AI, checked by me.

## What's in this folder

| File | What it does | The lesson behind it |
|---|---|---|
| [`check_plan_on_school_days.yaml`](check_plan_on_school_days.yaml) | Automation: fetch the plan every 15 min on school days, plus afternoon/evening, after a restart | Ask often only when it matters. The integration never polls by itself. |
| [`alarm_from_first_lesson.yaml`](alarm_from_first_lesson.yaml) | Automation: at 7:35 pm turn tomorrow's first lesson into an alarm (6:45 / 7:20 / 8:15 / none) and tell the kid | Decide in the evening. "No school" is a result, not an error. |

Entity names are examples — rename them to yours. Everything is cleaned up: no school, class,
calendar or anything that points to a real home.

## Build it yourself

1. Install the integrations you need via **HACS** (custom repository): substitution plan, parents'
   portal, holidays. Your school uses other apps? Look for an existing integration first.
2. Helpers: `input_boolean.kid_no_school_today` / `_tomorrow` (filled from the holidays),
   `input_datetime.kid_alarm` (time), `input_boolean.kid_alarm_on`.
3. Copy `check_plan_on_school_days.yaml` first and watch the plan sensor for a few days.
4. Then `alarm_from_first_lesson.yaml`. Test it on an evening before a day with a cancelled lesson.

## Build it with AI

It works with any school, any club. The recipe:

1. **Find where the info already lives** — app, portal, website, even a PDF.
2. **Look for an API** — or an existing integration. Many apps have one, just not documented.
3. **Fetch it** — into Home Assistant, as a sensor or a calendar.
4. **Use it** — alarm, calendar, a message on the phone.

Tell your AI assistant *what should happen*, not how:

> "Every evening at 7:35 pm, look at tomorrow's timetable in `sensor.substitution_plan`. If the first
> lesson is cancelled, set the alarm to 7:20; if the first two are cancelled, 8:15; otherwise 6:45.
> No school tomorrow: no alarm. Send the result to my son's phone."

Then **check it** — on a real evening, with a real cancelled lesson.
Idea: human. Code: AI. Checked: human.

## And then?

Curtain motors need batteries. Next time: how I calculate the perfect moment to charge my
curtains — efficiently.

---
← [Part 6](../06-waking-up-without-an-alarm/) · Next: Part 8 *(coming soon)*
