# Icewind Dale Almanac

A weather and calendar tool for Dungeon Masters running campaigns in Icewind Dale. It rolls the weather hour by hour, tracks the Harptos calendar, and keeps your events, reminders and notes, so the current conditions are one glance away during a session.

It is a single native Windows program of about 1.4 MB. There is nothing to install, it starts instantly, and it uses no CPU while idle.

## Download

Get `release/IcewindDaleWeatherHelper.exe` and run it. It needs 64-bit Windows.

The exe is not signed, so Windows SmartScreen may warn on first launch. Choose **More info → Run anyway**.

## Features

- **Seeded, chained weather.** One seed rolls the whole campaign. Each day continues from the night before, and the same seed always gives the same weather.
- **The current hour at a glance.** A realistic scene of the weather, its name, the temperature with cold tier and save DC, wind, severity, natural light, the forecast and every effect in play.
- **Time control.** Step the clock by 5 minutes, 30 minutes or an hour in either direction, or drag along the 24-hour timeline. Stepping past midnight advances the day.
- **Harptos calendar.** Months, tendays, festivals, Shieldmeet and the phases of Selûne, with each recorded day's weather and temperature.
- **Events and reminders.** One-time or repeating, lasting from 1 to 30 days. Every day of a multi-day event opens the same event and note.
- **Notes** for each day, and an **upcoming** list for the next ten days.
- **Wind sound** that follows the weather, with an **Interior** mode that muffles it as heard from indoors.
- **°F / °C** switch.
- **Dice ledger** showing every roll behind a day, hidden behind a small dice button until you want it.
- **Backup** export and import as a JSON file.

## Keys

| Key | Action |
|---|---|
| Right or Space / Left | Forward / back 1 hour |
| Shift + Right / Left | Forward / back 30 minutes |
| Ctrl + Right / Left | Forward / back 5 minutes |
| N | Advance to the next day |
| Ctrl + Z | Undo the last day step or event deletion |
| PgUp / PgDn | View the previous / next day |
| T or Esc | Back to today |
| E | New event or reminder |
| O | Write a note |
| M | Sound on / off |
| I | Interior (muffled) sound |
| F2 | Settings |
| F1 | Show all keys |

## Your data

The campaign is saved automatically to `%APPDATA%\IcewindDaleAlmanac\state.json`. For a portable setup, put a `state.json` next to the exe and it will be used instead.

Use **Settings → Export** to make a backup file and **Import** to restore one.

## Building from source

The app is written in C and lives in `native/`. It links only DLLs that ship with Windows.

Build the exe on Linux with `mingw-w64` installed:

```bash
native/build.sh
```

The result is `native/build/IcewindDaleWeatherHelper.exe`.

Run the tests (needs `gcc` and `node`):

```bash
native/test/run.sh
```

Regenerate the twelve scene images (needs Python with `numpy` and `Pillow`), then rebuild their thumbnails (needs ImageMagick):

```bash
python3 tools/gen_assets.py
```

```bash
THUMBS=1 native/build.sh
```

More detail is in [native/README.md](native/README.md), and the full behaviour is specified in [native/SPEC.md](native/SPEC.md).

## Repository layout

```
native/src/      C sources: weather engine, saved state, sound, user interface
native/assets/   The twelve weather scenes and their thumbnails
native/test/     Tests, including a comparison of the engine against its JavaScript reference
tools/           Script that generates the scene images
release/         The ready-made exe
Images/          Application icon
main.py          The original Python version (see below)
```

## Original Python version

`main.py` is the first version of this tool, a small CustomTkinter app that rolls one day of weather at a time. It is kept for reference and is no longer the shipped program.

To run it:

```bash
pip install customtkinter Pillow
```

```bash
python main.py
```

Known issue: with Windows display scaling above 100%, its window grows each time the displayed weather changes.

## Attribution

The weather progression rules come from a Reddit post by **Jee_Day_Eye**: [I created a weather events and effects tracker](https://www.reddit.com/r/DMAcademy/comments/j1148q/i_created_a_weather_events_and_effects_tracker/).

## License

This project is free to use and modify. Credit to **Jee_Day_Eye** for the original weather tracking logic.
