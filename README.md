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
