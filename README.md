# Gogs for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Gogs](https://github.com/gogs/gogs) — a lightweight self-hosted Git
service: host your own repositories with a web interface, issues, pull
requests and wikis — for TerraMaster NAS devices running TOS 7.0+.

Single container. Packaged from the official Gogs Docker image on
Docker Hub, `gogs/gogs:0.14.4`.

## License

Gogs is **MIT licensed** (see `upstream-LICENSE.txt`, the project's
own LICENSE file at the v0.14.4 tag). There is no second license and
no proprietary carve-out in the packaged image.

## First run

Gogs has **no default password and no pre-created account**. On first
run, open the web installer and create the administrator account, then
create repositories from the dashboard. Until the install is completed
anyone who can reach the port can open the installer, so keep the app
on the local network and complete the install promptly. Repositories,
configuration and the database are stored in the TOS data folder —
back it up with the rest of the NAS data.

Gogs has no built-in CI (unlike Gitea, there is no Actions
equivalent). Only the Web UI port is published; the SSH service stays
container-internal.

## Package contents

The submitted package (`gogs-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `gogs-fe2131art.lang` | Multilingual listing text (26 languages) |
| `gogs-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`gogs/gogs:0.14.4` (multi-architecture:
`linux/amd64` + `linux/arm64`), pinned to a fixed version tag.
Only the Web UI port is published (18118 → 3000). The image ships
its own healthcheck, a curl probe of the server's own
`/healthcheck` endpoint, which the compose repeats.

## Rebuilding

`build_packages.py` rebuilds the submitted package deterministically
from `src/gogs/` — rebuilding the same sources reproduces the
same sha256 for both archives:

```sh
python3 build_packages.py
```

Submitted digests:

- x86_64: `94d12c9d99c5951948b939c5db93d9bd623a0d14f4bd614fe6506ccea103ce01`
- aarch64: `2c75e8df0facf1bf2c614664804ecd2300ef4688c6130fb7592c3e004270950e`

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-gogs#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
