ARG BUILD_FROM
ARG GARAGE_VERSION=v2.6.0

# The upstream image is FROM scratch and only contains a static binary.
FROM dxflrs/garage:${GARAGE_VERSION} AS garage

# hadolint ignore=DL3006
FROM ${BUILD_FROM}

COPY --from=garage /garage /usr/bin/garage
COPY rootfs /

RUN chmod a+x \
        /etc/s6-overlay/s6-rc.d/init-garage/run \
        /etc/s6-overlay/s6-rc.d/garage/run \
        /etc/s6-overlay/s6-rc.d/garage/finish \
        /etc/s6-overlay/s6-rc.d/garage-setup/run \
    && garage --version

ARG BUILD_ARCH
ARG BUILD_VERSION
LABEL \
    io.hass.name="Garage" \
    io.hass.description="Lightweight, self-hosted, S3-compatible object storage" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version="${BUILD_VERSION}"
