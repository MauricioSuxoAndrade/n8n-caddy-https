# n8n con HTTPS

Despliegue de n8n detrás de Caddy, que obtiene y renueva el certificado HTTPS.

1. Cambie el dominio en `docker-compose.yml` y `Caddyfile`.
2. Abra los puertos 80 y 443 del servidor.
3. Ejecute `docker compose up -d`.
