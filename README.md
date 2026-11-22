# Homelab

Repositorio de configuración y documentación de los servicios que forman el homelab doméstico.

El proyecto utiliza Docker Compose para gestionar aplicaciones independientes. Los archivos fuente y la documentación se mantienen en Git y GitHub desde la máquina de desarrollo. Los servicios se despliegan en el servidor Debian de producción.

## 1. Infraestructura

| Máquina | Función |
|---|---|
| `devtop` | Desarrollo, edición de configuraciones y control de versiones |
| `debian-media` | Servidor de producción y ejecución de contenedores Docker |

El servidor de producción utiliza almacenamiento persistente separado de los archivos de configuración del repositorio.

- Archivos de despliegue: `/home/jose/Homelab`
- Datos persistentes: `/srv/homelab`

## 2. Aplicaciones

| Aplicación | Directorio | Descripción |
|---|---|---|
| Media | [`media/`](media/README.md) | Gestión y reproducción de películas y series |
| WireGuard | [`wireguard/`](wireguard/README.md) | Acceso remoto seguro a la LAN doméstica |

Cada aplicación dispone de su propio archivo `compose.yaml` y documentación.

Los stacks son independientes: las operaciones sobre uno no deben afectar al otro.

## 3. Estructura del repositorio

```text
Homelab/
├── README.md
├── .gitignore
├── bootstrap.sh
├── media/
│   ├── README.md
│   └── compose.yaml
└── wireguard/
    ├── README.md
    └── compose.yaml
```

- `README.md`: documentación general.
- `.gitignore`: exclusiones de Git, incluidos los archivos de variables y secretos.
- `bootstrap.sh`: preparación inicial del servidor.
- `media/`: configuración y documentación del stack multimedia.
- `wireguard/`: configuración y documentación del servidor VPN.

## 4. Requisitos

En el servidor de producción:

- Debian.
- Docker Engine.
- Docker Compose V2 o compatible.
- Acceso a los directorios persistentes de `/srv/homelab`.
- Configuración de red y permisos necesarios para cada aplicación.

En la máquina de desarrollo:

- Git.
- Docker Engine y Docker Compose para validar los archivos.
- Acceso al repositorio GitHub.

## 5. Variables de entorno y secretos

El archivo `.env` se mantiene en la raíz del repositorio de trabajo, pero **no se versiona ni se transfiere desde desarrollo a producción**.

El stack Media utiliza variables para configurar, entre otros elementos:

- Credenciales de ProtonVPN.
- País del servidor VPN.
- Zona horaria.
- UID y GID de los procesos de los contenedores.

En producción debe existir su propio `.env`, con los valores correspondientes al servidor.

No incluir en Git:

- Archivos `.env` reales.
- Contraseñas, tokens o credenciales.
- Claves privadas de WireGuard.
- Perfiles WireGuard `.conf`.
- Códigos QR de WireGuard.
- Configuraciones persistentes de las aplicaciones.

Los datos persistentes se mantienen fuera del repositorio, bajo `/srv/homelab`.

## 6. Validación de configuraciones

Los archivos Compose deben validarse antes de desplegar cambios.

Desde la raíz del repositorio:

```bash
# Validar Media utilizando el .env de la raíz
docker compose --env-file .env -f media/compose.yaml config --quiet

# Validar WireGuard
docker compose -f wireguard/compose.yaml config --quiet
```

Una validación correcta no muestra errores y devuelve código de salida `0`.

La validación no crea ni modifica contenedores.

## 7. Operaciones sobre los stacks

Cada aplicación se administra de forma independiente.

### Media

```bash
docker compose --env-file .env -f media/compose.yaml ps
docker compose --env-file .env -f media/compose.yaml logs -f
docker compose --env-file .env -f media/compose.yaml up -d
docker compose --env-file .env -f media/compose.yaml down
```

### WireGuard

```bash
docker compose -f wireguard/compose.yaml ps
docker compose -f wireguard/compose.yaml logs -f
docker compose -f wireguard/compose.yaml up -d
docker compose -f wireguard/compose.yaml down
```

Antes de ejecutar `down`, tener en cuenta que se detendrán los servicios del stack correspondiente. No utilizar opciones que eliminen volúmenes persistentes.

## 8. Flujo de trabajo y despliegue

El desarrollo y el control de versiones se realizan en `devtop`.

Flujo previsto:

1. Modificar los archivos de la aplicación en desarrollo.
2. Validar la configuración Compose.
3. Revisar los cambios con `git diff`.
4. Registrar los cambios mediante un commit.
5. Enviar los cambios a GitHub.
6. Transferir a producción únicamente los archivos necesarios para el despliegue.
7. Validar la configuración en producción.
8. Aplicar los cambios exclusivamente al stack afectado.
9. Comprobar el estado de los contenedores y los servicios.

La transferencia se realizará mediante SSH y `rsync`, evitando copiar archivos `.env`, secretos o datos persistentes.

El procedimiento detallado de despliegue se incorporará cuando terminemos la reorganización del repositorio.

## 9. Preparación inicial del servidor

`bootstrap.sh` contiene las operaciones de preparación inicial del entorno Media:

- Creación del usuario de servicio `media`, si no existe.
- Creación del grupo `docker`, si no existe.
- Preparación de directorios para las aplicaciones multimedia.
- Asignación de propietarios y permisos.
- Creación de una plantilla `.env.example`, si no existe.

El script no prepara WireGuard ni realiza tareas de actualización de aplicaciones.

**Precaución:** el script aplica `chown -R` y `chmod -R` sobre `/srv/homelab`. No debe ejecutarse sobre un servidor existente sin revisar previamente sus efectos, ya que podría modificar los permisos de configuraciones y datos de otros servicios, incluido WireGuard.

Es un script de inicialización, no un mecanismo de actualización o despliegue.

## 10. Principios de mantenimiento

- Mantener los stacks independientes.
- No modificar datos persistentes durante una reorganización del repositorio.
- No almacenar secretos en Git.
- Validar Compose antes de desplegar.
- No actualizar imágenes ni cambiar versiones sin una decisión expresa.
- Realizar copias de seguridad antes de modificar configuraciones críticas.
- Aplicar los cambios únicamente al servicio afectado.
