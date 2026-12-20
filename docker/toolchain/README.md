# Toolchain image

[`Dockerfile`](Dockerfile) builds an image with the bootstrapped compiler and what its Bazel build needs:

- `/opt/rattle/bin/rattle`, with the commit it was built from in `/opt/rattle/REVISION` and the hash of its inputs in `/opt/rattle/INPUTS`
- the Rust nightly that `antt/rust-toolchain.toml` names, with the musl target
- Bazelisk, with the Bazel that `rattle/.bazelversion` names already downloaded
- gcc and binutils, for the tests that call C

[`.github/workflows/toolchain-image.yml`](../../.github/workflows/toolchain-image.yml) builds it on pushes to `main` that touch the compiler's sources, and pushes it to `ghcr.io/OWNER/rattle-toolchain`, tagged `inputs-HASH`, `sha-COMMIT` and `latest`. It also publishes the compiler on its own as the assets of the release `toolchain`.

`HASH` is what [`inputs-hash`](inputs-hash) prints: a hash of the files the bootstrap reads, which leaves out docs, tests, examples and Markdown. Commits with the same inputs share one image, so the image for a checkout is

```sh
docker pull ghcr.io/OWNER/rattle-toolchain:inputs-$(docker/toolchain/inputs-hash)
```

## Using the image

Bazel looks for the compiler at `rattle/build/rattle` in the checkout, and `rattle-install` puts it there:

```sh
docker run --rm -it --privileged -v "$PWD:/work" -w /work ghcr.io/OWNER/rattle-toolchain:latest
rattle-install                     # in the repository root or the rattle folder
cd rattle && bazel test --define checked=off //...
```

The tests run unverified programs, and `.bazelrc` keeps them off the network. Without `--privileged`, Bazel can't create its `linux-sandbox` in the container and falls back to `processwrapper-sandbox`, which builds and runs everything but doesn't isolate tests or block their network.

The compiler builds any checkout, but it is the compiler of its inputs. It stamps its files with a hash of its own sources and refuses files that another compiler wrote. `rattle-install` says whether the checkout's HEAD has the same inputs. To work on the compiler itself, rebuild it with `./bootstrap.sh build/rattle`.

In GitHub Actions, run the job in the image:

```yaml
jobs:
  test:
    runs-on: ubuntu-24.04
    container:
      image: ghcr.io/OWNER/rattle-toolchain:latest
      options: --privileged
    steps:
      - uses: actions/checkout@v4
      - run: rattle-install && cd rattle && bazel test --define checked=off //...
```

## Building it

From the repository root:

```sh
docker build -f docker/toolchain/Dockerfile -t rattle-toolchain .
```

That bootstraps from AnTT, which takes about four hours on 4 cores and 16 GiB. To start from an earlier image's compiler instead, as `./bootstrap.sh build/rattle` does, add `--build-arg SEED_IMAGE=ghcr.io/OWNER/rattle-toolchain:latest`, which took 40 minutes on the same machine. Either way, the bootstrap checks that its last two stages are equal byte for byte.

In the workflow, a commit whose inputs already have an image takes seconds: the run adds its tags to that image and builds nothing. Otherwise it seeds from `latest` when there is one, which keeps it well under a standard runner's six-hour limit.

Once a month, and when started by hand with **full**, it bootstraps from AnTT, so the compiler doesn't only descend from earlier images. If an image with the same inputs exists, the new compiler has to equal its compiler byte for byte, or the run fails before pushing anything. That checks the reuse above: a compiler that depended on its seed would show up here.

## Setting up a fork

1. Enable workflows in the fork's **Actions** tab. GitHub disables them in new forks.
2. Run **Toolchain image** by hand once. The first run has no image to seed from, so it bootstraps from AnTT.
3. The package that the first push creates may be private. To pull without logging in, make it public in its **Package settings**.

## Without Docker

A machine that runs a setup script instead of an image, such as a Claude Code cloud environment, can download the compiler from the release:

```sh
curl -fsSL --create-dirs -o rattle/build/rattle https://github.com/OWNER/rattle/releases/download/toolchain/rattle
chmod +x rattle/build/rattle
```

`REVISION`, `INPUTS` and `rattle.sha256` beside it say what it was built from. Bazel's build also needs `rustup target add x86_64-unknown-linux-musl` in `antt`, and Bazel itself, which Bazelisk fetches from `releases.bazel.build` and the module registry at `bcr.bazel.build`.
