# The image of robot.env(): Robot Framework and RequestsLibrary on the
# Python image of python.env().
#
# The base and both packages are pinned, so the image is the same
# wherever it is built.
FROM python:3.15.3-alpine3.25@sha256:f45f653bdb4fe612ace86462b88f185fbcd54d2a000bff80be87fc09e1605732

ARG ROBOTFRAMEWORK_VERSION=7.5.1
ARG REQUESTS_LIBRARY_VERSION=0.9.7

RUN pip install --no-cache-dir --disable-pip-version-check \
      "robotframework==${ROBOTFRAMEWORK_VERSION}" \
      "robotframework-requests==${REQUESTS_LIBRARY_VERSION}"

CMD ["robot", "--version"]
