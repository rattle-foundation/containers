# syntax=docker/dockerfile:1
# Rattle 0.1.0-preview.4 for Linux x86-64: compiler, standard library, cargo-rattle, antt.
# Targets: `full` (the default, with the proof kit in prove/) and `light` (without it: build and run only).
# BASE is refreshed by the scheduled workflow; it stays pinned by digest.
ARG BASE=python:3.12-slim-bookworm@sha256:632b142d1919e68b62ff253ce73cec78dc0ea7ae7809f096f50e36311ac3d0b2

FROM ${BASE} AS fetch
ARG URL=https://github.com/rattle-foundation/rattle/releases/download/v0.1.0-preview.4/rattle-x86_64-linux.tar.xz
ARG SHA256=28c8ecdd1abdf68c17d87b962b176458b3c00cf6e19b6eb7bab692b1baa77ef8
# Nothing else is fetched: one download, checked against its SHA-256 before anything is unpacked.
RUN python3 - <<'PY'
import hashlib, os, shutil, tarfile, urllib.request
url, want = os.environ["URL"], os.environ["SHA256"]
digest = hashlib.sha256()
with urllib.request.urlopen(url, timeout=120) as reply, open("/tmp/package.tar.xz", "wb") as out:
    while chunk := reply.read(1 << 20):
        digest.update(chunk)
        out.write(chunk)
if digest.hexdigest() != want:
    raise SystemExit("SHA-256 of %s is %s, expected %s" % (url, digest.hexdigest(), want))
with tarfile.open("/tmp/package.tar.xz", "r:xz") as package:
    package.extractall("/unpacked", filter="data")
os.remove("/tmp/package.tar.xz")
(folder,) = os.listdir("/unpacked")
shutil.move("/unpacked/" + folder, "/pkg")
shutil.move("/pkg/prove", "/prove")
PY

FROM ${BASE} AS light
ARG VERSION=0.1.0-preview.4
LABEL org.opencontainers.image.title="rattle" \
      org.opencontainers.image.description="Rattle, a Rust-like language whose contracts can be proved (preview)" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.url="https://github.com/rattle-foundation/rattle" \
      org.opencontainers.image.source="https://github.com/rattle-foundation/containers" \
      org.opencontainers.image.licenses="Apache-2.0"
RUN groupadd --gid 1000 rattle \
 && useradd --uid 1000 --gid 1000 --create-home --shell /bin/bash rattle \
 && install -d -o rattle -g rattle /work \
 && chmod 1777 /home/rattle
COPY --from=fetch /pkg /opt/rattle
ENV PATH=/opt/rattle:$PATH \
    HOME=/home/rattle \
    ANTT_CACHE_DIR=/home/rattle/.cache/antt
USER rattle
WORKDIR /work
CMD ["cargo-rattle", "--version"]

FROM light AS full
LABEL org.opencontainers.image.title="rattle (with proof kit)"
COPY --from=fetch /prove /opt/rattle/prove
