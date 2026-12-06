# Despliegue con Docker (alternativa a la máquina virtual)

Además de `vm/despliegue_asterisk.sh` (VirtualBox, ver [vm.md](vm.md)), la centralita puede ejecutarse
en un contenedor. Usa **los mismos ficheros de `configs/`**, así que el
comportamiento es el mismo: extensiones 1001/1002, buzón de voz (600, 6001,
6002), prueba de eco (500) y locuciones en español.

|                          | Máquina virtual                            | Docker                                      |
| ------------------------ | ------------------------------------------ | ------------------------------------------- |
| Arranque                 | minutos (descarga de imagen e instalación) | segundos                                    |
| Tamaño                   | imagen de disco completa                   | ~50 MB (~22 MB comprimida)                  |
| Asterisk                 | 20 (Debian 12) / 16 (Debian 11)            | 20.11 (Alpine 3.22)                         |
| Actualizar configuración | `vm/actualizar_config.sh`                  | `docker compose exec asterisk cda-recargar` |

## Requisitos

- Docker Engine 23+ o Docker Desktop (Windows / macOS), con Compose v2.
- Los móviles (Linphone, Zoiper…) en la misma red que el equipo que ejecuta Docker.

## Puesta en marcha rápida

1. Averigua la IP de tu equipo en la red de los móviles (wifi/LAN):
   - Windows: `ipconfig` → "Dirección IPv4" del adaptador wifi/Ethernet
   - Linux: `ip -4 addr` · macOS: `ipconfig getifaddr en0`

2. Crea un fichero `.env` en la raíz del repositorio con esa IP:

   ```dotenv
   EXTERNAL_IP=192.168.1.50
   ```

3. Construye y arranca:

   ```bash
   docker compose up -d --build
   ```

4. Comprueba que está sano (`healthy`) y mira el log:

   ```bash
   docker compose ps
   docker compose logs -f asterisk
   ```

5. Configura los móviles:

   | Campo              | Valor                                                    |
   | ------------------ | -------------------------------------------------------- |
   | Servidor / dominio | la `EXTERNAL_IP` del paso 1 (puerto 5060, **UDP** o TCP) |
   | Usuario            | `1001` o `1002`                                          |
   | Contraseña         | `1234` / `1234` (ver `configs/pjsip.conf`)               |

   Llama al **500** (eco) para comprobar el audio en los dos sentidos.

## ¿Por qué hace falta `EXTERNAL_IP`?

Con la red por defecto de Docker (bridge), Asterisk solo ve la IP interna del
contenedor (172.x.x.x) y se la anuncia a los móviles. Estos enviarían el audio
a una dirección inalcanzable: la llamada conecta pero **no se oye nada**.

Con `EXTERNAL_IP`, al arrancar se añaden a los transportes las opciones
`external_media_address` y `external_signaling_address` con esa IP. El cambio
se aplica solo dentro del contenedor: `configs/pjsip.conf` no se modifica.

Si hay clientes en una red que no debe reescribirse, añádela con `LOCAL_NET`
(varias redes separadas por espacios).

### Linux: sin `EXTERNAL_IP`

En Linux el contenedor puede usar directamente la red del equipo. No hay NAT,
así que no hacen falta `EXTERNAL_IP` ni publicar puertos:

```bash
docker build -f docker/Dockerfile -t asterisk-cda .
docker run -d --name asterisk-cda --init --network host \
  -v "$PWD/configs:/config:ro,z" -v buzones:/var/spool/asterisk asterisk-cda
```

En Docker Desktop (Windows/macOS) `--network host` no expone los puertos a la
red local: usa la red bridge con `EXTERNAL_IP`.

## Uso diario

```bash
# Consola de Asterisk (equivalente a "asterisk -rvvv" en la VM)
docker compose exec asterisk asterisk -rvvv

# Tras editar algo en configs/ (PJSIP, dialplan, voicemail): recarga en caliente
docker compose exec asterisk cda-recargar

# Tras cambiar modules.conf o los bloques [transport-*]: reinicio
docker compose restart

# Parar (los mensajes de voz se conservan en el volumen "buzones")
docker compose down

# Parar y borrar también los mensajes de voz
docker compose down -v
```

`configs/` se monta en el contenedor como solo lectura, así que **no hace
falta reconstruir la imagen** para cambiar la configuración.

## Variables de entorno

| Variable          | Por defecto                   | Descripción                                                                     |
| ----------------- | ----------------------------- | ------------------------------------------------------------------------------- |
| `EXTERNAL_IP`     | _(vacía)_                     | IP del host que se anuncia a los móviles. Necesaria con red bridge.             |
| `LOCAL_NET`       | _(vacía)_                     | Redes adicionales consideradas internas (`192.168.0.0/16 10.0.0.0/8`).          |
| `RTP_PORT_START`  | `10000`                       | Primer puerto UDP de audio.                                                     |
| `RTP_PORT_END`    | `10099`                       | Último puerto UDP de audio (~50 llamadas simultáneas).                          |
| `PJSIP_TRANSPORT` | `transport-udp transport-tcp` | Transportes (separados por espacios) a los que se añaden los parámetros de NAT. |

`compose.yaml` publica automáticamente el rango RTP indicado. El rango es
corto a propósito: Docker publica cada puerto por separado y abrir los
10 000 puertos que usa Asterisk por defecto hace el arranque muy lento.

## Cómo está construida la imagen

- **Alpine 3.22 + paquete `asterisk` de Alpine**: nada se compila y el build
  tarda segundos.
- **Build multietapa**: las locuciones en español (con suma SHA-256
  verificada) y la zona horaria `Europe/Madrid` se preparan en una etapa
  intermedia, y solo esos ficheros llegan a la imagen final.
- **Configuración generada al arrancar** (`docker/cda-config`), por capas:
  `docker/asterisk/` (ajustes del contenedor) → `configs/` copiada en la imagen
  → `configs/` montada en `/config`. La última capa prevalece, y los ficheros
  del host no se modifican.
- **Seguridad**: Asterisk se ejecuta como el usuario `asterisk` (no root), sin
  capacidades de Linux (`cap_drop: ALL`) y con `no-new-privileges`.
- **Log y salud**: el log sale por la salida estándar (`docker compose logs`) y
  un healthcheck ejecuta `asterisk -rx "core show uptime"` cada 30 s.

## Solución de problemas

| Síntoma                                             | Causa probable                                                                                                         |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| El móvil no se registra                             | IP del servidor errónea, o el cortafuegos bloquea 5060 UDP/TCP (en Windows, permite Docker Desktop en redes privadas). |
| La llamada conecta pero no hay audio                | Falta `EXTERNAL_IP` o no es la IP del host en la wifi; o el rango RTP no está publicado.                               |
| Audio en un solo sentido                            | `EXTERNAL_IP` apunta a otra interfaz (VPN, adaptador virtual de VirtualBox/WSL…).                                      |
| Los cambios de `configs/` no se aplican             | Ejecuta `cda-recargar`; para `modules.conf` o el transporte, `docker compose restart`.                                 |
| Ver qué configuración se ha generado                | `docker compose exec asterisk cat /etc/asterisk/pjsip.conf`                                                            |
| En el log: `no local system nameservers configured` | Aviso inofensivo por el DNS de Docker; no afecta a las llamadas.                                                       |
