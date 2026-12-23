# Rattle in a container

Images of [Rattle](https://github.com/rattle-foundation/rattle) 0.1.0-preview.2, a Rust-like language whose contracts can be proved, and of antt, the proof checker behind it. They are built from the files of the release, whose SHA-256 is checked before anything is unpacked. Nothing else is downloaded.

**This is an early preview, and nobody has audited it.** Use it only on code that you trust. Rattle is not affiliated with or endorsed by Anthropic PBC.

## Three commands

Start a package, run it, and prove it, in the folder you are in:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/rattle-foundation/rattle cargo-rattle new hello
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" -w /work/hello ghcr.io/rattle-foundation/rattle cargo-rattle run
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" -w /work/hello ghcr.io/rattle-foundation/rattle cargo-rattle prove
```

`run` prints `Hello, Rattle! Twice 21 is 42.`, and `prove` ends with ``Proved `hello` ``. The files in `hello/` belong to you, because the container runs as your user. Without `--user` it runs as user 1000, which is you on most Linux desktops.

Check a proof file with antt alone (the small image):

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/rattle-foundation/antt antt check .
```

## Tags

| Image | Tag | What it holds | Download |
|---|---|---|---|
| `ghcr.io/rattle-foundation/rattle` | `0.1.0-preview.2`, `latest` | compiler, `cargo-rattle`, `antt`, the standard library and the proof kit | about 730 MB |
| `ghcr.io/rattle-foundation/rattle` | `0.1.0-preview.2-light`, `light` | the same without the proof kit: `new`, `build`, `run` and `check`, but no `prove` | about 140 MB |
| `ghcr.io/rattle-foundation/antt` | `0.1.0-preview.2`, `latest` | `antt` only | about 60 MB |

Only Linux on x86-64 with AVX2, which most processors since 2013 have. On a Mac with Apple silicon, Docker would have to emulate x86-64; use the [Homebrew tap](https://github.com/rattle-foundation/homebrew-tap) for antt instead.

## In GitHub Actions

The runner's user has the number 1001, so tell the container to use it:

```yaml
jobs:
  prove:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/rattle-foundation/rattle:0.1.0-preview.2
      options: --user 1001
    steps:
      - uses: actions/checkout@v4
      - run: cargo-rattle prove
```

## What is in the image

The package of the release is in `/opt/rattle`, owned by root and read-only for you, and it is on `PATH`: `rattle`, `cargo-rattle`, `antt`. The base is `python:3.12-slim-bookworm` (Debian 12), pinned by digest and replaced every Monday by its newest build. `HOME` is `/home/rattle`; the antt cache is in `~/.cache/antt` inside the container, so it is gone when the container is. To keep it, add `-v rattle-cache:/home/rattle/.cache`.

The images carry a build provenance and an SBOM (`docker buildx imagetools inspect ghcr.io/rattle-foundation/rattle:0.1.0-preview.2 --format '{{ json .Provenance }}'`).

## License

Apache-2.0, as Rattle. The files here only build the images.
