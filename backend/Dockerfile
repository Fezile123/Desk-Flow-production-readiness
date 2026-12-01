# ---------- Stage 1: install deps and generate the Prisma client ----------
FROM node:20-slim AS build
WORKDIR /app

# Prisma needs OpenSSL
RUN apt-get update -y \
 && apt-get install -y --no-install-recommends openssl \
 && rm -rf /var/lib/apt/lists/*

COPY package*.json ./
COPY prisma ./prisma
RUN npm ci
RUN npx prisma generate

# ---------- Stage 2: slim runtime image ----------
FROM node:20-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=5000

RUN apt-get update -y \
 && apt-get install -y --no-install-recommends openssl \
 && rm -rf /var/lib/apt/lists/*

COPY package*.json ./
# Production deps only. Skip scripts: the postinstall hook needs the prisma CLI (a dev dependency).
RUN npm ci --omit=dev --ignore-scripts && npm cache clean --force

# Bring in the generated Prisma client and query engine from the build stage
COPY --from=build /app/node_modules/.prisma ./node_modules/.prisma

COPY --chown=node:node server.js ./
COPY --chown=node:node src ./src
COPY --chown=node:node prisma ./prisma

# Run as the non-root user that ships with the Node image
USER node

EXPOSE 5000
CMD ["node", "server.js"]
