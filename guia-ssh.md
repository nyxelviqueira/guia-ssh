# Guía de instalación y configuración de un servidor SSH en Ubuntu

Esta guía explica, paso a paso, cómo instalar y configurar un servidor **SSH** en Ubuntu para administrar un equipo de forma remota y segura. Está pensada para alguien que ya sabe moverse por el terminal pero no ha montado nunca un servicio de acceso remoto.

Al terminar tendrás un servidor al que podrás conectarte desde otro equipo, con autenticación por clave en lugar de por contraseña, y con el acceso directo del usuario `root` desactivado.

---

## Índice

- [1. Introducción](#1-introducción)
  - [1.1 Qué es SSH](#11-qué-es-ssh)
  - [1.2 Cómo funciona una conexión](#12-cómo-funciona-una-conexión)
- [2. Requisitos previos](#2-requisitos-previos)
- [3. Instalación del servidor](#3-instalación-del-servidor)
- [4. Configuración](#4-configuración)
  - [4.1 El fichero sshd_config](#41-el-fichero-sshd_config)
  - [4.2 Autenticación por clave](#42-autenticación-por-clave)
  - [4.3 Aplicar los cambios](#43-aplicar-los-cambios)
- [5. Comprobación](#5-comprobación)
  - [5.1 Copiar ficheros por la misma conexión](#51-copiar-ficheros-por-la-misma-conexión)
- [6. Resolución de problemas](#6-resolución-de-problemas)
- [7. Endurecimiento básico del servicio](#7-endurecimiento-básico-del-servicio)
  - [7.1 Revisar los accesos al servidor](#71-revisar-los-accesos-al-servidor)
- [8. Referencias](#8-referencias)

---

## 1. Introducción

### 1.1 Qué es SSH

**SSH** (*Secure Shell*) es un protocolo que permite abrir una sesión de terminal en un equipo remoto a través de la red. Sustituyó a *Telnet*, que enviaba todo —incluida la contraseña— en texto plano.

Dos ideas que conviene tener claras desde el principio:

- **Cifra toda la sesión**, no solo la autenticación. Quien capture el tráfico no ve ni los comandos ni sus resultados.
- **Autentica también al servidor.** La primera vez que te conectas, el cliente guarda la huella del servidor en `~/.ssh/known_hosts`. Si esa huella cambia, avisa: podría ser un ataque de intermediario.

El servicio del lado del servidor se llama `sshd` y escucha por defecto en el puerto `22/TCP`.

### 1.2 Cómo funciona una conexión

![Esquema de una conexión SSH entre cliente y servidor](imagenes/esquema-ssh.png)

El proceso, resumido:

1. El cliente abre una conexión contra el puerto 22 del servidor.
2. El servidor presenta su clave pública y ambos negocian un canal cifrado.
3. El cliente se autentica, por contraseña o por clave.
4. Si la autenticación es correcta, se abre la sesión.

---

## 2. Requisitos previos

- Un equipo con **Ubuntu Server 22.04 LTS** o superior (sirve igual una máquina virtual).
- Un usuario con permisos de `sudo`. *No trabajes como root.*
- Conectividad entre cliente y servidor, y la dirección IP del servidor (`ip addr`).
- Un cliente SSH: viene de serie en Linux, macOS y Windows 10/11.

> **Aviso:** si el servidor está expuesto a Internet, no lo dejes con autenticación por contraseña. El apartado 4.2 explica cómo pasar a autenticación por clave, que es lo que deberías usar siempre.

---

## 3. Instalación del servidor

Los pasos son estos:

1. Actualiza la lista de paquetes:

   ```bash
   sudo apt update
   ```

2. Instala el servidor:

   ```bash
   sudo apt install openssh-server
   ```

3. Comprueba que el servicio está activo:

   ```bash
   sudo systemctl status ssh
   ```

   Debe aparecer `active (running)`. Si no arrancó, actívalo con `sudo systemctl enable --now ssh`.

4. Si tienes el cortafuegos `ufw` activo, abre el puerto:

   ```bash
   sudo ufw allow OpenSSH
   sudo ufw status
   ```

---

## 4. Configuración

### 4.1 El fichero sshd_config

La configuración del servidor está en `/etc/ssh/sshd_config`. Antes de tocarlo, haz una copia:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo nano /etc/ssh/sshd_config
```

Estas son las directivas que más se usan:

| Directiva | Valor recomendado | Para qué sirve |
|---|---|---|
| `Port` | `22` | Puerto de escucha del servicio |
| `PermitRootLogin` | `no` | Impide entrar directamente como root |
| `PasswordAuthentication` | `no` | Obliga a autenticarse por clave |
| `PubkeyAuthentication` | `yes` | Habilita la autenticación por clave |
| `AllowUsers` | `ramon` | Restringe quién puede conectarse |
| `MaxAuthTries` | `3` | Intentos fallidos antes de cortar |
| `LoginGraceTime` | `30` | Segundos para completar la autenticación |
| `X11Forwarding` | `no` | Desactiva el reenvío gráfico si no se usa |
| `ClientAliveInterval` | `300` | Cierra sesiones inactivas |

> **Importante:** no pongas `PasswordAuthentication no` hasta haber probado que entras con clave. Si no, te quedas fuera del servidor.

### 4.2 Autenticación por clave

El par de claves se genera **en el cliente**, no en el servidor:

```bash
ssh-keygen -t ed25519 -C "ramon@portatil"
```

Se crean dos ficheros en `~/.ssh/`: la clave privada `id_ed25519`, que no sale nunca de tu equipo, y la pública `id_ed25519.pub`, que es la que se copia al servidor:

```bash
ssh-copy-id ramon@192.168.1.50
```

El comando añade tu clave pública al fichero `~/.ssh/authorized_keys` del servidor.

### 4.3 Aplicar los cambios

Comprueba primero que la configuración no tiene errores de sintaxis y recarga después:

```bash
sudo sshd -t
sudo systemctl restart ssh
```

Si `sshd -t` no devuelve nada, la sintaxis es correcta. Recargar el servicio **no corta** las sesiones ya abiertas, así que puedes hacerlo sin miedo a quedarte fuera.

---

## 5. Comprobación

Desde el cliente, conéctate indicando usuario y dirección:

```bash
ssh ramon@192.168.1.50
```

La primera vez te pedirá aceptar la huella del servidor. Para ver qué está pasando por dentro —útil cuando algo falla— añade `-v`:

```bash
ssh -v ramon@192.168.1.50
```

Comprueba además que el servicio escucha donde debe:

```bash
sudo ss -tlnp | grep ssh
```

Para comprobarlo sin abrir una sesión completa, basta con pedirle al servidor que se identifique:

```bash
ssh -o BatchMode=yes ramon@192.168.1.50 exit
```

Desde Windows, el cliente de OpenSSH viene incluido y se usa igual desde PowerShell. Si prefieres una herramienta gráfica, *PuTTY* sigue siendo la más extendida.

### 5.1 Copiar ficheros por la misma conexión

SSH no sirve solo para abrir sesiones: `scp` y `sftp` usan el mismo canal cifrado para mover ficheros.

```bash
scp informe.pdf ramon@192.168.1.50:/home/ramon/
scp -r carpeta/ ramon@192.168.1.50:/home/ramon/
sftp ramon@192.168.1.50
```

---

## 6. Resolución de problemas

| Síntoma | Causa habitual | Solución |
|---|---|---|
| `Connection refused` | El servicio no está arrancado | `sudo systemctl status ssh` |
| `Connection timed out` | El cortafuegos bloquea el puerto | `sudo ufw allow OpenSSH` |
| `Permission denied (publickey)` | La clave no está en `authorized_keys` | Repetir `ssh-copy-id` |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Cambió la clave del servidor | Revisar `~/.ssh/known_hosts` |
| `Too many authentication failures` | El cliente ofrece demasiadas claves | `ssh -o IdentitiesOnly=yes -i ruta_clave` |
| `Bad owner or permissions` | Permisos incorrectos en `~/.ssh` | `chmod 700 ~/.ssh` y `chmod 600 ~/.ssh/authorized_keys` |

Cuando nada de lo anterior aclare el problema, mira el registro del servidor:

```bash
sudo journalctl -u ssh -n 50
```

---

## 7. Endurecimiento básico del servicio

Con el servidor funcionando, conviene reducir su superficie de exposición. Estas son las medidas mínimas:

- **Desactivar la autenticación por contraseña**, una vez comprobado que entras con clave.
- **Limitar quién puede entrar** con `AllowUsers` o `AllowGroups`.
- **Reducir el tiempo de gracia** de la autenticación con `LoginGraceTime 30`.
- **Instalar `fail2ban`**, que bloquea temporalmente las direcciones que acumulan intentos fallidos.

```bash
sudo apt install fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

> **Sobre cambiar el puerto:** mover SSH del 22 a otro puerto reduce el ruido de los escaneos automáticos, pero no es una medida de seguridad por sí misma: un escaneo completo lo encuentra igual. Hazlo si quieres los registros más limpios, no como sustituto de la autenticación por clave.

### 7.1 Revisar los accesos al servidor

Conviene comprobar de vez en cuando quién se ha conectado y si hay intentos fallidos. En Ubuntu, los accesos quedan registrados por `systemd`:

```bash
sudo journalctl -u ssh --since today
last -n 10
```

| Comando | Qué muestra | Cuándo usarlo |
|---|---|---|
| `journalctl -u ssh` | Registro completo del servicio | Investigar un fallo o un intento de acceso |
| `last` | Últimas sesiones iniciadas | Comprobar quién entró y cuándo |
| `who` | Usuarios conectados ahora | Ver sesiones abiertas en este momento |

---

## 8. Referencias

- [Documentación oficial de Ubuntu sobre OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Manual de OpenSSH](https://www.openssh.com/manual.html)
- [Página de manual de sshd_config](https://man.openbsd.org/sshd_config)

---

*Guía elaborada para la Actividad 2 del módulo Afondamento nas Competencias Profesionais. Ramón Viqueira Hierro, 2.º ASIR a distancia, curso 2026-2027.*

## Información del proyecto

Esta documentación se ha elaborado utilizando Markdown.

El control de versiones se realiza mediante Git
y el repositorio remoto se encuentra alojado en GitHub.

## Próximas mejoras

- Añadir la configuración de un cliente SSH en Windows con PuTTY.
- Explicar cómo usar un archivo ~/.ssh/config con alias para varios servidores.
- Añadir un apartado sobre túneles SSH y redirección de puertos.
