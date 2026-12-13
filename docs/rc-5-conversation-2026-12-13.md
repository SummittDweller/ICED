# RC-5 conversation: December 13, 2026

## Starting and verifying recording

The [dashboard screenshot](rc-5-dashboard-2026-12-13.png) shows **Wait for
start** and **0 points**: the logger was not recording when captured.

1. Unplug it, then hold its **play/start button** for about 5 seconds until
   the play icon appears; release it.
2. The screenshot shows a **15-minute interval** and **zero start delay**.
   After at least 15 minutes, reconnect and use **Reload Data** to confirm
   points and timestamps appear. The [test runbook](01-reset-and-verify.md)
   instead recommends a 1-minute interval for a two-hour test.
3. Avoid **Quick Reset** if there is data you need to preserve.

## Battery display

**Battery `--`** means the dashboard is not showing a battery reading; it does
not establish that the battery is dead or healthy. The reason it is
unavailable cannot be confirmed from the screenshot. Check the logger's own
battery indicator and test it unplugged.
