FROM jenkins/inbound-agent:latest

USER root

# Встановлення Python та pip
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    && rm -rf /var/lib/apt/lists/*

USER jenkins
