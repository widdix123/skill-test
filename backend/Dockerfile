# ---------- Stage 1: Builder ----------
FROM node:18-alpine AS builder
WORKDIR /app

# Copy only package manifests
COPY package*.json ./

# Install production dependencies
RUN npm ci --omit=dev

# Copy application source
COPY . .

# ---------- Stage 2: Runtime ----------
FROM node:18-alpine AS runtime
WORKDIR /app

# Copy the built app from builder
COPY --from=builder /app /app

# Create and use a non-root user for security
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
RUN chown -R appuser:appgroup /app
USER appuser

# Default environment
ENV NODE_ENV=production

# Expose backend API port
EXPOSE 5007

# Run backend
CMD ["node", "./src/server.js"]

