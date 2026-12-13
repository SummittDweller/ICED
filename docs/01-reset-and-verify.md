# 01 - Reset the RC-5 and verify it is recording (2 hours)

Start time: ____:____   Planned check-ins: +5 min, +30 min, +60 min, +120 min

## A. Stop and back up

1. If the logger shows the play icon, hold the button for 5 seconds until the stop icon appears.
2. Plug it into the computer by USB and open ElitechLog (macOS/Windows).
3. Download and save any existing data (CSV/PDF) into `data/` before reconfiguring.

## B. Reconfigure

1. In ElitechLog, click **Quick Reset** (syncs the logger clock to the computer) or open **Parameters**.
2. Set the logging interval to 1 minute for this test (about 120 points in 2 hours).
3. Set start delay to 0, and make sure the start button is enabled (press-button start).
4. Click **Save Parameter**.
5. Unplug the logger and refit the cover.

## C. Start

1. Press and hold the button for 5 seconds until the play icon appears on the LCD.
2. Note the time started: ____:____
3. Place it where it will log (near the thing you want to measure).

## D. Verify over 2 hours

| Time | Check | OK? |
|---|---|---|
| +0 | Play icon shown; temperature displayed and plausible | |
| +5 min | Still running; reading changes sensibly (warm it in your hand: it should rise) | |
| +30 min | Icon still shows recording | |
| +60 min | Same | |
| +120 min | Stop (hold 5 s), connect USB, download in ElitechLog | |

After download confirm: about 120 records, timestamps at 1-minute spacing, first timestamp near your start time, no gaps. Save the CSV as `data/YYYY-MM-DD_test.csv`.

## Troubleshooting

- Won't start: hold the full 5 seconds; confirm press-button start is enabled; check the battery.
- Wrong timestamps: redo Quick Reset with the computer clock correct.
- Only reconfigure after stopping the logger and saving its data.
