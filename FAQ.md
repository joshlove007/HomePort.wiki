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

`docker exec -it homeport dotnet HomePort.Web.dll admin create-admin <user> --email <email>`, then sign in at
`/signin?local=1`. Coming from Organizr, import instead (see [Migrating from Organizr](Migrating-from-Organizr)).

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

So the browser sends HomePort's session to your apps' host names (`sonarr.example.com`), which forward auth, the gate
on a shared domain, and the Jellyfin and Seerr sign-on need. Leave it empty while testing next to Organizr.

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
