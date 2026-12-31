FROM registry.gitlab.pxeger.com/attempt-this-online/languages/base

# check not already installed
RUN ! which kojic

# see https://github.com/koji-language/koji/releases for the latest version
ARG KOJI_VERSION=0.7.0

RUN curl -L "https://github.com/koji-language/koji/releases/download/v$KOJI_VERSION/koji-$KOJI_VERSION-linux-x64.tar.gz" | \
    tar -xz && \
    mv -T "koji-$KOJI_VERSION-linux-x64" /opt/koji && \
    ln -s /opt/koji/kojic /usr/local/bin/kojic
