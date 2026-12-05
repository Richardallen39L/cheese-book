Cheese Book v2.8.0 (web, Google Drive)
Upload index.html, sw.js and this README.txt to the cheese-book GitHub Pages repo (replace the old ones).
Suggested commit message: Cheese Book 2.8.0: maturing tickbox and stages, ageing events to Google Calendar

New in 2.8.0 (includes 2.7.0)
- Maturing tickbox: Edit recipe now has a Maturing box with "This cheese has a maturing period". Tick it for a cheese that matures; leave it clear for one eaten fresh (no Ready date beyond the make, no calendar button, no After-the-make rows).
- Maturing stages can be entered and edited there: stage, days, temp, pH, with + Stage and delete. Stages run one after another from the day the make finishes; 0 days is a single-day point (a weigh or taste). Save checks every stage has a description and a number of days.
- Recipes that already had ageing stages and were never ticked are treated as maturing until you open and save them.
- The calendar button uses the recipe's current stages, so a make saved before you added the stages can still be put in the calendar. If a cheese is ticked but has no stages, the make shows a note to add them.

In 2.7.0
- Add to Google Calendar: open a saved make under Make log (click its date) and press Add to Google Calendar. One all-day event is created per ageing stage ("After the make" steps in the recipe), spanning the stage's days, plus a "<cheese>: ready" event on the ready date. Events go into your calendar "Cheese and Salami".
- The ageing clock starts on the day the last step of the make was ticked (the actual time, not the plan). A stage with 0 days is a single-day event. Part days are rounded to whole days (all-day events).
- Each event's description gives the stage, its days and end date, temperature and pH where the recipe has them.
- The make remembers which events it added, so pressing the button again cannot duplicate them. Remove from calendar deletes this make's events (and tolerates ones you have already deleted in Calendar).
- Calendar sign-in is separate from the Drive sign-in: Drive keeps its current scope and nothing changes for Drive. The first time you press Add, Google asks for Calendar access (allow pop-ups for the site if nothing appears). Uses the same Google Cloud client ID and the Calendar scopes already set up for Recipe Book.
- Not in this version: turn/wash/weigh reminders (the recipes only hold stage lengths), and an ageing Today list.
