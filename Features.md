# Features

A tour of what HomePort does, area by area. Each section links to the page with the details.

## The portal

![The portal with the sidebar](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/portal-sidebar-light.png)

- **Tabs.** Every app is a tab with a name, an address and a logo. The tab editor asks how people should open it:
  inside HomePort (in a frame), full page with the [HomePort bar](HomePort-bar-and-app-addresses) to get back, or in a
  new window. A tab can also be one of HomePort's own pages, such as the homepage. Apps opened inside stay loaded when
  you switch to another tab, so they don't reload every time. Tab addresses can use variables such as `{username}`,
  `{email}` and `{domain}`.
- **Categories.** Tabs are grouped in collapsible categories, ordered by drag and drop on *Admin > Portal > Tabs*.
- **Sidebar or launcher.** The admin picks the default navigation (a sidebar, or a 9-dot app launcher with the
  content full width), and each person can choose their own under *Account > Preferences*.
- **Who sees what.** Each tab is visible to a range of groups. HomePort keeps Organizr's group numbers: 0 Admin,
  1 Co-Admin, 2 Super User, 3 Power User, 4 User, your own groups from 5 up, and 999 Guest.
- **Logos.** Pick from the [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) set (HomePort suggests one
  from the tab's name), use an icon font (Font Awesome, Material Design Icons and others), or upload your own image.
- **When an app won't load.** Many apps refuse to be shown inside another site. HomePort checks for that and says so
  on the tab instead of leaving a blank frame, with a button to open the app in its own window. Apps behind the
  [built-in gate](The-built-in-gate-and-forward-auth) can be allowed to show inside HomePort.
- **Ctrl K.** One search box for every tab you can open and, for admins, every admin page and setting.
- **Announcements.** Banners at the top of the portal for everyone or for chosen groups, with a start and end time,
  info, warning or critical, dismissible or not, and optionally on the sign-in page.
- **Light and dark, phones, install.** Follows the device's theme or a choice per person, works on phones, and can be
  installed as an app (PWA) from the account menu.

| | |
| --- | --- |
| ![App launcher](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/portal-launcher-light.png) | ![Ctrl K](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/command-palette-dark.png) |
| The app launcher | Ctrl K, here in dark mode |

## The homepage

![Homepage cards](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/homepage-widgets-light.png)

The homepage is a grid of cards, each refreshing on its own timer. HomePort's server talks to your apps, so API keys
never reach the browser, and every card has its own group so you decide who sees it. There are cards for media
servers, the *arr apps, download clients, request apps, DNS blockers, monitoring, weather, a calendar with iCal feeds,
bookmarks and your own HTML. The full list, with what each card shows, is on [Homepage widgets](Homepage-widgets).

## Signing in

![Sign-in page](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/signin-light.png)

- **Local accounts** with two-factor sign-in (an authenticator app) and recovery codes, lockouts after failed
  attempts, and "sign out everywhere" from the account's Sessions page.
- **A directory:** Active Directory, OpenLDAP or FreeIPA over LDAPS or StartTLS. Use it alone, or first with local
  accounts as a fallback. HomePort binds as the person signing in, so signing in needs no service account; an
  optional lookup account (its password stored encrypted) adds profile photos, the connection test and the scheduled
  refresh of directory attributes and groups.
- **OpenID Connect:** Microsoft Entra ID, Synology SSO Server, Authentik, Keycloak, Pocket ID, Zitadel, Google, or any
  other provider. Entra can use a certificate HomePort makes instead of a client secret.
- **Groups from outside.** Directory groups and identity-provider groups can decide the HomePort group.
- **The sign-in page** can put single sign-on first with the password form behind a link, show the password form
  first, or offer single sign-on only.
- **Signing in to other apps.** Jellyfin and Seerr sign people in when they sign in to HomePort; Plex Web too where
  Plex allows it.
- **Self-service.** Password reset by email, self-registration and invite codes, all optional.

More on [Sign-in and SSO](Sign-in-and-SSO).

| | |
| --- | --- |
| ![Single sign-on providers](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-signin-sso-light.png) | ![Users](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-users-light.png) |
| Single sign-on providers and group mappings | Users, their groups and how they sign in |

## Access to the apps themselves

- **Forward auth** for nginx, Traefik and Caddy: the proxy asks HomePort whether this person may open the app, and
  gets their name, email and group in headers. Organizr's `/api/v2/auth/N` check works too, so an existing nginx gate
  keeps working unchanged.
- **The built-in gate** proxies apps itself, for reverse proxies that can't call an auth endpoint (Synology DSM's).
  Per app: sign-in everywhere, LAN skips sign-in, LAN only, sign-in on some paths, or no sign-in (HomePort only
  routes), plus path rules such as "`/api` is public" or "`/admin` is Admins only, even on the LAN". The app's panel
  says in plain words who gets in. With a wildcard in front, it can be the front door for every app, with an optional
  access log.
- **App addresses in one click.** In the tab editor, **Full page with the HomePort bar** (or giving a new-window tab
  its own address) puts the app behind the gate at an address of its own, such as `jellyfin.example.com`, with the
  HomePort bar if you want it. See [HomePort bar and app addresses](HomePort-bar-and-app-addresses).

![The gate's app panel](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-gate-light.png)

More on [The built-in gate and forward auth](The-built-in-gate-and-forward-auth).

## Administration

![Admin overview](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-overview-light.png)

The admin area has an **Overview** (what's left to set up, health, recent activity) and pages grouped as:

| Group | Pages |
| --- | --- |
| People | Users, Groups, Profiles (pictures and attributes from the directory or the identity provider) |
| Portal | Tabs and categories, Homepage, Portal settings, Announcements |
| Sign-in | Sign-in (passwords and the directory), Single sign-on, App sign-on, Recovery & sign-up |
| Access | Gate, Forward auth, API tokens |
| System | Audit log, Email, Security alerts, Backup & restore (with Import from Organizr) |
| Plugins | Bookmarks, Speed test, Invites, Chat, Health checks, ShuckStop |

Admins can do everything. Co-Admins see most pages and manage the portal and the homepage, but the things that
decide who gets in or what HomePort trusts (sign-in and directory settings, secrets, the gate, security alerts,
backups, announcements) are for Admins.

| | |
| --- | --- |
| ![Tabs](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-tabs-light.png) | ![Announcements](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-announcements-light.png) |
| Tabs and categories | Announcements |

## Security

- Secrets (API keys, passwords, tokens) are encrypted at rest, write-only in the UI and API, and never logged. Single
  sign-on client secrets, the email password, the Jellyfin and Seerr API keys and the Seerr fallback password can also
  be read from Docker secret files.
- An audit log of every admin change and sign-in, and **security alerts** by email, webhook or ntfy.
- Scoped **API tokens** for scripts, with an end date, and an
  [admin API for scripts and AI agents](Admin-API-for-scripts-and-AI-agents).
- **Backups** on the server, encrypted exports and restore.

| | | |
| --- | --- | --- |
| ![Security alerts](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-security-alerts-light.png) | ![API tokens](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-api-tokens-light.png) | ![Backup and restore](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-backup-restore-light.png) |
| Security alerts | API tokens | Backup & restore |

More on [Security](Security).

## Plugins

Bookmarks, a speed test, invite codes, a chat room, health-check pings and drive-deal emails, each off until you turn
it on. See [Plugins](Plugins).

![Plugins](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-plugins-light.png)

## Organizr compatibility

- **Import** an Organizr install from a copy of its database and `config.php`, with a dry-run report first.
- **Compatible endpoints:** the forward-auth check, the `jellyfin_credentials` cookie the Jellyfin SSO plugin reads,
  and the `/api/v2` routes scripts and plugins use.

![Import dry run](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-import-organizr-light.png)

More on [Migrating from Organizr](Migrating-from-Organizr).

## On a phone

| | | |
| --- | --- | --- |
| ![Homepage on a phone](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/phone-homepage-light.png) | ![Launcher on a phone](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/phone-launcher-dark.png) | ![Sign-in on a phone](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/phone-signin-light.png) |
