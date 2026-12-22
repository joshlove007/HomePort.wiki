# Homepage widgets

The homepage is a grid of cards. Each one talks to an app from HomePort's server (never from the browser, so API keys
stay on the server), refreshes on its own timer, and has its own group, so you decide who sees it. Turn cards on, order
them and set them up on *Admin > Portal > Homepage*; each app has its own settings page there.

![Homepage cards](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/portal-sidebar-light.png)

## The cards

### Media

| Card | Shows |
| --- | --- |
| **Plex** | Now playing, recently added and playlists from a Plex Media Server |
| **Jellyfin** | Now playing and recently added (the same server Jellyfin sign-on uses) |
| **Emby** | Now playing and recently added |
| **Emby Live TV** | What's recording, what's scheduled and what was recorded last |
| **Tautulli** | Library stats and the most watched and popular movies, TV, users and platforms |
| **JellyStat** | Libraries, most active people, most watched titles and recent plays |
| **Seerr requests** | Movie and series requests from Seerr or Overseerr, a search to request more, and approve, decline and delete for Co-Admins |
| **Ombi requests** | The same for Ombi |

### Calendar and the *arr apps

| Card | Shows |
| --- | --- |
| **Calendar** | One month, week or agenda view merging Sonarr, Radarr, Lidarr, CouchPotato, SickRage, Trakt and your own iCal feeds, each in its own color. Each person only sees the apps they're allowed to; if one source fails, the rest still show and a line names the one that didn't answer. |
| **Sonarr**, **Radarr**, **Lidarr** | Upcoming episodes, movies and albums |
| **Sonarr queue**, **Radarr queue**, **Lidarr queue** | What each is downloading |
| **CouchPotato**, **SickRage** (or SickChill), **Trakt** | Upcoming releases and episodes |

iCal feed addresses can carry a private key, so they're write-only secrets; the settings page only shows the host.

### Downloads

| Card | Shows |
| --- | --- |
| **qBittorrent**, **Transmission**, **Deluge**, **rTorrent**, **uTorrent** | Transfer speeds and the torrent list, with options to hide seeding or finished torrents |
| **SABnzbd** | The queue and latest finished jobs; Co-Admins can pause and resume |
| **NZBGet** | The queue and latest finished jobs |
| **JDownloader** | The download list and LinkGrabber, through a MyJD-API bridge |
| **Jackett**, **Prowlarr** | A search over your indexers (Prowlarr also shows indexer health and last week's numbers); Admins and Co-Admins can send a result on, to Jackett's blackhole folder or Prowlarr's download client |

Download clients can share one combined "Downloaders" card. Tracker URLs and magnet links, which carry private
trackers' passkeys, are never passed on to the browser.

### Network and monitoring

| Card | Shows |
| --- | --- |
| **Pi-hole** | Queries, blocked queries and the most blocked domains, from one or more Pi-holes (v6 API) |
| **AdGuard Home** | Queries, blocked queries, processing time and top domains |
| **UniFi** | WAN, internet, WiFi, LAN and VPN health, clients and throughput |
| **Uptime Kuma** | Which monitors are up, down or pending, with response times (from its Prometheus metrics and an API key) |
| **Healthchecks** | Which healthchecks.io (or self-hosted Healthchecks) checks are up, late or down |
| **Monitorr** | Which services are online, offline or unresponsive |
| **PromPage** | Services on a PromPage status page, with their uptime |
| **Netdata** | Up to seven gauges or charts: CPU, memory, disks, network or your own |
| **Speedtest** | Latest download, upload and ping from Speedtest-Tracker with a small chart of recent tests; without a tracker, each person's own results from the [Speed test plugin](Plugins#speed-test) |
| **OctoPrint** | The printer's state, the job's progress and the temperatures |

### Everything else

| Card | Shows |
| --- | --- |
| **Weather & Air** | Current weather, a short forecast, air quality and pollen for one place, from Open-Meteo (no API key) |
| **Bookmarks** | Links from the [Bookmarks plugin](Plugins#bookmarks), by category |
| **Custom HTML** | Up to eight blocks of your own HTML, each in its own sandboxed frame, so a block can't reach HomePort |
| **Donate** | A Stripe checkout for donations, and each person's own donations |
| **Welcome** | A greeting with today's date above the cards |

## Settings every card has

- **On or off**, and **who sees it** (a group; Guest makes it public).
- **Refresh interval.**
- **The app's address**, and its API key, token or password where it needs one. Keys are write-only: the page shows
  `***Secure***` once one is stored, and a key only ever goes to the address it was saved with. Change the address and
  you type the key again.
- **Certificates:** apps with a self-signed certificate can be checked against a CA you upload on the Homepage page,
  or (Admins only) not checked at all.

## When a card can't load

A card that can't reach its app says so in the card ("couldn't be reached", "needs a look in settings" for a refused
key) with a Retry button, and the rest of the homepage carries on. *Admin > Overview* shows how many cards are on and
whether they loaded.

## Coming from Organizr

The importer brings over every homepage item it knows, with its order, group, settings and keys. See
[Migrating from Organizr](Migrating-from-Organizr).

Writing a new card is one folder in `src/HomePort.Web/Homepage/Widgets/`; see "Homepage widgets" in
[docs/development.md](https://github.com/joshlove007/HomePort/blob/main/docs/development.md#homepage-widgets).
