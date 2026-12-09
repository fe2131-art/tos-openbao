# OpenBao for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[OpenBao](https://github.com/openbao/openbao)
— a secrets manager with a web UI and API —
for TerraMaster NAS devices running TOS 7.0+.

Single container with Raft integrated storage in
the app folder; no external database. KV v2 is
enabled at `secret/`. The first start initializes
OpenBao with one unseal key, saved together with
the initial root token as `.unseal-key` and
`.root-token` (mode 600) in the app folder, and
later restarts unseal automatically. Sign in with
the root token; no credential is packaged.
Packaged from the official Docker Hub image,
`openbao/openbao:2.7.3` (amd64 + arm64).

## License

OpenBao is released under the **MPL-2.0**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: anyone who can read the app folder or
its backups can unseal OpenBao and use the root
token. It serves plain HTTP, so use it only on a
trusted LAN and never expose it to the internet.
The first download is about 80 MB.

## Package contents

The submitted package
(`openbao-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`,
`openbao-fe2131art.lang` and
`openbao-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
