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
and tax settings, including their weekly rent. Rent defaults to $500 per week
if left blank. Automatic budget buttons preserve the current rent allocation.
Users can instead skip and save an editable generic example: $30/hour, 40
hours/week, $500/week rent, tax code M, 3.5% KiwiSaver, no student loan or IETC,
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
The rules also reject profile writes that are not in the encrypted-v1 format,
so an older open app tab cannot silently replace an encrypted profile with
plaintext. Existing plaintext profiles remain readable by their owner for
migration on sign-in; the rules file does not automatically publish itself
when the website is deployed. In Firebase Console, open **Realtime Database
→ Rules**, replace the rules with this file, and click **Publish**. Do this
before relying on the encrypted-profile write restriction.

Before a cloud profile is written, the browser encrypts it with AES-GCM using
a random key. That key is wrapped by a key derived from the user's separate
vault password (PBKDF2-SHA-256, 600,000 iterations, random salt) and by a
one-time 256-bit recovery key. Neither password nor recovery key is sent to
Firebase or stored by the planner. Your browser may separately offer to save
the password in its password manager. The recovery key is displayed once
during setup. A Firebase project owner can see ciphertext and technical
metadata, but cannot decrypt a migrated profile using database access alone.
Encryption covers the
planner profile, not Firebase Authentication metadata such as account UID or
email. This is client-side encryption and does not protect against a malicious
website update: the site maintainer controls the code served to browsers and
could change it to capture information entered in the page.

On the first sign-in after this feature is deployed, each account must create
a vault to encrypt its existing cloud profile. On other devices, enter the
same password or recovery key to unlock it. By default, the encryption key
stays only in page memory, so unlock again after a reload. If you opt into
**Remember this device**, the browser stores a non-exportable Web Crypto key
in IndexedDB so it can unlock the vault again in that browser profile. The
planner never stores your password. Site code running on this origin can use a
remembered key, so only enable this on a trusted, private device. Use **Forget
vault unlock on this device** in the planner menu to remove it; **Delete all
saved data** also clears remembered vault keys.
Until an account completes that migration, its old Firebase profile remains
plaintext and visible to the project owner. The recovery key is displayed
once during setup and is not saved by the site. If you forget the password,
use the recovery key to unlock the profile; losing both means the cloud
profile cannot be recovered. The Google account password cannot unlock or
reset the vault. Choose a unique password with at least 12 non-space
characters.
Migrating replaces the live database record, but does not erase any
previously downloaded exports or database backup snapshots. Check Firebase
backup settings and remove any historical backups or exports containing
plaintext before claiming that all stored copies are encrypted.
This migration covers only `users/{uid}/profile`. If the Firebase project
contains older username-keyed records from an earlier app version, inspect
and remove those separately after confirming they are no longer needed; this
app cannot migrate them.

The browser's local profile/cache remains in that browser's local storage and
is not encrypted by the planner. It is not sent to the site maintainer, but
someone with access to that browser profile, device, or a suitably privileged
browser extension may read it. Signing out does not remove an opted-in
remembered vault key; forget it from the planner menu before sharing the
device. Cloud encryption requires HTTPS and browser Web Crypto support; never
enter a vault password on a page with a browser certificate warning.

Google sign-in and Firebase Realtime Database can be used on Firebase's free
Spark plan, subject to its current quotas. Do not upgrade to a billing plan
unless you intentionally want paid usage. Cloud data is private per account
after the UID-scoped rules are published and cloud profiles are migrated to
the encrypted format.

## Custom-domain HTTPS

GitHub Pages provisions the TLS certificate automatically; no certificate
purchase or manual certificate upload is needed. The current Pages
configuration for `nzbudgetplanner.com` reports HTTPS enforcement off, and a
DNS check found an unexpected apex A record (`162.255.119.199`). Remove that
record at the domain's DNS provider and keep the four GitHub Pages A records:
`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and
`185.199.111.153`. Then wait for DNS propagation and certificate provisioning.
GitHub says DNS changes can take up to 24 hours to propagate and HTTPS can
take up to an hour after correct configuration. If HTTPS is still unavailable,
remove and re-add `nzbudgetplanner.com` in **Repository Settings → Pages** to
trigger certificate provisioning, then select **Enforce HTTPS** once GitHub
offers it. Until the custom domain has a valid certificate, use the HTTPS
GitHub Pages URL rather than bypassing a browser warning.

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

## Build styles

Tailwind CSS is compiled into [`assets/tailwind.css`](./assets/tailwind.css),
which GitHub Pages serves as a local stylesheet. After changing Tailwind
classes or configuration, install Node.js dependencies with `npm install`,
then run `npm run build:css` and commit the regenerated stylesheet.

## Publish with GitHub Pages

The site is published from the `webpage` branch and the repository root:

1. Open the repository on GitHub.
2. Click **Settings**.
3. In the left menu, click **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `webpage` branch and `/(root)`, then click **Save**.
6. Wait a minute, then open <https://nzbudgetplanner.com/>.

After the first setup, pushing changes to `webpage` updates the site.
