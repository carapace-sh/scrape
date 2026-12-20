FROM rust
ARG VERSION

RUN apt-get update && apt-get install -y --no-install-recommends cmake perl pkg-config clang \
    && rm -rf /var/lib/apt/lists/*

RUN git clone https://tangled.org/tangled.org/core --branch "${VERSION}" --depth 1

ADD bobbin.patch /

WORKDIR /core
RUN git apply ../bobbin.patch
RUN cargo fetch
RUN RUSTUP_TOOLCHAIN=stable cargo install --path bobbin/crates/bobbin --root /usr

ENTRYPOINT ["/usr/bin/bobbin"]
