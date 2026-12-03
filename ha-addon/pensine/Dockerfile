ARG BUILD_FROM
FROM ${BUILD_FROM}
ARG BUILD_ARCH
ARG PENSINE_VERSION

# The binary and the license texts of the release of this version, checked against the SHA256SUMS published with it.
# The build context is this directory only, so the texts come from the release; they end up in /usr/share/licenses/pensine.
# A release made before THIRD-PARTY-LICENSES existed does not list the texts in its SHA256SUMS: the image has none, as before.
RUN apk add --no-cache tzdata curl jq tailscale \
 && case "${BUILD_ARCH}" in \
      amd64) asset=pensine-linux-x64 ;; \
      aarch64) asset=pensine-linux-arm64 ;; \
      *) echo "Unsupported architecture: ${BUILD_ARCH}" >&2; exit 1 ;; \
    esac \
 && base="https://github.com/WilliamFriconneau/memcp/releases/download/v${PENSINE_VERSION}" \
 && cd /tmp \
 && curl -fsSLO "${base}/SHA256SUMS" \
 && curl -fsSLO "${base}/${asset}" \
 && awk -v asset="$asset" '$2 == asset' SHA256SUMS | sha256sum -c - \
 && install -m 0755 "$asset" /usr/bin/pensine \
 && for doc in LICENSE NOTICE THIRD-PARTY-LICENSES; do \
      if awk -v doc="$doc" '$2 == doc { found = 1 } END { exit !found }' SHA256SUMS; then \
        { curl -fsSLO "${base}/${doc}" \
          && awk -v doc="$doc" '$2 == doc' SHA256SUMS | sha256sum -c - \
          && install -D -m 0644 "$doc" "/usr/share/licenses/pensine/${doc}" \
          && rm "$doc"; } || exit 1; \
      else \
        echo "The SHA256SUMS of the release of v${PENSINE_VERSION} does not list ${doc}: not installed." >&2; \
      fi; \
    done \
 && rm "$asset" SHA256SUMS

COPY run.sh /run.sh
CMD ["/run.sh"]
