# Development container for magick-rust: Rust toolchain plus ImageMagick 7
# built from source (Debian only packages the incompatible 6.x series).
FROM mcr.microsoft.com/devcontainers/rust:1-bookworm

RUN apt-get update \
 && export DEBIAN_FRONTEND=noninteractive \
 && apt-get -y install --no-install-recommends \
      build-essential clang libclang-dev pkg-config \
      libjpeg-dev libpng-dev libtiff-dev libwebp-dev libfreetype-dev \
 && rm -rf /var/lib/apt/lists/*

# build.rs accepts 7.1.1 up to (not including) 7.2. Override with
# "build": { "args": { "MAGICK_VERSION": "..." } } in devcontainer.json.
ARG MAGICK_VERSION=7.1.2-36
RUN curl -fsSL "https://github.com/ImageMagick/ImageMagick/archive/refs/tags/${MAGICK_VERSION}.tar.gz" \
    | tar xz -C /tmp \
 && cd /tmp/ImageMagick-${MAGICK_VERSION} \
 && ./configure --with-magick-plus-plus=no --with-perl=no --disable-docs \
 && make -j"$(nproc)" \
 && make install \
 && ldconfig /usr/local/lib \
 && cd / \
 && rm -rf /tmp/ImageMagick-${MAGICK_VERSION}
