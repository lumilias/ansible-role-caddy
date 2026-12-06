# AGENTS.md

Guidance for AI agents (and people) changing or reviewing this role. Read
`README.md` for the user-facing documentation; this file covers how the role
works, what has gone wrong before, and how to check a change.

## What this role is

An Ansible role that builds Caddy with plugins (xcaddy, on the target host),
runs it as a sandboxed systemd service, and generates a Caddyfile for HTTPS
reverse proxies with DNS-01 certificates, geoblocking, and rate limiting.

Its main consumer is `vps-rproxy`, which runs it on an internet-facing proxy
and pins it to a commit SHA in `ansible/requirements.yaml`. A change here
reaches production only when that pin is bumped, so review each change as if it
will run on a public server.

## Layout and flow

`tasks/main.yaml` runs these in order. Keep the order:

1. `geoip.yaml` (only when `caddy_geoip_enabled`): checksum-verified
   `geoipupdate` package, `/etc/GeoIP.conf`, first download, weekly cron.
2. `install.yaml`: build dependencies, xcaddy, version and module checks, the
   build, and the `caddy` system user (home in `caddy_home`).
3. `configure.yaml`: log folders and files, then the Caddyfile, checked by
   `caddy validate` before it is written.
4. `service.yaml`: unit file, then enable and start.

The Caddyfile must exist before the service first starts, which is why the
service tasks come last.

Handlers: `Reload caddy` for Caddyfile changes (graceful, through the admin
socket), `Restart caddy` for a new binary or unit file.

`meta/argument_specs.yaml` validates every variable when the role starts.
Unknown keys in nested options (such as an endpoint) fail the run, so a
consumer must strip any keys of its own before passing endpoints in.

## Rules for changes

- **Every new variable** goes in `defaults/main.yaml`,
  `meta/argument_specs.yaml`, and the README variable tables. New endpoint
  keys go in the argument specs for both `caddy_endpoints` and
  `wildcard_endpoints`.
- **Secrets.** The Caddyfile contains DNS provider tokens: keep it
  `root:<caddy_group>` with mode `0640` and `diff: false` on its task. Tasks
  that write `GeoIP.conf` or other credentials use `no_log: true`. Don't log or
  print the rendered Caddyfile in tasks.
- **Idempotency.** A second run must report no changes (Molecule checks this).
  Use `creates:`, check tasks, or a `changed_when` that reflects real change.
  Read-only checks need `changed_when: false` and `check_mode: false`.
- **Style.** Fully qualified module names, quoted file modes, `true`/`false`.
  `ansible-lint` runs with the `production` profile.
- **`ansible_managed` only exists in the `template` module.** Using it in
  `copy` content (or anywhere else) fails at run time with "'ansible_managed' is
  undefined". Write a literal comment instead.
- **Workflows.** Pin every action to a full commit SHA with a `# vX.Y.Z`
  comment. Dependabot keeps them current; don't downgrade or switch back to tags.
- **Writable paths.** The unit uses `ProtectSystem=strict`. If Caddy must write
  somewhere new, add it to `ReadWritePaths`. `ProtectHome=true` requires
  `caddy_home` to be outside `/home`.
- **Admin API.** It listens on `caddy_admin_socket` (a unix socket in the
  unit's `RuntimeDirectory`). `ExecReload` must pass the same address with
  `--address`, or reloads fail.

## Caddyfile template pitfalls

These were real bugs or near misses in `templates/Caddyfile.j2`:

- **`log` is site-level only.** Caddy rejects it inside `handle`. Wildcard
  routes get their own site-level `log` with `hostnames <fqdn>`.
- **Output must match `caddy fmt`**: tab indentation, no consecutive blank
  lines, no blank line after the header comment or at the start of a block.
  Otherwise every `caddy validate` warns. Macro indent arguments are `'\t'`.
- **Whitespace-only macros return `None` on ansible-core 2.22.** `None | trim`
  becomes the string `"None"`. Test macro output with
  `{% if value and value | trim %}`, not with `| length`.
- **Directive order.** `geoblock` and `rate_limit` register their own order
  (before `basic_auth`), so no `order` global option is needed. `abort` runs
  after `handle`, so per-route protections in a wildcard site are rendered
  inside each `handle`, with the route's keys merged over its parent's.
- **Client IP.** Geoblocking and rate limiting use Caddy's client IP. Behind a
  CDN that is the CDN's edge, unless `caddy_trusted_proxies` and
  `caddy_client_ip_headers` are set. `allowed_remote_ips` deliberately uses
  `remote_ip` (the direct peer), not the client IP.
- **Rate-limit zone names** come from the site's FQDN and must stay unique.
- Jinja string literals decode backslash escapes. In regexes, prefer
  character classes such as `[.]`, `[*]`, and `[ \t]` to backslashes.

## Build and version checks

- `caddy_version: latest` asks the GitHub API for the newest release on each
  run; a pinned tag skips the API.
- Plugins may be pinned as `package@version` (a tag or Go pseudo-version, never
  a branch). `caddy list-modules --packages --versions` prints
  `<module> <version> <package>`; the role rebuilds when a pinned version is
  not on the module's line, or a module is missing.
- Builds set `GOTOOLCHAIN=auto` because distribution Go packages lag behind
  what Caddy and some plugins (for example `caddy-geoblock`) require.

## Checks before proposing a change

```sh
pip install ansible-core ansible-lint yamllint
yamllint .
ansible-lint
```

Render the template and compare it with `caddy fmt`. Use a scratch folder
outside the repo. Pass test values with `-e @vars.yml`: `vars_files` takes
precedence over play `vars`, so values set there are silently overridden by
the role defaults.

```yaml
# render.yml
- hosts: localhost
  gather_facts: false
  vars_files: [<role>/defaults/main.yaml]
  tasks:
    - ansible.builtin.template:
        src: <role>/templates/Caddyfile.j2
        dest: ./Caddyfile
    - ansible.builtin.template:
        src: <role>/templates/caddy.service.j2
        dest: ./caddy.service
```

```sh
ansible-playbook render.yml -e @vars.yml -e caddy_log_path=$PWD/logs -e caddy_admin_socket=$PWD/admin.sock
caddy fmt Caddyfile | diff Caddyfile -     # no output means formatted
```

Render at least two variable sets: one with every feature (geoblock, trusted
proxies, timeouts, headers, rate limits, `allowed_remote_ips`, a wildcard
endpoint with routes that override and inherit), and a minimal one with
nothing optional. Empty-feature renders are where blank-line bugs show up.

To validate plugin directives, build Caddy with the same plugins:

```sh
xcaddy build --output ./caddy \
  --with github.com/caddy-dns/cloudflare \
  --with github.com/caddyserver/transform-encoder \
  --with github.com/mholt/caddy-ratelimit \
  --with github.com/anujc4/caddy-geoblock
./caddy validate --adapter caddyfile --config Caddyfile
```

`validate` needs a real GeoIP database at `db_path`; the `testdata/` folder of
`anujc4/caddy-geoblock` has small test databases. Use a 40-character dummy
Cloudflare token. To confirm what a directive does, inspect
`./caddy adapt --adapter caddyfile --config Caddyfile`.

Molecule (`molecule test`, Docker, Ubuntu 24.04 and Rocky 9) is the only check
that exercises the systemd sandbox, the admin socket reload, and idempotency.
It runs with `caddy_geoip_enabled: false` (no MaxMind credentials), so
`tasks/geoip.yaml` is not covered: run any changed GeoIP task locally against a
scratch destination before proposing it. Rocky 9 tests a fresh install;
Ubuntu 24.04 first runs `prepare.yml`, which mimics a host set up by an older
version of the role (a running caddy whose home is `/home/caddy`). Any task
that changes existing state (users, paths, units) must handle that upgrade
path: a deploy to the real host failed on it once (`usermod` refusing to move
the home of a running user), which a fresh install never shows.
CI runs it; run it locally when you change the unit file or task flow.

If a check can't be run, say so in the review rather than implying it passed.

## Review checklist

- Does the change keep secrets out of logs, diffs, and world-readable files?
- Is it idempotent, and does it work in check mode?
- Are defaults, argument specs, and README updated together?
- Does the rendered Caddyfile validate and match `caddy fmt` with full and
  minimal variables?
- Could it break `vps-rproxy`: renamed or removed variables, new required
  keys, a changed default (headers, rate limits, paths), or certificate
  storage moving (`caddy_home`)? Call out anything that changes behavior on an
  existing host.
- Does the sandbox still allow everything Caddy needs (new paths, sockets,
  capabilities)?

## Don't

- Run the role against real hosts, or push, unless asked.
- Commit secrets, real hostnames, or real upstreams in examples or tests.
- Remove the `caddy validate` step or `diff: false` on the Caddyfile task.

## Commits

Short imperative summary lines (for example `Fix access logs for wildcard
routes`), with a body that explains why when the change is not obvious.
