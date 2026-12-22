# HomePort bar and app addresses

Some apps refuse to be shown inside HomePort, and opening them in a new window leaves people without a way back. The
**HomePort bar** solves that: the app opens in the browser window itself, at an address of its own, and HomePort stays
one click away.

The bar is still marked experimental, and a new version is in progress, so some labels and options may change. The
repository doc, [docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#homeport-bar-and-app-addresses),
always describes what `main` does.

## What the bar is

The bar is HomePort's own controls, added to the app's pages by the [built-in gate](The-built-in-gate-and-forward-auth).
There are two styles:

| Style | What people see |
| --- | --- |
| **Pill** (the default) | A small button in the bottom-left corner with the logo, "HomePort" and the 9-dot app launcher. People can move it to the right or shrink it to the logo. |
| **Top bar** | HomePort's header across the top of the page: the app launcher, the logo, the app's name and an account button. People can fold it into the pill and back. |

The launcher lists the same tabs as HomePort's own launcher, for whoever is signed in, and opens them the way the
portal would.

The top bar has **Push the page down** (on by default), so the page starts below it. Apps that pin their own header to
the top of the window, such as Jellyfin, still end up under the bar; for those, use the pill or turn **Push the page
down** off.

Good to know:

- **The app needs https.** Browsers only send the header the gate looks for to https sites, so an `http://` address
  never gets the bar.
- **The bar runs inside the app's pages.** The app's own scripts can hide it, move it or read the launcher's list (tab
  names, icons and addresses; never a session, a token, a user name or an email). That's fine for your own apps.
  Leave the bar off for any app you don't trust that much, and don't treat the bar as the way to reach HomePort's
  sign-in page: that's always your HomePort address.
- **Any gated app can have it.** On *Admin > Access > Gate*, open the app, then *Inside HomePort*: **Off**, **Pill**
  or **Top bar**.

## Giving an app its own address in one click

1. Open *Admin > Portal > Tabs* and edit the app's tab.
2. Choose **Opens: This window, with a HomePort bar (experimental)**.
3. **Save.**

That's it. HomePort (for an Admin, since this changes the gate):

- **gives the app an address of its own**, made from the tab's name (`Home Assistant` becomes `home-assistant`), and
  points the tab at it;
- **adds a gated app** for it on *Admin > Access > Gate*, marked "for a tab". The backend is the address the tab had,
  as long as that's the app's address without a page (`http://192.168.1.10:8096/`). If the tab opened a page inside
  the app, fill in **Where it really runs** under the tab editor's Advanced section;
- **lets the same people in** who see the tab: sign-in is required and the highest group allowed is the tab's;
- **keeps the two in step.** Change the tab's group and the app's follows. Choose another **Opens** and the app is
  removed and the tab gets its old address back. Delete the tab and the app goes too;
- **says what happened** right away: the new address and, for a path, whether the app works there;
- **handles clashes**: a name another app already has gets a number (`jellyfin-2`).

The gate has to be on. If it's off but already has LAN networks, the editor offers to turn it on when you save;
otherwise set it up on *Admin > Access > Gate* first.

## Subdomain or path

HomePort picks one of two kinds of address:

| | Subdomain (recommended) | Path on HomePort's address |
| --- | --- | --- |
| Example | `https://jellyfin.homeport.example.com/` | `https://homeport.example.com/jellyfin/` |
| What you set up | Wildcard DNS, a wildcard certificate and a reverse proxy catch-all, once ([below](#setting-up-subdomains)) | Nothing |
| The app runs | On its own origin, apart from HomePort | **On HomePort's origin** |
| The app must | Nothing special | Work under a path (a base URL setting, or only relative links) |

HomePort uses a subdomain whenever subdomains work, and a path otherwise.

**Paths mean trusting the app.** An app on a path shares HomePort's origin, so its pages could act in HomePort as
whoever is signed in, admins included. That's why the editor asks you to tick **"I trust this app with my HomePort
session"** once per app before it saves a path, and why subdomains are the safer choice.

Apps need to know their path, too. Set the app's base URL to the path and restart it (Jellyfin: *Dashboard >
Networking > Base URL* `/jellyfin`; Sonarr, Radarr and friends: *Settings > General > URL Base*), or tick **Strip the
prefix** for apps that only use relative links (qBittorrent, Portainer). Home Assistant can't run under a path, so it
needs a subdomain. After saving, HomePort tests the app at its new path and says plainly what's wrong, if anything.

An app keeps the address it got: switching subdomains on later doesn't move it. To move one, choose another **Opens**,
save, then choose "This window, with a HomePort bar" again.

## Setting up subdomains

**App domain** (*Admin > Access > Gate > App addresses*) is the domain apps get names under. Empty means HomePort's
own host name: with HomePort at `https://homeport.example.com`, apps become `<name>.homeport.example.com`.

You need three things, once, for that domain:

1. **Wildcard DNS:** a record `*.homeport.example.com` pointing where `homeport.example.com` points (a `CNAME` to it,
   or the same `A` record).
2. **A wildcard certificate** covering `*.homeport.example.com`. Wildcard certificates need a DNS challenge.
3. **A reverse proxy catch-all** that sends every `*.homeport.example.com` name to HomePort, keeping the host name
   and allowing WebSockets.

Then press **Test again** on *Admin > Access > Gate > App addresses*. HomePort calls a random name under the app
domain itself and checks that the answer comes from it. If it doesn't, the page says what's missing: the name doesn't
resolve, the certificate doesn't cover it, or something else answered.

With the catch-all in place, any name under the domain reaches HomePort. Names that aren't HomePort's own or a gated
app's get a plain 404, never the portal (see
[Unknown host names](The-built-in-gate-and-forward-auth#unknown-host-names)).

### On a Synology NAS

DSM's reverse proxy rules only match the exact host name they're made for, so a rule can't take a wildcard host. The
catch-all is a small custom nginx file instead. It sits next to DSM's rules, and nginx always prefers an exact name
over a wildcard, so every rule you already have keeps its host.

- **Certificate.** DSM's own Let's Encrypt only issues wildcard certificates for Synology DDNS names
  (`*.yourname.synology.me`). For your own domain, get one with a DNS challenge (for example `acme.sh` with your DNS
  provider's API) and import it on *Control Panel > Security > Certificate*. The file below uses DSM's default
  certificate, which DSM's own pages also use, so if you make this one the default it must cover those names too
  (`example.com`, `*.example.com` and `*.homeport.example.com` in one certificate, say). Or point the file at the
  imported certificate instead, as [docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#optional-upgrade-subdomains)
  shows.
- **The catch-all file**, `/usr/local/etc/nginx/conf.d/http.homeport_edge.conf` (as root; `8090` is HomePort's port
  from the compose file):

  ```nginx
  server {
      listen 443 ssl;
      listen [::]:443 ssl;
      server_name *.homeport.example.com;

      include /usr/syno/etc/www/certificate/system_default/cert.conf*;
      include /usr/syno/etc/security-profile/tls-profile/config/dsm.conf*;

      location / {
          proxy_pass http://127.0.0.1:8090;
          proxy_http_version 1.1;
          proxy_set_header Host              $host;
          proxy_set_header X-Forwarded-Host  $host;
          proxy_set_header X-Forwarded-For   $remote_addr;
          proxy_set_header X-Forwarded-Proto $scheme;
          proxy_set_header Upgrade           $http_upgrade;
          proxy_set_header Connection        $connection_upgrade;
          proxy_buffering         off;
          proxy_request_buffering off;
          client_max_body_size    0;
          # Let each app's idle timeout in the gate decide, not nginx's 60 second default.
          proxy_read_timeout      86400s;
          proxy_send_timeout      86400s;
      }
  }
  ```

- **Check and load it:**
  `sudo nginx -t -c /etc/nginx/nginx.conf.run && sudo /usr/syno/bin/synosystemctl reload nginx`. A reload doesn't
  restart DSM's web services. If the check fails, move the file out of `conf.d` right away: DSM reloads nginx by itself
  when you save a rule or at the next start, and would then load the broken file. Moving the file away and reloading
  also undoes it later.
- DSM doesn't manage this file, and a DSM update can wipe it, so keep a copy and check it's still there after an
  update.
- Then **Test again** in HomePort.

### A name that already has a rule

Because exact names win, a name your proxy already sends somewhere else (an old `jellyfin.homeport.example.com` rule,
say) never reaches HomePort, and the wildcard test can't see that, since it uses a random name. Give the app a name
nothing else uses, or retire the old rule first. A check of each name before HomePort takes it is part of the work in
progress on the bar.

## Chrome and local addresses

If HomePort is on a public address and a tab shows an app by a LAN address (`http://192.168.1.20:8989`), Chrome may
ask whether HomePort may connect to devices on your local network. Giving the app an address through HomePort, as on
this page, avoids that. See [Chrome and local network access](Chrome-and-local-network-access).

Full reference: [docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#homeport-bar-experimental).
