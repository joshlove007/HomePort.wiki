# Migrating from Organizr

HomePort can take over an existing Organizr install: users and their passwords, groups, categories, tabs, bookmarks,
homepage cards, sign-in and single sign-on settings and their secrets. The plan is to run HomePort next to Organizr
first, import, check everything, and only then move the portal's host name over. Organizr itself is never changed, so
going back is easy.

HomePort is an independent project, written from a behavior specification without Organizr's code (see
[CONTRIBUTING.md](https://github.com/joshlove007/HomePort/blob/main/CONTRIBUTING.md)). Compatibility is tested
black-box against throwaway Organizr containers.

## What carries over

| From Organizr | In HomePort |
| --- | --- |
| Groups, with their numbers | The same groups and numbers, so tab permissions and forward-auth thresholds mean the same |
| Users | The same users and ids. **Passwords keep working**: Organizr's bcrypt hash is checked at the next sign-in and replaced with HomePort's own. Two-factor secrets come along. |
| Directory accounts | Linked to the directory, as they were |
| Categories, tabs, bookmarks | As they were. Organizr's bundled tab images aren't shipped; HomePort maps their names to [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) logos. Your own uploaded images and avatars can be imported too. |
| Homepage items | Cards with their order, groups, settings and keys |
| Sign-in, LDAP, Entra and Synology settings | Imported; secrets are decrypted and re-encrypted with HomePort's keys straight away (or skipped, if you'd rather type them again) |
| Plugins | Bookmarks, Speed test, Invites, Chat, Health checks and ShuckStop settings |
| Everything else in `config.php` | Kept as it is in an "unmapped" settings section, so nothing is lost |
| Sessions | **Not** carried over by default: everyone signs in once. You can opt in. |

Things to know:

- **HomePort checks the directory's certificate** over LDAPS and StartTLS; Organizr didn't. A directory with its own CA
  needs that CA before anyone signs in through it (`admin set-ldap-ca`).
- **`config.php` is never run.** It's read with a small parser for the array it contains; anything other than plain
  values stops the import.
- **Settings weaker than HomePort's defaults** are flagged in the report.

## Dry run first

![Import dry run report](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-import-organizr-light.png)

Work from **copies**: stop Organizr for a minute, copy `organizr.db` (and `organizr.db-wal` if it's there) and
`data/config/config.php`, start it again. Then either:

- **In the browser:** *Admin > System > Backup & restore > Import from Organizr*, upload both files, and *Check what
  would be imported*. Tick the confirmation and *Import* to apply it. Uploaded files are deleted afterwards.
- **On the command line** (needed for the very first import, since a fresh HomePort has no Admin yet). The container
  needs to see the copies, so put them in a folder that keeps Organizr's layout and mount it at `/import`:

  ```text
  import/
  ├── organizr.db              (and organizr.db-wal, if there was one)
  ├── data/config/config.php
  ├── data/userTabs/...                     (optional, your tab images)
  └── plugins/images/userAvatars/...        (optional, synced avatars)
  ```

  ```bash
  sudo chown -R 1654:1654 import
  sudo chmod -R u+rwX,go-rwx import          # config.php holds secrets: owner-only
  ```

  Add `- ./import:/import` under `volumes:` in your `docker-compose.yml` (the repo's
  [compose.synology.yml](https://github.com/joshlove007/HomePort/blob/main/deploy/compose.synology.yml) has it as a
  commented line) and run `docker compose up -d`. The mount is read-write on purpose: SQLite has to create
  `organizr.db-shm` next to a WAL-mode database even to read it. Only ever mount the copies, never Organizr's live
  folder. Then:

  ```bash
  docker exec homeport dotnet HomePort.Web.dll import --db /import/organizr.db --config /import/data/config/config.php            # dry run
  docker exec homeport dotnet HomePort.Web.dll import --db /import/organizr.db --config /import/data/config/config.php --apply    # import
  ```

  When the import is done, remove the `/import` line from `docker-compose.yml`, run `docker compose up -d` again and
  delete the `import` folder.

The report counts what's new, updated and skipped, warns about anything that will surprise you, and lists what maps
where, which secrets are stored and what's kept unmapped. The import refuses to finish if it would leave no Admin who
can sign in. You can run it again later; rows are matched by their Organizr ids.

**Don't create a HomePort Admin before importing:** the import keeps Organizr's user ids and replaces an account with
the same id.

## The switch, step by step

The runbook, [docs/cutover.md](https://github.com/joshlove007/HomePort/blob/main/docs/cutover.md), goes through it with
commands, checks and a rollback. In short:

| Phase | What changes for people | Way back |
| --- | --- | --- |
| 1. Back up Organizr; run HomePort on a test host name with `HomePort__CookieDomain` **empty** | Nothing | Delete the test container |
| 2. Dry run, import, then check on the test host (sign-in, tabs, homepage, single sign-on) | Nothing | Delete HomePort's `/config` and start over |
| 3. Final re-import; the portal's host name and the existing gate's auth check move to HomePort; set the cookie domain | Everyone signs in once | Two settings back |
| 4. Later, optionally: gated apps move from the nginx gate to HomePort's built-in gate, one host at a time | Denied people see a sign-in or 403 page instead of a bare redirect | One reverse-proxy rule per host |

Why the cookie domain stays empty while testing: HomePort writes its Organizr-compatible session cookie under the same
name Organizr uses, so with a shared domain the test instance would overwrite Organizr's cookie for every app.

After the import, check that an imported Admin can actually sign in:

```bash
docker exec homeport dotnet HomePort.Web.dll admin list-admins
```

Every Admin line ends with `can sign in yes` or `no`, and the `admin` command can set a password, reset two-factor
sign-in or fix a directory or single sign-on link
([docs/admin-cli.md](https://github.com/joshlove007/HomePort/blob/main/docs/admin-cli.md)).

## What keeps working

- **The nginx gate.** HomePort answers `/api/v2/auth/N` like Organizr, and issues the `organizr_token_<uuid>` cookie
  the gate reads (and, unlike Organizr, checks its signature every time).
- **Jellyfin single sign-on.** HomePort sets the `jellyfin_credentials` cookie the
  [Jellyfin SSO plugin](https://github.com/joshlove007/jellyfin-plugin-organizr-sso) reads.
- **Entra and Synology redirect URIs.** The callback path is the same: `/api/v2/oidc/<provider>/callback`.
- **Scripts using the API.** The `/api/v2` routes scripts use answer the same way. Better: give each script a scoped
  [API token](Security#api-tokens).

## What's different (on purpose)

- A modern UI, with the sidebar or an app launcher, Ctrl K and dark mode.
- Secrets are encrypted at rest and write-only; Organizr kept most of them in `config.php`.
- Directory certificates are checked.
- Plex single sign-on uses a Plex account each person links once, whichever way they signed in (with Plex Web's
  own limits, see [Sign-in and SSO](Sign-in-and-SSO#signing-in-to-other-apps-app-sign-on)).
- Extras Organizr doesn't have: the built-in gate, security alerts, API tokens, backups and encrypted exports, Entra
  certificate credentials, group mapping from directory groups.

Full reference: [docs/import.md](https://github.com/joshlove007/HomePort/blob/main/docs/import.md) and
[docs/cutover.md](https://github.com/joshlove007/HomePort/blob/main/docs/cutover.md).
