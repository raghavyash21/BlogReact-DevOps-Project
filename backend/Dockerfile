# Production dependencies
FROM node:22-trixie-slim AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

# Production runtime
FROM node:22-trixie-slim AS runtime
ENV NODE_ENV=production
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack
WORKDIR /app

COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node package*.json ./
COPY --chown=node:node src ./src

USER node
EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD node -e 'fetch("http://127.0.0.1:"+(process.env.PORT||5000)+"/healthz").then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))'

CMD ["node", "src/server.js"]
