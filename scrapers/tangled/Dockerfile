FROM rust
ARG VERSION

RUN git clone https://tangled.org/tangled.org/core --branch "${VERSION}" --depth 1

ADD tangled.patch /

WORKDIR /core
RUN git apply ../tangled.patch
RUN cargo fetch
RUN RUSTUP_TOOLCHAIN=stable cargo install --path cli --root /usr

ENTRYPOINT ["/usr/bin/tangled"]
