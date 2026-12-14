# Планер (Planner) 2027

A one-page year planner for 2027 based on the Russian production calendar.

**Live page:** https://bulatnsbln.github.io/planner-2027/

## Features

- All twelve months on one page, weeks starting on Monday.
- Working days and weekends/public holidays in different colours, with a working-day count per month and for the year (247 working days, 118 days off).
- Shortened pre-holiday days are marked with a dot (Feb 20, Apr 30, Jun 11, Nov 3).
- Moved days are taken into account: Saturday Feb 20 is a working day, Feb 22, Nov 5 and Dec 31 are days off.
- Custom marks: click the first and last day of a range, pick one of ten colours and add a label. Marks are saved in the browser's `localStorage` and shown on hover.
- A switch to hide weekends and holidays.
- Past days are crossed out, today is outlined, and a counter shows the days (and working days) left in the year.
- Light and dark themes follow the system setting.

## Usage

Open the live page above, or open `index.html` in a browser. No build step and no dependencies.

The page is served by GitHub Pages from the `main` branch root.

To preview another date, run `setToday('30.05.2027')` in the browser console, and `resetToday()` to go back.
