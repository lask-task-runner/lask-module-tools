# The image of bazel.env(): Bazelisk, which runs the Bazel release a
# project names in .bazelversion, on Debian with the toolchains most
# rules expect (a C++ compiler, Python, Git). Bazel's own image is
# published for amd64 only.
#
# The base is pinned by its digest, and Bazelisk by its version and
# checksum.
FROM debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0

ARG BAZELISK_VERSION=1.31.0

RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl git python3 g++ unzip zip \
 && rm -rf /var/lib/apt/lists/*

RUN arch="$(dpkg --print-architecture)" \
 && case "$arch" in \
      amd64) sum=37c6c243a5a0d2cb6a16a74012c108c47ae9eb5c0455251881e66e7f393a4ce1 ;; \
      arm64) sum=202bd85dfd6b427187ffa0cf4892dbae7796ddd37a66f69c75519260492c4aaf ;; \
      *) echo "unsupported architecture: $arch" >&2; exit 1 ;; \
    esac \
 && curl -fsSL -o /usr/local/bin/bazelisk "https://github.com/bazelbuild/bazelisk/releases/download/v${BAZELISK_VERSION}/bazelisk-linux-${arch}" \
 && echo "${sum}  /usr/local/bin/bazelisk" | sha256sum -c - \
 && chmod +x /usr/local/bin/bazelisk \
 && ln -s bazelisk /usr/local/bin/bazel

CMD ["bazel", "--version"]
