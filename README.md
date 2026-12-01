# AI Budget Calendar

A single-file HTML app for pacing your monthly AI usage across the remaining workdays of the month.

## Usage

Open `index.html` in a browser. No build or dependencies needed.

- **Monthly budget / Unit**: Your total monthly AI allowance (e.g. `300 requests` or `$` for dollars).
- **Used this month**: How much you've used so far in the month you're viewing (saved per month).
- **Count today as a remaining day**: Whether today's budget is still available.
- **Calendar**: Weekends are excluded automatically. Click any weekday to toggle it as Out of Office (OOO); the per-day allowance recalculates immediately.

The per-day allowance is `(budget - used) / remaining non-OOO weekdays`. The progress bar shows usage against the expected pace for the elapsed workdays.

All data is stored in your browser's `localStorage`.
