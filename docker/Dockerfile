# Base image with Node.js + Chrome
FROM ubuntu:22.04

# Install dependencies
RUN apt-get update && apt-get install -y \
    wget curl gnupg2 software-properties-common \
    python3 python3-pip supervisor xvfb x11vnc fluxbox \
    git unzip net-tools && \
    rm -rf /var/lib/apt/lists/*

# Install Node.js
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install -y nodejs

# Install Playwright browsers
RUN npm i -g playwright && playwright install

# Create app directory
WORKDIR /app

# Copy project files
COPY ./runner ./runner
COPY ./dashboard ./dashboard
COPY ./docker/entrypoint.sh /entrypoint.sh
COPY ./docker/supervisord.conf /etc/supervisor/conf.d/supervisord.conf
COPY ./docker/novnc /novnc
COPY ./docker/websockify /websockify
COPY ./docker/scripts /docker/scripts

# Set permissions
RUN chmod +x /entrypoint.sh /docker/scripts/*.sh

# Expose port for Node.js server and noVNC
EXPOSE 3000 6080

# Start supervisord
CMD ["/entrypoint.sh"]
