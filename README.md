# NZ Pay & Weekly Budget Planner

A browser-based weekly pay and budget planner. GitHub Pages serves the app from
[`index.html`](./index.html).

The published page is public. Do not enter sensitive personal or financial
information until the app's data-storage access rules have been reviewed.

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
reading or writing it. The app's cloud sync will stop working until
authentication and user-specific rules are implemented. Rules in this repo do
not take effect in Firebase until you publish them in the console.

## Publish with GitHub Pages

The site is published from the `webpage` branch and the repository root:

1. Open the repository on GitHub.
2. Click **Settings**.
3. In the left menu, click **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `webpage` branch and `/(root)`, then click **Save**.
6. Wait a minute, then open
   <https://gandalf2025.github.io/weekly-budget-planner-nz-tax-codes/>.

After the first setup, pushing changes to `webpage` updates the site.
