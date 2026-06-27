# --- Backend: Express 5 + Mongoose API ---
FROM node:22-alpine

# Run as the built-in non-root user
ENV NODE_ENV=production

WORKDIR /app

# Install production dependencies first to leverage layer caching.
# (No package-lock.json in this project, so use npm install.)
COPY package.json ./
RUN npm install --omit=dev

# Copy application source. The .env file is intentionally excluded
# (see .dockerignore); env vars are injected at runtime via --env-file.
COPY . .

# PORT comes from the injected env file; the app listens on it.
EXPOSE 8080

USER node

CMD ["node", "main.js"]
