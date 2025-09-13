FROM node:20-alpine

# Install runtime dependencies and apply security updates
RUN apk add --no-cache graphicsmagick tzdata ca-certificates \
  && apk upgrade --no-cache

# Install n8n (latest) with temporary build dependencies, then clean up
RUN apk add --no-cache --virtual build-dependencies \
      python3 \
      build-base \
  && npm_config_user=root npm install -g n8n@latest \
  && apk del build-dependencies

# Set working directory
WORKDIR /data

# Run as non-root user for security
RUN addgroup -S n8n && adduser -S n8n -G n8n
USER n8n

CMD ["n8n"]
