FROM rust
ARG VERSION

RUN apt-get update && apt-get install -y --no-install-recommends cmake perl pkg-config clang \
    && rm -rf /var/lib/apt/lists/*

RUN git clone https://tangled.org/tangled.org/core --branch "${VERSION}" --depth 1

ADD knot.patch /

WORKDIR /core
RUN git apply ../knot.patch
RUN cargo fetch
RUN RUSTUP_TOOLCHAIN=stable cargo install --path knot2/crates/knot-server --root /usr

ENTRYPOINT ["/usr/bin/knot-server"]
