FROM archlinux:latest


RUN pacman -Syu --noconfirm base-devel git sudo fish openssh


RUN useradd -m -s /bin/fish plinth && \
    echo "plinth ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

USER plinth
WORKDIR /home/plinth
