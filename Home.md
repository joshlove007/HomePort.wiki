<p align="center">
  <img alt="HomePort: Homepage Portal" src="https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/branding/homeport-logo-light.svg" width="360">
</p>

<p align="center"><em>Every SHIP has a HomePort.</em></p>

HomePort is a homepage portal for the web apps you run. Each app is a tab in a sidebar or an app launcher, a homepage
shows live cards from your services, and one sign-in covers everything: local accounts with two-factor sign-in, Active
Directory or LDAP, Microsoft Entra ID, Synology or any OpenID Connect provider. It can also decide who may open the
apps themselves, either as a forward-auth endpoint for your reverse proxy or as a built-in gate that proxies them.

It's an original Apache-2.0 project written in C# on .NET 11, shipped as one container
([`joshlove007/homeport`](https://hub.docker.com/r/joshlove007/homeport)) with a SQLite database. It is compatible with
Organizr: it can import an Organizr install, people's passwords included, and answers the Organizr routes that proxies,
scripts and plugins rely on. HomePort is a sibling of [SHIP](https://github.com/joshlove007/SHIP), the Self-Hosted
Identity Portal.

![The HomePort portal with the sidebar and homepage cards](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/portal-sidebar-light.png)

## Start here

| If you want to... | Read |
| --- | --- |
| See what it can do | [Features](Features) |
| Run it | [Installation](Installation), then [Configuration](Configuration) |
| Let people sign in with AD, Entra, Synology or another provider | [Sign-in and SSO](Sign-in-and-SSO) |
| Protect apps that have no login of their own | [The built-in gate and forward auth](The-built-in-gate-and-forward-auth) |
| Open an app full page, with HomePort one click away | [HomePort bar and app addresses](HomePort-bar-and-app-addresses) |
| Fill the homepage | [Homepage widgets](Homepage-widgets) |
| Turn on extras (bookmarks, speed test, invites, chat) | [Plugins](Plugins) |
| Understand how secrets, alerts, tokens and backups work | [Security](Security) |
| Let a script or an AI agent set it up | [Admin API for scripts and AI agents](Admin-API-for-scripts-and-AI-agents) |
| Replace an existing Organizr | [Migrating from Organizr](Migrating-from-Organizr) |
| Get a quick answer | [FAQ](FAQ) |
| Know why Chrome asks about your local network | [Chrome and local network access](Chrome-and-local-network-access) |

## A quick look

| | | |
| --- | --- | --- |
| ![Homepage cards](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/homepage-widgets-light.png) | ![App launcher](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/portal-launcher-light.png) | ![Ctrl K search](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/command-palette-light.png) |
| Homepage cards | App launcher | Ctrl K finds tabs and settings |
| ![Sign-in page](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/signin-dark.png) | ![Admin overview](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-overview-light.png) | ![Built-in gate](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-gate-light.png) |
| Sign-in, single sign-on first | Admin overview | The built-in gate |

All screenshots come from a throwaway install with made-up people and apps.

## Where things are

- **This wiki:** guides and overviews. Each page links to the detailed reference.
- **The repository docs** ([`docs/`](https://github.com/joshlove007/HomePort/tree/main/docs)): the full reference,
  kept next to the code and updated with it.
- **Issues and security reports:** [issues](https://github.com/joshlove007/HomePort/issues) for bugs and ideas, and
  [private reporting](https://github.com/joshlove007/HomePort/security/advisories/new) for anything security related.

HomePort is pre-release: everything described here works and is tested, but there's no tagged release yet and the
image is built from `main`.
