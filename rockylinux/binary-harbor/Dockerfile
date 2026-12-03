# Since v2.16.0, official releases support multi-arch (amd64/arm64)
ARG app_version=2.16.0

FROM rockylinux/rockylinux:10.0

WORKDIR /packs

RUN yum install wget epel-release ca-certificates -y

RUN mkdir -p /packs/amd64/harbor /packs/arm64/harbor

RUN wget -O /packs/amd64/harbor/harbor-offline-installer.tgz https://github.com/goharbor/harbor/releases/download/v${app_version}/harbor-offline-installer-v${app_version}-amd64.tgz \
    && wget -O /packs/arm64/harbor/harbor-offline-installer.tgz https://github.com/goharbor/harbor/releases/download/v${app_version}/harbor-offline-installer-v${app_version}-arm64.tgz
