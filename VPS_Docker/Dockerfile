FROM debian:13

ENV DEBIAN_FRONTEND=noninteractive
ARG USERNAME
ARG PASSWORD

# Basic packages like on a fresh VPS
RUN apt-get update && apt-get install -y --no-install-recommends \
    openssh-server sudo curl wget nano vim htop git ca-certificates \
    iproute2 iputils-ping net-tools procps less unzip \
    && rm -rf /var/lib/apt/lists/*

# Create user with sudo rights
RUN test -n "$USERNAME" && test -n "$PASSWORD" \
    && useradd -m -s /bin/bash "$USERNAME" \
    && echo "$USERNAME:$PASSWORD" | chpasswd \
    && usermod -aG sudo "$USERNAME"

# SSH: no root login, password login allowed
RUN mkdir -p /run/sshd \
    && sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config \
    && sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D", "-e"]