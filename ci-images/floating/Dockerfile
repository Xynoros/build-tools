# Upstream images copied to ghcr.io/xynoros/ci-build-tools, for CI to pull from there: each one's
# tag, its digest, and the licence it is passed on under. copy-ci-images.py copies them, and
# ci_registry.py names the copies.
#
# No other file states these digests. Dependabot reads this one, as a Dockerfile, and proposes a
# tag's new digest. A new version is added here by hand, before the repository that moves to it.

# Node: MIT.
FROM node:26-bookworm@sha256:7c3962174e5880a36b74e44dccae51732f84818f4223577994084ffbcb2dc9da

# Rust: MIT or Apache-2.0.
FROM rust:1.100.0-bookworm@sha256:75d26c23c24cc6ea1cdabf0714a6bff8fd7bf3248716043fd7ae86dac7f41b94
FROM rust:1.100.0-alpine@sha256:8d0e82abfdf9a38071e07cabc5afba4ddbe077631a80e4e742a760c38beadc33

# Debian and Alpine: each package's own, the GPL among them.
FROM debian:trixie-slim@sha256:353279db7fe205451ab3aaf24621c31ce51c344b72fc8a1e9e8003dc03833747
FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

# Typst: Apache-2.0.
FROM ghcr.io/typst/typst:0.15.1@sha256:032e292249bcd378480cc7c142cfa324b63ef8aadeb88d7e7230320c4c9c422f

# BuildKit, which docker/setup-buildx-action starts: Apache-2.0.
FROM moby/buildkit:buildx-stable-1@sha256:806a47f64ca083ba5729962932a9a5221cce2caf09948e20e671161835091f0c
