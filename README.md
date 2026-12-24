# Time Together · Trip Planner

A small, phone-friendly planner for our Tadoussac & Saguenay Fjord trip (Sept 12–17, 2027).
It shows what's booked, what to book next, the day-by-day plan, park passes and a packing list.

## Files

| File | What it is |
|---|---|
| `index.html` | The app (landing page + planner). |
| `trip.json` | **The shared data.** Booking statuses, notes, days, packing list. Edit this to update the app for both of us. |
| `manifest.webmanifest`, `assets/` | Icons and the hero picture, so it can be added to a phone's home screen. |

## Put it online with GitHub Pages

1. On GitHub, create a new repository (for example `time-together`).
2. Click **Add file → Upload files**, drag in everything from this folder (keep the `assets` folder), and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/time-together/`. Send that link to Tim.

## Mark something as booked

1. Open the app and tap **Edit trip.json on GitHub** (at the bottom of the Bookings section), or open `trip.json` in the repository and click the pencil icon.
2. Find the item (for example `"id": "zodiac"`) and change `"status": "todo"` to `"status": "booked"`.
   Statuses: `booked`, `todo`, `optional`, `skipped`.
3. Optionally update `"note"` and the `"updated"` date at the top.
4. Click **Commit changes**. Refresh the app after a minute or two. Tim sees the same thing.

Keep the quotation marks and commas exactly as they are. If the page stops showing changes after an edit, a comma or quote is probably missing. GitHub's editor highlights the problem line.

To let Tim edit too, add him under **Settings → Collaborators**.

## Add it to a phone

Open the link in Safari (iPhone) or Chrome (Android), then **Share → Add to Home Screen**. It opens like an app.

## Privacy

A GitHub Pages site is public to anyone who has the link, even though search engines are asked not to list it.
This one shows when we're away and where we're staying. So:

- Never put confirmation numbers, phone numbers, addresses or payment details in `trip.json`.
- Consider a private repository: Pages from a private repo needs a paid GitHub plan (GitHub Pro).
- Or remove the hotel and cabin names if you'd rather not have them online.

## Packing ticks

Ticks in the packing list are saved in each phone's browser, not shared, so each of us can tick our own bag.
