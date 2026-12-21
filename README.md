# Family wall calendar

A touch-friendly family calendar for an iPad. Everything is in one file, `index.html`.

- **Calendar**: day, week and month views. Each person has their own colour. Events can repeat every day, week, month or year.
- **Chores**: a column for each person. Tap the circle to tick a chore off. Stars count the chores done this week.
- **Meals**: breakfast, lunch and dinner for each day of the week.
- **Lists**: groceries, to-dos, packing and anything else.
- Tap a person's circle at the top to see only their things.
- **Whole family colour**: events for everyone get their own colour. Pick it under **Family** → **Whole family colour**.
- **Deleting**: tap an event, then tap **Delete** twice. The button turns red after the first tap.
- After 5 minutes with nobody touching it, the screen goes back to this week's calendar.
- **Google Calendar**: shows events from the Google calendars you choose, including anything you add with Muse.

## Way 1: open it from Claude (easiest, syncs between devices)

1. On the iPad, open **Safari** and sign in at claude.ai.
2. Open the calendar's claude.ai link.
3. Tap **Add family** and add each person.
4. Tap the orange **+** button to add events, chores or lists.

Anything you add here is saved to your Claude account. It shows up on any device where you open the same link.

## Show your Google Calendar (and anything Muse adds)

This only works in Way 1, because it uses the Google Calendar connector in your Claude account.

1. Open the calendar on claude.ai.
2. Tap **Set up Google Calendar** (under the month name), or go to **Family** → **Google Calendar** → **Set up**.
3. If claude.ai asks to let the page use Google Calendar, tap **Allow**.
4. Tick the calendars you want on the wall. To give a calendar its own colour, such as public holidays, tap its colour circle and pick one. Or pick a person to use their colour. Then tap **Save**.
5. If a calendar isn't in the list, paste its ID into the box and tap **Add**. In Google Calendar, the ID is under **Settings** → (the calendar) → **Integrate calendar** → **Calendar ID**.

Tap a Google event to change it:

- **Who is it for?** Pick a person, and the event takes their colour on the wall. For a repeating event, this applies every time it repeats. This choice is kept on the wall calendar only.
- **Title, date, time, place and notes** save straight to Google Calendar. The first time, claude.ai asks to let the page change your calendar: tap **Allow**. For a repeating event, these changes apply to that one day only. To change every repeat, use Google Calendar.
- **Delete** removes the event from Google Calendar. For a repeating event, choose **Delete this day** or **Delete every time**. Tap the button twice.
- Calendars you can only view, such as public holidays, can't be changed or deleted.

The page checks Google every 5 minutes. To pull in changes right away, tap the **Update** button at the top right of the calendar. It says "Updating…" while it works, then "Calendar is up to date".

**If Muse uses a different Google account** from the one connected to Claude, share that calendar with the connected account: in Google Calendar, go to **Settings** → (the calendar) → **Share with specific people**, add the connected account's email address, and choose **See all event details**. Then paste the shared calendar's ID into step 5.

## Way 2: host it free on GitHub Pages (saves on that iPad only)

1. On github.com, open this repository and go to **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Pick the branch that has `index.html` and the `/ (root)` folder, then tap **Save**.
4. After a minute or two, the page shows a web address like `https://<your-username>.github.io/Skylight/`. Open it in Safari on the iPad.

In this version, everything is saved in that iPad's Safari, not online.

## Make the iPad behave like a wall display

1. **Put it on the Home Screen.** In Safari, tap the **Share** button, then **Add to Home Screen**.
2. **Keep the screen on.** Go to **Settings** → **Display & Brightness** → **Auto-Lock** → **Never**. Keep the iPad plugged in.
3. **Lock it to the calendar (optional).** Go to **Settings** → **Accessibility** → **Guided Access** and turn it on. Open the calendar, then triple-click the top (or Home) button to start. This stops kids from leaving the app.
