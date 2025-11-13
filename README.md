#!/bin/bash

# Resetear las reglas actuales
sudo ufw reset

# Permitir únicamente los puertos necesarios en TCP y UDP
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Puertos permitidos en TCP y UDP
PORTS=("31210" "6379" "8880" "80" "53" "22" "443" "3306")

for port in "${PORTS[@]}"
do
    sudo ufw allow "$port/tcp"
    sudo ufw allow "$port/udp"
done

# Habilitar el firewall
sudo ufw enable

# Mostrar el estado final
sudo ufw status verbose
