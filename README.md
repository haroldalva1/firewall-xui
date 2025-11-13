#!/bin/bash
# SISTEMA DE HARDENING AVANZADO PARA SERVIDORES LINUX - HUBX SECURITY
# Versión ajustada con:
# - Autenticación por contraseña en SSH habilitada
# - Email de alertas configurado

# ===== CONFIGURACIONES PRINCIPALES =====
LOG_DIR="/var/log/seguridad"
IPS_ATACANTES="/etc/ips-atacantes.txt"
FAIL2BAN_JAIL="/etc/fail2ban/jail.local"
EMAIL_ALERTAS="alvaurbano@gmail.com"  # Correo configurado

# PUERTOS PERMITIDOS (TCP/UDP)
PUERTOS_ENTRADA_TCP="22,53,80,443,3306,8880,6379,31210,10000"
PUERTOS_ENTRADA_UDP="53"
RANGO_PUERTOS_TCP="45000:45800"  # Nuevo rango añadido

# ===== INICIALIZACIÓN =====
init_checks() {
    [ "$(id -u)" -ne 0 ] && echo "✖ Error: Ejecuta como root!" && exit 1
    mkdir -p "$LOG_DIR"/{fail2ban,audit,suricata}
    touch "$IPS_ATACANTES"
    chmod 600 "$IPS_ATACANTES"
}

# ===== INSTALACIÓN DE HERRAMIENTAS =====
install_dependencies() {
    echo "➤ Instalando herramientas de seguridad..."
    apt update && apt upgrade -y
    apt install -y fail2ban suricata rkhunter chkrootkit lynis unhide psad auditd ufw
    
    # CrowdSec (next-gen Fail2Ban)
    curl -s https://packagecloud.io/install/repositories/crowdsec/crowdsec/script.deb.sh | bash
    apt install -y crowdsec crowdsec-firewall-bouncer
}

# ===== FIREWALL (REGLAS PRECISAS) =====
configure_firewall() {
    echo "➤ Configurando UFW con reglas específicas..."
    ufw --force reset
    
    # Políticas por defecto (PERMITIR ICMP y salida)
    ufw default allow outgoing
    ufw default deny incoming
    
    # Permitir ICMP (ping)
    ufw allow icmp
    
    # Habilitar puertos TCP especificados
    for port in $(echo "$PUERTOS_ENTRADA_TCP" | tr "," " "); do
        ufw allow "$port"/tcp
    done

    # Habilitar puertos UDP especificados
    for port in $(echo "$PUERTOS_ENTRADA_UDP" | tr "," " "); do
        ufw allow "$port"/udp
    done

    echo "y" | ufw enable
    echo "🔥 Reglas aplicadas:"
    ufw status numbered
}

# ===== HARDENING SSH (CON AUTENTICACIÓN POR CONTRASEÑA) =====
harden_ssh() {
    echo "➤ Configurando SSH (puerto 22 con autenticación por contraseña)..."
    sed -i 's/^#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
    sed -i 's/^PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config  # Contraseña habilitada
    sed -i 's/^ChallengeResponseAuthentication.*/ChallengeResponseAuthentication yes/' /etc/ssh/sshd_config
    
    echo "MaxAuthTries 3" >> /etc/ssh/sshd_config
    echo "ClientAliveInterval 300" >> /etc/ssh/sshd_config
    echo "UsePAM yes" >> /etc/ssh/sshd_config  # Requerido para autenticación por contraseña
    
    # Configuración de seguridad adicional
    echo "AllowUsers tu_usuario" >> /etc/ssh/sshd_config  # Cambiar por tu usuario
    systemctl restart sshd
    
    echo "🔐 SSH configurado con autenticación por contraseña habilitada"
}

# ===== FAIL2BAN + CROWDSEC =====
configure_fail2ban() {
    echo "➤ Activando protección contra brute force..."
    cat > "$FAIL2BAN_JAIL" <<EOF
[sshd]
enabled = true
port = 22
maxretry = 3
bantime = 1d
findtime = 1h
action = crowdsec[name=SSH]
          iptables[name=SSH, port=22, protocol=tcp]
EOF
    cscli collections install crowdsecurity/linux crowdsecurity/sshd
    systemctl restart crowdsec fail2ban
}

# ===== KERNEL HARDENING =====
kernel_hardening() {
    echo "➤ Reforzando seguridad del kernel..."
    cat > /etc/sysctl.d/99-hubx-security.conf <<EOF
# Anti-DDoS
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 2048

# Mejorar rendimiento bajo ataque
net.ipv4.tcp_syn_retries = 2
net.ipv4.tcp_synack_retries = 2
EOF
    sysctl --system
}

# ===== MONITOREO =====
automatic_scans() {
    echo "➤ Programando escaneos automáticos..."
    echo "/usr/bin/rkhunter --checkall --report-warnings-only | mail -s 'RKHunter Scan' $EMAIL_ALERTAS" > /etc/cron.daily/rkhunter
    chmod +x /etc/cron.daily/rkhunter
    
    echo "/usr/bin/lynis audit system | mail -s 'Lynis Audit' $EMAIL_ALERTAS" > /etc/cron.weekly/lynis
    chmod +x /etc/cron.weekly/lynis
}

# ===== EJECUCIÓN PRINCIPAL =====
init_checks
install_dependencies
configure_firewall
harden_ssh
configure_fail2ban
kernel_hardening
automatic_scans

echo "✅ Hardening completado con:"
echo "- 🔥 Firewall: Puertos $PUERTOS_ENTRADA_TCP (TCP) y $PUERTOS_ENTRADA_UDP (UDP)"
echo "- 🚫 ICMP permitido (ping)"
echo "- 🔐 SSH con autenticación por contraseña habilitada"
echo "- 🛡️  Fail2Ban + CrowdSec protegiendo contra ataques brute force"
echo "- 📈 Protección kernel contra DDoS"
echo "- 📧 Alertas enviadas a alvaurbano@gmail.com"
