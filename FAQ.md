# FAQ

### What is HomePort, in one sentence?

A homepage portal: your web apps as tabs, a homepage of live cards, one sign-in for everyone (local, LDAP/AD or any
OpenID Connect provider), and optionally the gate that decides who may open each app.

### Is it a fork of Organizr?

No. It's a new project in C#, written from a behavior specification without reading Organizr's source, and it uses
no Organizr code, artwork or logos. It is compatible with Organizr where that helps you switch: it imports an
Organizr install and answers the routes and cookies the things around Organizr rely on. It isn't affiliated with or
endorsed by the Organizr project.

### Is it only for homelabs?

No. It works the same for a family, a small business or a team. The examples just happen to use media apps.

### What does it run on?

Docker on Linux, amd64 or arm64, including Synology NAS (DSM 7). The image is `joshlove007/homeport`. You can also run
it from source with the .NET 11 SDK on Windows, macOS or Linux. See [Installation](Installation).

### What database does it use? Do I need to set one up?

SQLite, in the data folder. Nothing to set up. Schema changes run at startup, after HomePort backs the database up.

### How do I get in the first time?

Open HomePort from your home network: a fresh install shows **Finish setting up HomePort**, where you paste the setup
token from `docker logs homeport` and pick your user name and password. Or run
`docker exec -it homeport dotnet HomePort.Web.dll admin create-admin <user> --email <email>` and sign in at
`/signin?local=1`. See [Installation](Installation#the-first-admin). Coming from Organizr, import instead (see
[Migrating from Organizr](Migrating-from-Organizr)).

### Can an AI agent set HomePort up for me?

Yes. HomePort's admin API is made for it: give the agent the setup token of a fresh install, or a token from *Admin >
Access > API tokens > For an AI agent*. Tokens only do what their scopes allow, and high-risk changes still need you.
See [Admin API for scripts and AI agents](Admin-API-for-scripts-and-AI-agents).

### I'm locked out. Now what?

The `admin` command works on the server without signing in: `set-password`, `reset-2fa`, `list-admins`, and commands to
fix directory or single sign-on links. See
[docs/admin-cli.md](https://github.com/joshlove007/HomePort/blob/main/docs/admin-cli.md).

### The admin pages load but nothing responds.

Your reverse proxy isn't passing WebSockets. The admin pages keep one open; add the `Upgrade` and `Connection`
headers (on Synology DSM: *Custom Header > Create > WebSocket*).

### Everyone seems to come from the same address, or cookies aren't marked secure.

HomePort doesn't trust your proxy's `X-Forwarded-*` headers yet. Add the proxy's network to
`HomePort__TrustedProxyNetworks__0`. Look for the log line "Ignored X-Forwarded-* headers from ..." to see which
address to trust.

### An app shows a blank page inside HomePort.

Many apps forbid being shown in another site's frame. HomePort notices and offers to open it in a new window. If the
app is behind the [built-in gate](The-built-in-gate-and-forward-auth), set *Showing inside HomePort* to let HomePort
show it. Otherwise set the tab to open in a new window.

### Why do I need `HomePort__CookieDomain`?

So the browser sends the Organizr-compatible cookie and the single sign-on cookies to your apps' host names
(`sonarr.example.com`), which forward auth, an nginx gate, and the Jellyfin and Seerr sign-on need. HomePort's own
sign-in cookie never goes there. The built-in gate works without it. Leave it empty while testing next to Organizr.

### Chrome asks to "look for and connect to any device on your local network".

That's Chrome's Local Network Access check: HomePort's page is on a public address and a tab points at a LAN address.
Give the app an address through HomePort, open it in a new window, or allow it. See
[Chrome and local network access](Chrome-and-local-network-access).

### A gated app keeps sending me back to sign in.

HomePort notices after a few rounds and shows a card saying the app didn't get the sign-in and what to change, and the
app's status on *Admin > Access > Gate* reads **Sign-in loops**. See
[The built-in gate and forward auth](The-built-in-gate-and-forward-auth#more-per-app).

### The calendar shows the wrong day, or schedules run at odd times.

Set `TZ` (on Synology, `HOMEPORT_TZ`) to your time zone, such as `America/Chicago`. The container doesn't take the
host's zone and uses UTC without it.

### Can my apps' API keys leak to the browser?

No. Homepage cards are filled by HomePort's server; the browser only gets the results. Keys are encrypted at rest and
write-only in the admin pages and API.

### Where do I put passwords and API keys? Environment variables?

Never in environment variables or the compose file. Type them into the admin pages (they're stored encrypted), or for
single sign-on client secrets, the SMTP password, the Jellyfin and Seerr API keys and the Seerr fallback password,
point at a Docker secret file (`file:/run/secrets/<name>`).

### Does Plex single sign-on work?

Partly, and the docs are honest about it: Plex Web keeps its sign-in in its own site's storage, so HomePort can only
sign it in when Plex is served under HomePort's own address. Jellyfin and Seerr work on their own host names. See
[Sign-in and SSO](Sign-in-and-SSO#signing-in-to-other-apps-app-sign-on).

### Can I use it with Traefik, Caddy or nginx instead of the built-in gate?

Yes, with forward auth (`/auth/check`). See [The built-in gate and forward auth](The-built-in-gate-and-forward-auth).

### Where do the app logos come from?

From [homarr-labs/dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0), loaded from its CDN;
HomePort bundles only the list of names. The logos remain trademarks of their owners. You can also use icon fonts or
upload your own images.

### How do I back it up?

*Admin > System > Backup & restore*, or copy the whole data folder with the container stopped. Always keep `keys/` with
the database. See [Configuration](Configuration#backups).

### How does it relate to SHIP?

[SHIP](https://github.com/joshlove007/SHIP) (Self-Hosted Identity Portal) is a sibling project for self-service
passwords and a web console for Active Directory. They share a look, but they're separate apps and each works fine
alone. Run both and they can share the same Active Directory and Entra tenant, and HomePort's "Forgot password?" link
can point at SHIP. SHIP isn't an identity provider for HomePort. See
[Using HomePort with SHIP](Using-HomePort-with-SHIP). Every SHIP has a HomePort.

### Is there a release?

Not a tagged one yet. The image is built from `main` (`latest` and `sha-<commit>` tags). Pin an image digest if you
need an exact build.

### Where do I report a bug or a security problem?

Bugs and ideas: [issues](https://github.com/joshlove007/HomePort/issues). Security problems:
[private reporting](https://github.com/joshlove007/HomePort/security/advisories/new), please not a public issue.
