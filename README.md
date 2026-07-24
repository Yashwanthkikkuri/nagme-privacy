# NagMe — Privacy Policy site

A single static page hosting the privacy policy for the **NagMe** Android app
(`com.nagme.app`). Google Play requires a publicly reachable privacy policy URL
before an app can be published.

- `index.html` — the policy. Self-contained: no CSS frameworks, no fonts, no
  JavaScript, no external requests. Works in light and dark mode.

## Publishing with GitHub Pages

1. Create a **public** repo named `nagme-privacy` on GitHub.
   It must be public — Play's reviewers have to reach the URL while signed out.
2. Push this folder to it (see the commands printed during setup).
3. In the repo: **Settings → Pages**
   - **Source:** Deploy from a branch
   - **Branch:** `main`, folder `/ (root)`
   - **Save**
4. Wait 1–2 minutes, then confirm the page loads at:

   ```
   https://yashwanthkikkuri.github.io/nagme-privacy/
   ```

5. Paste that URL into **Play Console → App content → Privacy policy**.

## Keeping it accurate

The policy describes what the app actually collects, verified against the
database schema in the main NagMe repo. If any of the following change, update
`index.html` **and** the Data safety form in Play Console to match:

- New columns holding personal data
- Enabling proof photo uploads (`completion_requests.photo_ref` — declared as
  not currently collected)
- Adding an analytics or crash-reporting SDK (the `ErrorBoundary` has a TODO for
  Sentry — shipping that requires a policy update)
- Turning on paid plans through RevenueCat

Play compares your Data safety declaration against your policy and app
behaviour. A mismatch is a common cause of rejection.
