<!-- Generado por scripts/build-profile.mjs en WEB_CV_V2. No editar aquí: los cambios se pierden. -->
<div align="center">

<img src="assets/header.svg" alt="Toni Gomila · Backend Developer" width="100%"/>

<br/>

**Toni Gomila · Backend Developer** · Barcelona

Trabajo como Software Engineer en Volkswagen Group Services. Antes pasé más de cuatro años con aplicaciones Java para la Administración Pública. Fuera del trabajo opero mi propio homelab, así que conozco también lo que hay debajo del código.

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/toni-gomila/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:toni.gomila7@gmail.com)
[![Web](https://img.shields.io/badge/gomila.dev-181717?style=for-the-badge&logo=cloudflare&logoColor=white)](https://gomila.dev)

**[Currículum en PDF](https://gomila.dev/cv/Toni-Gomila-CV-ES.pdf)** · [Web in English](https://gomila.dev/en/)

</div>

<br/>

<img src="assets/whoami.svg" alt="whoami" width="100%"/>

## 💼 Lo que hago

- Software Engineer en **Volkswagen Group Services Barcelona**
- Trabajo en un entorno internacional, con distintas versiones de Java.
- Migro una aplicación de Java 8 a Java 17.
- Antes: Senior Software Developer en Inetum

## 🏠 Mi homelab

Un servidor casero sobre Proxmox, detrás de CG-NAT.

<img src="assets/homelab.svg" alt="Diagrama de flujo de izquierda a derecha. Internet llega por un Cloudflare Tunnel, que sale desde una LXC dentro de un único servidor Proxmox, hasta Nginx Proxy Manager, que reparte el tráfico a los stacks Docker de una VM (n8n, Logbook, Pulse y openGym), gestionados con Portainer. Una segunda vía, Tailscale, da acceso VPN a la red local mediante una LXC subnet router. Junto a ellos hay una LXC con esta web, que también llega por el túnel, y otras dos solo en red local: AdGuard Home y el panel homepanel. Fuera del servidor, un móvil Android reutilizado vigila que el servidor responde. No hay puertos de entrada abiertos y el servidor está detrás de CG-NAT." width="100%"/>

- Homelab sobre Proxmox: una VM con Docker, LXC para red y servicios, Nginx Proxy Manager y AdGuard Home.
- Servicios publicados con Cloudflare Tunnel desde detrás de CG-NAT, sin abrir puertos.
- Cloudflare Access con 2FA en los accesos de administración expuestos, fail2ban, firewall de Proxmox solo para la red local y servicios sensibles únicamente en red local.
- Backups de Proxmox dos veces al día y copia externa cifrada de los datos de las apps.
- Apps propias como Logbook (tareas y notas) y Pulse (métricas, consumo eléctrico e incidencias), y de terceros como openGym, un rastreador de gimnasio con passkeys.
- n8n propio, con flujos que avisan por Telegram de errores y de tareas pendientes.
- Gestión de tareas del homelab con Claude Code y el MCP de Logbook, mi app de tareas.

## 🛠️ Stack

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

## 🚀 Proyectos

| Proyecto | Qué es |
|---|---|
| [**homepanel**](https://github.com/gomila17/homepanel) | Panel propio para el homelab, hecho a medida. |

<br/>

<div align="center">
  <sub><a href="https://gomila.dev">gomila.dev</a></sub>
</div>
