# n8n con HTTPS automático

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Despliegue de n8n en un servidor propio. Caddy recibe el tráfico, obtiene y renueva el certificado, y n8n queda accesible solo dentro de la red de Docker.

```mermaid
flowchart LR
    I([Internet]) -- 443 --> C[Caddy<br>certificado HTTPS]
    C -- red interna :5678 --> N[n8n]
```

## Pasos
1. Apunte un dominio a la IP del servidor.
2. Reemplace el dominio en `docker-compose.yml` y `Caddyfile`.
3. Abra los puertos 80 y 443.
4. Ejecute `docker compose up -d` y entre a su dominio.
