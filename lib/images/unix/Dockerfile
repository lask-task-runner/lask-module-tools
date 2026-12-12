# The image of unix.env(): the everyday command-line tools, in one image so
# that a pipeline such as `curl ... | jq ...` runs in one container.
# git.env(), gh.env() and glab.env() run in it too.
#
# The base is pinned by its digest. The packages are Alpine 3.25's, as
# the repository has them when the image is built; lask tags the image
# by the hash of this file, so a machine builds it once and keeps it.
FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

RUN apk add --no-cache \
      bash coreutils findutils grep sed gawk diffutils file less tzdata \
      ca-certificates curl wget openssl \
      jq yq-go gettext-envsubst \
      tar gzip xz bzip2 zip unzip \
      git openssh-client rsync make \
      github-cli glab

CMD ["bash"]
