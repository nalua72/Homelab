# WireGuard

Servidor VPN WireGuard ejecutado en Docker sobre Debian.

Permite acceder de forma remota y segura a la LAN doméstica mediante un túnel cifrado. La configuración utiliza *split tunneling*: únicamente el tráfico destinado a la LAN doméstica y a la dirección VPN del servidor circula por WireGuard. El resto del tráfico de Internet continúa utilizando la conexión habitual del dispositivo cliente.

Esta documentación describe la instalación desplegada y verificada en noviembre de 2026.

## 1. Arquitectura

WireGuard funciona como un stack Docker Compose independiente del stack Media.

Utiliza una red bridge propia y no comparte el espacio de red de Gluetun.

| Componente | Función |
|---|---|
| WireGuard | VPN de entrada para acceder remotamente a la LAN |
| Gluetun | VPN de salida utilizada por determinadas aplicaciones multimedia |
| Docker bridge | Red independiente para el contenedor WireGuard |
| Debian | Sistema anfitrión que ejecuta Docker |

**Importante:** WireGuard y Gluetun son servicios VPN diferentes. No modificar ni reiniciar el stack Media para administrar WireGuard.

## 2. Direccionamiento

Valores correspondientes a la instalación actual:

| Elemento | Dirección |
|---|---|
| Router doméstico | `192.168.1.1` |
| LAN doméstica | `192.168.1.0/24` |
| Servidor Debian | `192.168.1.36` |
| Interfaz de red del servidor | `wlp2s0` |
| Red Docker de Media | `172.18.0.0/16` |
| Gateway de la red Docker de WireGuard | `172.19.0.1` |
| Red Docker de WireGuard | `172.19.0.0/16` |
| Contenedor WireGuard | `172.19.0.2` |
| Red VPN | `10.13.13.0/24` |
| Dirección VPN del servidor | `10.13.13.1` |
| Puerto de escucha | UDP `51820` |

La dirección interna del contenedor puede cambiar. No debe utilizarse como endpoint público de los clientes.

## 3. Clientes y peers

Cada dispositivo dispone de un peer independiente, con su propia identidad criptográfica y dirección VPN.

Inventario inicial:

| Dispositivo | Peer | Dirección VPN |
|---|---|---|
| Portátil Debian/Linux | `portatillinux` | `10.13.13.2` |
| MacBook | `mac` | `10.13.13.3` |
| Android | `android` | `10.13.13.4` |
| iPad 1 | `ipad1` | `10.13.13.5` |
| iPad 2 | `ipad2` | `10.13.13.6` |

No reutilizar un perfil en varios dispositivos. Cada dispositivo debe tener sus propias claves y dirección.

Al añadir nuevos clientes, asignar un nombre único y una dirección VPN que no esté utilizada.

## 4. Configuración de Docker

### 4.1. Imagen y servicio

- Imagen: `lscr.io/linuxserver/wireguard:latest`
- Nombre del contenedor: `wireguard`
- Red: bridge independiente.
- Capacidad: `NET_ADMIN`.
- Puerto publicado: `51820/udp`.
- Política de reinicio: `unless-stopped`.

### 4.2. Variables de entorno

La configuración desplegada utiliza:

| Variable | Valor o finalidad |
|---|---|
| `PUID` | `1001` |
| `PGID` | `1001` |
| `TZ` | `Europe/Madrid` |
| `SERVERURL` | `auto` |
| `SERVERPORT` | `51820` |
| `PEERS` | `portatillinux,mac,android,ipad1,ipad2` |
| `PEERDNS` | `192.168.1.1` |
| `INTERNAL_SUBNET` | `10.13.13.0` |
| `ALLOWEDIPS` | `192.168.1.0/24,10.13.13.1/32` |
| `LOG_CONFS` | `false` |

Los perfiles de cliente que se probaron correctamente utilizan DNS `1.1.1.1`. Aunque `PEERDNS` en el Compose conserva `192.168.1.1`, los perfiles se ajustaron tras detectar problemas de resolución DNS en Android desde redes externas.

No cambiar el DNS de los perfiles sin comprobar previamente el comportamiento de los clientes.

### 4.3. Persistencia

Archivo Compose:

```text
/home/jose/Homelab/wireguard/compose.yaml
```

Directorio persistente:

```text
/srv/homelab/wireguard/config
```

El directorio persistente contiene la configuración del servidor, claves, peers y perfiles de los clientes.

En el servidor actual pertenece al usuario de servicio `media` (UID/GID 1001) y utiliza permisos restrictivos.

No eliminar, recrear ni vaciar este directorio para modificar el Compose o añadir clientes.

## 5. Configuración del router

Para permitir conexiones desde redes externas se necesita una redirección de puerto en el router doméstico.

| Parámetro | Valor |
|---|---|
| Protocolo | UDP |
| Puerto externo | `51820` |
| Dirección IP de destino | `192.168.1.36` |
| Puerto interno | `51820` |

La dirección `192.168.1.36` debe mantenerse estable mediante una reserva DHCP.

La conexión doméstica necesita una IPv4 pública alcanzable. Si el operador utiliza CG-NAT, la redirección convencional puede no funcionar.

Si la dirección pública cambia, utilizar DDNS y comprobar que los perfiles de cliente contienen el endpoint actualizado.

No abrir a Internet los paneles de administración de Jellyfin, qBittorrent, Sonarr, Radarr o Prowlarr. Para el acceso VPN, el puerto entrante requerido es UDP 51820.

## 6. Funcionamiento del túnel

La configuración es de tipo *split tunneling*.

Los perfiles utilizan:

```ini
AllowedIPs = 192.168.1.0/24,10.13.13.1/32
```

Esto permite encaminar por WireGuard:

- El tráfico destinado a la LAN doméstica `192.168.1.0/24`.
- El tráfico destinado a la dirección VPN del servidor `10.13.13.1`.

No se utiliza `0.0.0.0/0`, por lo que la navegación general por Internet no se envía a través del túnel.

Si la red local desde la que se conecta un cliente utiliza también `192.168.1.0/24`, puede producirse un solapamiento de rutas. Debe comprobarse este aspecto al diagnosticar problemas de acceso.

## 7. Operaciones habituales

Ejecutar los comandos en el servidor Debian desde:

```bash
cd /home/jose/Homelab
```

### Validar la configuración

```bash
docker compose -f wireguard/compose.yaml config --quiet
```

### Consultar el estado

```bash
docker compose -f wireguard/compose.yaml ps
```

### Consultar logs

```bash
docker compose -f wireguard/compose.yaml logs -f
```

Para consultar las últimas líneas:

```bash
docker logs --tail 100 wireguard
```

### Consultar el estado de WireGuard

```bash
docker exec wireguard wg show
```

Este comando permite consultar los peers, los últimos handshakes y los contadores de transferencia.

### Consultar la interfaz VPN

```bash
docker exec wireguard ip address show wg0
```

No publicar salidas completas de diagnóstico si contienen información operativa sensible.

### Aplicar cambios o arrancar el servicio

```bash
docker compose -f wireguard/compose.yaml up -d
```

### Detener el servicio

```bash
docker compose -f wireguard/compose.yaml down
```

Detener WireGuard interrumpe el acceso VPN remoto. No utilizar opciones de eliminación de volúmenes ni borrar el directorio persistente.

## 8. Añadir un dispositivo nuevo

Procedimiento general:

1. Elegir un nombre de peer único.
2. Reservar una dirección libre de la red `10.13.13.0/24`.
3. Crear el peer mediante el procedimiento soportado por la imagen LinuxServer y la versión instalada.
4. Verificar que se han generado los archivos del dispositivo.
5. Comprobar la dirección VPN, DNS, endpoint y `AllowedIPs` del perfil.
6. Transferir el perfil o QR de forma segura al dispositivo autorizado.
7. Importar el perfil y probar la conexión desde una red externa.

Antes de modificar `PEERS` o recrear el servicio, realizar una copia de seguridad de `/srv/homelab/wireguard/config`.

No borrar la configuración persistente ni regenerar los peers existentes al añadir un dispositivo.

## 9. Seguridad y copias de seguridad

La configuración persistente contiene información sensible.

No incluir en Git ni en la documentación:

- Claves privadas.
- Claves `PresharedKey`.
- Archivos de configuración `.conf` de los clientes.
- Códigos QR.
- Copias de seguridad sin cifrar.

Un perfil de cliente debe tratarse como una contraseña: quien lo obtiene puede autenticarse como ese dispositivo.

### Copias de seguridad

Antes de actualizar la imagen, cambiar peers o modificar la configuración:

1. Realizar una copia consistente de `/srv/homelab/wireguard/config`.
2. Guardarla cifrada y con acceso restringido.
3. No almacenarla en el repositorio Git.
4. Comprobar periódicamente que puede recuperarse.

### Revocación de un dispositivo

Si se pierde un dispositivo o deja de estar autorizado:

1. Revocar el peer en el servidor utilizando el procedimiento soportado por la imagen y la versión instalada.
2. Comprobar que deja de estar autorizado.
3. Verificar que los demás dispositivos siguen conectando.

Borrar únicamente el archivo del dispositivo perdido no es suficiente: la clave pública del peer debe dejar de estar autorizada en el servidor.

## 10. Actualización del contenedor

La imagen utiliza actualmente la etiqueta `latest`.

Antes de actualizar:

1. Revisar los cambios de la imagen.
2. Realizar una copia de seguridad de `/srv/homelab/wireguard/config`.
3. Validar el Compose.
4. Descargar y aplicar la nueva imagen.
5. Comprobar el estado del contenedor y los peers.
6. Probar al menos un cliente.

Comandos:

```bash
cd /home/jose/Homelab

docker compose -f wireguard/compose.yaml config --quiet
docker compose -f wireguard/compose.yaml pull
docker compose -f wireguard/compose.yaml up -d
docker compose -f wireguard/compose.yaml ps
docker exec wireguard wg show
```

No actualizar WireGuard como consecuencia de cambios en el stack Media.

## 11. Diagnóstico

Comprobaciones útiles en el servidor:

```bash
# Direcciones de red
ip -br address

# Tabla de rutas
ip route

# Redes Docker
docker network ls

# Red Docker de WireGuard
docker network inspect wireguard_default

# Puerto UDP
sudo ss -lunp | grep ':51820'

# Estado del forwarding IPv4
sysctl net.ipv4.ip_forward

# Módulo WireGuard
lsmod | grep wireguard
```

En caso de problemas:

- Comprobar que el contenedor está activo.
- Comprobar que el puerto UDP 51820 está publicado.
- Revisar el último handshake con `wg show`.
- Comprobar que el endpoint público o DDNS es correcto.
- Revisar las rutas del cliente y el valor de `AllowedIPs`.
- Comprobar el forwarding IPv4 del servidor.
- Inspeccionar las reglas de firewall y NAT antes de realizar cambios.

**Precaución:** no desactivar el firewall, no vaciar reglas `iptables` o `nftables`, no cambiar globalmente la política `FORWARD` a `ACCEPT` y no modificar directamente cadenas gestionadas por Docker. Capturar primero el estado de la red y diseñar cualquier cambio de forma acotada y reversible.

## 12. Comprobaciones después de un reinicio

Después de reiniciar el contenedor o el servidor Debian:

1. Comprobar `docker compose ps`.
2. Ejecutar `docker exec wireguard wg show`.
3. Verificar que los peers siguen configurados.
4. Probar una conexión desde un dispositivo autorizado.
5. Comprobar el acceso a un recurso de la LAN.
6. Verificar que Jellyfin y el resto del stack Media continúan funcionando.

La configuración persistente debe conservar las identidades y los perfiles existentes.

## 13. Referencia operativa

La configuración documentada corresponde al despliegue verificado el 21 de noviembre de 2026.

Los valores de direccionamiento, nombres de interfaz, rutas y clientes son específicos de este homelab. Antes de reutilizar estos procedimientos en otro servidor, comprobar y adaptar esos valores.