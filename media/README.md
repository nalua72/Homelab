# Media Stack

Stack multimedia del homelab, gestionado mediante Docker Compose.

Permite descargar, organizar y reproducir películas y series. Las aplicaciones de gestión y descarga comparten la conexión de red de Gluetun, que utiliza ProtonVPN. Jellyfin mantiene su propia conexión de red y publica su servicio en la LAN.

## 1. Servicios

| Servicio | Imagen | Función |
|---|---|---|
| Gluetun | `qmcgaw/gluetun:latest` | Cliente VPN de ProtonVPN |
| qBittorrent | `linuxserver/qbittorrent:latest` | Cliente de descargas |
| Prowlarr | `linuxserver/prowlarr:latest` | Gestión de indexadores |
| FlareSolverr | `ghcr.io/flaresolverr/flaresolverr:latest` | Resolución de desafíos anti-bot para indexadores compatibles |
| Sonarr | `linuxserver/sonarr:latest` | Gestión de series |
| Radarr | `linuxserver/radarr:latest` | Gestión de películas |
| Jellyfin | `linuxserver/jellyfin:latest` | Servidor multimedia |

## 2. Arquitectura de red

El stack utiliza dos configuraciones de red diferenciadas.

### 2.1. Aplicaciones que utilizan Gluetun

Los siguientes servicios comparten el espacio de red del contenedor Gluetun:

- qBittorrent
- Prowlarr
- FlareSolverr
- Sonarr
- Radarr

La configuración se realiza mediante:

```yaml
network_mode: service:gluetun
```

Esto significa que estas aplicaciones no tienen una interfaz de red independiente dentro de Docker. Utilizan la conectividad y las reglas de firewall del contenedor Gluetun.

Gluetun establece la conexión con ProtonVPN mediante OpenVPN.

Los puertos publicados en el host para las interfaces web son:

| Aplicación | Puerto |
|---|---:|
| qBittorrent | 8080 |
| Sonarr | 8989 |
| Radarr | 7878 |
| Prowlarr | 9696 |

FlareSolverr escucha en el puerto `8191` dentro del espacio de red compartido. Ese puerto no está publicado en el host; Prowlarr puede acceder mediante `http://localhost:8191`.

### 2.2. Jellyfin

Jellyfin mantiene una configuración de red independiente de Gluetun.

Publica el puerto:

- TCP 8096.

El montaje de la biblioteca multimedia utiliza propagación `rslave`:

```yaml
- /srv/homelab/media:/media:rslave
```

Esta opción permite propagar al contenedor determinados montajes realizados posteriormente bajo el directorio del host.

**Importante:** no modificar la relación de red de qBittorrent, Prowlarr, Sonarr y Radarr con Gluetun sin revisar previamente las implicaciones de seguridad y conectividad.

## 3. Directorios persistentes

Los datos de las aplicaciones se almacenan fuera del repositorio, bajo `/srv/homelab`.

| Directorio del host | Montaje en contenedor | Uso |
|---|---|---|
| `/srv/homelab/gluetun` | `/gluetun` | Configuración y datos de Gluetun |
| `/srv/homelab/qbittorrent/config` | `/config` | Configuración de qBittorrent |
| `/srv/homelab/prowlarr/config` | `/config` | Configuración de Prowlarr |
| `/srv/homelab/sonarr/config` | `/config` | Configuración de Sonarr |
| `/srv/homelab/radarr/config` | `/config` | Configuración de Radarr |
| `/srv/homelab/jellyfin/config` | `/config` | Configuración de Jellyfin |
| `/srv/homelab/jellyfin/cache` | `/cache` | Caché de Jellyfin |
| `/srv/homelab/downloads` | `/downloads` | Descargas |
| `/srv/homelab/media/series` | `/series` | Biblioteca de series |
| `/srv/homelab/media/movies` | `/movies` | Biblioteca de películas |
| `/srv/homelab/media` | `/media` | Biblioteca de Jellyfin |

No almacenar estos datos dentro del repositorio Git. Son datos persistentes y deben conservarse aunque se sustituya o reorganice el archivo Compose.

## 4. Variables de entorno

El archivo `.env` se encuentra en la raíz del repositorio y no debe versionarse.

Variables utilizadas por el stack:

| Variable | Finalidad |
|---|---|
| `OPENVPN_USER` | Usuario de ProtonVPN |
| `OPENVPN_PASSWORD` | Contraseña de ProtonVPN |
| `VPN_COUNTRY` | País al que conectarse |
| `TZ` | Zona horaria |
| `PUID` | UID de los procesos de LinuxServer |
| `PGID` | GID de los procesos de LinuxServer |

Ejemplo orientativo de las variables, sin credenciales reales:

```dotenv
OPENVPN_USER=usuario_protonvpn
OPENVPN_PASSWORD=contraseña_protonvpn
VPN_COUNTRY=Netherlands
TZ=Europe/Madrid
PUID=1001
PGID=1001
```

Los valores reales deben mantenerse exclusivamente en el `.env` local de cada entorno.

**Importante para los despliegues:**

En producción, el archivo `.env` se encuentra en `/home/jose/Homelab/.env` y contiene las credenciales y valores propios del servidor Debian.

Este archivo debe mantenerse exclusivamente en producción. No debe sobrescribirse ni sustituirse durante las transferencias desde `devtop` mediante SSH o `rsync`.

Cada entorno debe conservar su propio archivo `.env`.

## 5. Acceso a las aplicaciones

Los puertos publicados en el host permiten acceder a las interfaces web desde la LAN.

Si el servidor tiene la dirección `192.168.1.36`:

| Aplicación | URL |
|---|---|
| Jellyfin | `http://192.168.1.36:8096` |
| qBittorrent | `http://192.168.1.36:8080` |
| Sonarr | `http://192.168.1.36:8989` |
| Radarr | `http://192.168.1.36:7878` |
| Prowlarr | `http://192.168.1.36:9696` |

Las credenciales de acceso se configuran en cada aplicación. No asumir usuarios ni contraseñas predeterminados.

No publicar estos paneles de administración directamente en Internet.

## 6. Integración de las aplicaciones

### 6.1. Prowlarr con Sonarr y Radarr

Prowlarr centraliza la gestión de indexadores.

Sonarr y Radarr pueden utilizar Prowlarr para realizar búsquedas mediante sus integraciones compatibles.

Cuando las aplicaciones se comunican dentro del mismo espacio de red compartido por Gluetun, la dirección de Prowlarr puede utilizar el nombre de servicio:

```text
http://localhost:9696
```

La dirección y el puerto deben configurarse de acuerdo con la integración utilizada y comprobarse mediante la prueba de conexión de cada aplicación.

Para los indexadores que necesiten FlareSolverr, configurar en Prowlarr la URL del proxy como `http://localhost:8191`. FlareSolverr comparte el espacio de red de Gluetun con Prowlarr.

### 6.2. qBittorrent

qBittorrent recibe las tareas de descarga y utiliza el directorio `/downloads`.

Sonarr y Radarr acceden al mismo directorio del host mediante sus respectivos montajes.

### 6.3. Sonarr y Radarr

- Sonarr organiza las series en `/series`.
- Radarr organiza las películas en `/movies`.

Estos directorios corresponden a subdirectorios de `/srv/homelab/media` en el host.

### 6.4. Jellyfin

Jellyfin utiliza `/media` para acceder a las bibliotecas multimedia.

Las bibliotecas deben configurarse desde la interfaz de administración de Jellyfin, apuntando a las rutas correspondientes dentro del contenedor.

## 7. Operaciones habituales

Ejecutar los comandos desde la raíz del repositorio.

### Validar la configuración

```bash
docker compose --env-file .env -f media/compose.yaml config --quiet
```

### Consultar el estado

```bash
docker compose --env-file .env -f media/compose.yaml ps
```

### Consultar logs

```bash
docker compose --env-file .env -f media/compose.yaml logs -f
```

Para consultar un servicio concreto:

```bash
docker compose --env-file .env -f media/compose.yaml logs -f jellyfin
```

### Arrancar o aplicar cambios

```bash
docker compose --env-file .env -f media/compose.yaml up -d
```

### Detener el stack

```bash
docker compose --env-file .env -f media/compose.yaml down
```

`down` detiene y elimina los contenedores y la red del proyecto, pero no debe combinarse con opciones de eliminación de volúmenes. Los datos persistentes del host se mantienen.

## 8. Mantenimiento y seguridad

- Mantener Gluetun como punto de salida de red de qBittorrent, Prowlarr, Sonarr y Radarr.
- No conectar directamente a Internet los servicios que comparten la red de Gluetun.
- No modificar los puertos publicados sin revisar la configuración de firewall de Gluetun.
- No incluir credenciales de ProtonVPN en Git.
- Realizar copias de seguridad de las configuraciones persistentes antes de actualizaciones o cambios importantes.
- No actualizar imágenes automáticamente como parte de una reorganización del repositorio.
- Comprobar Jellyfin y las aplicaciones de gestión después de cualquier cambio en el stack.

## 9. Actualizaciones

Las imágenes utilizan actualmente la etiqueta `latest`.

Antes de actualizar:

1. Revisar los cambios de las imágenes.
2. Realizar copia de seguridad de las configuraciones persistentes.
3. Validar el archivo Compose.
4. Descargar las imágenes nuevas de forma planificada.
5. Aplicar el cambio únicamente al stack Media.
6. Comprobar el estado y funcionamiento de las aplicaciones.

Comandos para una actualización planificada:

```bash
docker compose --env-file .env -f media/compose.yaml pull
docker compose --env-file .env -f media/compose.yaml up -d
docker compose --env-file .env -f media/compose.yaml ps
```

No realizar estas operaciones como parte de una simple modificación documental.
