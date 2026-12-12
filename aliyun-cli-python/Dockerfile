FROM python:3.13.18-alpine3.23 AS base

FROM base AS cli
# Linux amd64, verified against https://github.com/aliyun/aliyun-cli/releases/tag/v3.6.3
ADD --checksum=sha256:636006f251584d9b94634f6b81410440835589679e4fecc630f7d35200be19a2 \
    https://aliyuncli.alicdn.com/aliyun-cli-linux-3.6.3-amd64.tgz /tmp/aliyun.tgz
ARG TARGETARCH
RUN test "$TARGETARCH" = amd64 && tar -xzf /tmp/aliyun.tgz -C /usr/local/bin aliyun

FROM base
ENV HOME=/home/aliyun \
    ALIBABA_CLOUD_CLI_TELEMETRY_DISABLE=1 \
    ALIBABA_CLOUD_CLI_PLUGIN_AUTO_INSTALL=false
# The CLI checks this directory even for environment credentials on a read-only root filesystem.
RUN mkdir -p "$HOME/.aliyun"
COPY --from=cli /usr/local/bin/aliyun /usr/local/bin/aliyun
USER 65534:65534
