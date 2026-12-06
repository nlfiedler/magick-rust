FROM rust:latest

RUN apt-get update \
 && apt-get -y install curl build-essential clang pkg-config libjpeg-turbo-progs libpng-dev \
 && rm -rfv /var/lib/apt/lists/*

ENV MAGICK_VERSION 7.1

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

WORKDIR /magick
COPY build.rs .
COPY Cargo.toml .
COPY src src
COPY tests tests

RUN adduser --disabled-password --gecos '' magick-rust
RUN chown -R magick-rust .

USER magick-rust

ENV USER=magick-rust
ENV LD_LIBRARY_PATH=/usr/local/lib
