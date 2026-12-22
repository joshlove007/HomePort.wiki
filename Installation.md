# Installation

HomePort runs as one container. This page gets you from nothing to a working sign-in; the full reference, written
for a Synology NAS but useful anywhere, is
[docs/deploy.md](https://github.com/joshlove007/HomePort/blob/main/docs/deploy.md).

## What the container is

| | |
| --- | --- |
| Image | [`joshlove007/homeport`](https://hub.docker.com/r/joshlove007/homeport), amd64 and arm64, built from `main` |
| Tags | `latest`, and `sha-<first 7 characters of the commit>` |
| Port | 8080 inside the container |
| User | uid/gid 1654 (the .NET image's non-root `app` user); no shell, no package manager |
| Data | everything in `/config`: database, keys, backups, uploaded images |
| Health | `GET /healthz` answers `Healthy`; the image's healthcheck runs `dotnet HomePort.Web.dll --healthcheck` |

There are no secrets in environment variables. API keys and passwords are typed into the admin pages (or imported)
and stored encrypted. Some of them (single sign-on client secrets, the email password, the Jellyfin and Seerr API
keys, the Seerr fallback password) can instead be read from Docker secret files. See [Security](Security).

## Docker Compose

```yaml
services:
  homeport:
    image: joshlove007/homeport:latest
    container_name: homeport
    restart: unless-stopped
    user: "1654:1654"
    environment:
      HomePort__DataPath: /config
      HomePort__PublicUrl: https://homepage.example.com   # the address people use
      # The network your reverse proxy connects from, so its X-Forwarded-* headers are trusted.
      HomePort__TrustedProxyNetworks__0: 172.16.0.0/12
      # HomePort's time zone, for homepage card days and scheduled jobs. Empty means UTC.
      TZ: America/Chicago
    volumes:
      - ./config:/config
    ports:
      - "127.0.0.1:8090:8080"   # only the reverse proxy on this machine reaches it
    read_only: true
    tmpfs:
      - /tmp:size=64m,mode=1777
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
```

```bash
mkdir config && sudo chown 1654:1654 config && sudo chmod 700 config
docker compose up -d
docker compose ps                       # becomes "healthy" within about 30 seconds
curl -fsS http://127.0.0.1:8090/healthz # Healthy
```

The data folder must belong to uid 1654, or HomePort can't create its database and stops at startup. A named Docker
volume works too: the image's `/config` already has the right owner.

HomePort only writes under `/config`, so the read-only root filesystem, the small `/tmp` and the dropped capabilities
are safe defaults. The compose file in the repo,
[deploy/compose.synology.yml](https://github.com/joshlove007/HomePort/blob/main/deploy/compose.synology.yml), adds a
fixed network subnet, log rotation and the healthcheck.

## The first Admin

A new install has no accounts. There are three ways to make the first Admin.

**In the browser** (the easiest). Open HomePort from your home network. With no accounts yet, it shows **Finish
setting up HomePort** instead of the sign-in form. Paste the **setup token** from the container log (the screen shows
the command to copy), pick a user name and password, and you're signed in as the first Admin:

```bash
docker logs homeport 2>&1 | grep 'Setup token'
```

The setup token works once, for 60 minutes, and only from the server itself or a private network address, so nobody
can claim an install from the internet. Through your reverse proxy that works as long as HomePort trusts the proxy and
it sends `X-Forwarded-For` (see [below](#behind-a-reverse-proxy)). A restart while there's still no Admin makes a new
token, and once any Admin exists it's gone for good.
`HomePort__Setup__Enabled=false` turns the token and this screen off.

**On the server**, with the `admin` command inside the container (the password is asked twice and never echoed):

```bash
docker exec -it homeport dotnet HomePort.Web.dll admin create-admin alice --email alice@example.com
```

**With an AI agent:** give it the setup token and let it call the setup API, see
[Admin API for scripts and AI agents](Admin-API-for-scripts-and-AI-agents#setting-up-a-fresh-install-with-an-agent).

Then:

1. Sign in (the password form is always at `https://homepage.example.com/signin?local=1`).
2. Turn on two-factor sign-in under your account (*Account > Security*).
3. Follow *Admin > Overview*, which lists what's left to set up: tabs, homepage, sign-in, security alerts, backups.

Coming from Organizr? **Don't create an Admin first.** The import keeps Organizr's user ids and replaces any account
with the same id. Import instead, see [Migrating from Organizr](Migrating-from-Organizr).

The `admin` command also resets passwords and two-factor sign-in, links an account to the directory or to a single
sign-on identity, and installs a directory CA, all without signing in:
[docs/admin-cli.md](https://github.com/joshlove007/HomePort/blob/main/docs/admin-cli.md).

## Behind a reverse proxy

People should reach HomePort through your reverse proxy over HTTPS, never on the container's port directly.

1. **Forward the portal's host name** to HomePort's port (`http://127.0.0.1:8090` in the example).
2. **Keep the `Host` header** and send `X-Forwarded-For` and `X-Forwarded-Proto` (most proxies do by default).
3. **Allow WebSockets.** The admin pages are interactive and keep a WebSocket open; without `Upgrade`/`Connection`
   headers they load but never respond. The everyday pages (sign-in, tabs, homepage) don't need it.
4. **Trust the proxy.** HomePort only believes `X-Forwarded-*` headers from `HomePort__TrustedProxyNetworks`
   (loopback by default), so nobody else on the LAN can fake a client address or https. Use the narrowest network
   that contains the proxy. If the headers arrive from an address it doesn't trust, HomePort logs one warning:
   `Ignored X-Forwarded-* headers from <address>, which isn't a trusted proxy.` Trust that address (as `/32`) or fix
   the network.

## Synology NAS

The repository's walk-through is written for DSM 7 with Container Manager or `docker compose` over SSH, behind DSM's
own reverse proxy. In short:

1. Create `/volume1/docker/homeport/config`, owned by 1654 and mode 700.
2. Copy [deploy/compose.synology.yml](https://github.com/joshlove007/HomePort/blob/main/deploy/compose.synology.yml)
   to `/volume1/docker/homeport/docker-compose.yml` and
   [deploy/.env.example](https://github.com/joshlove007/HomePort/blob/main/deploy/.env.example) to `.env`, and set
   `HOMEPORT_PUBLIC_URL` and `HOMEPORT_TZ` (your time zone; the container doesn't take the NAS's).
3. `sudo docker compose up -d`, or *Project > Create* in Container Manager.
4. Control Panel > Login Portal > Advanced > **Reverse Proxy**: HTTPS on your host name to `http://localhost:8090`,
   and on *Custom Header* choose *Create > WebSocket*.
5. The compose file gives the `homeport` network a fixed subnet (`10.250.80.0/24` by default) and trusts it, because
   DSM's proxy reaches the container from that network's gateway.

DSM's reverse proxy can't call a forward-auth endpoint, which is what [the built-in gate](The-built-in-gate-and-forward-auth)
is for. Full details: [docs/deploy.md](https://github.com/joshlove007/HomePort/blob/main/docs/deploy.md).

## Upgrades

```bash
docker compose pull
docker compose up -d
```

Before applying database changes, HomePort copies the database to `/config/backups/` and logs "Backed up the database
to ...". To be able to go back to the exact image you run now, note its digest first
(`docker image inspect --format '{{index .RepoDigests 0}}' joshlove007/homeport:latest`) and pin
`image: joshlove007/homeport@sha256:...` if you need to roll back. `sha-` tags pin the source revision, but the
weekly rebuild for base-image updates can push a new image under the same tag.

## Running from source

With the .NET 11 SDK:

```bash
dotnet run --project src/HomePort.Web    # http://localhost:5180, data in src/HomePort.Web/App_Data
```

See [docs/development.md](https://github.com/joshlove007/HomePort/blob/main/docs/development.md).

Next: [Configuration](Configuration).
