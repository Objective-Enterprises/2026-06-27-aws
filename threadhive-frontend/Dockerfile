# --- Stage 1: build the Vite SPA ---
FROM node:22-alpine AS build

WORKDIR /app

# Install dependencies (package-lock.json is present, so use a clean ci install)
COPY package.json package-lock.json ./
RUN npm ci

# Vite inlines env vars at build time, so the API URL must be set here.
# Override per build with: --build-arg VITE_API_BASE_URL=https://api.example.com/api
ARG VITE_API_BASE_URL
ENV VITE_API_BASE_URL=$VITE_API_BASE_URL

# Build the static bundle into /app/dist
COPY . .
RUN npm run build

# --- Stage 2: serve the static files with nginx on port 3000 ---
FROM nginx:alpine

# SPA-aware config that listens on 3000
COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 3000

CMD ["nginx", "-g", "daemon off;"]
