# The image of protoc.env(): the Protocol Buffers compiler with the
# well-known types (/usr/include/google/protobuf) and the gRPC plugins
# (grpc_cpp_plugin, grpc_python_plugin and the rest).
#
# The base is pinned by its digest; the packages are Alpine 3.25's.
FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

RUN apk add --no-cache protobuf protobuf-dev grpc-plugins

CMD ["protoc", "--version"]
