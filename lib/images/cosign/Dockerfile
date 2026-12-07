# The image of cosign.env(): Sigstore's cosign on Alpine. Its own image
# is distroless, with no /bin/sh, which a lask command runs through, so
# the binary is copied out of it.
#
# Every image is pinned by its digest.
FROM gcr.io/projectsigstore/cosign:v3.1.6@sha256:7d08ec40d6f6fd9ced81a498c367ee6d4dd90d73218f58a791f78661bdbef769 AS cosign

FROM alpine:3.24@sha256:294b683cb724975bec92580e1e685676bd4b50bda910ddb8c51d4cabeaec77e6
RUN apk add --no-cache ca-certificates
COPY --from=cosign /ko-app/cosign /usr/local/bin/cosign

CMD ["cosign", "version"]
