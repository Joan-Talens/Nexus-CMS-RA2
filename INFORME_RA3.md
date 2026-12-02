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

