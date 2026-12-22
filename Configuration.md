# Configuration

HomePort has very few settings outside its admin pages. A handful of **bootstrap settings** come from environment
variables, because HomePort needs them before it can read its database; everything else is edited in the UI and
stored in the database.

## Environment variables

Settings are read from the `HomePort` section, so the environment variables are `HomePort__<Name>` (two
underscores). Lists use `__0`, `__1` and so on.

| Variable | Default | What it does |
| --- | --- | --- |
| `HomePort__DataPath` | `/config` in the image | Where the database, `keys/` and `backups/` live. |
| `HomePort__PublicUrl` | empty | The address people use, for example `https://homepage.example.com`. Used for links HomePort builds (sign-in redirects, emails, single sign-on redirect URIs). **The built-in gate stays off without it.** |
| `HomePort__TrustedProxyNetworks__0..n` | loopback only | Networks allowed to set `X-Forwarded-For`, `-Proto` and `-Host`. Add your reverse proxy's network, as narrow as you can (`172.17.0.1/32` is fine). |
| `HomePort__CookieDomain` | empty (host-only) | Set `.example.com` to share the Organizr-compatible cookie and the single sign-on cookies with sibling subdomains: needed for forward auth, an nginx gate, and the Jellyfin and Seerr sign-on cookies. HomePort's own sign-in cookie always stays on HomePort's host, whatever this says. Never guessed; the sign-in settings page suggests a value. |
| `HomePort__FrameAncestors__0..n` | empty | Other origins allowed to show HomePort in a frame. By default only HomePort itself may. |
| `HomePort__ImageCacheMaxMegabytes` | `500` | Size limit of the homepage artwork cache (`<DataPath>/cache/images`); least recently used images go first. |
| `HomePort__AdditionalHosts__0..n` | empty | Other host names HomePort answers to, such as a test name. Any other name that isn't a gated app gets a plain 404. See [unknown host names](The-built-in-gate-and-forward-auth#unknown-host-names). |
| `HomePort__UnknownHosts` | `NotFound` | What those other names get: `NotFound`, `Redirect` (to HomePort's start page) or `Allow`. |
| `HomePort__GateAccessLog` | `false` | `true` writes one JSON line per request through the built-in gate to the container log. |
| `HomePort__Setup__Enabled` | `true` | `false` turns off the setup token and the first-run screen of a fresh install. See [Installation](Installation#the-first-admin). |
| `TZ` | empty (UTC) | HomePort's time zone, an IANA name such as `America/Chicago` or `Europe/London`. The days and times on homepage cards (calendars, upcoming episodes) and scheduled jobs use it. The container doesn't take the host's zone, so set it. The admin pages show times in each viewer's own browser zone. |

Those are the main ones; the setup token has a few more, in
[docs/admin-api.md](https://github.com/joshlove007/HomePort/blob/main/docs/admin-api.md#setup-token). There are no
secret environment variables: passwords, API keys and tokens are entered in the admin pages and stored encrypted, see
[Security](Security).

**Moving from Organizr?** Keep `CookieDomain` empty while HomePort runs side by side on a test host name, and set it
at the switch. Otherwise HomePort's Organizr-compatible cookie would overwrite Organizr's own for every app under the
domain. [Migrating from Organizr](Migrating-from-Organizr) has the order.

## The data folder

Everything HomePort keeps is in the data folder (`/config` in the container):

| Path | What it is | Back it up? |
| --- | --- | --- |
| `homeport.db` (and `-wal`, `-shm` next to it) | The database: users, tabs, settings, audit log, encrypted secrets | Yes |
| `keys/` | The keys that decrypt stored secrets and sign cookies, and the Entra certificate. Without them every stored secret is unreadable. | Yes, always with the database |
| `backups/` | Database copies: before upgrades, before a restore, scheduled ones and the ones you make | Yes |
| `images/` | Uploaded and imported tab images, profile pictures, the sign-in background | Yes |
| `certs/` | Uploaded CA certificates (for the directory, or for apps with their own CA) | Yes |
| `cache/` | Homepage artwork cache, rebuilt on demand | No |
| `import/`, `backup-work/`, `restore-pending/` | Short-lived working folders | No |

Keep the folder owned by uid 1654 and mode 700. The database and `keys/` are each sensitive on their own; together
they decrypt every stored secret, so protect backups like a password store.

## Backups

Three ways, from easiest:

1. **In the browser:** *Admin > System > Backup & restore* makes database copies on a schedule ("keep the newest N"),
   on demand, and **encrypted exports** (`.hpbackup`) you download, optionally with the key ring so they can be restored
   on a new server. The same page restores an export, and keeps the safety copy it takes before the newest restore
   out of the "keep the newest N" count, so there's always a way back.
2. **Over the API:** `POST /api/v2/backup` makes a copy of the live database; list, download and delete with `GET` and
   `DELETE`. A copy doesn't include `keys/`.
3. **The whole folder:** stop the container, archive `config/` (owner-only), start it again.

Details: [docs/backup.md](https://github.com/joshlove007/HomePort/blob/main/docs/backup.md) and the backups section of
[docs/deploy.md](https://github.com/joshlove007/HomePort/blob/main/docs/deploy.md#10-backups).

![Backup and restore](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-backup-restore-light.png)

## Settings in the admin pages

| Page | What you set there |
| --- | --- |
| *Portal > Portal settings* | Navigation style (sidebar or launcher), where uncategorized tabs go, icon backgrounds, category behavior, which pages and sites the portal may show in frames, the installable app |
| *Portal > Tabs* | Tabs and categories, their order, logos and who sees them |
| *Portal > Homepage* | Which cards are on, their order and group, each app's address and key, an uploaded CA for apps with their own certificates |
| *Portal > Announcements* | Banners |
| *Sign-in > Sign-in* | Passwords, lockouts, "remember me", the sign-in page's layout and wording, the directory (LDAP) |
| *Sign-in > Single sign-on* | Identity providers and group mappings |
| *Sign-in > App sign-on* | Signing in to Plex, Jellyfin and Seerr |
| *Sign-in > Recovery & sign-up* | Password reset by email, self-registration |
| *Access > Gate*, *Forward auth*, *API tokens* | See [The built-in gate and forward auth](The-built-in-gate-and-forward-auth) and [Security](Security) |
| *System > Email* | The mail server for resets, invites and alerts |
| *System > Security alerts*, *Audit log*, *Backup & restore* | See [Security](Security) |

Press **Ctrl K** anywhere in the admin area and type a setting's name to jump to it.

Scripts can also read and change settings through the Organizr-compatible config API (`/api/v2/config`) with a scoped
[API token](Security#api-tokens). To set HomePort up from a script or an AI agent, see
[Admin API for scripts and AI agents](Admin-API-for-scripts-and-AI-agents).
