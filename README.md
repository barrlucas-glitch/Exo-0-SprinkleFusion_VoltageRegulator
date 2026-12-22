# EXO 0 Avionics Boards

KiCad projects and supporting work for the two EXO 0 custom avionics boards:

| Board | Owner | What it does |
| --- | --- | --- |
| **Sprinklefusion** | Lucas | Magnetic switch board. A magnet turns power on and off; it provides switched battery to the Sprinklemini and pyro. Replaces the Featherweight magnetic switch. |
| **Regulator board** | Prath | Takes switched battery in and puts out a lower regulated voltage (adjustable about 3 to 12 V). Replaces the AITRIP LM2596 that powers the Featherweight GPS. |

Reviewers: Greg and Edwin.

## Folder layout

```
sprinklefusion/          Lucas's board
  kicad/                 KiCad project (schematic, later PCB)
  simulation/            LTspice or KiCad sim files, plus a plot of each result
  calculations/          Design calculations and ratings checks, with sources and page numbers
  testing/               Test procedures and results
  datasheets/            README with links to every part's datasheet
regulator-board/         Prath's board (same layout)
interface/               The connection between the two boards
docs/                    Reviews, slides and links to the requirements sheet
```

## KiCad version

Both boards use **KiCad [version]** (check in KiCad under Help → About). Don't open a project in a newer version: KiCad upgrades the files and the other person's older KiCad can't read them.

## How we work

1. **Pull before you start** (get the latest changes).
2. Work only on your own board's files. KiCad files don't merge well, so two people must never edit the same schematic at once.
3. **Commit often**, with a message that says what changed, for example:
   - `Sprinklefusion: add reverse-battery protection block`
   - `Regulator: feedback resistor calc for 4.0 V output`
4. **Push** when you finish a session so everyone sees it.

## Ground rules (from the Phase 2 plan)

- Put a source link next to every number.
- Everything for both boards lives in this repo.
- No e-matches or pyro on anything we build until Greg and Edwin have taught us how to handle them.
- Set the power supply current limit before connecting anything. Nobody runs a high-current test alone.
