# Tcpreplay

Container images with [Tcpreplay](https://tcpreplay.appneta.com/), the tools that replay capture files onto a network interface at a chosen speed, and edit, split and inspect those files. They are compiled from the signed release tarball against the libpcap and libdnet of Ubuntu or Alpine, and rebuilt when Tcpreplay publishes a release and when the base image changes, for `linux/amd64` and `linux/arm64`.

This is an unofficial build, not affiliated with or endorsed by the Tcpreplay maintainers or AppNeta. Report problems with the image in this repository and problems with Tcpreplay itself [upstream](https://github.com/appneta/tcpreplay/issues).

## Quick start

Replay a capture onto the host's `eth0` at 10 Mbit/s:

```sh
docker run --rm --user 0 --cap-add NET_RAW --network host -v "$PWD:/work:ro" \
  ghcr.io/randomcontainers/tcpreplay --intf1=eth0 --mbps=10 capture.pcap
```

Change port 80 to 8080 in a capture file, which needs no privileges:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint tcprewrite \
  ghcr.io/randomcontainers/tcpreplay --portmap=80:8080 --infile=capture.pcap --outfile=rewritten.pcap
```

The entrypoint runs `tcpreplay` under `tini` in `/work`, so file names are relative to the directory you mount. The other tools (`tcprewrite`, `tcpprep`, `tcpcapinfo`, `tcpreplay-edit`, `tcpbridge` and `tcpliveplay`) run with `--entrypoint`. Without a rate option, `tcpreplay` keeps the timing recorded in the file; `--mbps`, `--pps`, `--multiplier` and `--topspeed` change it, and `--loop` repeats the file. The [guides](https://tcpreplay.appneta.com/guides/) and [man pages](https://tcpreplay.appneta.com/reference/man-pages/) cover every option.

## Replaying onto an interface

Reading and writing capture files works as any user. Sending on a network interface needs the `NET_RAW` capability, which a container process only has when it runs as root, so `tcpreplay`, `tcpreplay-edit`, `tcpbridge` and `tcpliveplay` need `--user 0` to send. Docker gives root in a container `NET_RAW` by default and Podman does not; `--cap-add NET_RAW` works with both. `tcpreplay --listnics` lists the interfaces it can see. Run as any other user, `tcpreplay` and `tcpreplay-edit` start with a warning that they may need root to see all network interfaces, which does not matter when they write to a file.

The interfaces are those of the container's network namespace. `--network host` replays onto the host's interfaces, and `--network container:<name>` onto another container's. A program that captures on that container's `eth0`, such as an IDS sensor, sees the packets you replay there:

```sh
docker run --rm --user 0 --cap-add NET_RAW --network container:sensor -v "$PWD:/work:ro" \
  ghcr.io/randomcontainers/tcpreplay --intf1=eth0 --topspeed --loop=5 capture.pcap
```

To keep replayed traffic off a real network, send it to a dummy interface on the host and capture there. Create the interface on the host as root:

```sh
sudo ip link add tr0 type dummy
sudo ip link set tr0 up
docker run --rm --user 0 --cap-add NET_RAW --network host -v "$PWD:/work:ro" \
  ghcr.io/randomcontainers/tcpreplay --intf1=tr0 capture.pcap
```

Packets go out with the MAC and IP addresses recorded in the file. To send to a real host or through a router, rewrite them first with `tcprewrite` (`--enet-dmac`, `--enet-smac`, `--srcipmap`, `--dstipmap`, `--endpoints`) or at replay time with `tcpreplay-edit`, which takes the same editing options.

## Splitting traffic between two interfaces

`tcpprep` sorts the packets of a file into client and server traffic and writes the result to a cache file. With the cache, `tcprewrite` gives each side its own addresses and `tcpreplay` sends each side on its own interface, for example through an inline device between `eth1` and `eth2`:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint tcpprep \
  ghcr.io/randomcontainers/tcpreplay --auto=bridge --pcap=capture.pcap --cachefile=capture.cache
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint tcprewrite \
  ghcr.io/randomcontainers/tcpreplay --cachefile=capture.cache --endpoints=192.0.2.10:192.0.2.20 \
  --infile=capture.pcap --outfile=split.pcap
docker run --rm --user 0 --cap-add NET_RAW --network host -v "$PWD:/work:ro" \
  ghcr.io/randomcontainers/tcpreplay --cachefile=capture.cache --intf1=eth1 --intf2=eth2 split.pcap
```

`tcpprep` also splits by address (`--cidr`), port (`--port`) or regular expression (`--regex`). `tcpcapinfo capture.pcap` prints the file header and every packet record, and flags records whose timestamp goes backwards or whose length is larger than the snapshot length.

## What is in the image

- `tcpreplay`, `tcpreplay-edit`, `tcpprep`, `tcprewrite`, `tcpcapinfo`, `tcpbridge` and `tcpliveplay` in `/usr/local/bin`, linked against the distro's libpcap and libdnet (packaged as libdumbnet on Ubuntu).
- Packets are sent through a Linux `PF_PACKET` socket with a `TX_RING` buffer.
- The fragroute engine, for `tcprewrite --fragroute`.
- `tcpreplay -v`, which prints each packet as `/usr/local/bin/tcpdump` decodes it. Only the default image has tcpdump.

Not included: the AF_XDP, io_uring, netmap and PF_RING send methods, the `libtcpreplay` library, and the man pages. `tcpreplay --version` prints the libpcap and libdnet versions and the features, and the configure flags are in `/usr/local/share/randomcontainers/tcpreplay/buildinfo`.

## Default or slim

The default image (`latest`) adds tcpdump. With it, `tcpreplay -v` prints a one-line decode of every packet it sends, and tcpdump can check the files `tcprewrite` writes:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint sh \
  ghcr.io/randomcontainers/tcpreplay \
  -c "tcprewrite --portmap=80:8080 --infile=capture.pcap --outfile=rewritten.pcap && tcpdump -n -r rewritten.pcap 'tcp port 8080'"
```

`tcpreplay -v` waits for tcpdump's output after each packet, so use it with small files or low rates. `slim` has only the Tcpreplay tools, and `-v` there stops with "Unable to execute tcpdump binary". Use `slim` when you do not need tcpdump, or as the base for your own image.

The default image is also published as `ghcr.io/randomcontainers/tcpreplay-tcpdump`, built in the [tcpreplay-tcpdump](https://github.com/randomcontainers/tcpreplay-tcpdump) repository with the same contents and a different digest.

## Tags

`<version>` is a Tcpreplay release such as `4.6.4`. `<minor>` and `<major>` are its shorter forms, `4.6` and `4`, and follow the newest release in that series.

| Default (with tcpdump) | Slim | Base |
|---|---|---|
| `latest`, `<version>`, `<minor>`, `<major>` | `slim`, `<version>-slim`, `<minor>-slim`, `<major>-slim` | Ubuntu |
| `ubuntu`, `<version>-ubuntu`, `<minor>-ubuntu`, `<major>-ubuntu` | `slim-ubuntu`, `<version>-slim-ubuntu`, `<minor>-slim-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04` | `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<minor>-alpine`, `<major>-alpine` | `slim-alpine`, `<version>-slim-alpine`, `<minor>-slim-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24` | `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current Tcpreplay version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

Replays onto an interface run as root instead, see [Replaying onto an interface](#replaying-onto-an-interface). Mount the capture files read-only there, so nothing in the directory ends up owned by root.

## Untrusted capture files

`tcprewrite`, `tcpprep` and `tcpreplay` decode the headers of every packet they read, and crafted capture files have triggered memory-safety bugs in that code before (several CVEs, most recently in 2026). Editing and inspecting files needs no network and no capabilities. For files from unknown sources, drop both and mount the input directory read-only:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD/in:/in:ro" -v "$PWD/out:/work" \
  --network none --cap-drop ALL --security-opt no-new-privileges \
  --entrypoint tcprewrite ghcr.io/randomcontainers/tcpreplay \
  --portmap=80:8080 --infile=/in/untrusted.pcap --outfile=rewritten.pcap
```

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new Tcpreplay release and are rebuilt when the base image changes. The packages the tools need are listed in `/usr/local/share/randomcontainers/tcpreplay/runtime-deps`. Switch to root to install more, then back:

```dockerfile
FROM ghcr.io/randomcontainers/tcpreplay:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends iproute2 \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

On Alpine, start from `slim-alpine` and use `apk add --no-cache iproute2`. The entrypoint is `["tini", "--", "tcpreplay"]`; set your own `ENTRYPOINT` if your image runs something else. To pick up new Tcpreplay releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/tcpreplay:latest \
  --repo randomcontainers/tcpreplay --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/tcpreplay:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/tcpreplay
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/tcpreplay:latest --format '{{ json .SBOM }}'
```

Before compiling, the build checks the tarball against the SHA-256 recorded in `package.yml` and its signature against Fred Klassen's release signing key in `keys/tcpreplay-release.gpg` (fingerprint `84E4 FA21 5C93 4A7D 97DC 76D5 E9E2 1497 93BD E17E`).

## Updates

The project checks the releases of [appneta/tcpreplay](https://github.com/appneta/tcpreplay/releases) every 15 minutes and skips pre-releases. A release is picked up once it is 24 hours old. Its tarball is checked against the SHA-256 digest GitHub recorded for the release asset, the new version and the tarball's SHA-256 are committed to `package.yml`, and the images are rebuilt. A release signed with a key that is not in `keys/tcpreplay-release.gpg` fails to build until the key is added. Only the newest release is built; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes, the default ones when a new tcpdump image is published, and all of them at least every 7 days, so distro security fixes, including those for libpcap, reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_SHA256=<sha256 from package.yml> \
  -t tcpreplay:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs. The build runs Tcpreplay's unit tests and the part of its test suite that writes to files; the rest of that suite sends on a real interface and does not run. The default image is generated from the `combos` entry in `package.yml` by [randomcontainers/ci](https://github.com/randomcontainers/ci).

## Licenses

Tcpreplay is licensed under the GNU General Public License, version 3. Most source files allow later versions only with the authors' permission (GPL-3.0-only), and the generated option parsers allow any later version (GPL-3.0-or-later). Code compiled in from other projects keeps its own license: the AutoOpts option library, used under its BSD-3-Clause option, with two gnulib files under LGPL-2.1-or-later; Dug Song's fragroute, `tcpliveplay` and a few other files under BSD-3-Clause; Niels Provos's `tree.h` under BSD-2-Clause; Berkeley files with the advertising clause, including the libpcap part of `dlt_names.c`, under BSD-4-Clause-UC; and John Walker's `bget.c` memory allocator in fragroute, which is in the public domain. The image's license label is `GPL-3.0-only AND GPL-3.0-or-later AND LGPL-2.1-or-later AND BSD-2-Clause AND BSD-3-Clause AND BSD-4-Clause-UC AND LicenseRef-Public-Domain`. The tarball also has OpenBSD's `strlcpy` and `strlcat` under ISC, for C libraries that lack those functions. glibc and musl have both, so the build does not compile them, and it fails if it ever would.

`/usr/local/share/randomcontainers/tcpreplay/licenses/` has Tcpreplay's `LICENSE` with the GPL-3.0 text, fragroute's license, the AutoOpts BSD and LGPL-3.0 texts, `LGPL-2.1`, and `NOTICES`, which collects the copyright notices at the top of each source file and the public domain statement of `bget.c`. The tarball has no copy of the LGPL-2.1 that the gnulib files name, so `LGPL-2.1` is the text published by the Free Software Foundation, from [`licenses/`](licenses/) in this repository.

The corresponding source for each image:

- Tcpreplay: every version has a GitHub release in this repository, named `v<version>`, with the exact `tcpreplay-<version>.tar.xz` that was compiled and its signature. The build applies no patches. `/usr/local/share/randomcontainers/tcpreplay/source` lists that release and the upstream download URLs.
- Build scripts: this repository at the commit in the image's `org.opencontainers.image.revision` label. The Dockerfiles hold every configure flag.
- Ubuntu packages: the source packages on [Launchpad](https://launchpad.net/ubuntu) for the versions listed in the SBOM. `apt-get source <package>=<version>` fetches a version that is still in the Ubuntu archive.
- Alpine packages: Alpine has no source packages. For the versions listed in the SBOM, the source is the APKBUILD and patches in [aports](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.24-stable), branch `3.24-stable`, and the archives on [distfiles.alpinelinux.org](https://distfiles.alpinelinux.org/distfiles/v3.24/).

The default image adds tcpdump, under BSD-style licenses; its license files are described in the [tcpdump](https://github.com/randomcontainers/tcpdump#licenses) repository.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license text in `licenses/`, which keeps its own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
