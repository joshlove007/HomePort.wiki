# Using HomePort with SHIP

[SHIP](https://github.com/joshlove007/SHIP) (Self-Hosted Identity Portal) is HomePort's sibling project. This page is
for people who run both. If you only run HomePort, you can skip it: nothing in HomePort needs SHIP.

## What each app does

| | HomePort | SHIP |
| --- | --- | --- |
| What it is | A homepage portal: your apps as tabs, a homepage with live cards, users and groups | A self-service password portal and a web console for Active Directory |
| Who signs in | Local accounts, Active Directory or LDAP, Microsoft Entra ID or any OpenID Connect provider | Directory accounts: Active Directory through SHIP's broker on a domain controller, or Active Directory, Samba AD or OpenLDAP in SHIP's direct LDAP mode. Optionally Microsoft Entra ID |
| What people do there | Open their apps, see what's going on | Reset a forgotten password, change it, keep their recovery methods and profile up to date |
| What admins do there | Tabs, homepage, users, groups, sign-in, the gate | Users, groups, computers, LAPS, BitLocker, helpdesk and family pages |

They are two separate products. **Each one works fine alone**, and everything on this page is optional and off until
you set it up. Neither app calls the other, and if one is down the other keeps working.

What they share is the directory: the same Active Directory domain, and if you use it, the same Entra tenant. So people
use the same username and password in both. Neither app signs you in to the other.

**Is SHIP an identity provider for HomePort?** No. SHIP signs people in to SHIP only. It doesn't offer OpenID Connect
to other apps today. If it ever does, HomePort's *Other OpenID Connect* preset would work with it unchanged.

## The shared Active Directory

SHIP manages your AD domain. HomePort can sign people in against that same domain:

1. In HomePort, open *Admin > Sign-in > Sign-in* and set up "Sign people in with a directory" (all the settings are in
   [Sign-in and SSO](Sign-in-and-SSO#ldap-and-active-directory)).
   - **Directory type:** Active Directory.
   - **Servers:** your domain controllers, for example `ldaps://dc1.example.com, ldaps://dc2.example.com`.
   - **Security:** LDAPS or StartTLS, with your domain's CA uploaded on the same page.
   - **Check passwords against:** *The directory only* is the best fit with SHIP. A password changed or reset in SHIP
     then replaces the old one in HomePort at once. Local passwords never work in this mode, so keep another way in
     for admins: single sign-on, or the `admin` command on the server.
   - *The directory, then HomePort accounts* also works, but HomePort then keeps a local copy of each directory
     password (for accounts below Co-Admin), so people can still sign in while the domain controllers are down. Until
     someone signs in to HomePort with their new password, **their old password keeps working in HomePort**. Turning on
     "Refuse sign-in when no mapping matches" on *Directory groups* stops that: the copy is then only used while the
     directory can't be reached.
2. HomePort binds **as the person signing in**, so it needs no service account. The lookup account is optional.
3. **Directory groups** (*Admin > Sign-in > Directory groups*) gives each AD account its HomePort group from its AD
   groups. For example, map `HomePort Users` to HomePort's *User* group and `HomePort Admins` to *Admin*.

Tip: use AD groups made for HomePort, rather than the groups that make someone a SHIP admin or helpdesk member. Then
being an admin in one app doesn't quietly make you an admin in the other.

HomePort checks directory passwords with the domain controller when people sign in, so a new password from SHIP works
in HomePort straight away.

## One Entra tenant, two app registrations

Both apps can offer **Sign in with Microsoft** with the same Entra tenant. Give each app **its own app registration**:

| | HomePort | SHIP |
| --- | --- | --- |
| Where | *Admin > Sign-in > Single sign-on*, the Microsoft Entra ID preset | Settings in SHIP, see [SHIP's Entra guide](https://github.com/joshlove007/SHIP/blob/main/docs/entra.md) |
| Redirect URI | `https://homepage.example.com/api/v2/oidc/<provider>/callback` (shown on the provider page) | `https://ship.example.com/auth/entra/callback` |
| Credential | A certificate HomePort makes (recommended), a client secret or a `file:` secret | A certificate SHIP makes, or a client secret file (`Ship__EntraSignIn__ClientSecretFile`) |
| Accounts | Any account in the tenant your settings allow | AD accounts only. With SHIP's default matching (`OnPremisesSid`), only accounts synced from AD by Entra Connect, found by the `onprem_sid` claim |

Why two registrations: if one app's credential ever leaks, it can't be used to sign in to the other app.

With SHIP's default matching, cloud-only Entra accounts (not synced from AD) can sign in to HomePort but not to SHIP.

After someone signs in to one app with Microsoft, the other usually signs them in with one click, because Microsoft
remembers them. That's Microsoft's own sign-in session, not a link between the two apps.

## SHIP as a HomePort tab

Add SHIP as a tab in HomePort (*Admin > Portal > Tabs*) so people find it in the sidebar or the app launcher. The tab
editor asks **How should people open it?**:

- **In a new window** (recommended), keeping the address it has. SHIP opens in its own browser tab, with its own
  address in the address bar. People can see they're on SHIP before they type their AD password. That habit protects
  them from fake sign-in pages.
- **Inside HomePort** (an iframe) works too, but the address bar then shows HomePort, not SHIP. If you still want it:
  - set `Ship__Hosting__FrameAncestors__0=https://homepage.example.com` (HomePort's address) on SHIP, or SHIP refuses
    to load in the frame;
  - keep both apps on the same parent domain, because SHIP's sign-in cookie isn't sent to a frame on another site;
  - expect *Sign in with Microsoft* to need SHIP's own window, because Microsoft's sign-in page won't load in a frame.
- **Never** choose *Full page with the HomePort bar* for SHIP or give it its own address through HomePort (both put it
  behind HomePort's built-in gate), and never add SHIP to the gate yourself. See
  [Security do's and don'ts](#security-dos-and-donts).

## Password links on HomePort's sign-in page

HomePort can send people to SHIP when they forget their password or need an account.

**Today:** *Admin > Sign-in > Sign-in*:

| Field | Set it to | Setting name |
| --- | --- | --- |
| Forgot password link | `https://ship.example.com/forgot` | `loginResetUrl` |
| Create account link | `https://ship.example.com/register` (only if you turned on registration in SHIP) | `loginRegisterUrl` |
| Open those links in a new tab | On (the default) | `loginLinksNewTab` |

The "Forgot password?" link then goes to SHIP. If you also turned on HomePort's own password reset by email, the link
goes to HomePort's reset page first. That page sends directory accounts on to SHIP, and HomePort's reset email to a
directory account includes the SHIP link. A directory account's *Account > Security* page shows the same link.

**Password portal (easier):** *Admin > Sign-in > Recovery & sign-up*, the **Password portal** card. Enter SHIP's
address, set **Name** to `SHIP`, and press **Use SHIP's paths**, which fills in SHIP's `/forgot`, `/password` and
`/register` pages for you. Then:

- the sign-in page's "Forgot password?" and "Create account" fall back to SHIP when the two link settings above are
  empty and HomePort's own password reset by email and registration are off (HomePort's own pages come first while
  they're on);
- directory accounts get a "Change it in SHIP" link on *Account > Security*;
- AD accounts see a reminder banner before their password expires (14 days by default), linking to SHIP.

**SHIP status card:** add it under *Admin > Portal > Homepage* (it stays hidden until it's set up, and shows to Admins
only until you pick another group on its settings page), then press its **Settings** button to enter SHIP's address
and token. It shows whether SHIP's broker is connected,
active sessions, and today's sign-ins and password resets. Turn on SHIP's metrics (`Ship__Metrics__Enabled=true`) and
give HomePort SHIP's metrics token, ideally as `file:/run/secrets/ship_metrics_token` (the example compose file below
has that secret). Without a token the card still shows whether SHIP's broker is connected, from SHIP's
`/healthz/ready`.

**Back to HomePort from SHIP:** in SHIP, *Settings > General*, set **Home portal address** (`HomePortalUrl`) to your
HomePort address and **Home portal name** (`HomePortalName`, "Home" by default). SHIP then shows a home button in its
top bar and account menu, and a "Back to" button after a password change.

All of these are optional. Leave them empty and each app behaves as it does on its own.

## ntfy

Both apps can use the same ntfy server (ntfy.sh or your own):

- **HomePort** sends security alerts for admins (*Admin > System > Security alerts*, see
  [Security](Security#security-alerts)). Use one topic for that, for example `homeport-admin-` followed by a long random
  string.
- **SHIP** sends recovery codes and security notices to people. Each person makes up their own topic in SHIP's *My
  profile*, so there's nothing to share there. With the broker (the usual setup), SHIP sends them from the domain
  controller, so the ntfy server must be reachable from there. In SHIP's direct LDAP mode the SHIP container sends
  them.

On ntfy.sh, anyone who knows a topic can read it, so treat topic names like passwords. Never reuse HomePort's admin
topic for anything else, and never use a person's SHIP topic for admin alerts. A private ntfy server with access tokens
is better still. Each app stores its own token.

## Security do's and don'ts

**Do:**

- Keep the two apps on separate host names (`homepage.example.com` and `ship.example.com`), each with its own config
  folder, keys and backups.
- Give each app its own Entra app registration and credential.
- Open SHIP in its own window, so people can check its address before they type a password.
- Keep SHIP's broker channel port (**8443**) on your LAN, for the domain controller only. (In SHIP's direct LDAP mode
  no broker connects, and SHIP's docs have you turn the port off.)

**Don't:**

- **Don't put SHIP behind HomePort's built-in gate**, and don't turn on the HomePort bar for it. The gate would see
  every AD password in clear, and the bar runs HomePort's script on SHIP's password pages. SHIP's "Forgot password"
  page must also keep working when HomePort is down.
- **Don't share keys, cookies or app registrations** between the apps. Never copy one app's `/config/keys` into the
  other.
- **Don't send port 8443 through any proxy** (HomePort's gate, your reverse proxy, a tunnel) and don't forward it on your
  router. Only the website port goes behind the reverse proxy.
- **Don't store HomePort's API keys in SHIP.** SHIP isn't a password vault. Use HomePort's encrypted store or Docker
  secret files.

### Cookies on the parent domain

`HomePort__CookieDomain=.example.com` makes the browser send some of HomePort's cookies to every host under
`example.com`, SHIP's host included. HomePort's own sign-in cookie isn't one of them (it always stays on HomePort's
host), but the Organizr-compatible cookie and the sign-on cookies HomePort sets for other apps (Plex, Jellyfin, Seerr)
are. A compromised SHIP container could read them, and the Organizr-compatible one passes forward auth and the gate as
that person.

Pick one:

- **Trust SHIP's host** with those cookies. That's reasonable when you run and update both yourself.
- **Leave `HomePort__CookieDomain` empty.** HomePort's cookies then stay on HomePort's own host. The built-in gate can
  still use host-only cookies for gated apps (see
  [The built-in gate and forward auth](The-built-in-gate-and-forward-auth)).
- Or put SHIP under a different parent domain from HomePort.

The other way round is safe: SHIP's own cookie only goes to SHIP's host.

## Example compose file

Both apps on one Docker host, each behind the same reverse proxy. Same conventions for both: uid 1654, a read-only
container with its own `/config`, the website on container port 8080 published on localhost only. The file is also in
the repository as
[docs/suite/compose-with-ship.yml](https://github.com/joshlove007/HomePort/blob/main/docs/suite/compose-with-ship.yml).

```yaml
# HomePort and SHIP on one Docker host, behind a reverse proxy on that host that terminates TLS (DSM's, Caddy,
# Traefik, nginx...). The walk-through is the HomePort wiki page "Using HomePort with SHIP". Each app works fine on its
# own: to run just one, delete the other service and its network.
#
# Placeholders only: change the host names, the subnets if they're taken, and the SHIP tag. No passwords, tokens or
# keys go in this file.
#
# Before the first start, next to this file:
#   mkdir -p homeport/config ship/config secrets
#   sudo chown 1654:1654 homeport/config ship/config && sudo chmod 700 homeport/config ship/config
#   Put a random token (16 or more letters and digits) in secrets/ship_metrics_token, then
#   sudo chown 1654:1654 secrets/ship_metrics_token && sudo chmod 400 secrets/ship_metrics_token
#   (Don't want SHIP's metrics? Delete the lines marked "metrics" and the secrets blocks instead.)
#
# Never put one app behind the other: SHIP is never a gated app in HomePort, and the two never share a config folder,
# keys, cookies or an app registration.

name: homeport-ship

services:
  homeport:
    image: joshlove007/homeport:latest
    container_name: homeport
    restart: unless-stopped
    # Both images run as uid/gid 1654 (the .NET "app" user). Stated here so the folder ownership is obvious.
    user: "1654:1654"
    environment:
      HomePort__DataPath: /config
      HomePort__PublicUrl: https://homepage.example.com
      # Empty means HomePort's cookies stay on its own host. If you set a parent domain (.example.com), the browser
      # sends HomePort's shared and sign-on cookies to SHIP's host too: see "Cookies on the parent domain" in the guide.
      HomePort__CookieDomain: ""
      # A reverse proxy on the host reaches the container from this network's gateway.
      HomePort__TrustedProxyNetworks__0: 10.250.80.0/24
    volumes:
      - ./homeport/config:/config
    ports:
      # Localhost only: people reach HomePort through the reverse proxy.
      - "127.0.0.1:8090:8080"
    networks:
      - homeport
    read_only: true
    tmpfs:
      - /tmp:size=64m,mode=1777
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    # For HomePort's optional SHIP homepage card, which reads SHIP's metrics with the same token.
    # secrets:
    #   - ship_metrics_token

  ship:
    # A release tag from https://github.com/joshlove007/SHIP/releases, or latest.
    image: joshlove007/ship:${SHIP_TAG:-1.0.0}
    container_name: ship
    restart: unless-stopped
    user: "1654:1654"
    environment:
      Ship__Hosting__DataPath: /config
      Ship__Hosting__PublicUrl: https://ship.example.com
      # The ship network's gateway, where a reverse proxy on the host connects from. To check, open SHIP through the
      # proxy once and look for event 7603 in `docker logs ship`.
      Ship__Hosting__TrustedProxyNetworks__0: 10.250.81.1/32
      # Only for an "Inside HomePort" (iframe) tab in HomePort. The guide recommends "In a new window" instead.
      # Ship__Hosting__FrameAncestors__0: https://homepage.example.com
      Ship__Metrics__Enabled: "true" # metrics (SHIP reads the token from /run/secrets/ship_metrics_token)
    volumes:
      - ./ship/config:/config
    ports:
      # Website: localhost only, people reach it through the reverse proxy.
      - "127.0.0.1:8091:8080"
      # Broker channel: only for the domain controller on your LAN. Never forward it on your router and never send it
      # through any proxy (HomePort's gate included).
      - "8443:8443"
    networks:
      - ship
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    secrets:
      - ship_metrics_token # metrics

# Separate networks: the two containers can't reach each other directly. Pick other private ranges if these are in use.
networks:
  homeport:
    name: homeport
    ipam:
      config:
        - subnet: 10.250.80.0/24
  ship:
    name: ship
    ipam:
      config:
        - subnet: 10.250.81.0/24

# Mounted at /run/secrets/<name>. The file must be readable by uid 1654.
secrets:
  ship_metrics_token: # metrics
    file: ./secrets/ship_metrics_token
```

Start it with `docker compose up -d`. It uses SHIP 1.0.0 unless you set `SHIP_TAG` (for example `SHIP_TAG=latest`, on
the command line or in a `.env` file next to it). Then
point your reverse proxy at `127.0.0.1:8090` for HomePort and `127.0.0.1:8091` for SHIP, with WebSockets passed
through for both. Each app's own guide takes it from there: [Installation](Installation) for HomePort, and
[SHIP's installation guide](https://github.com/joshlove007/SHIP/wiki/Installation) for the setup page and the broker.

## The same settings in both apps

The two apps use the same container conventions and similar settings, so one reverse-proxy recipe covers both. Only
the host name and the local port change.

| Purpose | HomePort | SHIP |
| --- | --- | --- |
| Public address | `HomePort__PublicUrl` | `Ship__Hosting__PublicUrl` (the address extra host names redirect to) and `Ship__EntraSignIn__PublicBaseUrl` (for the Entra redirect URI) |
| Trusted reverse proxies | `HomePort__TrustedProxyNetworks__N` (default: loopback only) | `Ship__Hosting__TrustedProxyNetworks__N` (default: loopback and private ranges) |
| Who may show it in a frame | `HomePort__FrameAncestors__N` | `Ship__Hosting__FrameAncestors__N` |
| Cookie on the parent domain | `HomePort__CookieDomain` (optional, empty by default) | None: SHIP's cookie is always for its own host |
| Data folder | `HomePort__DataPath` (`/config`) | `Ship__Hosting__DataPath` (`/config`) |
| Container port | 8080 | 8080, plus 8443 for the broker channel (LAN only, never through any proxy) |
| User | uid/gid 1654 | uid/gid 1654 |
| Container | Read-only root, `/tmp` in memory | Read-only root, `/tmp` in memory |
| Health | `GET /healthz`, image healthcheck `--healthcheck` | `GET /healthz`, image healthcheck `--healthcheck` |
| Secrets from files | `file:/run/secrets/<name>` in the settings that take it | `Ship__Metrics__TokenFile`, `Ship__EntraSignIn__ClientSecretFile` |
| WebSockets through the proxy | Needed for the admin pages | Needed |

Reverse proxy checklist, the same for both: terminate TLS, pass the original `Host`, send `X-Forwarded-For` and
`X-Forwarded-Proto`, pass WebSockets, and trust only the proxy's address in the app.
