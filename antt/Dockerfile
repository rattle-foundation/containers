# syntax=docker/dockerfile:1
# antt 0.1.0-preview.3, the proof checker behind Rattle, for Linux x86-64.
ARG BASE=debian:12-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c
ARG FETCH_BASE=python:3.12-slim-bookworm@sha256:632b142d1919e68b62ff253ce73cec78dc0ea7ae7809f096f50e36311ac3d0b2

FROM ${FETCH_BASE} AS fetch
ARG URL=https://github.com/rattle-foundation/rattle/releases/download/v0.1.0-preview.3/antt-x86_64-linux.tar.gz
ARG SHA256=0d610c7a03582c2f4adbfde75b0aad5bf6ad5a39b1fb2134cb286b6f2d9dda58
RUN python3 - <<'PY'
import hashlib, os, shutil, tarfile, urllib.request
url, want = os.environ["URL"], os.environ["SHA256"]
digest = hashlib.sha256()
with urllib.request.urlopen(url, timeout=120) as reply, open("/tmp/package.tar.gz", "wb") as out:
    while chunk := reply.read(1 << 20):
        digest.update(chunk)
        out.write(chunk)
if digest.hexdigest() != want:
    raise SystemExit("SHA-256 of %s is %s, expected %s" % (url, digest.hexdigest(), want))
with tarfile.open("/tmp/package.tar.gz", "r:gz") as package:
    package.extractall("/unpacked", filter="data")
(folder,) = os.listdir("/unpacked")
shutil.move("/unpacked/" + folder, "/pkg")
PY

FROM ${BASE}
ARG VERSION=0.1.0-preview.3
LABEL org.opencontainers.image.title="antt" \
      org.opencontainers.image.description="antt, the proof checker behind Rattle (preview)" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.url="https://github.com/rattle-foundation/rattle" \
      org.opencontainers.image.source="https://github.com/rattle-foundation/containers" \
      org.opencontainers.image.licenses="Apache-2.0"
RUN groupadd --gid 1000 antt \
 && useradd --uid 1000 --gid 1000 --create-home --shell /bin/bash antt \
 && install -d -o antt -g antt /work \
 && chmod 1777 /home/antt
COPY --from=fetch /pkg /opt/antt
ENV PATH=/opt/antt:$PATH \
    HOME=/home/antt \
    ANTT_CACHE_DIR=/home/antt/.cache/antt
USER antt
WORKDIR /work
CMD ["antt", "--version"]
