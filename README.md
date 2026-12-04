# NZ Pay & Weekly Budget Planner

A browser-based weekly pay and budget planner. GitHub Pages serves the app from
[`index.html`](./index.html).

The public privacy policy is available at [`privacy.html`](./privacy.html) and
linked from the bottom of the planner homepage.

Budgets are saved on the current device and, after Google sign-in, synced to
Firebase Realtime Database under the signed-in user's Firebase UID. Each
week's hours and allocations are kept separately. Google Calendar sync imports
only timed events whose titles contain "shift" (case-insensitive). Manual
hours remain editable for past, current, and future weeks. The selected week's
budget can be downloaded as an SVG chart.

On the first successful Google sign-in, each account is asked to enter its pay
and tax settings. Users can instead skip and save an editable generic example:
$30/hour, 40 hours/week, tax code M, 3.5% KiwiSaver, no student loan or IETC,
15% debt allocation, and standard break settings. The example is not a
statistical average or tax advice. The choice is saved to that account and the
setup prompt will not return after settings are saved.

The planner is a general budgeting and mathematical estimator, not
personalised financial, tax, accounting, investment, or legal advice. It does
not calculate GST or determine GST obligations. The homepage and
[`privacy.html`](./privacy.html) explain this limitation. The footer's **Delete
all saved data** control removes planner data stored in the browser and, when
signed in, requests deletion of that account's Firebase profile. When signed
out, it can remove only browser data; sign into each account to delete its
cloud profile.

## Security and cost

The Firebase web configuration in `index.html` is public browser configuration,
not a password. Do not put a service-account key or OAuth client secret in this
site. The Realtime Database rules in [`database.rules.json`](./database.rules.json)
allow a signed-in user to access only
`users/{their Firebase UID}/profile`; all other paths remain denied.
Older username-keyed database records are not imported or exposed by these
rules. The first sign-in creates a UID-scoped profile from the current local
budget when no cloud profile exists.

Google sign-in and Firebase Realtime Database can be used on Firebase's free
Spark plan, subject to its current quotas. Do not upgrade to a billing plan
unless you intentionally want paid usage. Cloud data is private per account
after the UID-scoped rules are published. The app is still a public website;
use a device you trust and sign out when using a shared device.

## Set up Google sign-in and cloud sync

These one-time steps configure the Firebase project and publish the site with
its public Firebase web-app settings.

1. Open the Firebase project you intend to use (the previous setup notes named
   `user-ids-for-budget-planner`). Confirm it is on the **Spark** plan.
2. In Firebase, open **Authentication → Sign-in method** (or **Sign-in
   providers**) and enable **Google**. Select a project support email and save.
3. Open **Authentication → Settings → Authorized domains**. Add
   `nzbudgetplanner.com`. Keep `localhost` only if you will test from a local
   web server.
4. Open **Realtime Database**. Create a database if the project does not have
   one yet. Copy its exact database URL; do not guess the region-specific URL.
5. In **Realtime Database → Rules**, replace the rules with the contents of
   [`database.rules.json`](./database.rules.json), then click **Publish**.
   The rules grant access only when `auth.uid` matches the UID in the path.
6. Open **Project settings → General → Your apps** and confirm the registered
   Web app matches the configuration in `index.html`: `apiKey`, `authDomain`,
   `databaseURL`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`,
   and `measurementId`.
7. The supplied project's configuration is already filled in as
   `FIREBASE_CONFIG` in `index.html`. If you switch Firebase projects, replace
   those values with the new Web app's configuration. These values are public;
   never paste a service-account private key or OAuth client secret there.
8. In **Google Cloud Console → Google Auth Platform → Audience**, choose
   **External** for a personal Gmail account. While the app is in **Testing**,
   add the Google account(s) that will test it under **Test users**. If Google
   prompts for consent-screen branding or a support email, complete those
   fields with your app name and email.
9. Save and push the changes to the `webpage` branch. Wait for GitHub Pages to
   deploy `https://nzbudgetplanner.com/`.
10. Open the HTTPS site, sign in with a test Google account, change a week's
    hours or budget, and switch weeks. Confirm the status says **Synced**.
    Sign in with the same account on another device to check that its profile
    and weekly budgets load. Use **Sign out** on shared devices.
11. When ready for public Google sign-in, review the OAuth audience and publish
    the app from Testing. Basic Firebase sign-in and Calendar access are
    separate permissions; sign-in does not grant Calendar access.
12. For Calendar import, open **Google Cloud Console → APIs & Services →
    Library** in the project used for the Calendar OAuth client and enable
    **Google Calendar API**.
13. In **Google Auth Platform**, add the `calendar.readonly` scope and your
    Google account as a test user while the app is in Testing. Calendar access
    is sensitive and public release may require Google's verification.
14. Create a **Web application** OAuth client for Calendar. Add
    `https://nzbudgetplanner.com` as an authorized JavaScript origin. The
    planner uses its configured shared client ID for every user; users do not
    need to create or enter their own client ID. Never add a client secret to
    this static website.
15. Users can optionally open **Calendar Settings** to choose a calendar ID
    (the default is `primary`). To import shifts, select a week with the
    arrows and click **Sync Shifts**, then approve Google's Calendar access
    prompt.

## Weekly budgets and chart

Use the arrows beside the shift panel to move between weeks. The hours input is
always editable: typing a value marks that week's hours as a manual override.
Syncing or adding/removing shifts switches that week back to shift-derived
hours; you can manually adjust it again at any time. Changes save locally
automatically and sync to Firebase while signed in. Choose **Download budget
chart** to save an SVG for the currently selected week.

## Search indexing

The site includes a sitemap at [`sitemap.xml`](./sitemap.xml). To request
indexing, verify the custom domain in Google Search Console and submit that
sitemap. Search ranking and timing are controlled by Google and cannot be
guaranteed.

## Publish with GitHub Pages

The site is published from the `webpage` branch and the repository root:

1. Open the repository on GitHub.
2. Click **Settings**.
3. In the left menu, click **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `webpage` branch and `/(root)`, then click **Save**.
6. Wait a minute, then open <https://nzbudgetplanner.com/>.

After the first setup, pushing changes to `webpage` updates the site.
