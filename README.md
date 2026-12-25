# White Family Hub

Family to-dos, calendar, meals, groceries, workouts, a church-calendar layer and a Glance wall screen with the saint of the day. It's a static site (no build step) on GitHub Pages, with data in a Firebase Realtime Database. Nothing loads until someone signs in with the family email.

This copy starts empty: no members, tasks, calendars, meals or workout data. Members, lists and calendars are added in the app.

## Setup checklist

Already done: Firebase project `white-family-hub` (config is in `js/core.js`), Realtime Database, rules, Email/Password sign-in. Still to do: the family email (created in step 1.4), members (setup screen on first launch), calendar IDs (Settings → Google Calendar), and the repo secrets in step 4.

**1. Firebase** ([console](https://console.firebase.google.com/))
1. Create a project, then **Build → Realtime Database → Create database** (pick the closest region, start locked).
2. **Authentication → Sign-in method** → enable **Email/Password**. Under **Settings → Authorized domains**, add `yaskanamori139-creator.github.io`.
3. **Realtime Database → Rules**: paste `database.rules.json` and **Publish**. (Or `firebase deploy --only database` from a computer.)
4. Create the family account once: **Authentication → Users → Add user**, or open the hub with `?create=1` and tap **Create family account**. Use the plain URL on every device after that.
5. **Project settings → Your apps → Add app (Web)**, copy the config object, and paste it over the placeholders in `FIREBASE_CONFIG` at the top of `js/core.js`.

**2. GitHub Pages**: push to `main`, then **Settings → Pages → Deploy from a branch → main / (root)**. The site is at `https://yaskanamori139-creator.github.io/White-Family-Hub/`.

**3. First launch**: sign in, then add family members and lists on the setup screen. Workouts (Street Parking) appear for members named **Dad** or **Mom**.

**4. Google Calendar sync (optional)**, run by `.github/workflows/gcal.yml` every 10 minutes:
1. Firebase **Project settings → Service accounts → Generate new private key** (a JSON file).
2. In [Google Cloud console](https://console.cloud.google.com/) for the same project, enable the **Google Calendar API**.
3. Repo **Settings → Secrets and variables → Actions**: add `GCAL_SA_KEY` (the whole JSON file) and `FIREBASE_DB_URL` (`https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com`).
4. In Google Calendar, share each calendar with the service account's `client_email`, with **Make changes to events**.
5. In the hub, **Settings → Google Calendar**: add each calendar ID and who it belongs to. Status shows there after the next run.

**5. Phone reminders (optional)**: uses the same workflow and secrets. Enable the **Firebase Cloud Messaging API** in Google Cloud for the project. On each phone, open **Settings → Phone reminders** and turn them on. iPhones must add the hub to the Home Screen first (iOS 16.4+).

**6. Updates**: every change bumps the build with `sed -i "s/OLD-BUILD/NEW-BUILD/g" index.html` so wall screens reload.

## File map

The hub has no build step. `index.html` holds only the page markup and loads everything else in order as plain scripts, so globals are shared across files.

- `index.html`: head, page markup, and the inline `HUB_BUILD` line. Screens reload when `HUB_BUILD` changes, and every CSS and JS tag carries `?v=<HUB_BUILD>` so the new files load fresh. To bump, replace the old build string everywhere in `index.html` (for example `sed -i "s/OLD-BUILD/NEW-BUILD/g" index.html`).
- `css/hub.css`: all hub styles.
- `js/core.js`: Firebase, setup, state, theme and utils, sidebar, app start, Google Calendar fetch.
- `js/tasks.js`: tasks view, list page (kanban), list view, task CRUD, celebration, list CRUD, member edit.
- `js/calendar.js`: overview and calendar.
- `js/settings.js`: import, settings, Firebase sync, mass update, render view, quick links.
- `js/workouts.js`: Street Parking workouts.
- `js/input.js`: on-screen keyboard, icon rail, phone tabs (bottom bar and + button), natural-language quick add, chore rotation.
- `js/glance.js`: Glance idle screen (events, weather, saint of the day), meal plan to groceries, auto-update, saint of the day.
- `js/groceries-meals.js`: groceries, meal plan and freezer meals.
- `js/smart.js`: smart hub (brief, auto-roll, kid mode, rotation, dinner ideas, learned groceries, before-you-leave).
- `js/push.js`: phone reminders opt-in (Settings → Phone reminders); `.github/push-reminders.mjs` sends them every 10 minutes from the Google Calendar workflow.
- `js/boot.js`: boot and service worker registration.
- `sw.js`: offline service worker. If you add a JS or CSS file, add it to `PRECACHE` there and add its tag to `index.html`.

Syntax check: `for f in js/*.js sw.js; do node --check "$f"; done`
