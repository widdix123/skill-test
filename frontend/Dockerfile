# ---------- Stage 1: Build ----------
FROM node:18-alpine AS builder

# Set working directory
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm ci

# Copy all source code
COPY . .

# Build the frontend (Vite + React)
RUN npm run build

# ---------- Stage 2: Serve ----------
FROM caddy:2.8-alpine AS production

# Copy build output to Caddy's web root
COPY --from=builder /app/dist /srv/dist

# Copy custom Caddyfile configuration
COPY Caddyfile /etc/caddy/Caddyfile

# Expose HTTP port
EXPOSE 80

# Start Caddy
CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile", "--adapter", "caddyfile"]

