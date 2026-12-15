FROM rust
ARG VERSION

RUN git clone https://tangled.org/tangled.org/core --branch "${VERSION}" --depth 1

ADD tangled.patch /

WORKDIR /core
RUN git apply ../tangled.patch
RUN cargo fetch
RUN sed -i '1i#![recursion_limit = "512"]' /usr/local/cargo/git/checkouts/sdk-*/b045fae*/crates/tangled-sdk/src/lib.rs
RUN RUSTUP_TOOLCHAIN=stable cargo install --path cli --root /usr

ENTRYPOINT ["/usr/bin/tangled"]
