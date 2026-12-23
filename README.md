# MAN PWR

A phone-first weekly goal tracker for personal use. The site is a static GitHub Pages app; Firebase Authentication handles email-link sign-in and Cloud Firestore stores goal settings and weekly check-ins.

## Current features

- One goal per editable category, with a weekly target from 1 to 7 days.
- Sunday-to-Saturday check-ins. Past days can be corrected; future days are disabled.
- Weekly progress and an overall completion percentage.
- Individual weekly progress charts for each goal, an overall chart, and expandable week-by-week history.
- Up and down buttons on the homepage to reorder goals; order is saved to your account.
- Each goal can start immediately or on Sunday. A goal started midweek gets a scaled target for the days remaining; its partial first week is left out of history.
- Deleting a goal immediately deletes its check-ins and history.
- A short celebration when a weekly target is reached.
- Email-link sign-in. The browser remembers the session on that device.
- No in-app backup or export in the first version.

## Connect Firebase

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/). The no-cost Spark plan is enough for this personal tracker.
2. Add a **Web app** in Project settings. Copy its Firebase configuration values into the `firebaseConfig` object in `index.html`. The web config is public by design; do not put a service-account key or other secret in the site.
3. In **Authentication → Sign-in method**, enable **Email/Password** and then enable **Email link (passwordless sign-in)**.
4. In **Authentication → Settings → Authorized domains**, add `barkerj24.github.io`.
5. Create a **Cloud Firestore** database. Do not leave it in unrestricted test mode.
6. Publish the rules in `firestore.rules` in the Firestore Rules tab. They allow each signed-in account to access only its own data.
7. In **Authentication → Settings → Authorized domains**, confirm the domain is listed. The sign-in link returns to:
   `https://barkerj24.github.io/Self_Improvement/`

Firebase's Spark plan currently limits email-link sign-in messages to 5 per day. The app keeps the sign-in session on the same browser, so daily visits should not normally need a new email.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)`, then save.
4. After GitHub publishes the site, open `https://barkerj24.github.io/Self_Improvement/` on your phone and request a sign-in link.

## Data layout

Each account's data is under `users/{uid}/goals/{goalId}`. Each goal stores its start date, configuration history, and optional pending Sunday changes. Weekly completion dates are stored under `users/{uid}/goals/{goalId}/weeks/{weekStart}`. Removing a goal removes its weekly records as well.

## Security note

The Firebase browser configuration is visible to visitors, as is normal for Firebase web apps. Privacy comes from the Firestore rules, which must be published before using real data. Never replace those rules with public read/write access, and never add a Firebase service-account or Admin SDK key to this public repository.
