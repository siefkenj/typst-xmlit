FROM mcr.microsoft.com/devcontainers/base:bookworm

ARG TYPST_VERSION=0.15.0
# The release's published SHA-256 digests for TYPST_VERSION. To upgrade, change the version and both
# digests (https://api.github.com/repos/typst/typst/releases/tags/vX.Y.Z lists them).
ARG TYPST_SHA256_X86_64=59b207df01be2dab9f13e80f73d04d7ff8273ffd46b3dd1b9eef5c60f3eeabea
ARG TYPST_SHA256_AARCH64=cdf50ffc7b8ba759ed02200632eda3d78eb8b99aacb6611f4f75684990647620
# Typst test runner (https://github.com/typst-community/tytanic); 0.4.x
# targets Typst 0.15.x.
ARG TYTANIC_VERSION=0.4.0
# The release's published SHA-256 digests for TYTANIC_VERSION. To upgrade, change the version and both
# digests (https://api.github.com/repos/typst-community/tytanic/releases/tags/vX.Y.Z lists them).
ARG TYTANIC_SHA256_X86_64=23dcb54a3092acd6b12e7eb9d73ee35ada10ffd960170b5fac48e85427e2a23f
ARG TYTANIC_SHA256_AARCH64=9a64760f582da17f044d2ac6a0045a947f80c9c69dc5bf298a05086a0177c9b2

RUN apt-get update && apt-get install -y --no-install-recommends \
        binaryen \
        fonts-dejavu-core \
        fonts-dejavu-extra \
        fontconfig \
        unzip \
        vim \
    && rm -rf /var/lib/apt/lists/*

# Make vim the default editor for git commits (e.g. `git commit` with no -m).
RUN git config --system core.editor vim

# Install the typst CLI, pinned to the compiler version in typst.toml.
# Detected via `uname -m` rather than Docker's $TARGETARCH build-arg, since
# that's only populated by BuildKit/buildx, not the legacy builder.
RUN case "$(uname -m)" in \
        x86_64) ARCH=x86_64 SHA256="$TYPST_SHA256_X86_64" ;; \
        aarch64) ARCH=aarch64 SHA256="$TYPST_SHA256_AARCH64" ;; \
        *) echo "Unsupported architecture: $(uname -m)" >&2 && exit 1 ;; \
    esac \
    && curl -fsSL "https://github.com/typst/typst/releases/download/v${TYPST_VERSION}/typst-${ARCH}-unknown-linux-musl.tar.xz" -o /tmp/typst.tar.xz \
    && echo "$SHA256  /tmp/typst.tar.xz" | sha256sum -c - \
    && tar -xf /tmp/typst.tar.xz -C /tmp \
    && install -m 755 "/tmp/typst-${ARCH}-unknown-linux-musl/typst" /usr/local/bin/typst \
    && rm -rf /tmp/typst*

# Install tytanic (`tt`), the Typst test runner.
RUN case "$(uname -m)" in \
        x86_64) ARCH=x86_64 SHA256="$TYTANIC_SHA256_X86_64" ;; \
        aarch64) ARCH=aarch64 SHA256="$TYTANIC_SHA256_AARCH64" ;; \
        *) echo "Unsupported architecture: $(uname -m)" >&2 && exit 1 ;; \
    esac \
    && curl -fsSL "https://github.com/typst-community/tytanic/releases/download/v${TYTANIC_VERSION}/tytanic-${ARCH}-unknown-linux-musl.tar.xz" -o /tmp/tytanic.tar.xz \
    && echo "$SHA256  /tmp/tytanic.tar.xz" | sha256sum -c - \
    && tar -xf /tmp/tytanic.tar.xz -C /tmp \
    && install -m 755 "/tmp/tytanic-${ARCH}-unknown-linux-musl/tt" /usr/local/bin/tt \
    && rm -rf /tmp/tytanic*
