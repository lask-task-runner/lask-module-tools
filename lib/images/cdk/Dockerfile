# The image of cdk.env(): the AWS CDK CLI on the Node.js image of
# node.env(), with the Docker CLI for an app's container image assets.
#
# The base and the CLI are pinned, so the image is the same wherever it
# is built; lask tags it by the hash of this file.
FROM node:26.15.0-alpine3.25@sha256:86e5f875d14818ce8131f24a3e8936c20694140045b8f03b645e60534852424e

ARG AWS_CDK_VERSION=2.1150.0

RUN apk add --no-cache docker-cli \
 && npm install --global --no-fund --no-audit --no-update-notifier "aws-cdk@${AWS_CDK_VERSION}" \
 && npm cache clean --force

CMD ["cdk", "--version"]
