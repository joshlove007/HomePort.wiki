# The built-in gate and forward auth

Many self-hosted apps have no sign-in of their own, or one you'd rather not expose. HomePort can decide who may open
them, using the same people and groups as the portal, in two ways:

| | Forward auth | Built-in gate |
| --- | --- | --- |
| Who proxies the app | Your reverse proxy (nginx, Traefik, Caddy) | HomePort itself (with Microsoft's YARP) |
| How the proxy asks | Calls `/auth/check` for each request | It doesn't: it sends the host to HomePort |
| Works with Synology DSM's proxy | No (DSM can't call an auth endpoint) | Yes |
| Rules live in | Your proxy's config | *Admin > Access > Gate*, applied at once |
| Not signed in | 401, the proxy redirects to sign-in | HomePort's sign-in, then back to the page asked for |
| Signed in, not allowed | 403 | A 403 page |

Both need your proxy in `HomePort__TrustedProxyNetworks`. Forward auth also needs the Organizr-compatible cookie on
the parent domain (`HomePort__CookieDomain=.example.com`), because HomePort's own sign-in cookie never leaves
HomePort's host. The built-in gate works either way: an app on a host that cookie doesn't reach signs people in with a
quick handshake instead. See [Configuration](Configuration).

## Groups

Access is "this group or more privileged", with Organizr's numbers:

| Number | Group |
| --- | --- |
| 0 | Admin |
| 1 | Co-Admin |
| 2 to 4 | Super User, Power User, User (you can rename them) |
| 5 and up | Your own groups |
| 998 | Anyone signed in |
| 999 | Everyone, guests included |

## Forward auth

*Admin > Access > Forward auth* lists the hosts HomePort protects (`sonarr.example.com` or `*.example.com`); after
signing in, people are only sent back to those hosts and to HomePort.

### `/auth/check?group=N`

For new setups. Answers:

- **200** allowed, with `Remote-User`, `Remote-Email`, `Remote-Groups` and `Remote-Name` headers for the app;
- **401** not signed in, with `X-HomePort-Signin` holding the sign-in link that returns to the page asked for;
- **403** signed in but not allowed.

Add `&redirect=1` for proxies that pass the answer to the browser (Traefik, Caddy): HomePort then answers a 302 to the
sign-in page instead of the 401.

nginx, in short (the full example clears the `Remote-*` headers a browser might send):

```nginx
location / {
    auth_request /homeport-auth;
    auth_request_set $homeport_signin $upstream_http_x_homeport_signin;
    error_page 401 = @homeport_signin;
    proxy_pass http://sonarr:8989;
}
location = /homeport-auth {
    internal;
    proxy_pass http://homeport:8080/auth/check?group=4;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    # plus X-Forwarded-For, -Proto, -Host and -Uri
}
location @homeport_signin { return 302 $homeport_signin; }
```

Traefik uses a `forwardAuth` middleware with `address: http://homeport:8080/auth/check?group=4&redirect=1`; Caddy uses
`forward_auth homeport:8080 { uri /auth/check?group=4&redirect=1 }`. Complete, copyable configs for all three are in
[docs/forward-auth.md](https://github.com/joshlove007/HomePort/blob/main/docs/forward-auth.md).

### `/api/v2/auth/N` (Organizr compatible)

Answers 200 or 401 exactly as Organizr's endpoint does, so an existing nginx "organizr-gate" keeps working when the
portal's host name moves to HomePort. It reads HomePort's session and the Organizr-compatible session cookie HomePort
issues, and HomePort checks that cookie's signature on every request.

## The built-in gate

![The gate's app panel with the who-gets-in summary](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-gate-light.png)

The gate is **off by default**. Turn it on with **Proxy the hosts below** on *Admin > Access > Gate* (Admins only), add
apps, and point each gated host name at HomePort in your reverse proxy, keeping the `Host` header.

### Apps

Each app has a host name (`sonarr.example.com`), a backend (`http://192.168.1.20:8989`) and a mode:

| Mode | Who gets in |
| --- | --- |
| **Sign-in everywhere** | People signed in and allowed |
| **LAN skips sign-in** | Clients on your LAN networks without signing in; everyone else signs in |
| **LAN only** | Only LAN clients; everyone else gets a plain 403, never a sign-in page |
| **Sign-in on some paths** | Only the paths you list need sign-in |
| **No sign-in, HomePort only routes** | Everyone, signed in or not. For apps with a sign-in of their own (Jellyfin, Immich, a camera page) that you want behind HomePort's address anyway. The app is never told who someone is, path rules can still put parts like `/admin` behind sign-in, and the apps table marks it **no sign-in** so it isn't picked by accident. |

Plus a **highest group allowed** (a new app starts at anyone signed in, and an app made from a tab follows its tab's
group; pick the group the app is meant for), **also allow these users** and **these groups**, and the app's own LAN
networks.

**Path rules** carve out parts of an app: `/api` public for the app's mobile client, `/admin` Admins only even on the
LAN, `/status` LAN only. The longest matching prefix wins.

The **Who gets in** section opens with a summary that's worked out again as you change the fields, by asking the
gate's own rules, for example: *On your LAN (192.168.1.0/24): anyone, no sign-in. Elsewhere: Admin to Family, plus
riley, signed in.* The apps table shows the same summary.

### More per app

- **Showing inside HomePort.** Many apps (Grafana, Home Assistant, Portainer, Vaultwarden, Uptime Kuma) refuse to be
  shown in another site's frame. The gate can let HomePort's own origin show them, or only HomePort, and can fix
  `http://` redirects that would break inside an https portal.
- **Host-only cookie:** the app's host gets a sign-in of its own through a quick handshake with HomePort, instead of
  reading the shared cookie. It's always on for apps on a host the shared cookie doesn't reach, and you can turn it on
  for any app you want kept apart.
- **Cookies the app sees:** all, or only the ones you name, so one app doesn't get every other app's cookies.
- **Timeouts and uploads** (under *Advanced*): an **idle timeout** (100 seconds by default; raise it for long polling,
  quiet WebSockets or long imports), a **connect timeout** (5 seconds by default, so an app that's down shows its page
  quickly) and an optional **upload limit**. Uploads stream straight through and have no size limit unless you set one.
- **Maintenance mode** and an "App unavailable" page instead of a proxy error. Every backend is health-checked once a
  minute.
- **Sign-in loops are caught.** If an app keeps sending a signed-in browser back to sign in (four times in 30 seconds),
  HomePort stops the loop and shows a card saying the app didn't get the sign-in and what to change, and the app's
  status reads **Sign-in loops** for an hour, or until the app or the gate's settings change.
- **The HomePort bar:** HomePort's controls on the app's own pages, for apps that open full page or in a new window.
  Apps made from a tab are set up in the tab editor. See
  [HomePort bar and app addresses](HomePort-bar-and-app-addresses).

### Importing rules

*Gate > Import gate rules* takes a small JSON file with the apps, their modes, groups, allow lists and path rules,
previews exactly what would change, and applies it in one go. The current format is `"format": "homeport-gate/1.1"`,
which adds the no-sign-in mode, the host-only cookie, framing, the bar, cookies, timeouts and the upload limit. Files
in the first format (`homeport-gate/1`) still import exactly as before. A field the file leaves out keeps its current
value, and nothing is ever deleted. It's the way to move from an nginx gate:
[docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#importing-gate-rules) shows how each
nginx block maps to the file.

### Automating the gate

Scripts and AI agents can read and change the gate through the
[admin API](Admin-API-for-scripts-and-AI-agents) (`/api/admin/v1/gate`): list apps and their health, change an app's
fields, turn the gate on or off, and preview or apply an import. It needs a token with `gate:read` or `gate:write`, and
anything that changes who gets in also needs `admin:high`. Details in
[docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#automating-the-gate).

### Jellyfin behind the gate

With Jellyfin's public address as a gated app (open mode suits it, since its phone and TV apps sign in on their own),
single sign-on into Jellyfin's web page keeps working: when a browser opens it without Jellyfin's sign-on cookie, the
gate makes a quick round trip to HomePort and hands the person's Jellyfin sign-in back as a cookie on Jellyfin's own
host. Sign-in still also puts that cookie on the parent domain, for Jellyfin reached directly, so give it a short
*Shared cookie lifetime* on the Jellyfin card and it only sits there for a few minutes. See
[Sign-in and SSO](Sign-in-and-SSO) and
[docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#jellyfins-hand-off).

## The gate as your front door

With a wildcard rule in your reverse proxy (`*.example.com` to HomePort), the built-in gate can be the one place every
app goes through. [HomePort bar and app addresses](HomePort-bar-and-app-addresses#setting-up-subdomains) shows how to
set up the wildcard, including a catch-all for Synology DSM. A few things help once it's there.

### Unknown host names

HomePort only answers as itself on its own names: `HomePort__PublicUrl`'s host, the names you list in
`HomePort__AdditionalHosts__0`, `__1`, ... (a test name such as `homeport-test.example.com`) and loopback
(`localhost`). A gated app's host goes to the app. **Any other name gets a plain 404**, never the portal or the
sign-in page, which on a stranger's name would look like phishing.

- When you move HomePort from a test name to its real one, add the test name to `HomePort__AdditionalHosts__0` for as
  long as it should keep working.
- `HomePort__UnknownHosts` changes the answer: `NotFound` (the default), `Redirect` (to HomePort's start page) or
  `Allow` (HomePort on any name, as older versions did).
- `/healthz`, the wildcard test and the forward-auth endpoints answer on any name.

### The access log

`HomePort__GateAccessLog=true` (off by default) writes one JSON line per request through the gate to the container's
output, so `docker logs homeport` shows who opened what:

```json
{"time":"2026-12-21T23:40:41.193Z","host":"sonarr.example.com","method":"GET","path":"/api/v3/queue","status":200,"bytes":5120,"durationMs":42,"client":"203.0.113.9","lan":false,"user":"alice","app":3}
```

Query strings, cookies and other headers are never written, so API keys don't end up in the log. Docker's log
rotation keeps it in check.

## Which one should I use?

- **Synology DSM's reverse proxy, or you want rules in a UI:** the built-in gate.
- **nginx, Traefik or Caddy you're happy with, heavy streaming traffic:** forward auth.
- **An existing organizr-gate:** keep it, pointed at HomePort's `/api/v2/auth/N`, and move hosts to the built-in gate
  one at a time later if you want ([docs/cutover.md](https://github.com/joshlove007/HomePort/blob/main/docs/cutover.md#11-later-homeports-own-gate-instead-of-nginx)).

Either way, if HomePort is down the gated apps are unreachable too.

Full reference: [docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md) and
[docs/forward-auth.md](https://github.com/joshlove007/HomePort/blob/main/docs/forward-auth.md).
