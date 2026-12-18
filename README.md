# Nexun Agent

**English** · [Español](#español)

The node agent of **Nexun System Viewer**, a private console to monitor and operate your own servers. It runs on each server you connect and reports to your console.

## What it does

- Detects Podman or Docker on the server, lists its containers and counts its images, volumes and networks.
- Measures resource use every minute: CPU, load, memory and swap, disk space, disk and network throughput, temperature.
- Starts, stops or restarts containers when an administrator asks for it from the console (a closed list of actions, all audited).

## What it does not do

- It opens no ports: it only makes outbound HTTPS requests to your console.
- It never runs commands sent from the console, and it does not read your files or your containers' data.
- It runs as your user (rootless Podman), never as root.

## Install

You don't run this image by hand. In your console, open **Nodes → your server → Enrollment token**, and run on the server the one-line command it shows. The installer pulls this image, pairs the server with a single-use token (valid 10 minutes) and installs a user service that survives reboots.

Requirements: Linux with systemd, Podman 4.4 or later, and a regular user account (not root).

The installer also authorizes a restricted SSH key so administrators can open the console's web terminal (interactive shell only: no tunnels or forwarding). Add `--no-terminal` at the end of the command to skip it.

## Uninstall

```sh
systemctl --user disable --now nexun-agent
rm ~/.config/containers/systemd/nexun-agent.container
rm -r ~/.config/nexun-agent
sed -i '/ nexun-console$/d' ~/.ssh/authorized_keys
```

Then remove the server from the console.

## License

Proprietary software. All rights reserved. This image may only be used with a Nexun System Viewer console you are authorized to use; copying, modifying, redistributing or reverse engineering it is not permitted.

---

## Español

**[English](#nexun-agent)** · Español

El agente de nodo de **Nexun System Viewer**, una consola privada para monitorizar y operar tus propios servidores. Se ejecuta en cada servidor que conectas e informa a tu consola.

### Qué hace

- Detecta Podman o Docker en el servidor, lista sus contenedores y cuenta sus imágenes, volúmenes y redes.
- Mide el consumo cada minuto: CPU, carga, memoria y swap, espacio en disco, lectura y escritura de disco, red y temperatura.
- Inicia, detiene o reinicia contenedores cuando un administrador lo pide desde la consola (una lista cerrada de acciones, todas auditadas).

### Qué no hace

- No abre puertos: solo hace peticiones HTTPS salientes a tu consola.
- Nunca ejecuta comandos enviados desde la consola, y no lee tus archivos ni los datos de tus contenedores.
- Se ejecuta con tu usuario (Podman rootless), nunca como root.

### Instalación

No ejecutas esta imagen a mano. En tu consola abre **Nodos → tu servidor → Token de enrolamiento** y ejecuta en el servidor el comando de una línea que aparece. El instalador descarga esta imagen, empareja el servidor con un token de un solo uso (válido 10 minutos) e instala un servicio de usuario que sobrevive a los reinicios.

Requisitos: Linux con systemd, Podman 4.4 o superior y una cuenta de usuario normal (no root).

El instalador también autoriza una llave SSH restringida para que los administradores abran la terminal web de la consola (solo una terminal interactiva: sin túneles ni reenvíos). Añade `--no-terminal` al final del comando para omitirlo.

### Desinstalación

```sh
systemctl --user disable --now nexun-agent
rm ~/.config/containers/systemd/nexun-agent.container
rm -r ~/.config/nexun-agent
sed -i '/ nexun-console$/d' ~/.ssh/authorized_keys
```

Después elimina el servidor en la consola.

### Licencia

Software propietario. Todos los derechos reservados. Esta imagen solo puede usarse con una consola de Nexun System Viewer que estés autorizado a usar; no se permite copiarla, modificarla, redistribuirla ni aplicarle ingeniería inversa.
