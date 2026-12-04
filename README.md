# NZ Pay & Weekly Budget Planner

A browser-based weekly pay and budget planner. GitHub Pages serves the app from
[`index.html`](./index.html).

The published page is public. Avoid entering highly sensitive personal or
financial information.

The calculator now saves its profile in the current browser on the current
device. It does not sync profiles between people or devices. Anyone with access
to that browser profile may be able to see its locally saved data.

## Lock down Firebase data

The Firebase database URL in `index.html` is public browser configuration, not
a password. Access must be controlled by Firebase Realtime Database rules.

The rules in [`database.rules.json`](./database.rules.json) deny all database
reads and writes. To apply them:

1. Open the Firebase console for the `user-ids-for-budget-planner` project.
2. Open **Realtime Database**, then the **Rules** tab.
3. Replace the existing rules with the contents of `database.rules.json`.
4. Click **Publish**.

This does not delete existing data, but it blocks everyone—including you—from
reading or writing it. Rules in this repo do not take effect in Firebase until
you publish them in the console.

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
6. Wait a minute, then open
   <https://nzbudgetplanner.com/>.

After the first setup, pushing changes to `webpage` updates the site.
