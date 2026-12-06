# ansible-role-caddy

An Ansible role that installs Caddy with the plugins used by this role, creates
a systemd service, and generates a Caddyfile from variables.

The role supports Debian/Ubuntu and RHEL-based hosts. It has been tested on
Ubuntu 24.04.

## What the role does

- Installs build dependencies for `xcaddy`
- When GeoIP is enabled, installs `geoipupdate` (verified against the release
  checksums) and configures weekly GeoIP database updates
- Builds Caddy with `xcaddy` when Caddy is missing, is not the version in
  `caddy_version`, or lacks a required module
- Creates the `caddy` system user and group, with its home in `/var/lib/caddy`
- Creates the log directories and log files for every site
- Writes and validates `/etc/caddy/Caddyfile` (mode `0640`, group `caddy`)
- Installs a sandboxed `/etc/systemd/system/caddy.service`, then enables and
  starts Caddy
- Moves Caddy's admin API from `localhost:2019` to a unix socket that only the
  `caddy` user and group can reach
- Reloads Caddy gracefully when the Caddyfile changes, and restarts it when the
  binary or unit file changes

Caddy is built with these modules:

- `github.com/caddy-dns/cloudflare`
- `github.com/caddyserver/transform-encoder`
- `github.com/mholt/caddy-ratelimit`
- `github.com/anujc4/caddy-geoblock`

The global Caddy TLS policy uses the P-384 (`p384`) EC private key type for
new certificates and certificate renewals.

## Requirements

- ansible-core 2.14 or newer
- A Debian/Ubuntu or RHEL-based target with systemd
- `become: true`
- Internet access on the target for GitHub and Go package downloads
- MaxMind account credentials and a GeoIP version, when GeoIP is enabled

## Installation

Install the role from Ansible Galaxy or its source repository:

```yaml
# requirements.yaml
roles:
  - src: https://github.com/Lumilias/ansible-role-caddy.git
    name: lumilias.caddy
```

```shell
ansible-galaxy install -r requirements.yaml
```

Include it in a play:

```yaml
- hosts: caddy
  become: true
  roles:
    - lumilias.caddy
```

## Example

```yaml
geoip_version: "6.1.0"
maxmind_account_id: "123456"
maxmind_license_key: "replace-me"
maxmind_edition_ids: "GeoLite2-Country"

caddy_tls_providers:
  - provider: cloudflare
    challenge_type: dns
    provider_api_token: "replace-me"
    resolver_ip: "1.1.1.1"

caddy_endpoints:
  - friendly_name: App
    fqdn: app.example.com
    upstream: "192.0.2.10:8080"
    tls_insecure: false
    tls_provider: cloudflare

  - friendly_name: Local services
    fqdn: "*.local.example.com"
    tls_provider: cloudflare
    wildcard_endpoints:
      - friendly_name: Service 1
        fqdn: service1.local.example.com
        upstream: "192.0.2.11:8081"
        tls_insecure: false

caddy_geoblock:
  db_path:
    - /usr/share/GeoIP/GeoLite2-Country.mmdb
  allow_countries:
    - US
    - CA
  blocked_status: 451
  blocked_message: "Access from your country is not allowed."
```

The `tls_provider` on an endpoint must match a `provider` in
`caddy_tls_providers`. The role creates Caddy imports using that provider name.

## Variables

### Paths and service

| Variable | Default | Purpose |
|---|---|---|
| `caddy_binary_path` | `/usr/local/bin/caddy` | Caddy executable |
| `caddyfile_path` | `/etc/caddy` | Directory containing `Caddyfile` |
| `caddy_user` | `caddy` | System user that runs Caddy |
| `caddy_group` | `caddy` | System group for Caddy |
| `caddy_home` | `/var/lib/caddy` | Home of the `caddy` user, where Caddy stores certificates and ACME state |
| `caddy_log_path` | `/var/log/caddy` | Caddy log directory |
| `caddy_log_mode` | `0640` | Mode for Caddy log files |
| `caddy_log_dir_mode` | `0750` | Mode for Caddy log folders |
| `caddy_admin_socket` | `/run/caddy/admin.sock` | Admin API unix socket; `""` keeps Caddy's default of `localhost:2019` |

### Versions and global options

| Variable | Default | Purpose |
|---|---|---|
| `caddy_version` | `latest` | Caddy release to build: `latest` or a tag such as `v2.10.0` |
| `caddy_xcaddy_version` | `latest` | xcaddy release to install: `latest` or a tag such as `v0.4.4` |
| `caddy_github_token` | `""` | Optional GitHub token for the `latest` release lookup |
| `caddy_acme_email` | `""` | Optional email address for ACME account registration |

With `caddy_version: latest`, the role asks the GitHub API for the newest
release on every run and rebuilds when a new one appears. Pin a tag to avoid
unplanned upgrades and to stop depending on the GitHub API. Unauthenticated
API requests are limited to 60 an hour per IP address; set
`caddy_github_token` if a host shares its address with other GitHub clients.

### Caddy plugins

| Variable | Default | Purpose |
|---|---|---|
| `caddy_required_plugins` | Cloudflare, transform, rate limit, and geoblock modules | Go packages and module names used to check and build Caddy |
| `caddy_build_dependencies` | Build tools for Debian, RedHat, or the Debian fallback | Packages required to install `xcaddy` and build Caddy |
| `caddy_build_gopath` | `/root/go` | `GOPATH` on the managed host where `xcaddy` is installed and Caddy is built |

Builds run with `GOTOOLCHAIN=auto`, so Go downloads a newer toolchain when the
distribution's Go package is older than Caddy requires.

Overrides should include both `package` and `module` keys. To pin a plugin,
append `@<version>` to `package`, using a tag or a Go pseudo-version (not a
branch name). The role rebuilds Caddy when the version built into the binary
differs from the pin:

```yaml
caddy_required_plugins:
  - package: github.com/caddy-dns/cloudflare@v0.2.4
    module: dns.providers.cloudflare
```

Unpinned plugins are built from their latest version, and only when Caddy is
rebuilt for another reason.

### TLS providers

`caddy_tls_providers` is a list of Caddy named snippets. Each item supports:

| Key | Required | Purpose |
|---|---|---|
| `provider` | Yes | Provider name referenced by endpoints |
| `challenge_type` | Yes | Caddy ACME challenge type, normally `dns` |
| `provider_api_token` | Yes | DNS provider API credential |
| `resolver_ip` | No | DNS resolver used for the ACME DNS challenge |

The API token is written into the Caddyfile, which the role makes readable only
by root and the `caddy` group. Keep the token itself in Ansible Vault.

Example:

```yaml
caddy_tls_providers:
  - provider: cloudflare
    challenge_type: dns
    provider_api_token: "{{ cloudflare_api_token }}"
    resolver_ip: "1.1.1.1"
```

### Endpoints

`caddy_endpoints` is a list of HTTPS reverse proxies:

| Key | Required | Purpose |
|---|---|---|
| `friendly_name` | Yes | Comment and human-readable name in the Caddyfile |
| `fqdn` | Yes | Hostname to serve; prefix with `*` for wildcard handling |
| `upstream` | For regular endpoints | Reverse-proxy target |
| `tls_insecure` | No | Skips upstream TLS certificate verification; defaults to `false` |
| `tls_provider` | Yes | Provider name from `caddy_tls_providers` |
| `wildcard_endpoints` | For wildcard FQDNs | Per-hostname routes beneath the wildcard |
| `rate_limit` | No | Rate limit for this site, replacing `caddy_rate_limit`; `false` turns it off |
| `security_headers` | No | Set `false` to skip `caddy_security_headers` for this site |
| `allowed_remote_ips` | No | Only accept connections from these CIDRs; others are aborted |

For wildcard endpoints, each entry in `wildcard_endpoints` supports
`friendly_name`, `fqdn`, `upstream`, `tls_insecure`, `rate_limit`,
`security_headers`, and `allowed_remote_ips`. Routes inherit the last three from
the wildcard endpoint unless they set their own.

Without `tls_insecure: true`, Caddy verifies upstream TLS certificates.
Wildcard domains with no matching `wildcard_endpoints` route are aborted.

### GeoIP and geoblocking

GeoIP installation is controlled by `caddy_geoip_enabled`, which defaults to
`true` when `caddy_geoblock` is defined and `false` otherwise. When it is
enabled, these variables are required:

| Variable | Purpose |
|---|---|
| `geoip_version` | GeoIP Update package version |
| `maxmind_account_id` | MaxMind account ID |
| `maxmind_license_key` | MaxMind license key |
| `maxmind_edition_ids` | Edition list used by GeoIP Update, such as `GeoLite2-Country` |

The role writes `/etc/GeoIP.conf`, runs `geoipupdate` once if the first
edition's database is missing from `caddy_geoip_database_dir` (default
`/usr/share/GeoIP`), and schedules a weekly update at 03:00 on Mondays.

`caddy_geoblock` is optional. When present, its configuration is added to every
regular and wildcard endpoint. Supported keys include:

- `db_path`: database paths
- `allow_countries`: country allowlist
- `deny_countries`: country denylist
- `allow_continents`: continent allowlist
- `deny_continents`: continent denylist
- `allow_subdivisions`: subdivision allowlist
- `deny_subdivisions`: subdivision denylist
- `allow_cities`: city allowlist
- `deny_cities`: city denylist
- `allow_asn`: AS number allowlist
- `deny_asn`: AS number denylist
- `allow_asn_org`: AS organization allowlist
- `deny_asn_org`: AS organization denylist
- `allow_ip_ranges`: IP range allowlist
- `deny_ip_ranges`: IP range denylist
- `blocked_status`: HTTP status for blocked requests
- `blocked_message`: response message for blocked requests

List-valued options can be YAML lists. `db_path` may be a string or a list;
other list-valued options are joined into one geoblock directive per option.

## Security options

| Variable | Default | Purpose |
|---|---|---|
| `caddy_trusted_proxies` | `[]` | CIDRs of proxies (such as a CDN) whose client IP headers Caddy trusts |
| `caddy_client_ip_headers` | `[]` | Headers that carry the client IP from trusted proxies, such as `CF-Connecting-IP` |
| `caddy_server_timeouts` | `{}` | Global server timeouts, such as `{read_header: 10s}` |
| `caddy_security_headers` | `{}` | Response headers for every site |
| `caddy_rate_limit` | `{}` | Default per-client rate limit for every site |

Geoblocking and rate limiting use Caddy's client IP. When a site is behind a
CDN, set `caddy_trusted_proxies` and `caddy_client_ip_headers`, or every
request appears to come from the CDN. Connections from other addresses cannot
spoof the header, because Caddy only reads it from trusted proxies. To accept a
CDN-fronted site only through the CDN, also set the site's
`allowed_remote_ips` to the CDN's ranges.

`caddy_security_headers` uses the prefixes of Caddy's `header` directive. With
`?`, a header is only added when the upstream app didn't set one:

```yaml
caddy_security_headers:
  "?Strict-Transport-Security": "max-age=31536000"
  "?X-Content-Type-Options": nosniff
  "?Referrer-Policy": strict-origin-when-cross-origin
  "-Server": ""
```

A rate limit counts requests per client IP. `events` and `window` are required;
`paths` and `methods` limit it to matching requests, such as login endpoints:

```yaml
rate_limit:
  paths: [/login]
  methods: [POST]
  events: 10
  window: 5m
```

Clients over the limit get `429 Too Many Requests`.

The systemd unit runs Caddy with a restricted sandbox: a read-only file system
except `caddy_home` and `caddy_log_path`, no new privileges, only the
`CAP_NET_BIND_SERVICE` and `CAP_NET_ADMIN` capabilities, and a system call
filter. Check it with `systemd-analyze security caddy`.

## Logs

Paths are relative to `caddy_log_path` (default `/var/log/caddy`):

- Caddy runtime log: `caddy.log`
- Regular endpoint access log: `<fqdn>/access.log`
- Wildcard endpoint access log: `<wildcard_endpoint.fqdn>/access.log`

Access logs use Common Log Format, with one difference: the first field is the
client IP Caddy resolved (`request>client_ip`), not the address that connected.
Behind a proxy listed in `caddy_trusted_proxies`, that is the real client taken
from `caddy_client_ip_headers`; for direct connections the two are the same.

## Upgrading from earlier versions

- The `caddy` user is now a system user with its home in `caddy_home`
  (`/var/lib/caddy`). If the user already existed with a different home, Caddy
  will look for certificates in the new location and obtain new ones. To keep
  the old ones, move `<old home>/.local/share/caddy` to
  `/var/lib/caddy/.local/share/caddy` before running the role.
- GeoIP is no longer installed unless `caddy_geoblock` is defined or
  `caddy_geoip_enabled: true` is set.
- Wildcard route matchers are now named after the full hostname
  (`@service1_local_example_com` instead of `@service1`).

## Testing

```shell
pip install ansible-core ansible-lint yamllint molecule "molecule-plugins[docker]"
yamllint . && ansible-lint
molecule test
```
