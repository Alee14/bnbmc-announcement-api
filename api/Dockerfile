FROM bun:latest

WORKDIR /api

COPY bun.lockd .
COPY package.json .

RUN bun install

COPY . .

ENTRYPOINT ["bun", "index.ts"]
