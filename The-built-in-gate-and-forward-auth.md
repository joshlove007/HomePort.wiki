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

Both need the session cookie on the parent domain (`HomePort__CookieDomain=.example.com`, unless a gated app uses the
host-only cookie) and your proxy in `HomePort__TrustedProxyNetworks`. See [Configuration](Configuration).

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

Plus a **highest group allowed** (a new app starts at Admins only, the safest choice), **also allow these users** and
**these groups**, and the app's own LAN networks.

**Path rules** carve out parts of an app: `/api` public for the app's mobile client, `/admin` Admins only even on the
LAN, `/status` LAN only. The longest matching prefix wins.

The **Who gets in** section opens with a summary that's worked out again as you change the fields, by asking the
gate's own rules, for example: *On your LAN (192.168.1.0/24): anyone, no sign-in. Elsewhere: Admin to Family, plus
riley, signed in.* The apps table shows the same summary.

### More per app

- **Showing inside HomePort.** Many apps (Grafana, Home Assistant, Portainer, Vaultwarden, Uptime Kuma) refuse to be
  shown in another site's frame. The gate can let HomePort's own origin show them, or only HomePort, and can fix
  `http://` redirects that would break inside an https portal.
- **Host-only cookie** for apps on another domain, or that you want isolated from the shared cookie.
- **Cookies the app sees:** all, or only the ones you name, so one app doesn't get every other app's cookies.
- **Maintenance mode** and an "App unavailable" page instead of a proxy error. Every backend is health-checked once a
  minute.
- **The HomePort button** (experimental): a small button on the app's own pages that leads back to the portal.

### Importing rules

*Gate > Import gate rules* takes a small JSON file (`"format": "homeport-gate/1"`) with the apps, their modes, groups,
allow lists and path rules, previews exactly what would change, and applies it in one go. It's the way to move from an
nginx gate: [docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#importing-gate-rules) shows
how each nginx block maps to the file.

### Jellyfin behind the gate

With Jellyfin's public address as a gated app, the Jellyfin sign-on cookie is only ever set on Jellyfin's own host,
never on the parent domain where every other app could read it. See [Sign-in and SSO](Sign-in-and-SSO).

## Which one should I use?

- **Synology DSM's reverse proxy, or you want rules in a UI:** the built-in gate.
- **nginx, Traefik or Caddy you're happy with, heavy streaming traffic:** forward auth.
- **An existing organizr-gate:** keep it, pointed at HomePort's `/api/v2/auth/N`, and move hosts to the built-in gate
  one at a time later if you want ([docs/cutover.md](https://github.com/joshlove007/HomePort/blob/main/docs/cutover.md#11-later-homeports-own-gate-instead-of-nginx)).

Either way, if HomePort is down the gated apps are unreachable too.

Full reference: [docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md) and
[docs/forward-auth.md](https://github.com/joshlove007/HomePort/blob/main/docs/forward-auth.md).
