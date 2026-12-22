# Admin API for scripts and AI agents

HomePort has its own API for setting it up and running it, at `/api/admin/v1`. It's meant for your scripts, and for
AI agents (Claude Code, Copilot and the like) that you ask to "set up HomePort for me". It's separate from the
Organizr-compatible API under `/api/v2`, which stays as it is for Organizr's scripts and apps (see
[API tokens](Security#api-tokens)).

The full reference, with every scope, error code and example, is
[docs/admin-api.md](https://github.com/joshlove007/HomePort/blob/main/docs/admin-api.md).

## What it's like

- Plain JSON, real status codes, and errors as problem details with a stable `code` to match on.
- `ETag` and `If-Match`, so a script or agent never overwrites a change it didn't see.
- `Idempotency-Key` on creating calls, so a retry never does something twice.
- An OpenAPI document at `/openapi/v1.json` listing what your version offers. Areas are added one at a time; today
  that includes the overview, diagnostics, tokens,
  [tabs, categories and groups](https://github.com/joshlove007/HomePort/blob/main/docs/admin-api.md#tabs-categories-and-groups)
  and the [built-in gate](The-built-in-gate-and-forward-auth#automating-the-gate).

`GET /api/admin/v1/overview` is the place to start: it's the Overview page's checklist of what's set up and what's
left.

## Getting a token

Send an API token in the `Authorization: Bearer` header. Three ways to get one:

- **In HomePort:** *Admin > Access > API tokens > For an AI agent*. The token is named after the agent and you
  ("Claude Code on my-pc for alice"), lasts 7 days by default (at most 30) and starts with the `read`, `config:plan`
  and `config:apply` scopes.
- **On the server:**
  `docker exec homeport dotnet HomePort.Web.dll admin create-token --for <you> --agent "<what runs it>"`.
- **On a fresh install,** with the setup token (below).

Keep the token in a file and pass it to `curl` on standard input, not on the command line:

```bash
printf 'header = "Authorization: Bearer %s"\n' "$(cat ~/.homeport/token)" |
  curl --config - https://homeport.example.com/api/admin/v1/overview
```

## Setting up a fresh install with an agent

A new install with no Admin prints a **setup token** in the container log and writes it to `/config/setup-token`:

```bash
docker logs homeport 2>&1 | grep 'Setup token'
```

It works once, for 60 minutes, only from the server itself or your local network, and stops working as soon as any
Admin exists. Give it to your agent with something like: "HomePort is at https://homeport.example.com; the setup token
is in the log. Set it up with docs/admin-api.md, make me the Admin from /run/secrets/homeport_admin_pw, and keep the
agent token in ~/.homeport/token." Putting your password in a Docker secret file keeps it away from the agent.

One call, `POST /api/admin/v1/setup`, makes your Admin account and, if asked, a short-lived token for the agent. The
same token also works in the browser: see [Installation](Installation#the-first-admin).

## What keeps it safe

- **Scopes.** A token only does what its scopes allow: `read`, `config:apply` for everyday changes, `users`,
  `gate:read` and `gate:write`, `backups`, `secrets:write`, and so on.
- **A token never makes a token.** Only a person can, in HomePort or on the server.
- **High-risk changes need you.** Granting Admin, changing sign-in providers or the directory, letting more people
  through the gate or turning off two-factor sign-in need the `admin:high` scope. Only you can add it, with your
  authenticator code, for at most 24 hours, and doing so raises a security alert.
- **Secrets are write-only.** No answer, error or log line contains one.
- **Everything is audited**, naming the token that did it, and there are rate limits.

Prefer the Organizr-style API for an existing script? [API tokens](Security#api-tokens) on the Security page covers
`/api/v2`.
