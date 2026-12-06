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
- Installs `/etc/systemd/system/caddy.service`, then enables and starts Caddy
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

### Versions and global options

| Variable | Default | Purpose |
|---|---|---|
| `caddy_version` | `latest` | Caddy release to build: `latest` or a tag such as `v2.10.0` |
| `caddy_xcaddy_version` | `latest` | xcaddy release to install: `latest` or a tag such as `v0.4.4` |
| `caddy_acme_email` | `""` | Optional email address for ACME account registration |

With `caddy_version: latest`, the role asks the GitHub API for the newest
release on every run and rebuilds when a new one appears. Pin a tag to avoid
unplanned upgrades and to stop depending on the GitHub API.

### Caddy plugins

| Variable | Default | Purpose |
|---|---|---|
| `caddy_required_plugins` | Cloudflare, transform, rate limit, and geoblock modules | Go packages and module names used to check and build Caddy |
| `caddy_build_dependencies` | Build tools for Debian, RedHat, or the Debian fallback | Packages required to install `xcaddy` and build Caddy |
| `caddy_build_gopath` | `/root/go` | `GOPATH` on the managed host where `xcaddy` is installed and Caddy is built |

Builds run with `GOTOOLCHAIN=auto`, so Go downloads a newer toolchain when the
distribution's Go package is older than Caddy requires.

Overrides should include both `package` and `module` keys:

```yaml
caddy_required_plugins:
  - package: github.com/caddy-dns/cloudflare
    module: dns.providers.cloudflare
```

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

For wildcard endpoints, each entry in `wildcard_endpoints` supports
`friendly_name`, `fqdn`, `upstream`, and `tls_insecure`.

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

## Logs

Paths are relative to `caddy_log_path` (default `/var/log/caddy`):

- Caddy runtime log: `caddy.log`
- Regular endpoint access log: `<fqdn>/access.log`
- Wildcard endpoint access log: `<wildcard_endpoint.fqdn>/access.log`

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
