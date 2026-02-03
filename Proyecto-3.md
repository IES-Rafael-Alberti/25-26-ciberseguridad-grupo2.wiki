# Proyecto 3 — Hardening y Limpieza (Linux + Windows 11)

Documento unificado que recoge **dos líneas de trabajo** dentro del mismo proyecto:

* **Parte A — Hardening de Linux** (endurecimiento del sistema)
* **Parte B — Limpieza y aislamiento de Windows 11 (VM)**

El objetivo común es aplicar el principio de **mínima superficie de ataque**, manteniendo la **funcionalidad básica** de cada sistema según su uso final.

---

## Índice

* [[1. Objetivo y alcance](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#1-objetivo-y-alcance)](#1-objetivo-y-alcance)
* [[2. Entorno de trabajo](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#2-entorno-de-trabajo)](#2-entorno-de-trabajo)
* [[3. Parte A — Hardening Linux](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#3-parte-a--hardening-linux)](#3-parte-a--hardening-linux)

  * [[3.1 Hardening con sysctl](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#31-hardening-con-sysctl)](#31-hardening-con-sysctl)
  * [[3.2 Bloqueo de módulos (modprobe)](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#32-bloqueo-de-m%C3%B3dulos-modprobe)](#32-bloqueo-de-módulos-modprobe)
  * [[3.3 AppArmor](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#33-apparmor)](#33-apparmor)
  * [[3.4 LKRG](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#34-lkrg)](#34-lkrg)
  * [[3.5 Cloud-init](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#35-cloud-init)](#35-cloud-init)
  * [[3.6 Servicios del sistema](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#36-servicios-del-sistema)](#36-servicios-del-sistema)
  * [[3.7 Firewall (UFW)](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#37-firewall-ufw)](#37-firewall-ufw)
  * [[3.8 Limpieza del sistema](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#38-limpieza-del-sistema)](#38-limpieza-del-sistema)
  * [[3.9 Fail2Ban](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#39-fail2ban)](#39-fail2ban)
* [[4. Parte B — Limpieza y aislamiento Windows 11 (VM)](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#4-parte-b--limpieza-y-aislamiento-windows-11-vm)](#4-parte-b--limpieza-y-aislamiento-windows-11-vm)

  * [[4.1 Fundamentación](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#41-fundamentaci%C3%B3n)](#41-fundamentación)
  * [[4.2 Fase 1 — Win11Debloat](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#42-fase-1--win11debloat)](#42-fase-1--win11debloat)
  * [[4.3 Fase 2 — Ajustes manuales](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#43-fase-2--ajustes-manuales)](#43-fase-2--ajustes-manuales)
* [[5. Validación final](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#5-validaci%C3%B3n-final)](#5-validación-final)
* [[6. Reparto de tareas](https://chatgpt.com/c/698266e4-5a94-8325-bbd8-4b1f9ac94387#6-reparto-de-tareas)](#6-reparto-de-tareas)

---

## 1. Objetivo y alcance

Aplicar medidas de **endurecimiento y limpieza** en dos sistemas distintos:

* **Linux**: reforzar kernel, red y servicios.
* **Windows 11 (VM)**: eliminar bloatware, reducir telemetría y aislar componentes innecesarios.

Algunas medidas son **agresivas** y pueden afectar compatibilidad o conectividad. Estas implicaciones se indican en cada sección.

---

## 2. Entorno de trabajo

* **Linux**: Sistema Linux de escritorio/servidor
* **Windows**: Windows 11 en **máquina virtual**
* **Uso final**:

  * Linux: sistema endurecido
  * Windows: navegación web y ofimática básica

---

## 3. Parte A — Hardening Linux

### 3.1 Hardening con sysctl

Configuración de parámetros de kernel y red para reducir exposición y fuga de información.

<img width="998" height="846" alt="1" src="https://github.com/user-attachments/assets/b0f3e006-0e23-40ee-82b2-28c453ff0d1e" />

Aplicación de cambios:

<img width="710" height="504" alt="2" src="https://github.com/user-attachments/assets/1991dec2-b9aa-45a8-91ea-f5e07645881c" />

Impacto principal:

* ASLR reforzado
* Restricción de información del kernel
* Endurecimiento de red IPv4
* Desactivación de IPv6

---

### 3.2 Bloqueo de módulos (modprobe)

Se bloquean módulos del kernel no necesarios para reducir superficie de ataque.

<img width="676" height="250" alt="3" src="https://github.com/user-attachments/assets/6b56b1b2-f063-43e7-856e-1130586d19b5" />

Riesgo: pérdida de funcionalidad (USB, Bluetooth, ciertos sistemas de ficheros).

---

### 3.3 AppArmor

Verificación y activación de perfiles en modo **enforce**.

<img width="578" height="21" alt="4" src="https://github.com/user-attachments/assets/41eef0b8-7681-4868-98e7-9c100a5cfbad" />
<img width="392" height="86" alt="5" src="https://github.com/user-attachments/assets/cb1fbaa3-574d-4895-b19f-2dcbe0f0b0b8" />

---

### 3.4 LKRG

Instalación de **Linux Kernel Runtime Guard** como protección adicional en tiempo de ejecución.

<img width="1134" height="308" alt="7" src="https://github.com/user-attachments/assets/1e2f656e-93d1-4c63-84cd-a9ecb8244349" />
<img width="865" height="327" alt="6" src="https://github.com/user-attachments/assets/df5c3d9d-fb7d-4400-a508-fec3dec2cf7f" />
<img width="1047" height="58" alt="9" src="https://github.com/user-attachments/assets/d15afd73-511c-4b91-a932-8178b0e4e365" />
<img width="1123" height="136" alt="10" src="https://github.com/user-attachments/assets/34654d61-e835-409e-b7b8-892410e8ccfc" />

---

### 3.5 Cloud-init

Deshabilitación y purga de **cloud-init** en sistemas no cloud.

<img width="656" height="103" alt="11" src="https://github.com/user-attachments/assets/e5bfc5fc-90b9-49de-86c7-93cdfcd37ca5" />
<img width="626" height="63" alt="12" src="https://github.com/user-attachments/assets/ba50ab8f-247e-4cfd-b5de-998e04eebea8" />

---

### 3.6 Servicios del sistema

Desactivación de servicios no necesarios.

<img width="758" height="286" alt="13" src="https://github.com/user-attachments/assets/9868d6b0-7c3e-4aea-88c2-2f11d73cad78" />

---

### 3.7 Firewall (UFW)

Configuración básica de firewall.

<img width="819" height="268" alt="14" src="https://github.com/user-attachments/assets/5c1522c5-aacc-4492-90ba-1e51d10f58f2" />

---

### 3.8 Limpieza del sistema

Eliminación de paquetes de compilación y **snapd**.

<img width="1246" height="555" alt="15" src="https://github.com/user-attachments/assets/40d6040a-8742-4e83-a874-2f709404f669" />
<img width="632" height="548" alt="16" src="https://github.com/user-attachments/assets/34196386-4fb4-44f3-9d94-111e172c72be" />

---

### 3.9 Fail2Ban

Instalación y activación de **Fail2Ban** para proteger servicios como SSH.

<img width="366" height="43" alt="17" src="https://github.com/user-attachments/assets/375e9a84-37f1-4cab-b0e5-678c47e12b8f" />

---

## 4. Parte B — Limpieza y aislamiento Windows 11 (VM)

### 4.1 Fundamentación

Windows 11 incluye numerosas aplicaciones y servicios orientados a un uso generalista. Para una VM destinada a **web y ofimática**, se reduce el sistema a lo esencial.

---

### 4.2 Fase 1 — Win11Debloat

Uso de **Win11Debloat** para eliminar bloatware y aplicar ajustes de privacidad y sistema.

<img width="1370" height="960" alt="1Script de Win11Debloat" src="https://github.com/user-attachments/assets/410afce6-936b-4442-877b-b450d6020291" />
<img width="1920" height="1027" alt="2Interfaz Win11Debloat" src="https://github.com/user-attachments/assets/a327ed0f-cf4c-4821-9196-eb5dc3c4a29a" />
<img width="1370" height="960" alt="3AppRenival 1" src="https://github.com/user-attachments/assets/2a4f38c5-6fd3-4c56-8d92-799df5d17b4e" />
<img width="1370" height="960" alt="4AppRemoval 2" src="https://github.com/user-attachments/assets/ebc1b643-17c5-4116-9ba3-00a2a3632d64" />
<img width="989" height="728" alt="5System Tweaks 1" src="https://github.com/user-attachments/assets/d2d285af-18fb-4b24-a681-5f94b971abc8" />
<img width="989" height="728" alt="6System Tweaks 2" src="https://github.com/user-attachments/assets/c36ef162-6e57-4a2b-bb39-47fb1070b2a2" />
<img width="989" height="728" alt="7Cambios 1" src="https://github.com/user-attachments/assets/6e3b25d0-76d1-419a-84bb-ca386ab2dbf0" />
<img width="989" height="728" alt="8Cambios 2" src="https://github.com/user-attachments/assets/c1922270-6b20-4069-934c-3be24a188527" />
<img width="989" height="728" alt="9Aplicando 1" src="https://github.com/user-attachments/assets/46a2ef38-24b9-45f6-af73-39ec67c53429" />
<img width="989" height="728" alt="10Aplicando 2" src="https://github.com/user-attachments/assets/e37320a8-7bd7-450a-80c3-9c72dfa7c229" />

---

### 4.3 Fase 2 — Ajustes manuales

Endurecimiento adicional mediante configuración manual.

<img width="980" height="1048" alt="11Des Protocolo SMB" src="https://github.com/user-attachments/assets/1fa2379c-6bd5-4bc6-8e1b-b86ce868fac6" />
<img width="980" height="1048" alt="12Des Servicio Experiencia Usuario" src="https://github.com/user-attachments/assets/f54100cb-7874-4c84-81db-d9d40a9e5cc4" />
<img width="980" height="1048" alt="13AislamientoNucleo" src="https://github.com/user-attachments/assets/93d6803d-763c-417d-ae7e-c326e3bb5f4e" />
<img width="1920" height="1027" alt="14Propiedades Ethernet" src="https://github.com/user-attachments/assets/553b0681-3474-43d5-acf2-6892f3c3ef83" />
<img width="1920" height="1027" alt="15Des NetBios" src="https://github.com/user-attachments/assets/46437584-b317-4010-959e-48f6050e4a9d" />
<img width="1920" height="1027" alt="16Des Prog de tareas Customer Expirence" src="https://github.com/user-attachments/assets/85811c62-3b74-4078-b35c-52d12bd9de8c" />
<img width="1920" height="1027" alt="17Des Prog de tareas Application Expirence png" src="https://github.com/user-attachments/assets/c542fc23-b26d-46fa-af55-912d1ef07ebb" />
<img width="1920" height="1027" alt="18Minimo de apps de arranque" src="https://github.com/user-attachments/assets/21d9298f-83f6-48e6-8932-cfeb1f9a63e7" />
<img width="1920" height="1027" alt="19Des HIBERNACION" src="https://github.com/user-attachments/assets/d89a6f2c-7463-4725-a073-7dea053da715" />

---

## 5. Validación final

* El sistema Linux arranca correctamente con las medidas aplicadas.
* Windows 11 funciona correctamente para navegación web y ofimática.
* No se detectan errores críticos tras los cambios.

---

## 6. Reparto de tareas

* **Miembro A**: Hardening Linux (sysctl, AppArmor, LKRG).
* **Miembro B**: Limpieza Windows con Win11Debloat.
* **Miembro C**: Ajustes manuales Windows y validación final.