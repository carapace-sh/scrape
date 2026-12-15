FROM rust
ARG VERSION

RUN git clone https://github.com/jj-vcs/jj-server

ADD jj-server-cli.patch /

WORKDIR /jj-server
RUN git checkout "${VERSION}"
RUN git apply ../jj-server-cli.patch
RUN cargo add --package cli carapace_spec_clap clap_complete
RUN cargo install --path cli --root /usr

ENTRYPOINT ["jj"]
