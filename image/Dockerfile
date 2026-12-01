# The official Coder image with the Azure (az) and Google Cloud (gcloud) CLIs
# added. Terraform runs inside the Coder pod, so templates that shell out to
# these CLIs (for example the az commands in the Windows template) need them
# on the server image.
#
# Build it for the Coder version you deploy (CODER_VERSION defaults to the
# version in helm/values.yaml), and use the same version as the Helm chart:
#
#   docker build --build-arg CODER_VERSION=2.38.11 \
#     -t <registry>/coder-multi-cloud:2.38.11 image/
ARG CODER_VERSION=2.38.11
FROM ghcr.io/coder/coder:v${CODER_VERSION}

USER root

# Checks below run as root with HOME=/home/coder, so each install removes the
# config it writes there. Otherwise user 1000 can't write its own config.

# Azure CLI: installed with pip into a virtualenv, since Alpine has no package
# for it. Build dependencies are removed once the install finishes.
RUN apk add --no-cache python3 && \
    apk add --no-cache --virtual .build-deps \
        gcc musl-dev python3-dev libffi-dev openssl-dev cargo make && \
    python3 -m venv /usr/local/azure-cli && \
    /usr/local/azure-cli/bin/pip install --no-cache-dir azure-cli && \
    ln -s /usr/local/azure-cli/bin/az /usr/local/bin/az && \
    apk del .build-deps && \
    az version && \
    rm -rf /home/coder/.azure

# Google Cloud CLI: the standalone archive from Google, which uses the
# python3 installed above.
ENV CLOUDSDK_PYTHON=python3
RUN ARCH="$(uname -m)" && \
    if [ "${ARCH}" = "aarch64" ]; then ARCH="arm"; fi && \
    curl -fsSL "https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-linux-${ARCH}.tar.gz" \
        | tar -xz -C /usr/local && \
    /usr/local/google-cloud-sdk/install.sh --quiet --usage-reporting=false \
        --path-update=false --command-completion=false && \
    ln -s /usr/local/google-cloud-sdk/bin/gcloud /usr/local/bin/gcloud && \
    gcloud version && \
    rm -rf /home/coder/.config /home/coder/.cache

USER 1000:1000
