# Tesla Order Tracker

An iPhone app that keeps an eye on your Tesla order and tells you when your **estimated delivery date** changes.

> **Not affiliated with Tesla.** This is an independent app. It uses the same unofficial endpoints as Tesla's own app, so it can stop working if Tesla changes them.

## What it does

- **Shows your estimated delivery.** You see the delivery window or appointment, plus your VIN, delivery tasks and order status once Tesla provides them.
- **Checks in the background.** You choose how often: every 1, 4, 8, 12 or 24 hours. iOS decides exactly when checks run, so they can come later than you set.
- **Notifies you when something changes.** That includes the delivery window, appointment, VIN, ETA or order status. You can also get a quiet notice after every check.
- **Check history.** See the last 12 checks, when each ran and what delivery estimate it saw, with changes marked.
- **Inventory browser.** Browse Tesla's inventory with your own filters. Cars that match, and cars that are new since your last look, are marked.
- **Dark, light or system appearance.**

Requires iOS 17 or later.

## Privacy

Signing in to a third-party app with your Tesla account takes trust, so here's exactly what happens:

- **You sign in on Tesla's own page.** The app keeps only the sign-in token, stored in your iPhone's Keychain.
- **The app talks only to Tesla's servers.** There's no developer server and no analytics, and nothing about you or your order is sent to me.
- **You can check this yourself.** Turn on **Settings › Privacy & Security › App Privacy Report** on your iPhone, use the app for a while, then look at which domains it contacted.
- **You can cut off access at any time.** Sign out in the app (**⋯ › Sign Out**), or change your Tesla password.

## Reporting a bug

Please [open an issue](https://github.com/ChadDa3mon/Tesla-Order-Status/issues/new) and include:

1. **What happened**, and what you expected to happen.
2. **Steps to reproduce it**, if you can.
3. **Your iPhone model and iOS version** (Settings › General › About).
4. **The app version** (Settings › Tesla Order › Version, or from the App Store/TestFlight listing).
5. If it's about background checks or notifications: what **⋯ › Check Status** shows. A screenshot with personal details blurred is fine.

### ⚠️ Don't post personal details

Issues are **public**. Before posting, remove or blur:

- Your **order reference number** (starts with `RN`) and **VIN**
- Your name, email, address or delivery location
- Anything from the **Raw API response** section of the order screen, unless you've removed every personal value from it

If a bug can only be shown with personal data, say so in the issue and we'll find another way to share it.

### Common issues

| Problem | What to try |
|---|---|
| Background checks don't seem to run | Make sure Background App Refresh is on (Settings › General › Background App Refresh), Low Power Mode is off, and you haven't swiped the app away in the app switcher. iOS often runs checks only a few times a day. |
| No notifications | Settings › Notifications › Tesla Order: make sure notifications are allowed. Use **⋯ › Settings › Send Test Change Alert** to check. |
| A field shows "—" or is missing | Tesla may not have provided it yet, or Tesla changed its data. If it should be there, open an issue (see "Don't post personal details" above). |
| Signed out unexpectedly | Tesla sometimes ends sign-in sessions, for example after a password change. Sign in again. |

## Feature requests

Ideas are welcome. [Open an issue](https://github.com/ChadDa3mon/Tesla-Order-Status/issues/new) and describe what you'd like the app to do.
