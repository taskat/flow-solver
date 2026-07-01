FROM mcr.microsoft.com/devcontainers/java:21-bookworm

RUN apt-get update && apt-get install -y \
    curl \
    wget \
    unzip \
    zip \
    git \
    build-essential \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

ENV KTLINT_VERSION=1.3.1
ENV DETEKT_VERSION=1.23.6

# Install ktlint globally
RUN curl -sSLO https://github.com/pinterest/ktlint/releases/download/${KTLINT_VERSION}/ktlint \
    && chmod a+x ktlint \
    && mv ktlint /usr/local/bin/

# Install detekt CLI globally
RUN curl -sSLO https://github.com/detekt/detekt/releases/download/v${DETEKT_VERSION}/detekt-cli-${DETEKT_VERSION}.zip \
    && unzip detekt-cli-${DETEKT_VERSION}.zip \
    && chmod a+x detekt-cli-${DETEKT_VERSION}/bin/detekt-cli \
    && mv detekt-cli-${DETEKT_VERSION}/bin/detekt-cli /usr/local/bin/detekt \
    && mv detekt-cli-${DETEKT_VERSION}/lib /usr/local/lib/detekt-lib \
    && rm -rf detekt-cli-${DETEKT_VERSION}.zip detekt-cli-${DETEKT_VERSION}

USER vscode