# Building and Testing

# Builder
FROM node:21-alpine AS builder

# Work Directory
WORKDIR /app

# Copy dependency .jsons for caching 
COPY package*.json ./

# Install dependencies including Dev ones
RUN npm install

# Copy source code and tests
COPY . . 

# Run tests
RUN npm test

# Delete Dev dependencies
RUN npm prune --omit=dev

# PRod image
FROM node:21-alpine

WORKDIR /app


COPY --from=builder --chown=node:node /app/node_modules ./node_modules
COPY --from=builder --chown=node:node /app/package.json ./package.json
COPY --from=builder --chown=node:node /app/config.json ./config.json
COPY --from=builder --chown=node:node /app/app.js ./app.js
COPY --from=builder --chown=node:node /app/routes ./routes
COPY --from=builder --chown=node:node /app/public ./public
COPY --from=builder --chown=node:node /app/views ./views

USER node

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:3000/ || exit 1

CMD ["node", "app.js"]