# Track Pace — trackside timing app

A single HTML file. No install, no account, works offline once loaded.

## Getting it onto your phone

1. Put `track-pace.html` somewhere your iPhone can reach it. Easiest routes:
   - AirDrop the file from your Mac to your iPhone, then open it in Safari.
   - Or drop it in iCloud Drive, open Files on the phone, tap the file, tap Share, Open in Safari.
2. In Safari, tap the Share button, then **Add to Home Screen**.
3. Name it "Track Pace". Tap Add.

It now launches full screen with no Safari chrome, like a normal app. Settings are remembered on the phone.

## The screen

| Position | What it shows |
|---|---|
| Top left | Running clock, tenths of a second |
| Top right | Cumulative distance in metres, yellow |
| Middle | The hero number, huge |
| Below hero | Pace, 5k, 10k, half, marathon in a row |
| Lower buttons | &minus; Lap, preset distance, + Lap |
| Bottom | Start / Stop, Reset |

**Tap the hero number** to cycle it: pace, 5k, 10k, half, marathon. It remembers your pick. Tapping a cell in the row below jumps straight to that one.

## Running a session

Group start, one clock, read the number as each runner comes through.

**Single rep, 400m**

1. Check the preset says 400 m. Tap the preset button to cycle it if not.
2. Tap **Start** as the group goes.
3. Read the hero number aloud as each runner crosses the line. The pace and projections recalculate every frame, so whatever is on screen is that runner's number at that moment.
4. Tap **Stop** after the last runner.
5. Hold **Reset** for one second to zero the clock and return the distance to your preset.

**Continuous 1200m**

1. Preset 400 m, tap Start.
2. As they come through 400, tap **+ Lap**. The clock keeps running and the distance shows 800.
3. Tap **+ Lap** again at 800. Distance shows 1200.
4. Pace is now the average across the whole 1200m, not the last lap. That is the number you want for a projection.

Mis-tapped? **&minus; Lap** steps the distance back.

**6 x 400m off 90 seconds**

Stop, hold Reset, Start again for each rep. Three actions between reps.

## Settings (gear icon, top right)

**Lap length** — 400m or 300m. Changes the +/&minus; Lap step and the preset list.

**Projection model** — Riegel or Flat.

Riegel is the standard endurance equivalence formula: T2 = T1 x (D2/D1)^1.06. It slows the projection as distance grows, which is what actually happens to runners. Use this by default.

Flat holds the current pace the whole way. It answers "if you held this exact pace" and nothing more. When Flat is on, the hero label reads "5k Projection · flat" so you know which number you are calling out.

The difference is large, so it is worth knowing which one you are reading:

| 400m lap | Pace | Riegel marathon | Flat marathon |
|---|---|---|---|
| 1:15 | 3:08 /km | 2:54:23 | 2:11:52 |
| 1:30 | 3:45 /km | 3:29:16 | 2:38:14 |
| 1:40 | 4:10 /km | 3:52:31 | 2:55:49 |
| 2:00 | 5:00 /km | 4:39:01 | 3:30:59 |

**Keep screen awake** — holds the display on while the clock runs. On by default. It uses battery, so turn it off if you are timing all evening on a low charge.

**Reset** — Hold or Tap. Hold is the default and needs a full second, with a red bar filling the button so you can see it arming.

## A caution worth passing on

A single 400m tells you very little about a marathon. The projection is a coaching prompt, not a prediction. It is most trustworthy when the rep is longer, the effort is even, and the athlete has the endurance base to back it up. A 1200m at steady effort gives a far more honest 5k number than one hard 400m.

The app makes this visible. A runner holding 90 seconds per lap reads a 3:29:16 Riegel marathon off one lap, 3:20:44 off 800m, and 3:15:55 off 1200m. Same pace, different confidence.

## Checked

All pace and projection figures were verified against an independent Python implementation. Reference check: a 20:00 5k projects to 41:42 for 10k, 1:32:00 for the half and 3:11:49 for the marathon, which matches published Riegel equivalence tables.
