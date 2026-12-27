# Family wall calendar

A touch-friendly family calendar for an iPad. Everything is in one file, `index.html`.

- **Calendar**: day, week, month and **Hours** views. Each person has their own colour. Events can repeat every day, week, month or year.
- **Hours**: the week laid out hour by hour, with a red line at the current time. On a phone it shows 3 days. Tap an empty time to add an event at that hour.
- **Birthdays**: add a birthday next to each name under **Family**. Birthdays show on the calendar every year, and a countdown appears above the calendar in the 60 days before.
- **Chores**: a column for each person. Tap the circle to tick a chore off. Give a chore a **Time of day** (Morning, Afternoon or Evening) to group it into a routine.
- **Stars and rewards**: each chore earns stars (1 unless you pick another number) for the person it's for. Unticking takes them back. Tap **Rewards** on the Chores page to add rewards like "Movie night, 20 stars". When someone has enough stars, a **Redeem** button appears. Tap someone's star count to give bonus stars or fix a mistake.
- **Meals**: breakfast, lunch, dinner and a snack for each day of the week.
- **Recipes**: tap **Recipes** on the Meals page to save recipes with ingredients, steps and notes. Open a recipe to add its ingredients to the Groceries list or put it on the meal plan.
- **Paste a recipe from ChatGPT**: in ChatGPT, tap the copy button under the recipe. On the calendar, go to **Meals** → **Recipes** → **+**, press and hold the **Paste a recipe** box, and tap **Paste**. The name, ingredients, steps and notes fill in by themselves. Check them, then tap **Save**. This also works for recipes copied from a website or a message.
- **Lists**: groceries, to-dos, packing and anything else.
- **Photos**: tap **Add photos** to put family photos on the calendar. They play as a slideshow when nobody has touched the screen for a while (10 minutes unless you change it in Settings). Tap the slideshow to stop it.
- **Board**: a whiteboard to draw on with a finger. Pick a colour and pen size, or the eraser. Drawings show on every device. **Clear** needs two taps.
- **Timer**: tap the stopwatch button at the top and pick a time, or type your own hours, minutes and seconds and tap **Start**. A big countdown shows at the bottom of the screen. When time is up, the screen turns orange and an alarm plays until you tap **OK** (it stops by itself after 2 minutes). Tap **Test sound** to check the volume. The calendar has to be open on the screen for the alarm to ring.
- **Settings** (the gear button): night mode and the photo slideshow. These settings only change the device you set them on, so phones aren't affected.
- **Night mode**: turn it on in Settings and pick the hours (for example 10 PM until 6:30 AM). During those hours, the screen dims to a quiet clock one minute after the last touch. Tap to wake it. **Preview night screen** shows what it looks like.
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

Only people who can edit the calendar can add or delete photos. Everyone else sees them.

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

In this version, everything is saved in that iPad's Safari, not online. Photos and Google Calendar don't work in this version.

## Make the iPad behave like a wall display

1. **Put it on the Home Screen.** In Safari, tap the **Share** button, then **Add to Home Screen**.
2. **Keep the screen on.** Go to **Settings** → **Display & Brightness** → **Auto-Lock** → **Never**. Keep the iPad plugged in.
3. **Lock it to the calendar (optional).** Go to **Settings** → **Accessibility** → **Guided Access** and turn it on. Open the calendar, then triple-click the top (or Home) button to start. This stops kids from leaving the app.
