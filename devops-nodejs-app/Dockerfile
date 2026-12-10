# Stage 1: Build dependencies
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev

# Stage 2: Minimal production runtime
FROM node:20-alpine
WORKDIR /app

# Copy production modules and application source
COPY --from=builder /app/node_modules ./node_modules
COPY package.json server.js ./

# Run as non-root user for container security best practices
USER node

EXPOSE 3000
CMD ["npm", "start"]