FROM rust
ARG VERSION

RUN git clone https://github.com/jj-vcs/jj-server --branch "${VERSION}" --depth 1

ADD jj-server.patch /

WORKDIR /jj-server
RUN git apply ../jj-server.patch
RUN cargo add --package cli carapace_spec_clap clap_complete
RUN cargo install --path cli --root /usr

ENTRYPOINT ["jj"]
