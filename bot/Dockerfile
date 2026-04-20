FROM bun:latest

WORKDIR /bot

COPY bun.lockd .
COPY package.json .

RUN bun install

COPY . .

ENTRYPOINT ["bun", "index.ts"]
