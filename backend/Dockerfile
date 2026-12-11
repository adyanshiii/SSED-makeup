# TaskFlow API (Node.js + Express)
FROM node:22-alpine

ENV NODE_ENV=production
WORKDIR /app

# Dependencies first, so this layer stays cached until package.json changes.
COPY package*.json ./
RUN npm install --omit=dev --no-audit --no-fund \
    && npm cache clean --force

# Application source code
COPY src ./src

# Run as the image's unprivileged "node" user (uid 1000), not root.
USER 1000:1000
EXPOSE 3000

CMD ["node", "src/server.js"]
