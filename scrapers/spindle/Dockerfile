FROM golang AS core
ARG VERSION

WORKDIR /
RUN git clone https://tangled.org/tangled.org/core --branch "${VERSION}" --depth 1

ADD spindle.patch /

WORKDIR /core
RUN git apply ../spindle.patch
RUN go get github.com/carapace-sh/carapace-spec-urfavecli
RUN go mod tidy 2>/dev/null; go mod tidy
RUN grep 'tangled.org/ptr.pet/hydrant ' go.mod | awk '{print $2}' | sed 's/.*-\([0-9a-f]*\)$/\1/' > /hydrant.sha

FROM rust AS hydrant
RUN apt-get update && apt-get install -y --no-install-recommends cmake perl pkg-config make \
    && rm -rf /var/lib/apt/lists/*

COPY --from=core /hydrant.sha /tmp/hydrant.sha
RUN git clone https://tangled.org/ptr.pet/hydrant
WORKDIR /hydrant
RUN git checkout --detach "$(cat /tmp/hydrant.sha)" \
    && RUSTUP_TOOLCHAIN=stable RUSTFLAGS="" CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER=gcc cargo build --release -p hydrant-ffi

FROM core AS build
COPY --from=hydrant /hydrant/target/release/libhydrant_ffi.a /hydrant-ffi/
RUN CGO_LDFLAGS="-L/hydrant-ffi" GOBIN=/usr/bin/ go install ./cmd/spindle

ENTRYPOINT ["/usr/bin/spindle", "_carapace", "spec"]
