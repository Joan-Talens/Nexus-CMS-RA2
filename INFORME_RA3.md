# INFORME RA3 — Administración de WordPress

## 1. Configuración inicial

Se creó la rama `ra3-admin` para realizar la práctica.

Se añadieron las carpetas `logs`, `datos`, `backups` y `scripts`.

Se modificó el archivo `docker-compose.yml` para añadir el registro de logs de Nginx y el servicio WP-CLI.

También se creó el script `wp` para ejecutar comandos de WordPress desde la terminal.

## 2. Usuarios y perfiles

Se crearon los siguientes usuarios:

| Usuario | Rol |
|---|---|
| coord.web | Editor |
| profe.redes | Autor |
| alumna.fct | Colaborador |
| familia.garcia | Suscriptor |
| revisor.fp | Revisor |

Se comprobó que cada perfil dispone de diferentes permisos.

- **Colaborador:** puede crear entradas y enviarlas a revisión, pero no publicarlas ni subir archivos.
- **Editor:** puede revisar y publicar entradas de otros usuarios.
- **Autor:** puede publicar sus propias entradas, pero no editar las de otros usuarios.
- **Suscriptor:** solamente puede acceder a su perfil.
- **Revisor:** puede editar entradas, pero no tiene permisos de borrado.

## 3. Rol personalizado Revisor

Se creó el rol `revisor` copiando los permisos del Editor.

Posteriormente se eliminaron nueve capacidades relacionadas con el borrado de entradas, páginas y categorías.

Se creó el usuario `revisor.fp` y se comprobó que podía editar contenido, pero no eliminarlo.

También se verificó que el registro de nuevos usuarios está desactivado (`users_can_register = 0`) y que el rol predeterminado es `subscriber`.

## 4. Comparación y selección de plugins

### Plugins de cookies

Se compararon dos opciones:

| Plugin | Instalaciones activas | Valoración |
|---|---:|---:|
| Complianz GDPR/CCPA Cookie Consent Banner | Más de 1 millón | No disponible |
| Cookie Notice | 800.000 | 96 % |

**Elección:** Cookie Notice (`cookie-notice`).

**Motivo:** Se eligió por ser una opción sencilla para configurar el aviso de cookies.

### Almacenamiento de mensajes

Se seleccionó Flamingo (`flamingo`), con 800.000 instalaciones activas y una valoración del 84 %.

Permite almacenar los mensajes recibidos mediante Contact Form 7 y consultarlos desde el panel de administración.

## 5. Formulario de contacto y Flamingo

Se configuró el formulario de Contact Form 7 añadiendo un campo obligatorio llamado `ciclo`, con las opciones ASIR, DAW y SMR.

En los ajustes adicionales se añadió:

`skip_mail: on`

El formulario se colocó en la página Contacto.

Se realizó una prueba de envío y se comprobó que el mensaje aparecía correctamente en Flamingo.

## 6. Aviso de cookies

Se instaló y activó Cookie Notice.

Se configuró el texto del aviso en español y se habilitaron los botones para aceptar y rechazar las cookies.

Se comprobó que el aviso aparecía en la página pública mediante una ventana privada.

## 7. Historial de actividad

Se instaló y activó Simple History.

Se comprobó desde el panel de administración que registra las acciones y modificaciones realizadas en WordPress.

## 8. Limpieza de plugins

Se eliminaron los plugins Akismet y Hello Dolly, que estaban inactivos.

Se conservaron activos:

- Contact Form 7
- Flamingo
- Cookie Notice
- Simple History
- Limit Login Attempts Reloaded

## 9. Conclusión

Con esta práctica se ha aprendido a gestionar usuarios y permisos de WordPress, crear roles personalizados, instalar y configurar plugins y comprobar el funcionamiento de los formularios, el almacenamiento de mensajes y el historial de actividad.

## 10. Comparación de plugins para R1 y R3

### R1. Formularios de contacto y almacenamiento

Se compararon las siguientes opciones:

| Plugin | Instalaciones activas | Valoración | Última actualización |
|---|---:|---:|---|
| Contact Form 7 | 10.000.000 | 80 | 10/11/2026 |
| Forminator | 600.000 | 96 | 02/11/2026 |
| CFDB7 | 600.000 | 100 | 09/10/2026 |

**Elección: Contact Form 7 + Flamingo.**

Se eligió esta combinación porque permite crear formularios personalizados y almacenar los mensajes recibidos directamente en WordPress.

### R3. Registro de actividad de usuarios

Se compararon las siguientes opciones:

| Plugin | Instalaciones activas | Valoración | Última actualización |
|---|---:|---:|---|
| WP Activity Log | 300.000 | 94 | 05/11/2026 |
| Aryo Activity Log | 200.000 | 86 | 28/10/2026 |
| Simple History | 300.000 | 98 | 17/10/2026 |

**Elección: Simple History.**

Se eligió por su valoración de 98 sobre 100 y porque permite consultar desde el panel de WordPress las acciones realizadas por los usuarios.

## 11. Copias de seguridad y restauración

### 11.1. Creación de copias de seguridad

Se creó el script `scripts/backup.sh` para automatizar las copias de seguridad del proyecto.

El script realiza las siguientes operaciones:

- Genera una copia de la base de datos MariaDB en formato `.sql.gz`.
- Comprime la carpeta `wp-content` de WordPress en formato `.tar.gz`.
- Comprueba la integridad de los archivos generados.
- Conserva las últimas 7 copias de seguridad.

Las copias se almacenan en el directorio `backups/`.

Para ejecutar el script:

```bash
./scripts/backup.sh
```

Se comprobó su funcionamiento correctamente. Como prueba, se generaron los archivos correspondientes a la copia `20261118-133015`.

### 11.2. Restauración de copias

Se creó el script `scripts/restore.sh` para recuperar la base de datos y los archivos de WordPress a partir de una copia anterior.

El script permite consultar las copias disponibles y seleccionar la fecha que se quiere restaurar. Antes de realizar la operación, comprueba la integridad de los archivos y solicita confirmación al usuario.

Para restaurar una copia:

```bash
./scripts/restore.sh 20261118-133015
```

Durante las pruebas se corrigió el comando de extracción del archivo de `wp-content`, permitiendo completar correctamente la restauración.

### 11.3. Prueba de recuperación

Para comprobar que el sistema de copias funciona correctamente, se realizó una prueba controlada:

1. Se creó una copia de seguridad.
2. Se eliminó la entrada de WordPress con ID 60, titulada «Mi primera entrada como autor».
3. Se eliminó el plugin Flamingo.
4. Se comprobó que ambos elementos habían desaparecido.
5. Se ejecutó el script de restauración utilizando la copia `20261118-133015`.
6. Se comprobó que la entrada ID 60 volvió a aparecer.
7. Se verificó que Flamingo volvió a estar instalado y activo.

La prueba finalizó correctamente, demostrando que se pueden recuperar tanto los datos de la base de datos como los archivos de WordPress.

### 11.4. Protección de las copias

Se añadió `backups/` al archivo `.gitignore` para evitar que las copias de seguridad se publiquen en GitHub.

El archivo `.env` se mantiene separado para proteger las credenciales de acceso.

En GitHub Codespaces las copias se ejecutan manualmente, ya que el entorno puede detenerse. Se recomienda descargar periódicamente los archivos de seguridad.

La programación automática mediante `cron` se realizará en el equipo del aula.

## 12. Conclusión de la práctica RA3

En esta práctica se ha trabajado con la administración de WordPress, la gestión de usuarios y roles, la instalación de plugins, el control de actividad y la configuración de copias de seguridad.

También se ha comprobado mediante una prueba real que es posible recuperar una entrada eliminada y un plugin desinstalado utilizando los scripts desarrollados.

## 13. Plantillas y tema hijo

### 13.1. Creación del tema hijo

Se creó el tema hijo `iaw-hijo` a partir del tema `twentytwentyfive`.

Se activó el nuevo tema y se comprobó que contenía los archivos `style.css` y `functions.php`.

Se creó la carpeta `temas/iaw-hijo` en el repositorio para guardar el archivo `theme.json`.

### 13.2. Configuración de estilos

Se configuró el archivo `theme.json` para modificar los colores generales del sitio.

Se estableció un fondo gris claro, texto azul marino y enlaces azules. También se configuró el color de los títulos y el color de los enlaces al pasar el cursor.

El archivo se guardó en el repositorio y se copió al directorio del tema hijo utilizado por WordPress.

Se comprobó visualmente que los nuevos colores se aplicaban correctamente en el sitio.

### 13.3. Edición de plantillas y partes de plantilla

Se revisó la plantilla de entradas individuales y se comprobó la presencia de los bloques de autor de la entrada y categorías.

También se modificó la parte de plantilla del pie de página, sustituyendo el texto anterior por:

«Ciclo ASIR · Implantación de Aplicaciones Web · 2026».

Se comprobó que el nuevo pie aparecía en el sitio.

### 13.4. Creación de la plantilla personalizada

Se creó una plantilla personalizada llamada «Página informativa» desde el editor del sitio.

Se preparó su estructura con cabecera, título, contenido y pie de página.

La plantilla se asignó a la página «Horario del ciclo» desde el panel de configuración de la página.

### 13.5. Almacenamiento de los cambios

Las modificaciones realizadas desde el editor del sitio se guardan en la base de datos de WordPress como plantillas y partes de plantilla (`wp_template` y `wp_template_part`).

El archivo `theme.json` del tema hijo se mantiene dentro de `temas/iaw-hijo/` en el repositorio.

## 14. Canales RSS y Atom

### 14.1. Diferencias entre RSS y Atom

Los canales RSS y Atom permiten distribuir automáticamente las publicaciones de un sitio web para que otros programas o páginas puedan recibirlas sin tener que visitar directamente la web.

Se identificaron las siguientes diferencias:

| Elemento | RSS 2.0 | Atom 1.0 |
|---|---|---|
| Elemento raíz | `<rss><channel>` | `<feed>` |
| Cada entrada | `<item>` | `<entry>` |
| Fecha | `<pubDate>` (formato RFC 822) | `<updated>` y `<published>` (ISO 8601) |
| Identificador | `<guid>` (opcional) | `<id>` (obligatorio) |
| Estándar | Especificación de Harvard | RFC 4287 del IETF |

Se comprobó que WordPress genera automáticamente canales RSS y Atom, tanto para las entradas generales como para categorías y comentarios.

### 14.2. Configuración del canal RSS

Se configuró WordPress para mostrar un máximo de cinco elementos en los canales RSS y utilizar extractos en lugar del contenido completo de las entradas.

Se utilizaron las opciones de lectura de WordPress para aplicar esta configuración.

### 14.3. Integración del canal RSS en el sitio

Se añadió un icono RSS en la parte de plantilla del pie de página, enlazado a `/feed/`.

También se añadió un enlace para suscribirse a los eventos, utilizando la dirección:

`/category/eventos/feed/`

Se comprobó que el enlace de eventos abre el canal RSS correspondiente y muestra su contenido en formato XML.

El canal contiene las entradas de la categoría Eventos, como «Hackathon de ciberseguridad», «Charla: contenedores en producción» y «Jornada de puertas abiertas del ciclo ASIR».

### 14.4. Consumo de canales RSS externos

Se creó la página «Noticias del sector» y se añadió un bloque RSS conectado al canal de noticias de WordPress.org:

`https://wordpress.org/news/feed/`

El bloque se configuró para mostrar cinco elementos, con fecha y extracto.

El segundo bloque RSS, correspondiente al canal del compañero, queda pendiente de configurar porque todavía no se dispone de su dirección pública.

### 14.5. Comprobación del funcionamiento

Al acceder al canal de eventos se comprobó que WordPress devuelve un documento XML con la estructura RSS 2.0.

También se comprobó que el icono RSS del pie de página permite acceder al canal general del sitio.

Los canales RSS permiten que otros lectores y aplicaciones consulten las publicaciones de Nexus CMS automáticamente.

## 15. Actualizaciones controladas e informes de acceso

### 15.1. Inventario inicial de versiones

Antes de realizar las actualizaciones se comprobó el estado de las imágenes, PHP, WordPress, plugins y temas.

Las versiones iniciales principales eran:

| Componente | Versión inicial |
|---|---|
| PHP | 8.3.36 |
| WordPress | 7.1.5 |
| Contact Form 7 | 6.2.4.1 |
| Cookie Notice | 3.1.18 |
| Flamingo | 2.6.4 |
| Limit Login Attempts Reloaded | 3.4.0 |
| Simple History | 5.36.0 |
| WordPress Importer | 0.9.7 |

Se comprobó que había actualizaciones disponibles para varios plugins.

### 15.2. Copia de seguridad y rama de actualización

Antes de modificar el stack se ejecutó:

```bash
./scripts/backup.sh
```

La copia de seguridad se generó correctamente el 02/12/2026 con el identificador `20261202-150453`.

Se generaron los siguientes archivos:

- `backups/db_20261202-150453.sql.gz`
- `backups/wp-content_20261202-150453.tar.gz`

Después se comprobó que Git no tenía cambios pendientes y se creó la rama `ra3-actualizacion`.

### 15.3. Actualización de plugins

Se instaló inicialmente una versión anterior de Contact Form 7 (`6.2.3`) para realizar la prueba de actualización.

Después se ejecutó una simulación con:

```bash
./wp plugin update --all --dry-run
```

La simulación mostró cuatro plugins con actualizaciones disponibles.

A continuación se ejecutó:

```bash
./wp plugin update --all
```

Las actualizaciones se completaron correctamente:

| Plugin | Versión inicial del inventario | Versión final |
|---|---:|---:|
| Contact Form 7 | 6.2.4.1 | 6.2.6 |
| Cookie Notice | 3.1.18 | 3.1.22 |
| Flamingo | 2.6.4 | 2.6.4 |
| Limit Login Attempts Reloaded | 3.4.0 | 3.4.10 |
| Simple History | 5.36.0 | 5.37.1 |
| WordPress Importer | 0.9.7 | 0.9.7 |

En la prueba de Contact Form 7 se pasó de la versión 6.2.3 a la 6.2.6.

También se comprobó que el formulario de contacto seguía funcionando y que los mensajes se almacenaban correctamente en Flamingo.

### 15.4. Actualización de PHP

Se modificó `docker-compose.yml` para cambiar las imágenes:

- `wordpress:7.1-php8.3-fpm` por `wordpress:7.1-php8.4-fpm`.
- `wordpress:cli-php8.3` por `wordpress:cli-php8.4`.

Se descargó la nueva imagen y se recrearon los servicios.

Después de la actualización se comprobó que PHP funcionaba con la versión 8.4.28.

WordPress mantuvo la versión 7.1.5.

### 15.5. Comprobación del núcleo de WordPress

Se ejecutó:

```bash
./wp core check-update
```

El resultado indicó que WordPress estaba actualizado.

También se ejecutó:

```bash
./wp core update-db
```

La base de datos ya estaba en la última versión, 61833.

Por último, se comprobó la integridad del núcleo:

```bash
./wp core verify-checksums
```

La instalación verificó correctamente los checksums. Apareció un aviso indicando que existía el archivo adicional `wp-config-docker.php`, que no forma parte de los archivos oficiales comprobados.

### 15.6. Verificación del funcionamiento y fusión

Después de actualizar se revisaron los siguientes elementos:

- Página principal.
- Una entrada.
- Página Contacto y envío del formulario.
- Panel de administración.
- Canal RSS.
- Archivo `logs/error.log`.

Se comprobó que la web seguía funcionando correctamente.

Se creó el commit:

```bash
git commit -am "RA3: PHP 8.4 y actualizaciones"
```

El commit generado fue `d741af5`.

Posteriormente se volvió a la rama `ra3-admin`, se fusionó `ra3-actualizacion` y se subieron los cambios a GitHub.

### 15.7. Generación de tráfico y registros de Nginx

Se generaron peticiones para comprobar el funcionamiento del registro de accesos.

Se ejecutó:

```bash
for i in $(seq 1 30); do curl -s -o /dev/null "http://localhost:8080/?p=$i"; done
curl -s -o /dev/null http://localhost:8080/no-existe
tail -5 logs/access.log
```

Se comprobó que Nginx registraba las peticiones HTTP, incluyendo respuestas 301 y 404.

También se revisó la definición del formato de registro de Nginx mediante:

```bash
docker compose exec nginx grep -A3 log_format /etc/nginx/nginx.conf
```

Se identificaron campos como la dirección IP, fecha, petición, código de respuesta, bytes enviados, referente y navegador.

### 15.8. Generación del informe de accesos

Se creó el archivo `scripts/informe-accesos.sh` siguiendo el script proporcionado por el profesorado.

El script utiliza herramientas como `awk`, `sort`, `uniq` y GoAccess para analizar el archivo `logs/access.log`.

Se le dieron permisos de ejecución:

```bash
chmod +x scripts/informe-accesos.sh
```

Después se ejecutó:

```bash
./scripts/informe-accesos.sh
```

El resumen obtenido fue:

| Estadística | Resultado |
|---|---:|
| Peticiones totales | 2119 |
| Direcciones IP distintas en el resumen | 1 |
| Respuestas 200 | 1656 |
| Respuestas 304 | 265 |
| Respuestas 302 | 35 |
| Respuestas 301 | 20 |
| Respuestas 404 | 15 |
| Intentos POST a `/wp-login.php` registrados | 10 |

GoAccess generó correctamente el informe HTML:

`informes/accesos_20261202-1520.html`

Para visualizarlo se inició un servidor temporal con:

```bash
python3 -m http.server 8000 -d informes
```

Se abrió el informe desde el navegador mediante el puerto 8000 de Codespaces.

En el informe de GoAccess se obtuvieron estos datos:

| Estadística | Resultado |
|---|---:|
| Total Requests | 2119 |
| Valid Requests | 2119 |
| Failed Requests | 0 |
| Unique Visitors | 18 |
| Requested URLs | 768 |
| Not Found | 14 |
| Referrers | 84 |
| Log Size | 728.71 KiB |

La diferencia entre las direcciones IP distintas del resumen y los visitantes únicos de GoAccess se debe a que GoAccess calcula los visitantes teniendo en cuenta también la fecha y el navegador.

### 15.9. Comprobación de Simple History

Se accedió al panel de administración de WordPress y se abrió Simple History.

Se comprobó que el plugin registraba la actualización de Simple History de la versión 5.36.0 a la 5.37.1.

También se revisó el filtro de inicios de sesión. En la consulta realizada aparecieron dos eventos con el estado «Conectado».

El registro de Nginx mostró diez solicitudes POST a `/wp-login.php`. Queda pendiente comprobar los tres intentos fallidos desde otro equipo que solicita el ejercicio y verificar su aparición en Simple History.

### 15.10. Conclusión de las actualizaciones y los informes

Con esta parte de la práctica se ha aprendido a realizar actualizaciones controladas de plugins y PHP, comprobar el núcleo de WordPress, verificar el funcionamiento de la web y generar informes de acceso mediante Nginx y GoAccess.

También se ha comprobado que Simple History permite consultar las acciones realizadas dentro de WordPress, complementando la información técnica de los registros de Nginx.
