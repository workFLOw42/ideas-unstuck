# Part 5 — What should talk to what?

> *"The magic isn't the device. It's the connection."*

▶️ **Watch:** [Part 5 on YouTube](https://youtube.com/shorts/RDSFA24Vy8c)

A figure from the shop costs about fifteen euros — for **one** story. A 30-cent NFC sticker plays
**anything** from the streaming app we already pay for. That's the money part.

The fun part is what happens around it, without anyone pressing a button:

- **No waiting.** The next random episode is picked before he even puts the card down (Part 4).
- **The lamp follows the cover.** The colours of the album cover fade into his reading lamp.
- **Quieter at night.** Day, evening, night — and on school nights, night starts earlier.
- **A sleep timer that fades.** Thirty minutes; in the last five the volume goes down step by step. No click.
- **Wakes up again?** Light on: the timer stops, the story keeps going. Light off: thirty fresh minutes.

Everything adapts to him, invisibly. He just falls asleep, relaxed.

**Bought for this:** the reader — €45 ready-made, about €15 if you solder and print it yourself.
Same speaker, same lamp.

**No AI runs in my home.** Just code — written with the help of AI, checked by me.

## What's in this folder

| File | What it does | The lesson behind it |
|---|---|---|
| [`lamp_follows_the_cover.yaml`](lamp_follows_the_cover.yaml) | Script: get the album cover, pick its strongest colour, fade the lamp to it; dimmer while the sleep timer runs | Album cover, not track cover. Fade slowly — 30 s, not a disco. |
| [`volume_by_time_of_day.yaml`](volume_by_time_of_day.yaml) | Automation: cap the volume by day / evening / night; night starts earlier on school nights | A **cap**, never a fixed value — turned down stays down. Check again when a new period starts. |
| [`sleep_timer_that_fades.yaml`](sleep_timer_that_fades.yaml) | Script + automation: 30-minute timer, fade in the last five; ceiling light on = cancel, off again = start over | Every run remembers *its* end time. Restart the timer and the old run gives up on its own. |

**Placeholders:** `[speaker_01]`, `[lamp_01]`, `[ceiling_light_01]`, `[sleep_timer_01]`, `[now_playing_01]` … —
the legend at the top of each file says what goes where. Replace them **including the brackets**.
Times and volumes are examples, not recommendations.

## Build it yourself

1. Have Part 3 and 4 running (reader, speaker, chips, random episodes).
2. Create a **timer helper** per room (*Settings → Devices & services → Helpers → Timer*) and a **text helper**
   that holds the album URI being played (the Part 4 automation can write it).
3. Add `lamp_follows_the_cover.yaml` as a script and call it with `script.turn_on` right after a story starts.
4. Add `volume_by_time_of_day.yaml` as an automation. Pick your own times and limits.
5. Add both parts of `sleep_timer_that_fades.yaml`: the script, then the automation.
   Start the script at bedtime (e.g. from the chip automation when it's night) — always with `script.turn_on`.
6. Test in the evening: start a story, wait for the colours, switch the ceiling light on and off,
   and watch the timer start over.

## Build it with AI

Describe the **situation**, not the code. For example:

> *"I use Home Assistant with an NFC reader, a smart speaker and a colour lamp in my kid's room
> (SpotifyPlus integration for the music). When a story plays, the lamp should slowly take the strongest
> colour of the album cover. The volume must never be louder than a limit for day, evening and night;
> on school nights, night starts earlier. At night, a 30-minute sleep timer should fade the volume out in
> the last five minutes instead of stopping hard. If the ceiling light goes on, stop the timer but keep the
> story playing; when it goes off again at night, start the timer again from 30 minutes.
> Write scripts and automations, explain every step and tell me what could go wrong."*

Then **check it** — in the real room, in the evening, with the real kid.
Idea: human. Code: AI. Checked: human.

## And then?

Falling asleep works. Now the other end of the night: **waking up without an alarm** —
light and curtains, gently.

---
← [Part 4](../04-the-randomizer/) · Next: Part 6 — Waking up without an alarm *(coming soon)*
