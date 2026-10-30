# Admin page

Open `https://<host>:8484/` (plain `http://` on that port is redirected) and log in with the admin password. The self-signed certificate makes the browser warn once; see [Trusting the Certificate](Trusting-the-Certificate) to let the browser save the password.

## Worlds

The **Worlds** page is a table with one row per world folder:

| Column | Shows |
| --- | --- |
| Back up | a checkbox, ticked while the world is backed up; clearing it turns the world off (its other settings stay) |
| World | the title from `world.json`, the id, the game system, and the world's own schedule if it has one |
| Backed up | **Yes** (the last run succeeded; "no changes since the backup before" when nothing had changed), **Failed** with the reason, **Skipped** (the world was active and its settings say to wait), **Not yet** with the time of the first run, **Off**, or **Not readable** |
| Last backup | how long ago the last successful backup was (hover for the exact time) and when the next run is |
| Size | the size of the world folder (summed in the background, refreshed every 10 minutes and after a backup) |
| Repository | the GitHub repository the world goes to (a link) |
| Actions | **Back up now** and the **cogwheel** with the world's settings |

**Rescan** re-reads the worlds folder (a new world is also found on the next scheduled run). **Back up all now** queues every enabled world.

The cogwheel of a world opens its settings:

- back this world up (on/off, the same as the row's checkbox),
- repository (empty = the default name),
- the global schedule or its own,
- what to do while the world is active in Foundry.

A world whose folder is gone can be **forgotten** there: its settings, status and local git copy are removed; the repository on GitHub stays.

## Other pages

The cogwheel in the header opens the menu of pages (the current one is highlighted): **Worlds** (the table above) and

- **Schedule**: the global schedule (every day / every week / every few hours, at a time) and the active-world rule.
- **Foundry**: the address Foundry answers `/api/status` on (which world is active), saved to `config.json` (`foundry.url`), or "do not ask Foundry". **Test** asks the typed address without saving it (reachable, which world is active, or why it did not answer). **Use the installer's address** goes back to `FOUNDRY_URL`.
- **GitHub**:
  - the token: never shown. A checkmark says one is set, and **Add new token** opens a dialog for the next one. A new token is checked with GitHub before it replaces the old one in `env`. Without a token the field is on the page.
  - **Test setup** checks the token, `git`, the data folder, the state folder, Foundry's `/api/status`, the release repository for automatic updates (public, so it is looked up without the token; if GitHub cannot be asked, that is a warning, not a failure) and every enabled world's repository: exists / will be created / cannot be pushed to / is public.
  - the repository name prefix and whether missing repositories are created.
  - **Publish releases**: see [Installable World Releases](Installable-World-Releases).
- **Notifications**: the recipients and the SMTP server, with a test e-mail. See [Notifications and Daily Check](Notifications-and-Daily-Check).
- **Admin password**.

## Footer and login

The footer shows the installed version, whether a newer release exists, and **Check for update**: when a newer release exists it asks whether to [update now](Automatic-Updates#update-now) (**Update now** / **Not now**).

The login page's footer only has the "Built by Dxcufgb 2026" line. The top bar shows the logo on every page, the login page included, and its d20 is the browser tab's icon.

The login form has a fixed, hidden user name (`admin`), so the browser's password manager (Chrome's too) offers to save the password and fills it in next time; changing the password updates the saved one. Chrome (and Edge) save and fill passwords only on pages whose certificate they trust: with the self-signed certificate they never offer it until you [trust the certificate](Trusting-the-Certificate). The login page says so and links the certificate (`GET /_admin/certificate.crt`, no login needed: the self-signed certificate, never the key; `404` for a certificate from a real CA and on plain HTTP). A real certificate needs nothing.

See also: [Admin Page on a Public Address](Admin-Page-on-a-Public-Address) and the [Admin API](Admin-API) for scripts.
