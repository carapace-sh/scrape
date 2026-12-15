FROM rust
ARG VERSION

RUN git clone https://github.com/jj-vcs/jj-server

ADD jj-server-daemon.patch /

WORKDIR /jj-server
RUN git checkout "${VERSION}"
RUN git apply ../jj-server-daemon.patch
RUN cargo add --package jj-server-daemon carapace_spec_clap clap_complete
RUN cargo install --path daemon --root /usr

ENTRYPOINT ["jj-server-daemon"]
