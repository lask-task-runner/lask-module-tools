# The image of ansible.env(): ansible-core on the Python image python.env()
# runs, with the SSH client a playbook connects through.
#
# Both the base and ansible-core are pinned, so the image is the same
# wherever it is built; lask tags it by the hash of this file.
FROM python:3.15.3-alpine3.25@sha256:f45f653bdb4fe612ace86462b88f185fbcd54d2a000bff80be87fc09e1605732

ARG ANSIBLE_CORE_VERSION=2.22.1

RUN apk add --no-cache openssh-client sshpass git \
 && pip install --no-cache-dir --disable-pip-version-check "ansible-core==${ANSIBLE_CORE_VERSION}"

CMD ["ansible", "--version"]
