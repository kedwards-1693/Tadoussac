# Time Together · Trip Planner

A small, phone-friendly planner for our Tadoussac & Saguenay Fjord trip (Sept 12–17, 2027).
It shows what's booked, what to book next, the day-by-day plan, park passes and a packing list.

## Files

| File | What it is |
|---|---|
| `index.html` | The app (landing page + planner). |
| `trip.json` | **The shared data.** Booking statuses, notes, days, packing list. Edit this to update the app for both of us. |
| `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | The home-screen icon. |
| `assets/` | Optional spare copy of the picture (it's also built into `index.html`). |

## Put it online with GitHub Pages

1. On GitHub, create a new repository (for example `time-together`).
2. Click **Add file → Upload files**, drag in everything from this folder (keep the `assets` folder), and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/time-together/`. Send that link to Tim.

## Mark something as booked (from your phone)

**One-time setup on each phone**
1. In the app, scroll to the bottom of **Bookings**. Tap **GitHub's new key page** and sign in.
2. Name the key (for example "Trip planner, Kirsty's phone"), and set an expiry date after the trip.
3. Under **Repository access**, choose **Only select repositories** and pick this repository.
4. Under **Permissions → Repository permissions**, set **Contents** to **Read and write**. Leave everything else alone.
5. Tap **Generate token**, copy it, go back to the app, paste it into **GitHub key**, check the username and repository name, and tap **Connect**.

**After that:** tap **Update** on any booking, choose Booked / To book / Optional / Skipped, edit the note if you like, and tap **Save**. Tim sees it the next time he opens the app (allow a minute or two).

**For Tim's phone:** GitHub keys only work on repositories the key's owner owns, so make a second key from *your* account (name it "Trip planner, Tim's phone") and paste it into the app on his phone.

**Keeping it safe:** the key can only change this one repository. Don't put confirmation numbers or payment details in notes. To remove it from a phone, tap **Disconnect this phone**. To cancel a key completely, go to GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens and delete it.

**Editing by hand still works:** open `trip.json` on GitHub, click the pencil, change `"status"` to `booked`, `todo`, `optional` or `skipped`, and commit. Keep the quotation marks and commas exactly as they are.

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
