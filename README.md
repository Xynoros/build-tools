# build-tools

The build scripts the Xynoros repositories share. Each repository pins this one
as a git submodule at `build-tools/`, and runs the scripts from there. A
repository takes a fix by moving its pin.

| Script | What it does | How a repository uses it |
|---|---|---|
| `container-runtime.sh` | Picks a container engine that answers (Apple `container`, Docker, Podman, or `CONTAINER_RUNTIME`), without starting one or pulling an image | `source "$ROOT/build-tools/container-runtime.sh"`, then `detect_container_runtime` |
| `make-help.awk` | `make help`: the Makefile's `##` lines, aligned and wrapped | `awk [-v list="$(LIST)"] -f build-tools/make-help.awk Makefile Makefile` |
| `test_make_help.py` | Checks that `make help` lists every public target and nothing else | `python3 build-tools/test_make_help.py --root . [--list '<placeholder>=VARIABLE']` |
| `prepare-sdk-artifacts.sh` | Prints the SDK artifact bundle a product builds from: `SDK_ARTIFACTS` verified against the SDK commit `upstream.lock.json` locks, or one resolved from the `SDK_REPO` checkout and verified against its commit, each with the Protocol that SDK commit pins (read from GitHub for a locked one). A product that keeps a `protocol` submodule must pin that Protocol and have it checked out clean | `bash build-tools/prepare-sdk-artifacts.sh <language>...` |
| `checkout-commit.sh` | Checks a GitHub repository out at a destination, at a commit, fetching only that commit, and making the destination where it does not exist, its files as committed whatever git's line-ending settings (Git for Windows would rewrite them to CRLF). Refuses a commit that is no full hash, a checkout with local changes, untracked files among them, and a destination that holds files and is no checkout. For a product that reads another repository's files at the commit it pins | `bash build-tools/checkout-commit.sh <repository> <commit> <destination>`, the repository named as `xynolog/protocol` |
| `checkout-protocol.sh` | Checks Protocol out at a destination with `checkout-commit.sh`, at the commit the SDK bundle's `artifacts.json` records it was built from, and lays over it the bundle's printed tree, the files Protocol's printer writes (the archive `protocol.tree` in `artifacts.json` names). Before the checkout moves, it clears what git ignores in `specs`, `conformance/sdk` and `conformance/worker`, where the printer writes, so no file a tree laid at another commit outlives it, whether that commit ignores its printed files or tracks them. Refuses a bundle whose manifest records no tree, as bundles of SDK commits before the tree's do not, before it touches the destination. Takes a bundle the SDK's `verify-artifact-bundle.py` has passed, which checks the tree's digest, file count and members, as `prepare-sdk-artifacts.sh` prints and sdk's `upstream.yml` hands over as `sdk-artifacts`. For a product that pins no Protocol of its own | `bash build-tools/checkout-protocol.sh <bundle directory> <destination>`, the destination `protocol/`, `.local/protocol` or `.build/protocol` |
| `advisories.py` | Fails on any published advisory for a dependency in a tracked lockfile (or one CI resolved) that `advisories.toml` does not ignore with a reason, and on an ignore that matched nothing | `python3 build-tools/advisories.py --root . [--lockfile PATH]`, with osv-scanner on PATH |
| `install-osv-scanner.sh` | Installs the osv-scanner release `advisories.py` runs, checked against its recorded SHA-256 | `bash build-tools/install-osv-scanner.sh <directory>` |
| `ci-images.py` | Gives a repository every container image its CI uses from `ghcr.io/xynoros`, as its `ci-images.json` declares them: the copy of an upstream image, or an image built once for each change of what it is made from. `check` fails on an image a file names any other way, and on a distribution's mirror or opam asked outside an image built once | `python3 build-tools/ci-images.py --root . copy <name>`, `pulled <name>` for a copy a script runs, `built <name>`, `publish` on a push to main, and `check` |
| `ci-images/` | The upstream images that are copied, each with its digest and licence: `floating/`, whose digests Dependabot refreshes, and `pinned/`, whose digests another file owns | Read by `ci-images.py`. An image, or a version of one, is listed here before a repository's CI moves to it |
| `ocaml/toolchain.json` | The OCaml compiler, dune and opam repository that Protocol's conformance harness is built with | An input of the image `images` builds the harness in |

`.github/workflows/ci-images.yml` writes the public package
`ghcr.io/xynoros/ci-build-tools` on a push to `main`: the copies
(`copy-ci-images.py`). Only Linux images are copied, and only those whose
licence lets them be passed on.

Only what a Xynoros repository runs belongs here. The scripts began as those of
[xynolog/build-tools](https://github.com/xynolog/build-tools) at `614710a1`,
which keeps the ones the xynolog repositories run.

`tests/` holds the scripts' own tests. CI runs them, and three against the real
thing: `tests/live_osv_scanner.py` with osv-scanner, `tests/live_sdk_protocol.py`
with GitHub's xynolog/sdk, and `tests/live_checkout_protocol.py` with GitHub's
xynolog/protocol. It runs `test_make_help.py` against the consumer Makefile in
`tests/consumer/`.
