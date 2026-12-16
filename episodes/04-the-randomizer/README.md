# Part 4 — The randomizer

> *"One chip, a whole world. He picks the series. Chance picks the episode."*

▶️ **Watch:** [Part 4 on YouTube](https://youtube.com/shorts/hEMkGTqF2ug)

After Part 3, every new album meant a new chip — fifty albums, fifty chips, and new homework for Dad
every evening. So now **one chip stands for a whole series**. My son decides *where* he wants to go,
chance decides *which* episode.

And because rolling the dice takes a moment, it happens **ahead of time**: while he listens, the next
episode is already picked and parked. Chip down — story on. Every time a different one.

This is also the first part with my **AI sidekick** on screen. It writes the code. I check it. It's a bit
cheeky about that.

## What's in this folder

| File | What it does | The lesson behind it |
|---|---|---|
| [`chip_plays_random_episode.yaml`](chip_plays_random_episode.yaml) | Automation: chip scanned → album? play it. Series? play the parked episode, then roll for the next one | Pick **ahead of time**, never while a kid is waiting. Start the dice with `script.turn_on`, so nothing waits for it. |
| [`pick_next_episode.yaml`](pick_next_episode.yaml) | Script: count the albums of a series, pick one at random, park its URI in a text helper | Two calls to the music service — that's why it runs in the background. No answer? Keep the old episode. |

**Placeholders:** `[reader_name_01]`, `[speaker_01]`, `[tag_id_01]`, `[series_artist_id_01]`, `[next_episode_01]` … —
the legend at the top of each file says what goes where. Replace them **including the brackets**.

## Build it yourself

1. Have Part 3 running (reader + speaker + one chip list).
2. Install the [SpotifyPlus](https://github.com/thlucas1/homeassistantcomponent_spotifyplus) integration (HACS).
   Each series is an **artist** there — copy its ID from the artist's share link.
3. Create **one text helper per series** (*Settings → Devices & services → Helpers → Text*, max. length 255).
4. Add `pick_next_episode.yaml` as a script (*Settings → Automations & scenes → Scripts → ⋮ → Edit in YAML*),
   so it gets the ID `script.pick_next_episode`.
5. Replace your Part 3 automation with `chip_plays_random_episode.yaml` and fill in your chips.
6. Test: scan a series chip twice — two different episodes. The second one should start right away.

## Build it with AI

Describe the **situation**, not the code. For example:

> *"I use Home Assistant with an ESPHome NFC reader (tag_scanned) and the SpotifyPlus integration.
> Some chips should play one album, others should stand for a whole series (a Spotify artist) and play a
> random album of it. Picking must not make my kid wait: keep the next random album ready in a text
> helper per series, play that one instantly, and pick the next one in the background afterwards.
> Write one automation and one script. Explain every step and tell me what could go wrong."*

Then **check it** — and test it with an album chip, a series chip and an unknown chip.
Idea: human. Code: AI. Checked: human.

## And then?

Once things can talk to each other, the real question starts: **what should talk to what?**
Lights that match the story, the volume by time of day, a sleep timer that fades out …

---
← [Part 3](../03-the-first-chip/) · Next: [Part 5 — What should talk to what?](../05-what-should-talk-to-what/)
