# Proyecto 3: Limpieza y aislamiento — Windows 11 (VM)

## Índice

- [1. Objetivo y alcance](#1-objetivo-y-alcance)
- [2. Hardening con sysctl (kernel y red)](#2-hardening-con-sysctl-kernel-y-red)
- [3. Bloqueo de módulos con modprobe](#3-bloqueo-de-módulos-con-modprobe)
- [4. AppArmor (estado y enforcement)](#4-apparmor-estado-y-enforcement)
- [5. LKRG (protección runtime del kernel)](#5-lkrg-protección-runtime-del-kernel)
- [6. Cloud-init (deshabilitar y purgar)](#6-cloud-init-deshabilitar-y-purgar)
- [7. Deshabilitar servicios (multipathd y motd-news)](#7-deshabilitar-servicios-multipathd-y-motd-news)
- [8. Firewall con UFW](#8-firewall-con-ufw)
- [9. Limpieza (paquetes y snapd)](#9-limpieza-paquetes-y-snapd)
- [10. Fail2Ban](#10-fail2ban)

---

## 1. Objetivo y alcance

Este proyecto documenta el endurecimiento (hardening) de un sistema Linux mediante:

- Parámetros de kernel y red vía `sysctl`.
- Reducción de superficie de ataque bloqueando módulos del kernel.
- Control de acceso obligatorio con AppArmor.
- Protección adicional del kernel en runtime con LKRG.
- Deshabilitar componentes/servicios no necesarios.
- Configuración básica de firewall con UFW.
- Limpieza de paquetes para minimizar herramientas instaladas.

**Nota:** algunas medidas son “agresivas” (por ejemplo, deshabilitar IPv6 o ignorar ICMP echo/ping) y pueden afectar conectividad, monitorización o compatibilidad. Abajo se detallan riesgos y verificación.

---

## 2. Hardening con sysctl (kernel y red)

### 2.1. Objetivo
Ajustar parámetros de kernel para dificultar explotación, reducir fuga de información y endurecer el stack de red.

### 2.2. Configuración aplicada
Crear el siguiente fichero:

```bash
sudo nano /etc/sysctl.d/99-security-hardening.conf
```
<img width="998" height="846" alt="1" src="https://github.com/user-attachments/assets/9e2e657f-f5b0-45b9-b350-099fe840e41e" />

Y su contenido (resumen por categorías) es:

- **Memoria / mitigaciones**
  - `kernel.randomize_va_space = 2` (ASLR fuerte)
  - `kernel.kptr_restrict = 2` (restringe punteros del kernel)
  - `kernel.dmesg_restrict = 1` (restringe lectura de dmesg)
  - `kernel.yama.ptrace_scope = 1` (endurece ptrace)

- **BPF JIT**
  - `net.core.bpf_jit_harden = 2`

- **Red IPv4**
  - `net.ipv4.icmp_echo_ignore_all = 1` (ignora ping)
  - `net.ipv4.ip_forward = 0` (sin reenvío)
  - `net.ipv4.conf.all.rp_filter = 1` y `net.ipv4.conf.default.rp_filter = 1` (anti-spoofing)
  - `net.ipv4.conf.all.accept_redirects = 0`, `net.ipv4.conf.default.accept_redirects = 0`, `net.ipv4.conf.all.secure_redirects = 0` (sin redirects)

- **Red IPv6**
  - `net.ipv6.conf.all.disable_ipv6 = 1`
  - `net.ipv6.conf.default.disable_ipv6 = 1`
  - `net.ipv6.conf.lo.disable_ipv6 = 1`

### 2.3. Cómo aplicar los cambios 
```bash
sudo sysctl --system
```

<img width="710" height="504" alt="2" src="https://github.com/user-attachments/assets/4698f5f7-20c1-4097-b151-a4143cdedf6a" />


### 2.4. Verificación rápida

```bash
sysctl kernel.randomize_va_space
sysctl kernel.kptr_restrict
sysctl kernel.dmesg_restrict
sysctl kernel.yama.ptrace_scope
sysctl net.core.bpf_jit_harden
sysctl net.ipv4.ip_forward
sysctl net.ipv4.icmp_echo_ignore_all
sysctl net.ipv6.conf.all.disable_ipv6
```

### 2.5. Impacto/riesgos

- Deshabilitar IPv6 puede romper entornos donde IPv6 sea requerido (DNS, redes corporativas, cloud, etc.).
- Ignorar ICMP echo (ping) puede dificultar monitorización/diagnóstico.
- `rp_filter=1` puede interferir con routing asimétrico o algunas VPN/entornos multi-homed.

---

## 3. Bloqueo de módulos con modprobe

### 3.1. Objetivo
Reducir superficie de ataque impidiendo cargar drivers o protocolos innecesarios.

### 3.2. Configuración aplicada
Crear el fichero con:

```bash
sud nano /etc/modprobe.d/blacklist-security.conf
```
<img width="676" height="250" alt="3" src="https://github.com/user-attachments/assets/f20c4b31-6914-4747-82ed-6f87c973d532" />


Y se bloquean módulos forzando “instalación falsa”:

```conf
install usb-storage /bin/false
install firewire-core /bin/false
install firewire-ohci /bin/false
install bluetooth /bin/false
install cramfs /bin/false
install squashfs /bin/false
install udf /bin/false
install dccp /bin/false
install sctp /bin/false
install rds /bin/false
install tipc /bin/false
```

### 3.3. Verificación

- Comprobar si un módulo está cargado:

```bash
lsmod | egrep 'usb_storage|bluetooth|sctp|dccp|tipc|rds'
```

- Probar carga manual (debería fallar) (solo si tienes consola local y sabes lo que haces):

```bash
sudo modprobe usb-storage
```

### 3.4. Impacto/riesgos

- Bloquear `usb-storage` impide montar pendrives/discos USB (útil en hardening, pero afecta operativa).
- Bloquear `bluetooth` elimina soporte BT.
- Bloquear `squashfs`/`udf` puede afectar lectura de ciertos medios/formatos.

---

## 4. AppArmor (estado y enforcement)

### 4.1. Objetivo
Asegurar que AppArmor está activo y aplicando perfiles en modo `enforce`.

### 4.2. Comandos ejecutados

- Estado:

```bash
sudo aa-status
```
<img width="366" height="43" alt="17" src="https://github.com/user-attachments/assets/07905993-c8d1-4fde-b44f-b4078a79c9ba" />


- Forzar `enforce` (global):

```bash
sudo aa-enforce /etc/apparmor.d/*
```
<img width="578" height="21" alt="4" src="https://github.com/user-attachments/assets/85b66fed-7320-4b9e-8a6a-1939eacd20ca" />

### 4.3. Verificación

```bash
sudo aa-status
sudo aa-status --enforced
```
<img width="392" height="86" alt="5" src="https://github.com/user-attachments/assets/c9319cbf-27f6-4a50-a50d-2e7012fe38d7" />


---

## 5. LKRG (protección runtime del kernel)

### 5.1. Objetivo
Añadir una capa extra de detección/mitigación en runtime ante ciertos ataques al kernel (integridad/credenciales).

### 5.2. Instalación realizada

```bash
sudo apt update
sudo apt install git build-essential linux-headers-$(uname -r) dkms -y

git clone https://github.com/lkrg-org/lkrg.git
cd lkrg
sudo make
sudo make install
```

<img width="1134" height="308" alt="7" src="https://github.com/user-attachments/assets/9182b2b5-4bbc-4967-b323-c4ed9c411da2" />
<img width="855" height="484" alt="8" src="https://github.com/user-attachments/assets/766b68e6-b1e6-44ba-8212-b2e30eb2a8de" />
<img width="1047" height="58" alt="9" src="https://github.com/user-attachments/assets/154b07dc-2119-4440-a39f-ac90ff002c76" />

### 5.3. Verificación

```bash
sudo lsmod | grep lkrg
sudo dmesg | grep LKRG
```
<img width="1123" height="136" alt="10" src="https://github.com/user-attachments/assets/b0ee19a0-d91c-4ae9-8430-212a99c872e6" />


---

## 6. Cloud-init (deshabilitar y purgar)

### 6.1. Objetivo
Eliminar cloud-init en entornos donde no se use (reduce superficie y servicios innecesarios).

### 6.2. Acciones realizadas

```bash
sudo touch /etc/cloud/cloud-init.disabled
sudo apt purge cloud-init -y
sudo rm -rf /etc/cloud/ /var/lib/cloud/
```

<img width="656" height="103" alt="11" src="https://github.com/user-attachments/assets/4006fcaf-9fb7-46e2-b650-adf0379c24ed" />
<img width="626" height="63" alt="12" src="https://github.com/user-attachments/assets/e8609702-b22b-46f8-9a65-9a15d133f8bd" />


### 6.3. Impacto/riesgos

- En máquinas cloud (AWS/Azure/GCP, imágenes cloud, etc.) cloud-init puede ser crítico para networking, SSH keys, hostname, userdata, etc. Purgarlo puede romper reprovisionado o automatización.

---

## 7. Deshabilitar servicios (multipathd y motd-news)

### 7.1. Objetivo
Reducir servicios en ejecución y “ruido” del sistema.

### 7.2. Acciones realizadas

```bash
sudo systemctl stop multipathd
sudo systemctl disable multipathd
sudo systemctl disable motd-news.timer
```
<img width="758" height="286" alt="13" src="https://github.com/user-attachments/assets/885d5812-cf60-49dc-b4b4-ffea9409786b" />

### 7.3. Verificación

```bash
systemctl is-enabled multipathd
systemctl is-active multipathd
systemctl is-enabled motd-news.timer
systemctl list-timers | grep motd-news
```

### 7.4. Impacto/riesgos

- `multipathd` es relevante en almacenamiento multipath (SAN). En un PC normal suele ser prescindible; en servidores con multipath puede ser necesario.

---

## 8. Firewall con UFW

### 8.1. Objetivo
Aplicar una política básica: bloquear entrante, permitir saliente y permitir SSH.

### 8.2. Configuración realizada

```bash
sudo apt install ufw
sudo ufw default deny incoming  # Bloquear todo lo que entra
sudo ufw default allow outgoing # Permitir salir a internet
sudo ufw allow ssh              # IMPORTANTE: Permitir SSH o te quedas fuera
sudo ufw enable
```
<img width="819" height="268" alt="14" src="https://github.com/user-attachments/assets/ff6f2693-1a72-4326-9737-4c2395947d48" />

### 8.3. Verificación

```bash
sudo ufw status verbose
sudo ss -tulpn
```

### 8.4. Impacto/riesgos

- Si se habilita UFW sin permitir el puerto de administración (SSH u otro), puedes perder acceso remoto.
- En servidores con servicios publicados, habrá que abrir puertos explícitos.

---

## 9. Limpieza (paquetes y snapd)

### 9.1. Objetivo
Reducir herramientas instaladas tras compilar LKRG y eliminar Snap si no se usa.

### 9.2. Acciones realizadas

```bash
sudo apt remove --purge build-essential git
sudo apt autoremove

sudo apt purge snapd
rm -rf ~/snap
```
<img width="1246" height="555" alt="15" src="https://github.com/user-attachments/assets/e7718a9e-8cc1-47a3-bae0-841a57f688d9" />
<img width="632" height="548" alt="16" src="https://github.com/user-attachments/assets/21aea160-9fc3-498e-b23a-87577f1fd23e" />

### 9.3. Impacto/riesgos

- Quitar `git`/`build-essential` está bien si no se compila nada más, pero complica futuras actualizaciones manuales (por ejemplo, recompilar LKRG tras un update de kernel).

---

## 10. Fail2Ban

### 10.1. Objetivo
Mitigar ataques de fuerza bruta bloqueando temporalmente IPs que acumulen intentos fallidos (por ejemplo, contra SSH).

### 10.2. Instalación

```bash
sudo apt update
sudo apt install fail2ban
```

### 10.3. Configuración recomendada

En Debian/Ubuntu se recomienda **no** editar `jail.conf` directamente, sino crear un override en `jail.local`:

```bash
sudo nano /etc/fail2ban/jail.local
```

Ejemplo mínimo para proteger SSH:

```ini
[sshd]
enabled = true
port = ssh
logpath = /var/log/auth.log
maxretry = 5
findtime = 10m
bantime = 1h
```

ç
### 10.4. Activación y verificación

```bash
sudo systemctl enable --now fail2ban
sudo systemctl status fail2ban

sudo fail2ban-client status
sudo fail2ban-client status sshd
```

### 10.5. Impacto/riesgos

- Puede bloquear IPs legítimas si hay falsos positivos o si introduces mal la contraseña varias veces.
- Si cambias `logpath` incorrectamente, el jail puede quedar activo pero sin detectar eventos.
- En sistemas que no usan `/var/log/auth.log` (por ejemplo, logging solo por `journald`), hay que ajustar backend/logpath.

