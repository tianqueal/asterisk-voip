# Centralita VoIP con Asterisk — Trabajo grupal CDA

Centros de Datos, 2026/27. Centralita Asterisk (PJSIP) para dos móviles con
Linphone o Zoiper.

| Extensión | Función |
|---|---|
| `1001`, `1002` | Llamada entre los móviles (si no contesta, buzón de voz) |
| `600` | Consultar el buzón propio (PIN `1234`) |
| `6001`, `6002` | Dejar un mensaje directamente en el buzón de 1001 / 1002 |
| `500` | Prueba de eco |

## Despliegue

Hay dos métodos. Los dos usan la misma configuración de [`configs/`](configs/).

| | Máquina virtual (VirtualBox) | Docker |
|---|---|---|
| Arranque | `./vm/despliegue_asterisk.sh` | `docker compose up -d --build` |
| Aplicar cambios de `configs/` | `./vm/actualizar_config.sh <ID>` | `docker compose exec asterisk cda-recargar` |
| Guía | [docs/vm.md](docs/vm.md) | [docs/docker.md](docs/docker.md) |

### Fichero `.env` (solo Docker)

Antes de arrancar con Docker, crea un fichero `.env` junto a `compose.yaml` con
la IP de tu equipo en la red de los móviles (sin ella, las llamadas conectan
pero sin audio):

```
EXTERNAL_IP=192.168.1.50
```

El fichero no se incluye en el repositorio porque la IP cambia de un equipo a
otro. La máquina virtual no lo necesita. Más detalles en
[docs/docker.md](docs/docker.md).

## Estructura

```
configs/              configuración de Asterisk, común a los dos métodos
  ├── pjsip.conf       transporte, extensiones y contraseñas
  ├── extensions.conf  plan de marcado
  ├── voicemail.conf   buzones de voz
  └── modules.conf     módulos (sin chan_sip)
vm/                   despliegue en VirtualBox y sus tests
docker/               imagen Docker (Dockerfile y scripts del contenedor)
compose.yaml          arranque con Docker Compose
compose.coolify.yaml  variante para desplegar en Coolify (red del host, Linux)
docs/                 guías de cada método
.github/              CI (tests del script de la VM)
```
