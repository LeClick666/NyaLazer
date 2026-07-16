# NyaLazer

A fork of [osu!lazer](https://github.com/ppy/osu) built for **nyaosu**, a small private server.
It only ever connects to `lazer.nyaosu.my` — it cannot connect to the official osu! servers.

## Download

Grab **`NyaLazer-win-Setup.exe`** from the [latest release](https://github.com/LeClick666/NyaLazer/releases/latest)
and run it. It updates itself from this repository afterwards — no need to download it again.

Windows x64 only for now.

## What is different from stock osu!lazer

| | stock osu!lazer | NyaLazer |
|---|---|---|
| Ranked maps | only Ranked/Approved award pp | **every map awards pp** — graveyard, loved, unranked |
| Relax / Autopilot | unranked, heavy pp penalty | **scored exactly like nomod**, full pp, tracked in your profile |
| Mods | most mods are unranked | **every mod is ranked** |
| Server | osu.ppy.sh | nyaosu (private) |

### Extra mods

- **Timing Assist** — widens the hit window so a tap that is roughly on the beat counts as a
  perfect 300. Optionally adapts to how you are playing, gives more help on dense streams, and
  can rescue a note you were about to miss outright. It never assists aim.
- **Metronome** — ticks along with the map during gameplay, with a downbeat accent.
  Toggle it mid-play with **M**.

## Licence

osu!lazer is MIT licensed by ppy Pty Ltd; this fork keeps that licence. See
[LICENCE](https://github.com/ppy/osu/blob/master/LICENCE). This project is not affiliated with or
endorsed by ppy.
