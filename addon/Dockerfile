ARG BUILD_FROM
FROM $BUILD_FROM
ARG BUILD_VERSION

# The bridge program, built by .github/workflows/devops-01a-release.yml for
# the release v<add-on version>, and checked against that release's SHA-256
# before use. Update GOVEE_SHA256 with each release (DEVOPS-01A.md).
ARG GOVEE_SHA256=9c78dc26ff13360e90007dd96c389f4d81c130e80668d1b375d82196a2c41262
RUN set -eux; \
    curl -fsSL -o /tmp/govee2mqtt.tar.gz \
      "https://github.com/DevOps-01A/govee2mqtt/releases/download/v${BUILD_VERSION}/govee2mqtt-amd64.tar.gz"; \
    echo "${GOVEE_SHA256}  /tmp/govee2mqtt.tar.gz" | sha256sum -c -; \
    mkdir -p /app; \
    tar -xzf /tmp/govee2mqtt.tar.gz -C /app; \
    rm /tmp/govee2mqtt.tar.gz; \
    chmod 755 /app/govee

COPY run.sh /run.sh
CMD [ "/run.sh" ]
