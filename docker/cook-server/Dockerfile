FROM alpine:3.21

ARG COOKCLI_VERSION=0.41.1

# Since 0.39.0, release archives are named cook-<version>-<os>-<arch>[-<libc>]
# and ship with a .sha256 file holding only the hash.
RUN apk add --no-cache curl \
    && ARCHIVE_URL="https://github.com/cooklang/cookcli/releases/download/v${COOKCLI_VERSION}/cook-${COOKCLI_VERSION}-linux-x86_64-musl.tar.gz" \
    && curl -fsSL "${ARCHIVE_URL}" -o /tmp/cook.tar.gz \
    && echo "$(curl -fsSL "${ARCHIVE_URL}.sha256")  /tmp/cook.tar.gz" | sha256sum -c - \
    && tar -xzf /tmp/cook.tar.gz -C /usr/local/bin/ \
    && rm /tmp/cook.tar.gz \
    && apk del curl

EXPOSE 9080

CMD ["cook", "server", "--host", "0.0.0.0", "--port", "9080", "/recipes"]
