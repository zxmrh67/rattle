# syntax=docker/dockerfile:1
#
# An image with the bootstrapped Rattle compiler and everything its Bazel build needs:
# the Rust nightly that antt pins (with the musl target), Bazelisk with the Bazel that
# rattle/.bazelversion names already downloaded, and a C compiler for the tests that call C.
#
# Build it from the repository root:
#
#   docker build -f docker/toolchain/Dockerfile -t rattle-toolchain .
#
# That runs ./bootstrap.sh from AnTT, which takes about four hours on 4 cores and 16 GiB.
# To start from an earlier image's compiler instead, which is much faster, pass
#
#   --build-arg SEED_IMAGE=ghcr.io/OWNER/rattle-toolchain:latest
#
# Then that compiler builds stage 1 and is trusted, as `./bootstrap.sh build/rattle` does.
# The compiler is at /opt/rattle/bin/rattle. Bazel wants it at rattle/build/rattle in the
# checkout; `rattle-install` puts it there. See README.md beside this file.

# The image whose /opt/rattle/bin/rattle seeds the bootstrap. "base" has none, so the
# bootstrap starts from AnTT.
ARG SEED_IMAGE=base

FROM ubuntu:24.04 AS base

ARG BAZELISK_VERSION=1.28.0
ARG BAZELISK_SHA256=1d03e564dab205d7da72fbbf506679931ab2b33bc2bc92d1dc886dfedb6ef8a7
# Where Bazelisk downloads Bazel from, if not releases.bazel.build. GitHub has the same files:
# https://github.com/bazelbuild/bazel/releases/download. Bazelisk keys its cache by this URL, so
# containers have to set the same BAZELISK_BASE_URL to use the Bazel in the image.
ARG BAZELISK_BASE_URL=

# gcc and binutils: rules_cc finds the host's C compiler, and the Rust toolchain links with GNU ld.
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        binutils ca-certificates curl g++ gcc git libc6-dev python3 xz-utils \
    && rm -rf /var/lib/apt/lists/*

ENV RUSTUP_HOME=/opt/rustup \
    CARGO_HOME=/opt/cargo \
    BAZELISK_HOME=/opt/bazelisk \
    PATH=/opt/rattle/bin:/opt/cargo/bin:$PATH

# The toolchain that antt/rust-toolchain.toml names, so nothing is downloaded on first use.
COPY antt/rust-toolchain.toml /tmp/rust-toolchain.toml
RUN cd /tmp \
    && dist=https://static.rust-lang.org/rustup/dist/x86_64-unknown-linux-gnu \
    && curl -fsSLO "$dist/rustup-init" && curl -fsSL "$dist/rustup-init.sha256" | sed 's|  .*|  rustup-init|' > rustup-init.sha256 \
    && sha256sum --check --strict rustup-init.sha256 \
    && chmod +x rustup-init \
    && ./rustup-init -y --no-modify-path --profile minimal --default-toolchain none \
    && rm rustup-init rustup-init.sha256 \
    && channel=$(sed -n 's/^channel = "\(.*\)"$/\1/p' /tmp/rust-toolchain.toml) \
    && rustup toolchain install "$channel" --profile minimal \
        --component clippy,rustfmt --target x86_64-unknown-linux-musl \
    && rm /tmp/rust-toolchain.toml

COPY rattle/.bazelversion /tmp/.bazelversion
RUN curl -fsSL -o /usr/local/bin/bazelisk \
        "https://github.com/bazelbuild/bazelisk/releases/download/v${BAZELISK_VERSION}/bazelisk-linux-amd64" \
    && echo "${BAZELISK_SHA256}  /usr/local/bin/bazelisk" | sha256sum --check --strict \
    && chmod +x /usr/local/bin/bazelisk \
    && ln -s bazelisk /usr/local/bin/bazel \
    && if [ -z "$BAZELISK_BASE_URL" ]; then unset BAZELISK_BASE_URL; fi \
    && USE_BAZEL_VERSION=$(cat /tmp/.bazelversion) bazelisk version \
    && rm /tmp/.bazelversion

FROM ${SEED_IMAGE} AS seed

FROM base AS bootstrap
WORKDIR /src
COPY antt antt
COPY x86-model x86-model
COPY rattle rattle
RUN --mount=type=bind,from=seed,target=/seed \
    cd rattle \
    && if [ -x /seed/opt/rattle/bin/rattle ]; then \
         ./bootstrap.sh /seed/opt/rattle/bin/rattle; \
       else \
         ./bootstrap.sh; \
       fi

# Just the compiler, for `docker build --target binary --output type=local,dest=out`.
FROM scratch AS binary
COPY --from=bootstrap /src/rattle/build/rattle /rattle

FROM base AS toolchain
ARG RATTLE_REVISION=unknown
# What docker/toolchain/inputs-hash prints for RATTLE_REVISION.
ARG RATTLE_INPUTS=unknown
COPY --from=bootstrap /src/rattle/build/rattle /opt/rattle/bin/rattle
COPY docker/toolchain/rattle-install docker/toolchain/inputs-hash /opt/rattle/bin/
RUN echo "$RATTLE_REVISION" > /opt/rattle/REVISION \
    && echo "$RATTLE_INPUTS" > /opt/rattle/INPUTS \
    && (cd /opt/rattle/bin && sha256sum rattle) > /opt/rattle/SHA256SUMS
LABEL org.opencontainers.image.title="rattle-toolchain" \
      org.opencontainers.image.description="The bootstrapped Rattle compiler, with Bazel and the Rust nightly it uses" \
      org.opencontainers.image.revision="${RATTLE_REVISION}" \
      dev.rattle.inputs="${RATTLE_INPUTS}"
