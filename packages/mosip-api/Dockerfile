FROM public.ecr.aws/docker/library/node:23.1.0

WORKDIR /usr/src/app

# Install MinIO Client from pinned GitHub release
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && curl -fSL \
    https://github.com/minio/mc/releases/download/RELEASE.2025-08-13T08-35-41Z/mc.linux-amd64.RELEASE.2025-08-13T08-35-41Z \
    -o /usr/local/bin/mc \
 && chmod +x /usr/local/bin/mc \
 && /usr/local/bin/mc --version \
 && apt-get purge -y curl \
 && rm -rf /var/lib/apt/lists/*

COPY package.json yarn.lock tsconfig.json ./

RUN yarn install --production --frozen-lockfile

COPY src/ src/

CMD ["yarn", "start"]
