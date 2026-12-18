# Part 6 — Waking up without an alarm

> *"Sometimes I'm up right away, sometimes just before it's time. But always on time."*

▶️ **Watch:** Part 6 on YouTube *(link follows after the premiere)*

A sunrise alarm clock costs around a hundred euros. Ours cost **nothing extra**: the reading lamps
were already there, and the curtain motors I had bought just for fun — to let light in without
getting up. Now they finally have a real reason.

It started as an experiment, just for me. Then the kids thought it was cool. Now every room has
its own wake-up time.

## How it works

Every morning, the code asks **one question first: is it light outside yet?**

- **Light outside** → the **curtain** wakes you. Three minutes before the alarm it opens in quiet
  mode — slow, almost silent. At alarm time the room is full of daylight.
- **Still dark** → a curtain brings nothing, so the **reading lamp** does a **15-minute sunrise**:
  deep red, barely on, then slowly warm and bright.
- **Already awake?** The phone noticed (sleep detection). No slow show: the curtain just opens,
  or the lamp goes straight to a calm half light.
- **Woke up in the middle of the sunrise?** It stops right there and stays on a soft, warm light.
- **Who sets the alarm?** The code, every evening at 7:35 pm: work day or day off, holidays,
  appointments in the family calendar — and for away games it even checks the train times.
  *(How school decides the kids' alarm: Part 7.)*

No beep, no snooze. And I haven't overslept once.

**No AI runs in my home.** Just code — written with the help of AI, checked by me.

## What's in this folder

| File | What it does | The lesson behind it |
|---|---|---|
| [`wake_with_light_or_curtain.yaml`](wake_with_light_or_curtain.yaml) | Automation: bright → curtain, dark → sunrise lamp; already awake → no slow show | Decide **bright/dark first**, awake/asleep second. Awake changes *how gently*, never *whether*. |
| [`sunrise_lamp.yaml`](sunrise_lamp.yaml) | Script: deep red at brightness 5 → warm white, brightness with p², stops softly when you wake up | Start really low. Never leave the lamp stuck on dark red. |

Entity names are examples — rename them to yours. Everything is cleaned up: no real devices,
addresses or anything that points to a real home.

## Build it yourself

1. A **colour lamp** you already have, and optionally a **curtain motor** with a quiet mode.
2. Helpers: `input_datetime.bedroom_alarm` (time), `input_number.sunrise_minutes` (default 15).
3. An **"awake" sensor** — we use the phone's sleep confidence (Companion App) with a hysteresis:
   below 21 % = awake, above 79 % = asleep.
4. A **"light enough"** time: ours is two thirds of the way through dawn (between dawn and sunrise).
5. Copy the script, then the automation. Test it on a weekend morning, not on a work day.

## Build it with AI

Tell your AI assistant *what should happen*, not how:

> "Wake me 15 minutes before my alarm. If it's already light outside, open the curtain in quiet mode
> 3 minutes before. If it's dark, simulate a sunrise on my reading lamp. If I'm already awake, skip
> the slow part. Use these entities: …"

Then **check it** — in the real room, on a real morning.
Idea: human. Code: AI. Checked: human.

## And then?

Waking up on time is one thing. Knowing **when school actually starts** is another.

---
← [Part 5](../05-what-should-talk-to-what/) · Next: [Part 7 — School, sorted](../07-school-sorted/)
