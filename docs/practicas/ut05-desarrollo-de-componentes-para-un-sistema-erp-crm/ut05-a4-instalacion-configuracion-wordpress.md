# UT05-A4 · Instalación y configuración de WordPress con Docker Compose

<a class="md-button md-button--primary" href="ut05-a4-instalacion-configuracion-wordpress.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje

**RA:** Desarrolla componentes para un sistema ERP-CRM analizando y utilizando el lenguaje de programación incorporado.

### Contenido

1. Introducción.
2. La arquitectura conceptual: front-office frente a back-office.
3. La pila tecnológica del front-office: WordPress (y, más adelante, WooCommerce).
4. Despliegue de la pila con contenedores: Docker, Docker Compose, imágenes, redes y volúmenes.
5. Configuración inicial de WordPress desde el panel de administración.

### Criterios de evaluación

| CE | Enunciado | Cómo se trabaja en esta práctica |
|---|---|---|
| a) | Se han reconocido las sentencias del lenguaje propio del sistema ERP-CRM. | Lectura e interpretación de las directivas de `docker-compose.yml`, `.env` y de configuración de Apache. |
| b) | Se han utilizado los elementos de programación del lenguaje para crear componentes de manipulación de datos y extracción de información. | Uso de variables de entorno, volúmenes con nombre y consultas de comprobación a la base de datos. |
| c) | Se han modificado componentes software para añadir nuevas funcionalidades al sistema. | Ajuste del `docker-compose.yml` (versiones fijadas, *healthcheck*, configuración extra de Apache) y de los ajustes de WordPress. |
| d) | Se han integrado los nuevos componentes software en el sistema ERP-CRM. | Integración de los servicios `db` y `wordpress` en una red común; páginas, usuarios, plugins y traducciones dentro de WordPress. |
| e) | Se ha verificado el correcto funcionamiento de los componentes creados. | Pruebas de persistencia, de *loopback* y de *Salud del sitio*. |
| f) | Se han documentado todos los componentes creados o modificados. | Informe PDF con capturas y explicación propia de cada fichero. |
| g) | Se ha analizado la arquitectura del ERP-CRM. | Análisis de la arquitectura contenedor web + contenedor de BBDD + volúmenes, y de la separación front-office / back-office. |

## 2. Agrupamiento

Individual.

## 3. Contexto

Una pequeña empresa quiere abrir su tienda online. Antes de instalar WooCommerce, el departamento de sistemas te pide montar en tu equipo un **entorno de desarrollo reproducible** con WordPress y MySQL usando contenedores. El entorno tiene que poder arrancarse y pararse con un solo comando, conservar los datos aunque se borren los contenedores y quedar configurado de forma profesional (idioma, URLs amigables, portada, usuarios, comentarios…) para que el equipo de contenidos empiece a trabajar.

## 4. Objetivo de la actividad

- Desplegar WordPress + MySQL con **Docker Compose**, con persistencia de datos mediante **volúmenes**, accesible desde Chrome en `http://localhost:8090`.
- Elegir versiones de imágenes **compatibles entre sí** y justificar la elección.
- Entender y explicar **cada línea** de los ficheros de configuración.
- Realizar la **configuración inicial** de WordPress y verificar su estado con la herramienta *Salud del sitio*.

## 5. Enunciado de la actividad

> **Antes de empezar.** Esta guía se ha probado el 12/12/2026 con **WordPress 7.2**, **PHP 8.3**, **Apache 2.4** y **MySQL 8.4 LTS**, sobre Linux con Docker Engine y Docker Compose v2. Si cuando hagas la práctica hay versiones más nuevas, el procedimiento es el mismo; anota en tu informe las versiones que uses realmente.

### Parte 1 · Instalación de WordPress con Docker Compose

#### Paso 1.1 · Comprobar que Docker y Docker Compose están instalados

Abre una terminal y ejecuta:

```bash
docker --version
docker compose version
```

- `docker --version` muestra la versión del motor de Docker.
- `docker compose version` muestra la versión del plugin **Compose** (por ejemplo `Docker Compose version v5.0.1`). Vale cualquier versión **v2 o superior** (v2, v3, v5…): todas son el plugin moderno. Fíjate en que se escribe `docker compose` (con espacio). El antiguo `docker-compose` (con guion, v1) está obsoleto y no se usa en esta práctica.

Si alguno de los dos comandos falla, instala Docker siguiendo la documentación oficial de tu sistema operativo (en Windows y macOS, Docker Desktop ya incluye Compose).

Comprueba también que el puerto 8090 está libre (en Linux):

```bash
ss -ltn | grep 8090
```

- Si no aparece nada, el puerto está libre. Si aparece una línea, otro programa lo está usando y tendrás que elegir otro puerto (y cambiarlo en todos los ficheros donde aparezca `8090`).

#### Paso 1.2 · Comprobar la compatibilidad de versiones

Antes de escribir el `.yml` hay que decidir qué imágenes usar. Requisitos de WordPress 7.2 (están en el propio código, en `wp-includes/version.php`, y en la página *Requirements* de wordpress.org):

| Componente | Mínimo que exige WordPress 7.2 | Recomendado | Imagen elegida |
|---|---|---|---|
| PHP | 7.4 | 8.3 | `wordpress:7.2-php8.3-apache` (trae PHP 8.3.x y Apache 2.4) |
| MySQL | 5.5.5 | **8.4 o superior** | `mysql:8.4` (rama LTS de MySQL) |

Decisiones justificadas:

- **No usamos `wordpress:latest`**: la etiqueta `latest` cambia sin avisar y un `docker compose pull` puede subirte de versión mayor de golpe. Fijar `7.2-php8.3-apache` hace que el entorno sea **reproducible**: el profesor y todo el grupo tienen exactamente lo mismo.
- **No usamos `mysql:8.0`**: la rama 8.0 de MySQL terminó su soporte en abril de 2026. Además, WordPress 7.2 la marca como *"Servidor SQL obsoleto"* en *Salud del sitio* y recomienda la 8.4. `mysql:8.4` es la versión LTS (soporte largo) y es totalmente compatible con la extensión `mysqli` que usa WordPress.

Puedes comprobar que una etiqueta existe en Docker Hub sin descargarla:

```bash
docker manifest inspect wordpress:7.2-php8.3-apache > /dev/null && echo "existe"
docker manifest inspect mysql:8.4 > /dev/null && echo "existe"
```

- `docker manifest inspect` consulta el registro y devuelve la descripción de la imagen.
- `> /dev/null` descarta esa salida (es muy larga).
- `&& echo "existe"` solo se ejecuta si el comando anterior tuvo éxito.

#### Paso 1.3 · Crear la carpeta del proyecto

```bash
mkdir -p ~/wordpress-docker/apache
cd ~/wordpress-docker
```

- `mkdir -p` crea la carpeta `wordpress-docker` y, dentro, `apache`. La opción `-p` crea las carpetas intermedias y no da error si ya existen.
- `cd` entra en la carpeta del proyecto. **Todos los comandos `docker compose` se ejecutan desde aquí**, porque Compose busca el `docker-compose.yml` y el `.env` en la carpeta actual.

La estructura final será:

```text
wordpress-docker/
├── .env
├── docker-compose.yml
└── apache/
    └── listen-8090.conf
```

#### Paso 1.4 · Crear el fichero `.env` (credenciales)

Crea el fichero `.env` con este contenido (cambia las contraseñas por otras tuyas):

```dotenv
MYSQL_ROOT_PASSWORD=CambiaEstaRoot_2026
MYSQL_DATABASE=wordpress
MYSQL_USER=wp_user
MYSQL_PASSWORD=CambiaEstaWp_2026
```

Explicación línea a línea:

| Línea | Qué hace |
|---|---|
| `MYSQL_ROOT_PASSWORD=...` | Contraseña del superusuario `root` de MySQL. Solo se usa la primera vez que se crea la base de datos. |
| `MYSQL_DATABASE=wordpress` | Nombre de la base de datos que MySQL creará automáticamente al arrancar por primera vez. |
| `MYSQL_USER=wp_user` | Usuario de MySQL que usará WordPress (no usamos `root`: **principio de mínimo privilegio**). |
| `MYSQL_PASSWORD=...` | Contraseña de ese usuario. |

¿Por qué un `.env`? Docker Compose lee automáticamente el fichero `.env` de la carpeta del proyecto y sustituye cada `${VARIABLE}` del `.yml` por su valor. Así **las contraseñas no están escritas en el `.yml`**, que es el fichero que se comparte o se sube a un repositorio. Si usas Git, añade `.env` a `.gitignore`.

> **Importante:** las variables `MYSQL_*` solo tienen efecto la **primera vez**, cuando el volumen de datos está vacío. Si después cambias una contraseña en el `.env`, MySQL no la cambia; tendrías que borrar el volumen (perdiendo los datos) o cambiarla con SQL.

#### Paso 1.5 · Crear el fichero `apache/listen-8090.conf`

Crea el fichero `apache/listen-8090.conf` con una sola línea:

```apache
Listen 8090
```

- `Listen 8090` indica a Apache que, además del puerto 80, escuche también en el puerto 8090 **dentro del contenedor**.

¿Para qué sirve? WordPress guarda su dirección como `http://localhost:8090`. Para algunas tareas internas (tareas programadas *WP-Cron*, comprobaciones de la API REST, el editor de temas…) WordPress se hace peticiones **a sí mismo** a esa dirección (peticiones *loopback*). Pero dentro del contenedor `localhost` es el propio contenedor, donde Apache solo escucha en el 80, así que la petición falla. En nuestras pruebas, sin este fichero, *Salud del sitio* mostró dos errores críticos:

- *"La API REST ha encontrado un error"* — `cURL error 7: Failed to connect to localhost port 8090`.
- *"Tu sitio no ha podido realizar una solicitud de loopback."*

Con esta línea, Apache también responde en el 8090 interno y ambos errores desaparecen.

#### Paso 1.6 · Crear el fichero `docker-compose.yml`

```yaml
name: wordpress-docker

services:
  db:
    image: mysql:8.4
    container_name: wordpress_db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wp_network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  wordpress:
    image: wordpress:7.2-php8.3-apache
    container_name: wordpress_app
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8090:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_NAME: ${MYSQL_DATABASE}
      WORDPRESS_DB_USER: ${MYSQL_USER}
      WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - wp_data:/var/www/html
      - ./apache/listen-8090.conf:/etc/apache2/conf-enabled/listen-8090.conf:ro
    networks:
      - wp_network

volumes:
  db_data:
  wp_data:

networks:
  wp_network:
```

Explicación línea a línea:

| Línea | Explicación |
|---|---|
| `name: wordpress-docker` | Nombre del proyecto Compose. Se usa como prefijo de volúmenes y redes (`wordpress-docker_db_data`…). Sin esta línea se usaría el nombre de la carpeta. |
| `services:` | Abre la lista de servicios (contenedores) que forman la aplicación. |
| `db:` | Nombre del servicio de base de datos. **Este nombre es también su nombre de host dentro de la red**: WordPress lo encontrará como `db`. |
| `image: mysql:8.4` | Imagen oficial de MySQL, rama 8.4 LTS (ver paso 1.2). |
| `container_name: wordpress_db` | Nombre fijo del contenedor, para usarlo en comandos como `docker exec wordpress_db ...`. |
| `restart: unless-stopped` | Si el contenedor se cae o se reinicia el equipo, Docker lo vuelve a arrancar, salvo que lo hayas parado tú a mano. |
| `environment:` | Variables de entorno que recibe el contenedor. |
| `MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}` | Valor tomado del `.env`. Contraseña de `root`. |
| `MYSQL_DATABASE: ${MYSQL_DATABASE}` | Base de datos que se crea al inicializar. |
| `MYSQL_USER: ${MYSQL_USER}` | Usuario que se crea al inicializar, con todos los permisos solo sobre esa base de datos. |
| `MYSQL_PASSWORD: ${MYSQL_PASSWORD}` | Contraseña de ese usuario. |
| `volumes:` | Lista de montajes del servicio. |
| `- db_data:/var/lib/mysql` | Monta el **volumen con nombre** `db_data` en la carpeta donde MySQL guarda sus ficheros. Así los datos viven fuera del contenedor: aunque lo borres, la base de datos se conserva. |
| `networks:` / `- wp_network` | Conecta el servicio a la red privada `wp_network`. |
| `healthcheck:` | Define cómo sabe Docker si MySQL está **realmente listo** (no solo arrancado). |
| `test: ["CMD", "mysqladmin", "ping", ...]` | Ejecuta `mysqladmin ping` dentro del contenedor; si responde, el servicio está *healthy*. `-h 127.0.0.1` obliga a conectar por red (TCP) y no por el *socket* local: la primera vez, MySQL arranca un servidor **temporal** sin red para crear la base de datos y el usuario, y con `-h localhost` (que usa el *socket*) el *ping* ya respondería con ese servidor temporal, antes de que MySQL esté listo de verdad. `-p${MYSQL_ROOT_PASSWORD}` pasa la contraseña de root (va pegada a `-p`, sin espacio). |
| `interval: 10s` | Repite la comprobación cada 10 segundos. |
| `timeout: 5s` | Si la comprobación tarda más de 5 s, cuenta como fallo. |
| `retries: 10` | Tras 10 fallos seguidos, el contenedor se marca como *unhealthy*. |
| `start_period: 30s` | Durante los primeros 30 s los fallos no cuentan (la primera inicialización de MySQL tarda). |
| `wordpress:` | Nombre del servicio web. |
| `image: wordpress:7.2-php8.3-apache` | Imagen oficial de WordPress 7.2 con PHP 8.3 y servidor Apache, versión fijada (ver paso 1.2). |
| `container_name: wordpress_app` | Nombre fijo del contenedor web. |
| `restart: unless-stopped` | Igual que en `db`. |
| `depends_on:` | Orden de arranque entre servicios. |
| `db:` / `condition: service_healthy` | WordPress **no arranca hasta que el *healthcheck* de `db` diga que MySQL está listo**. Con un `depends_on` simple solo se espera a que el contenedor se cree, y WordPress podría intentar conectar antes de tiempo (error *"Error establishing a database connection"*). |
| `ports:` | Publicación de puertos del contenedor en tu equipo. |
| `- "8090:80"` | Formato `PUERTO_EQUIPO:PUERTO_CONTENEDOR`. Lo que llegue a `localhost:8090` en tu equipo se envía al puerto 80 del contenedor, donde escucha Apache. Va entre comillas para que YAML no lo interprete como otro tipo de dato. |
| `environment:` | Variables que la imagen de WordPress usa para generar `wp-config.php` automáticamente. |
| `WORDPRESS_DB_HOST: db:3306` | Servidor de BBDD: el host `db` (nombre del servicio) en el puerto 3306 de MySQL. Funciona gracias al **DNS interno** de la red de Docker. |
| `WORDPRESS_DB_NAME: ${MYSQL_DATABASE}` | Base de datos que usará WordPress (la misma que crea MySQL). |
| `WORDPRESS_DB_USER: ${MYSQL_USER}` | Usuario de BBDD de WordPress. |
| `WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}` | Su contraseña. |
| `- wp_data:/var/www/html` | Volumen con nombre para todo el código de WordPress: núcleo, `wp-config.php`, temas, plugins y **medios subidos** (`wp-content/uploads`). |
| `- ./apache/listen-8090.conf:/etc/apache2/conf-enabled/listen-8090.conf:ro` | **Montaje de un fichero** (*bind mount*) de tu equipo dentro del contenedor, en la carpeta de configuración que Apache carga al arrancar. `:ro` = solo lectura: el contenedor no puede modificarlo. |
| `networks:` / `- wp_network` | El servicio web se une a la misma red que `db`; por eso pueden hablar entre ellos. |
| `volumes:` (raíz) | Declara los volúmenes con nombre. Docker los crea si no existen. |
| `db_data:` / `wp_data:` | Sin opciones: se usa el *driver* `local` (los datos quedan en `/var/lib/docker/volumes/`). |
| `networks:` (raíz) | Declara las redes del proyecto. |
| `wp_network:` | Red de tipo *bridge* por defecto. MySQL **no publica ningún puerto** al exterior: solo es accesible desde los contenedores de esta red, lo que es más seguro. |

> **Nota:** ya no hace falta poner `version: "3.8"` al principio del fichero. Compose v2 ignora esa clave y muestra un aviso de que está obsoleta.

Valida la sintaxis antes de arrancar:

```bash
docker compose config -q && echo "Fichero correcto"
```

- `docker compose config` lee el `.yml`, sustituye las variables del `.env` y comprueba que todo es válido. Con `-q` no imprime el resultado, solo los errores.

#### Paso 1.7 · Levantar los contenedores

```bash
docker compose up -d
```

- `up` descarga las imágenes si no las tienes, crea la red, los volúmenes y los contenedores, y los arranca.
- `-d` (*detached*) los deja funcionando en segundo plano y te devuelve la terminal.

La primera vez tarda (descarga unos cientos de MB y MySQL se inicializa). Verás que `wordpress_db` pasa a *Healthy* y solo entonces arranca `wordpress_app`.

#### Paso 1.8 · Comprobar que todo funciona

```bash
docker compose ps
```

- Lista los contenedores del proyecto. `wordpress_db` debe aparecer como `Up ... (healthy)` y `wordpress_app` como `Up` con el puerto `0.0.0.0:8090->80/tcp`.

```bash
docker compose logs -f wordpress
```

- Muestra el registro del servicio `wordpress`. `-f` lo deja siguiendo en directo (sal con `Ctrl+C`). Útil si algo falla.
- Es normal ver el aviso `AH00558: apache2: Could not reliably determine the server's fully qualified domain name`: Apache solo indica que no tiene configurado un `ServerName`. **No es un error** y no afecta a la práctica.

Comprueba las versiones reales:

```bash
docker exec wordpress_app php -v
docker exec wordpress_app grep "wp_version =" /var/www/html/wp-includes/version.php
docker exec wordpress_db mysql --version
```

- `docker exec CONTENEDOR COMANDO` ejecuta un comando dentro de un contenedor en marcha.

Comprueba la petición *loopback* (WordPress llamándose a sí mismo desde dentro):

```bash
docker exec wordpress_app curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8090/
```

- Debe devolver un código `200` o `302`. Si da `000`, el fichero `listen-8090.conf` no se ha montado bien.

Por último, abre **Google Chrome** y ve a `http://localhost:8090`. Debe aparecer la pantalla de selección de idioma del instalador de WordPress.

#### Paso 1.9 · Comprobar la persistencia de datos

Cuando termines la Parte 2 (o al menos el paso 2.2), comprueba que los datos sobreviven al borrado de los contenedores:

```bash
docker compose down
docker volume ls | grep wordpress-docker
docker compose up -d
```

- `docker compose down` **para y borra los contenedores y la red**, pero **no** los volúmenes.
- `docker volume ls` debe seguir mostrando `wordpress-docker_db_data` y `wordpress-docker_wp_data`.
- Tras `docker compose up -d`, abre de nuevo `http://localhost:8090`: el sitio debe aparecer con su título y su contenido, sin volver a pedir la instalación.

> **¡Cuidado!** `docker compose down -v` borra también los volúmenes y, con ellos, **toda la base de datos y los ficheros de WordPress**. Úsalo solo si quieres empezar de cero.

#### Paso 1.10 · Comandos de gestión del día a día

| Comando | Para qué sirve |
|---|---|
| `docker compose stop` | Para los contenedores sin borrarlos. |
| `docker compose start` | Vuelve a arrancar los contenedores parados. |
| `docker compose restart wordpress` | Reinicia solo el servicio web (por ejemplo, tras cambiar la configuración de Apache). |
| `docker compose down` | Para y borra contenedores y red (los datos se conservan). |
| `docker compose pull` | Descarga versiones nuevas de las imágenes de las etiquetas indicadas. |
| `docker exec -it wordpress_db mysql --default-character-set=utf8mb4 -u wp_user -p wordpress` | Abre una consola MySQL en la base de datos de WordPress (pide la contraseña de `wp_user`). `--default-character-set=utf8mb4` hace que las tildes y la ñ se vean bien (sin esta opción la consola usa `latin1` y verás cosas como `pr�cticas`). Prueba `SHOW TABLES;` y `SELECT option_name, option_value FROM wp_options WHERE option_name IN ('siteurl','home','blogname');`. |

---

### Parte 2 · Configuración de WordPress

> Todos los pasos de esta parte se han realizado y comprobado sobre el WordPress del paso anterior corriendo en `http://localhost:8090` con Google Chrome. Los textos entre comillas son los que aparecen en pantalla en la versión en español. En cada paso, **haz captura** del resultado para tu informe.

#### Paso 2.1 · Elegir el idioma de instalación

1. Abre `http://localhost:8090`. WordPress te redirige a `/wp-admin/install.php`.
2. En la lista *"Select a default language"* selecciona **Español** (es el español de España, `es_ES`).
3. Pulsa **Continue**. WordPress descarga el paquete de idioma y la siguiente pantalla ya aparece en español (*"Hola"*).

#### Paso 2.2 · Datos del sitio y del administrador

Rellena el formulario *"Información necesaria"*:

| Campo | Valor | Comentario |
|---|---|---|
| Título del sitio | `Tienda DAW` (o el nombre de tu tienda) | Se puede cambiar después. |
| Nombre de usuario | Un usuario tuyo, **no uses `admin`** | `admin` es el primer usuario que prueban los ataques de fuerza bruta. |
| Contraseña | Deja la que propone WordPress o pon una que salga como *"Fuerte"* | **Guárdala**: la necesitas para entrar. |
| Tu correo electrónico | Un correo tuyo (en local no se envía ningún correo) | |
| Visibilidad en los motores de búsqueda | **Marca** *"Pedir a los motores de búsqueda que no indexen este sitio"* | Es un sitio de desarrollo: no queremos que Google lo indexe. |

Pulsa **Instalar WordPress**. Aparece *"¡Lo lograste! WordPress ya está instalado."* Pulsa **Acceder**.

#### Paso 2.3 · Acceder al panel de administración

1. En `http://localhost:8090/wp-login.php` escribe tu usuario y contraseña y pulsa **Acceder**.
2. Llegas al **Escritorio** (`/wp-admin/`). Ese es el *back-office* de WordPress; lo que ve el visitante en `http://localhost:8090/` es el *front-office*.

#### Paso 2.4 · Ajustes generales

Menú **Ajustes → Generales**:

1. **Descripción corta:** escribe un lema, por ejemplo `Tienda online de prácticas de 2º DAW`.
2. **Dirección de WordPress (URL)** y **Dirección del sitio (URL):** comprueba que ambas son `http://localhost:8090`. **No las cambies**: si pones una dirección errónea dejarás de poder entrar al panel.
3. **Idioma del sitio:** `Español`.
4. **Zona horaria:** comprueba que es `Madrid` (si estás en Canarias, elige `Canarias`).
5. **Formato de fecha:** selecciona `d/m/Y` (por ejemplo, 12/12/2026).
6. **Formato de hora:** `H:i` (24 horas).
7. **La semana comienza el:** `lunes`.
8. Pulsa **Guardar cambios**. Debe aparecer el aviso *"Ajustes guardados."*

#### Paso 2.5 · Enlaces permanentes (URL amigables)

Menú **Ajustes → Enlaces permanentes**:

1. En el apartado *"Ajustes comunes"* (por defecto viene marcada *"Día y nombre"*) selecciona **Nombre de la entrada** (`http://localhost:8090/pagina-ejemplo/`).
2. Pulsa **Guardar cambios**. Aparece *"Estructura de enlaces permanentes actualizada."*
3. Comprueba que funciona abriendo `http://localhost:8090/hola-mundo/`: debe mostrarse la entrada de ejemplo (si da error 404, revisa este paso).

> **Por qué:** las URL del tipo `/?p=123` no dicen nada ni al usuario ni a los buscadores. Al guardar, WordPress escribe las reglas de reescritura de Apache (`mod_rewrite`) en el fichero `.htaccess` del contenedor. Puedes verlo con `docker exec wordpress_app cat /var/www/html/.htaccess`.

#### Paso 2.6 · Eliminar el contenido de ejemplo

1. **Entradas → Todas las entradas**: pasa el ratón sobre *"¡Hola, mundo!"* y pulsa **Papelera**. Aparece *"1 entrada movida a la papelera."* (Su comentario de ejemplo se va con ella.)
2. **Páginas → Todas las páginas**: pasa el ratón sobre *"Página de ejemplo"* y pulsa **Papelera**. Aparece *"1 página movida a la papelera."*
3. **No borres** la página *"Política de privacidad"* (está en *Borrador*): la necesitarás cuando la tienda esté en producción.

#### Paso 2.7 · Crear las páginas básicas

Crea tres páginas: **Inicio**, **Blog** y **Contacto**. Para cada una:

1. **Páginas → Añadir página**.
2. Se abre el editor de bloques con la ventana *"Elige un patrón"*. Ciérrala con la **X** de la esquina superior derecha (empezaremos en blanco).
3. En *"Escribe un título"* escribe el título de la página.
4. Pulsa **Intro** y escribe un párrafo de contenido. Por ejemplo:
   - Inicio: `Bienvenido a la tienda online de prácticas del módulo de Sistemas de Gestión Empresarial.`
   - Blog: déjala **sin contenido** (WordPress mostrará ahí las entradas automáticamente).
   - Contacto: un texto con un correo de contacto.
5. Pulsa **Publicar** (arriba a la derecha). Aparece el panel *"¿Estás listo para publicar?"*; pulsa de nuevo **Publicar**.
6. Comprueba que la página es visible en `http://localhost:8090/inicio/`, `/blog/` y `/contacto/`.

#### Paso 2.8 · Portada estática y página de entradas

Una tienda no debe tener como portada la lista de las últimas entradas del blog. Menú **Ajustes → Lectura**:

1. En *"Tu página de inicio muestra"* selecciona **Una página estática (seleccionar abajo)**.
2. **Página de inicio:** `Inicio`.
3. **Página de entradas:** `Blog`.
4. Comprueba que *"Visibilidad en los motores de búsqueda"* sigue marcada (la marcaste en el paso 2.2).
5. Pulsa **Guardar cambios** → *"Ajustes guardados."*
6. Abre `http://localhost:8090/`: ahora aparece el contenido de la página Inicio.

#### Paso 2.9 · Ordenar el menú de navegación

El tema activo muestra automáticamente en la cabecera un menú con todas las páginas publicadas, por orden alfabético (*Blog, Contacto, Inicio*). Para que *Inicio* salga la primera:

1. **Páginas → Todas las páginas**.
2. Pasa el ratón sobre *Inicio* y pulsa **Edición rápida**.
3. En el campo **Orden** escribe `1` y pulsa **Actualizar**.
4. Repite con *Blog* (`2`) y *Contacto* (`3`).
5. Recarga `http://localhost:8090/`: el menú muestra **Inicio · Blog · Contacto**.

#### Paso 2.10 · Ajustes de comentarios

Menú **Ajustes → Comentarios**:

1. En *"Ajustes por defecto de las entradas"* **desmarca** *"Permitir avisos de enlaces de otros blogs (pingbacks y trackbacks) en las nuevas entradas"* (son una fuente habitual de spam).
2. En *"Para que un comentario aparezca"* **marca** *"El comentario debe aprobarse manualmente"*.
3. Pulsa **Guardar cambios** → *"Ajustes guardados."*

#### Paso 2.11 · Plugins: borrar lo que no se usa

Menú **Plugins → Plugins instalados**. Vienen dos plugins inactivos: *Akismet Anti-spam* y *Hello Dolly*.

1. Marca la casilla de **Hello Dolly** (es solo un ejemplo, no aporta nada).
2. En el desplegable *"Acciones en lote"* elige **Borrar** y pulsa **Aplicar**.
3. El navegador muestra un cuadro de confirmación: *"¿Seguro que quieres borrar los plugins seleccionados y sus datos?"*. Pulsa **Aceptar**.
4. La fila del plugin indica *"Borrando…"* y después aparece *"Hello Dolly ha sido borrado correctamente."*

Deja *Akismet* (lo valoraremos al abrir los comentarios al público).

> **Por qué:** cada plugin instalado, aunque esté inactivo, es código PHP en el servidor que puede tener vulnerabilidades.

#### Paso 2.12 · Actualizaciones y traducciones

El icono de actualizaciones de la barra superior muestra un número pendiente. Menú **Escritorio → Actualizaciones**:

1. Comprueba la línea *"Versión actual"* y el mensaje *"Tienes la última versión de WordPress."*
2. En la sección **Traducciones** aparecen traducciones al español disponibles para Akismet y los temas.
3. Pulsa **Actualizar las traducciones**. Cada elemento debe indicar *"Traducción actualizada correctamente."*

#### Paso 2.13 · Revisar el tema activo

Menú **Apariencia → Temas**:

1. Identifica el tema **activo** (en WordPress 7.2 es *Ipsum*; también vienen instalados *Twenty Twenty-Five*, *Twenty Twenty-Four* y *Twenty Twenty-Three*).
2. Es un **tema de bloques**: su aspecto (cabecera, pie, menú, colores) se edita desde **Apariencia → Editor**, no desde el antiguo *Personalizar*.
3. Visita `http://localhost:8090/` y comprueba que la cabecera muestra el título y la descripción del paso 2.4 y el menú del paso 2.9.

#### Paso 2.14 · Completar tu perfil de administrador

Menú **Usuarios → Perfil**:

1. **Primer nombre** y **Apellidos**: tus datos.
2. **Mostrar este nombre públicamente:** elige tu nombre y apellidos en lugar del nombre de usuario. **Así el nombre con el que inicias sesión no aparece publicado en las entradas**, lo que dificulta los ataques.
3. Pulsa **Actualizar perfil** → *"Perfil actualizado."*

#### Paso 2.15 · Crear un usuario con rol Editor

El equipo de contenidos no debe usar la cuenta de administrador. Menú **Usuarios → Añadir usuario**:

1. **Nombre de usuario (obligatorio):** `editor1`.
2. **Correo electrónico (obligatorio):** un correo de prueba, por ejemplo `editor1@example.com`.
3. **Primer nombre** / **Apellidos:** los que quieras.
4. **Contraseña:** WordPress ya propone una contraseña segura (si quieres otra, pulsa **Generar contraseña**). Guárdala.
5. **Enviar aviso al usuario:** desmárcalo (en local no hay servidor de correo).
6. **Perfil:** `Editor`.
7. Pulsa **Añadir usuario** → *"Nuevo usuario creado."* En **Usuarios → Todos los usuarios** aparecen tu usuario (*Administrador*) y `editor1` (*Editor*).

> Roles disponibles, de menos a más permisos: *Suscriptor, Colaborador, Autor, Editor, Administrador*. Explica en tu informe qué puede hacer cada uno.

#### Paso 2.16 · Verificar el estado con *Salud del sitio*

Menú **Herramientas → Salud del sitio**. Espera a que termine (*"Pruebas completadas"*).

Con el `docker-compose.yml` de esta guía (MySQL 8.4 + fichero `listen-8090.conf`) el estado debe ser **Bueno**, **sin errores críticos**. Quedan algunas **mejoras recomendadas** que son normales en un entorno de desarrollo local:

| Mejora recomendada | ¿Por qué aparece? | ¿Hay que arreglarla ahora? |
|---|---|---|
| Deberías eliminar los plugins inactivos | Akismet está inactivo. | Opcional. |
| Deberías eliminar los temas inactivos | Hay tres temas *Twenty…* sin usar. | Conviene dejar uno de reserva. |
| Se disuade a los motores de búsqueda de que indexen este sitio | Lo marcamos a propósito en el paso 2.2. | No: es correcto en desarrollo. |
| Tu web no usa HTTPS | En local trabajamos con `http://`. | No: en producción sí será obligatorio. |
| No se ha detectado caché de página pero el tiempo de respuesta del servidor está bien | No hay plugin ni servidor de caché. | No, en desarrollo. |

> **Comparativa para tu informe:** con un `docker-compose.yml` con `mysql:8.0` y **sin** el fichero `listen-8090.conf`, *Salud del sitio* muestra el estado *"Necesita mejoras"* con **2 errores críticos** (*"La API REST ha encontrado un error"* y *"Tu sitio no ha podido realizar una solicitud de loopback"*, ambos por `cURL error 7: Failed to connect to localhost port 8090`) y, entre las recomendaciones, *"Servidor SQL obsoleto"* (*"deberías plantearte ejecutar la versión 8.4 o superior de MySQL"*). Explica con tus palabras por qué ocurre cada uno y cómo los resuelve nuestra configuración.

Abre también la pestaña **Información → Servidor** y **Base de datos** y anota en el informe la versión de PHP, del servidor web y de MySQL que detecta WordPress.

---

### Preguntas de análisis (responde en el informe)

1. Dibuja un esquema de la arquitectura desplegada: navegador, puerto 8090 del equipo, contenedor `wordpress_app` (Apache + PHP + WordPress), red `wp_network`, contenedor `wordpress_db` (MySQL) y los dos volúmenes. Indica qué parte es *front-office* y cuál *back-office*.
2. ¿Por qué WordPress se conecta a `db:3306` y no a `localhost:3306`?
3. ¿Qué pasaría con tu web si quitaras el volumen `wp_data` y volvieras a crear los contenedores? ¿Y si quitaras `db_data`?
4. ¿Qué diferencia hay entre `docker compose down` y `docker compose down -v`?
5. ¿Por qué es mala idea usar la etiqueta `latest` en un entorno que comparten varias personas?
6. Busca en la base de datos (con la consola MySQL del paso 1.10) los valores de `siteurl`, `home`, `blogname` y `permalink_structure` de la tabla `wp_options` y relaciónalos con los pasos de la Parte 2.

## 6. Material proporcionado al alumnado

- Esta guía.
- Ordenador con Docker Engine y Docker Compose v2 (o Docker Desktop).
- Google Chrome.
- Documentación oficial: imagen `wordpress` y `mysql` en Docker Hub, *Requirements* de wordpress.org y documentación de Docker Compose.

## 7. Entrega

Un único informe en PDF que incluya:

- Portada con tus datos.
- Los ficheros `.env` (con las contraseñas **tachadas**), `docker-compose.yml` y `apache/listen-8090.conf`, **explicados con tus propias palabras**.
- Capturas de: salida de `docker compose ps`, versiones (paso 1.8), prueba de persistencia (paso 1.9) y de cada paso de la Parte 2.
- Captura de *Salud del sitio* en estado *Bueno* y la comparativa del paso 2.16.
- Respuestas a las preguntas de análisis.
- Problemas encontrados y cómo los resolviste.

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT06-A3.pdf`

## 8. Rúbrica

| Apartado de la Actividad | Criterio Relacionado | Mal | Regular | Bien | Muy Bien | Excelente |
|---|---|---|---|---|---|---|
| Análisis de la arquitectura y elección de versiones | CE g) Se ha analizado la arquitectura del ERP-CRM. | No presenta esquema ni justifica las versiones elegidas. (0 pts) | Esquema incompleto o erróneo; usa `latest` sin justificar. (0.25 pts) | Esquema correcto pero sin distinguir front-office/back-office; justificación de versiones genérica. (0.5 pts) | Esquema correcto y completo; justifica PHP y MySQL con los requisitos de WordPress. (0.75 pts) | Esquema impecable con red, volúmenes y puertos; justificación de versiones precisa (soporte, compatibilidad, reproducibilidad). (1 pts) |
| Interpretación de los ficheros de configuración | CE a) Reconoce las sentencias del lenguaje propio del sistema. | No explica los ficheros o copia la explicación sin entenderla. (0 pts) | Explica menos de la mitad de las directivas, con errores. (0.25 pts) | Explica la mayoría de las directivas, con alguna imprecisión. (0.75 pts) | Explica todas las directivas de `.env`, `.yml` y Apache con corrección. (1.25 pts) | Explicación propia, precisa y razonada de cada línea, incluyendo el porqué de cada decisión. (1.5 pts) |
| Variables, volúmenes y datos | CE b) Utiliza los elementos del lenguaje para manipular datos y extraer información. | No usa `.env` ni volúmenes, o los datos no persisten. (0 pts) | Usa volúmenes pero las credenciales están escritas en el `.yml`. (0.25 pts) | Usa `.env` y volúmenes; no extrae información de la base de datos. (0.75 pts) | Usa `.env` y volúmenes y consulta `wp_options` correctamente. (1.25 pts) | Todo lo anterior y relaciona los datos obtenidos con la configuración realizada. (1.5 pts) |
| Adaptación del `docker-compose.yml` | CE c) Modifica componentes para añadir funcionalidades. | Usa un `.yml` que no arranca. (0 pts) | El `.yml` arranca pero sin versiones fijadas ni `healthcheck`. (0.25 pts) | Fija versiones o añade `healthcheck`, pero no ambos. (0.75 pts) | Fija versiones, añade `healthcheck` con `depends_on: condition` y la configuración de Apache. (1.25 pts) | Todo lo anterior, valida con `docker compose config` y explica el efecto de cada mejora. (1.5 pts) |
| Configuración e integración en WordPress | CE d) Integra los nuevos componentes en el sistema. | No completa la instalación de WordPress. (0 pts) | Instala WordPress pero realiza menos de la mitad de los pasos de la Parte 2. (0.5 pts) | Realiza la mayoría de los pasos de la Parte 2 con algún fallo. (1 pts) | Realiza todos los pasos de la Parte 2 correctamente. (1.5 pts) | Todos los pasos correctos y explica la función de cada ajuste (seguridad, SEO, roles). (2 pts) |
| Verificación del funcionamiento | CE e) Verifica el correcto funcionamiento de los componentes creados. | No aporta ninguna prueba. (0 pts) | Solo muestra la web en el navegador. (0.25 pts) | Muestra `docker compose ps` y la prueba de persistencia. (0.75 pts) | Añade *Salud del sitio* en estado *Bueno* y la prueba de *loopback*. (1.25 pts) | Todas las pruebas, más la comparativa razonada de los errores críticos con y sin la configuración propuesta. (1.5 pts) |
| Documentación y respuestas | CE f) Documenta los componentes creados o modificados. Transversal: presentación. | Informe ausente, desordenado o con nombre de fichero incorrecto. (0 pts) | Faltan muchas capturas o preguntas; presentación confusa. (0.25 pts) | Informe completo pero con fallos de redacción o capturas poco claras. (0.5 pts) | Informe claro y completo, con todas las preguntas respondidas correctamente. (0.75 pts) | Informe profesional, impecable y bien estructurado; respuestas maduras y bien argumentadas. (1 pts) |

| | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día | Entrega en plazo |
|---|---|---|---|---|---|
| Entrega tarea en plazo | -5 | -3 | -2 | -1 | 0 |
