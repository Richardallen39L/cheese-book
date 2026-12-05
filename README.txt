Cheese Book v3.0.0 (web, Google Drive) - baseline
Upload all the files in this zip to the cheese-book GitHub Pages repo (replace the old ones).
Suggested commit message: Cheese Book 3.0.0: baseline - chart and free windows in dropdowns

New in 3.0.0 (baseline; includes 2.7.0 to 2.10.0)
- Version 3.0.0 is the new baseline for Cheese Book.
- The plan page now goes straight to the ingredients and the steps. The chart and the free windows are dropdowns (closed by default; the free windows heading shows how many there are). Each stays open or closed while you change the start time or milk. Print chart opens the chart for the print and puts it back afterwards.

In 2.10.0
- Edit recipe now looks and works like Recipe Book's editor: its own page with Save and Cancel at the top and bottom, a Name card, a tick strip for "This cheese has a maturing period", an amber Maturing stages panel, an Ingredients card and a Method card. The plan, chart and make log are hidden while you edit.
- Method steps are no longer a table of boxes. Each step is one row: up/down arrows, the step number, the text, then a quiet line with Time, alongside, Temp, pH, Attendance, "chart ends here", + Sub-steps (the sub-steps box only appears when the step has sub-steps or you press the link), + Step below and delete. The chart-end step is shaded.
- Ingredients have up/down arrows too, and Amount, Unit and Ingredient are separate columns.
- Cheese calendar events are now yellow (Google Calendar colour Banana). Events added earlier keep their old colour: Remove from calendar on the make, then Add again.

New in 2.9.0 (includes 2.7.0 and 2.8.0)
- Calendar events are now discrete instead of long bars. Each maturing stage has a Calendar choice in Edit recipe: Stage start only (one event), Every day (one event per day of the stage, "day 3 of 14"), or Every week (one event a week, "week 2"). Stages with 0 days are one event. A "<cheese>: ready" event is still added on the ready date.
- Stages entered before this version whose text says "daily" default to Every day; everything else defaults to Stage start only. Change them in Edit recipe and save.
- A batch of more than 60 events asks you to confirm first.
- The zip now holds the complete set of app files.

- Maturing tickbox: Edit recipe now has a Maturing box with "This cheese has a maturing period". Tick it for a cheese that matures; leave it clear for one eaten fresh (no Ready date beyond the make, no calendar button, no After-the-make rows).
- Maturing stages can be entered and edited there: stage, days, temp, pH, with + Stage and delete. Stages run one after another from the day the make finishes; 0 days is a single-day point (a weigh or taste). Save checks every stage has a description and a number of days.
- Recipes that already had ageing stages and were never ticked are treated as maturing until you open and save them.
- The calendar button uses the recipe's current stages, so a make saved before you added the stages can still be put in the calendar. If a cheese is ticked but has no stages, the make shows a note to add them.

In 2.7.0
- Add to Google Calendar: open a saved make under Make log (click its date) and press Add to Google Calendar. All-day events are created from the ageing stages ("After the make" steps in the recipe), plus a "<cheese>: ready" event on the ready date. Events go into your calendar "Cheese and Salami".
- The ageing clock starts on the day the last step of the make was ticked (the actual time, not the plan). A stage with 0 days is a single-day event. Part days are rounded to whole days (all-day events).
- Each event's description gives the stage, its days and end date, temperature and pH where the recipe has them.
- The make remembers which events it added, so pressing the button again cannot duplicate them. Remove from calendar deletes this make's events (and tolerates ones you have already deleted in Calendar).
- Calendar sign-in is separate from the Drive sign-in: Drive keeps its current scope and nothing changes for Drive. The first time you press Add, Google asks for Calendar access (allow pop-ups for the site if nothing appears). Uses the same Google Cloud client ID and the Calendar scopes already set up for Recipe Book.
- Not in this version: turn/wash/weigh reminders (the recipes only hold stage lengths), and an ageing Today list.
