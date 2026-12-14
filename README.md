# Webserver companion APT channel

Signed Debian snapshots of the two host companions of the Webserver app (`vn.anwaf.webserver`) for AnOS 3.10.0:
`webserver-host-companion` (ingress worker) and `webserver-redis-cold-companion`.

Served by GitHub Pages at <https://minhtribtc.github.io/webserver-companion-apt/>. One root per architecture;
1.0 ships `amd64` only, under `amd64/` (suite `webserver-companion`, component `main`).

**Status:** the signing key is published. No release snapshot is published yet: `amd64/` appears with the
Webserver 1.0.0 release.

## Signing key

| | |
| --- | --- |
| User ID | `AnWAF Webserver companion APT signing key` |
| Algorithm | Ed25519, sign only, expires 2029-12-13 |
| Fingerprint | `99A34A1E932BD4CF3A1FAAD570CF3A199D0C13E6` |
| Binary key | [`webserver-companion.gpg`](webserver-companion.gpg), SHA-256 `2e2152c26575b1519040d613b3896f8364619215cdc20f63900c0c56852b5910` |
| Armored key | [`webserver-companion.asc`](webserver-companion.asc) |

Check the full fingerprint through a second channel (the Webserver release notes) before you trust the key.

## Install on a Debian host

```sh
curl -fsSLo webserver-companion.gpg https://minhtribtc.github.io/webserver-companion-apt/webserver-companion.gpg
gpg --show-keys --with-fingerprint webserver-companion.gpg   # must show 99A3 4A1E 932B D4CF 3A1F  AAD5 70CF 3A19 9D0C 13E6
sudo install -d -m 0755 /etc/apt/keyrings
sudo install -m 0644 webserver-companion.gpg /etc/apt/keyrings/webserver-companion.gpg
```

`/etc/apt/sources.list.d/webserver-companion.sources`:

```deb822
Types: deb
URIs: https://minhtribtc.github.io/webserver-companion-apt/amd64/
Suites: webserver-companion
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/webserver-companion.gpg 99A34A1E932BD4CF3A1FAAD570CF3A199D0C13E6
```

`/etc/apt/preferences.d/webserver-companion`:

```deb822
Package: webserver-host-companion webserver-redis-cold-companion
Pin: origin "minhtribtc.github.io"
Pin-Priority: 100

Package: *
Pin: origin "minhtribtc.github.io"
Pin-Priority: -1
```

Then install the version named in the Webserver release notes:

```sh
sudo apt-get -o APT::Update::Error-Mode=any update &&
sudo apt-get install --no-install-recommends \
  "webserver-host-companion=$COMPANION_VERSION" "webserver-redis-cold-companion=$COMPANION_VERSION"
```

## Publishing rules

Snapshots are built and signed with `tools/companion-apt/build-repository.sh` of the Webserver repository. A signed
`Release` is valid for seven days, so it is re-signed before it expires. Pool files and `by-hash` objects that older
metadata references stay until that metadata has expired; new objects are pushed before `InRelease` changes.
