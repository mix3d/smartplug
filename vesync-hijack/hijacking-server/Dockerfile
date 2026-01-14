# Use Node.js LTS version
FROM node:20-slim

# Create app user for security
RUN groupadd -r appuser && useradd -r -g appuser appuser

# Set working directory
WORKDIR /app

# Install system dependencies if needed
RUN apt-get update && apt-get install -y \
    net-tools \
    iputils-ping \
    && rm -rf /var/lib/apt/lists/*

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production && npm cache clean --force

# Copy application files
COPY . .

# Create firmware directory for mounting custom firmware files
RUN mkdir -p /app/firmware && chown -R appuser:appuser /app/firmware

# Change ownership to app user
RUN chown -R appuser:appuser /app

# Switch to non-root user
USER appuser

# Expose ports
# 18266 - UDP port for device announcements
# 17273 - HTTP port for web server
# 41234 - TCP port for device configuration
EXPOSE 18266/udp 17273/tcp 41234/tcp

# Set environment variables
ENV NODE_ENV=production

# Create a volume for firmware files (optional - can be overridden with -v mount)
VOLUME ["/app/firmware"]

# Run the application
# Allow passing command-line arguments via docker run
ENTRYPOINT ["node", "index.js"]
