FROM node:22
ARG VERSION

RUN corepack enable

RUN git clone https://github.com/SocketDev/socket-cli --branch "${VERSION}" --depth 1

ADD socket.patch /

WORKDIR /socket-cli
RUN git apply ../socket.patch
RUN pnpm install --frozen-lockfile
RUN pnpm exec rollup -c .config/rollup.dist.config.mjs

ENTRYPOINT ["node", "dist/cli.js", "_carapace", "spec"]
