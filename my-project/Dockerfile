FROM node:18-alpine AS builder
WORKDIR /build
COPY package*.json ./
RUN npm install --omit=dev

FROM node:18-alpine
RUN addgroup -S nodegroup && adduser -S nodeuser -G nodegroup
WORKDIR /app
COPY --from=builder /build/node_modules ./node_modules
COPY . .
USER nodeuser
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=10s --start-period=10s --retries=3 \
    CMD node -e "require('http').get('http://localhost:3000/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"
CMD ["node", "index.js"]
