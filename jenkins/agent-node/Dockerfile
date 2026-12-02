FROM jenkins/inbound-agent:latest

USER root

# Встановлення Node.js та npm
RUN apt-get update && apt-get install -y \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

USER jenkins
