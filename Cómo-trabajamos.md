# Cómo trabajamos

## El método, en corto

- **Tablero:** todo el trabajo está en un [tablero Kanban](https://github.com/users/fbressan-itec/projects/1) (Backlog · Para hacer · En curso · En revisión · Hecho). Cada funcionalidad es una **tarjeta épica** (por ejemplo, FR-03 · Login, registro y recuperar contraseña) que quien la toma divide en **sub-tarjetas** chicas, cada una con algo que funciona solo.
- **Ramas:** una por sub-tarjeta, con la épica adelante (`feature/fr03-89-sesion-login…`). Todo se integra en `develop`, y al cerrar cada hito pasa a `main` como una [versión](Versiones).

  ```
  main ─────────────────────────────●──────   v0.1, v0.2…
                                   /
  develop ──●─────●─────●─────●───●────────   integración (solo por PR)
             \   /       \   /
              ●─●         ●─●                 feature/<épica>-<n°>-…
  ```

- **Pull Requests:** cada sub-tarjeta termina en un PR con su plantilla completa. Franco revisa y prueba los PR de Ulises y Leandro antes de aprobarlos, y se mergean con *merge commit* para que cada commit quede visible.
- **Controles automáticos:** en cada PR, GitHub revisa los mensajes de commit, el nombre de la rama, el back (linter y tests) y el front (linter, tipos y tests). Si alguno falla, no se puede mergear.
- **Vista previa y publicación:** cada PR arma una vista previa del front en Vercel. Cuando una versión llega a `main`, la app publicada (Vercel y Render) se actualiza sola.
- **Decisiones del grupo:** los cambios de alcance o de diseño se publican en [Discussions](https://github.com/fbressan-itec/callejeros_app/discussions) antes de aplicarlos.
- **Bitácora:** cada uno registra su avance al terminar cada sesión de trabajo ([detalle](Bitácora-de-progreso)).
- **IA:** la usamos como apoyo, principalmente para revisar el código y resolver errores.

---

## v0.1 · Tarjeta por tarjeta

### Configuración del repositorio
**A cargo:** Franco · 16/11

Repositorio, ramas protegidas, tablero con sus etiquetas e hitos, plantillas de tarjeta y de PR, y el primer control automático (mensajes de commit).

![El tablero Kanban con sus columnas: Backlog, Para hacer, En curso y En revisión](imagenes/REPO_TABLERO_01.jpg)

### DB-01 · Modelo de datos
**A cargo:** Franco · 16/11 al 17/11 · 3 sub-tarjetas

Las 18 tablas de la base diseñadas antes de programar, con diagramas en el README. Fue la primera vez que trabajamos con dos PR abiertos a la vez y resolvimos un conflicto entre ellos.

```mermaid
erDiagram
    Role ||--o{ User : ""
    User ||--|| UserPreferences : ""
    User ||--o{ UserStatusLog : ""
    User ||--o{ UserRoleLog : ""
    Role ||--o{ UserRoleLog : ""
    User ||--o{ Pet : ""
    Pet ||--|| PetHealth : ""
    Pet ||--o{ PetPhoto : ""
    Pet ||--o{ PetStatusLog : ""
    User ||--o{ Favorite : ""
    Pet ||--o{ Favorite : ""
    User ||--o{ AdoptionRequest : ""
    Pet ||--o{ AdoptionRequest : ""
    User ||--o{ Sponsorship : ""
    Pet |o--o{ Sponsorship : ""
    User ||--o{ Product : ""
    Product ||--o{ ProductStatusLog : ""
    User ||--o{ Alert : ""
    User ||--o{ News : ""
    User ||--o{ Comment : ""
    Alert |o--o{ Comment : ""
    News |o--o{ Comment : ""
    User ||--o{ Notification : ""
```

*La vista general de las 18 tablas y sus relaciones. El detalle de cada módulo está en [Base de datos](Base-de-datos).*

### BK-01 · Proyecto base del back
**A cargo:** Franco · 17/11 · 3 sub-tarjetas

Django con su linter, tests y Docker desde el primer día.

![Ingreso al panel de administración de Django](imagenes/BK-01_ADMIN_01.png)

*El back funcionando: ingreso al panel de administración.*

### FR-01 · Proyecto base del front
**A cargo:** Franco · 17/11 · 4 sub-tarjetas

Next con los colores, sombras y fuentes del maquetado, el cliente para hablar con el back y Docker.

| Escritorio | Celular |
| :---: | :---: |
| ![Inicio provisorio en escritorio](imagenes/FR-01_ESCRITORIO_01.png) | ![Inicio provisorio en el celular](imagenes/FR-01_CELULAR_01.jpg) |

*Página provisoria para comprobar el tema.*

### BK-02 · Usuarios, roles y autenticación
**A cargo:** Ulises · 17/11 al 18/11 · 4 sub-tarjetas

Usuarios con 4 roles, registro e ingreso con JWT, permisos por rol para cada endpoint y la documentación de la API con Swagger.

| Base de datos | Swagger |
| :---: | :---: |
| ![Tablas de la base y los usuarios de prueba](imagenes/BK-02_DB_01.png) | ![Swagger con los endpoints de autenticación](imagenes/BK-02_SWAGGER_01.png) |

*Las tablas de cuentas con un usuario de prueba por rol, y los endpoints de autenticación documentados.*

### FR-02 · Layout común
**A cargo:** Ulises · 19/11 · 3 sub-tarjetas

Barra superior, modo oscuro, pie de página, menú hamburguesa, botón flotante de alerta y botón Volver: todo lo que comparten las pantallas.

| Botón de alerta | Menú | Menú en modo oscuro |
| :---: | :---: | :---: |
| ![Inicio con el botón flotante de alerta](imagenes/FR-02_CELULAR_01.jpg) | ![Menú hamburguesa abierto](imagenes/FR-02_CELULAR_02.jpg) | ![Menú hamburguesa en modo oscuro](imagenes/FR-02_CELULAROSCURO_01.jpg) |

### FR-03 · Login, registro y recuperar contraseña
**A cargo:** Leandro · 19/11 al 20/11 · 3 sub-tarjetas

Sesión con JWT, pantallas protegidas que vuelven a la página de origen después de ingresar, y registro y recuperar contraseña en 3 pasos (el envío del código está maquetado).

| Login | Modo oscuro | Validación |
| :---: | :---: | :---: |
| ![Login en el celular](imagenes/FR-03_CELULAR_01.jpg) | ![Login en modo oscuro](imagenes/FR-03_CELULAROSCURO_01.jpg) | ![Login con los errores de validación](imagenes/FR-03_CELULAR_02.jpg) |

| Registro | Recuperar contraseña |
| :---: | :---: |
| ![Registro, paso 1](imagenes/FR-03_CELULAR_03.jpg) | ![Recuperar contraseña, paso 1](imagenes/FR-03_CELULAR_04.jpg) |

![Login en escritorio](imagenes/FR-03_ESCRITORIO_01.png)

### Adelanto de v0.2: BK-03a · Modelos de mascotas
**A cargo:** Ulises · 19/11

Las tablas de mascotas, su salud, fotos e historial de estados, con datos de prueba. El resto de la épica llega en v0.2.

![Diagrama de las tablas de mascotas y de cuentas](imagenes/BK-03_DB_02.png)

---

## v0.2 · Tarjeta por tarjeta

### BK-03 · Mascotas y fotos
**A cargo:** Ulises · 19/11 al 20/11 · 3 sub-tarjetas

Publicar, editar, adoptar y dar de baja mascotas, con fotos validadas (formato real y hasta 5 MB). Catálogo público con filtros y búsqueda, ficha de cada mascota y "mis publicaciones". Si quien publicó edita una mascota ya publicada, vuelve a revisión.

| Base de datos | Swagger | Admin |
| :---: | :---: | :---: |
| ![Tabla de mascotas con los datos de prueba](imagenes/BK-03_DB_01.png) | ![Swagger con los endpoints de mascotas](imagenes/BK-03_SWAGGER_01.jpg) | ![Listado de mascotas en el admin de Django](imagenes/BK-03_ADMIN_01.jpg) |

### BK-04 · Insignias calculadas
**A cargo:** Leandro · 20/11 al 22/11 · 2 sub-tarjetas

El **sistema de insignias**, uno de los aportes propios del proyecto: el back calcula para cada mascota sus insignias (caso urgente, especie, sexo, edad legible, sociabilidad, convivencia, castración y cuidados especiales) a partir de sus datos. Nunca se eligen a mano.

![Ficha de Rocco en Swagger con sus 9 insignias calculadas](imagenes/BK-04_SWAGGER_01.png)

### BK-05 · Favoritos
**A cargo:** Ulises · 23/11 · 2 sub-tarjetas

Marcar y quitar favoritos, la lista propia y el filtro de favoritos en el catálogo. Se guardan en la base, así se ven igual en cualquier dispositivo.

| Swagger | Base de datos |
| :---: | :---: |
| ![Lista de favoritos de un miembro en Swagger](imagenes/BK-05_SWAGGER_02.png) | ![Diagrama de la tabla de favoritos](imagenes/BK-05_DB_02.png) |

### BK-06 · Revisión de publicaciones por Staff
**A cargo:** Franco · 22/11 · 3 sub-tarjetas

Aprobar y rechazar publicaciones con un **flujo de revisión reutilizable** (lo va a usar también la tienda), validar el "caso urgente" que pide quien publica y la cola de revisión del panel, con las urgentes primero.

| Endpoints de revisión | Cola de revisión |
| :---: | :---: |
| ![Swagger con los endpoints de revisión](imagenes/BK-06_SWAGGER_01.png) | ![Cola de revisión con Nala pendiente](imagenes/BK-06_SWAGGER_02.png) |

### BK-07 · Solicitudes de adopción
**A cargo:** Leandro · 22/11 al 23/11 · 2 sub-tarjetas y un cierre

Postularse a adoptar, consultar mis solicitudes y revisarlas desde Staff. Al aprobar, se comparte el contacto de quien publicó; solo se puede aprobar si la mascota sigue disponible.

| Swagger | Base de datos |
| :---: | :---: |
| ![Swagger con los endpoints de solicitudes](imagenes/BK-07_SWAGGER_01.png) | ![Diagrama de solicitudes con mascotas y usuarios](imagenes/BK-07_DB_02.png) |

### FR-05 · Inicio
**A cargo:** Franco · 23/11 · 2 sub-tarjetas

La portada del maquetado con su carrusel institucional y secciones fijas, más las últimas mascotas publicadas y el contador traídos de la API.

| Carrusel | Últimas mascotas | Modo oscuro |
| :---: | :---: | :---: |
| ![Inicio en el celular con el carrusel](imagenes/FR-05_CELULAR_01.jpg) | ![Últimas mascotas en el celular](imagenes/FR-05_CELULAR_02.jpg) | ![Inicio en modo oscuro](imagenes/FR-05_CELULAROSCURO_01.jpg) |

![Últimas mascotas en escritorio](imagenes/FR-05_ESCRITORIO_02.png)

### FR-06 · Catálogo de adopción
**A cargo:** Ulises · 23/11 al 26/11 · 3 sub-tarjetas

La página `/adopciones`: tarjetas de cada mascota, pestañas por especie, paginación, filtros avanzados con buscador y adoptadas, y favoritos desde la tarjeta. Sin sesión, el corazón y "+ Publicar" piden ingresar.

| Catálogo | Filtros avanzados | Modo oscuro |
| :---: | :---: | :---: |
| ![Catálogo de adopción en el celular](imagenes/FR-06_CELULAR_01.jpg) | ![Modal de filtros avanzados](imagenes/FR-06_CELULAROSCURO_02.jpg) | ![Catálogo en modo oscuro](imagenes/FR-06_CELULAROSCURO_01.jpg) |

### FR-07 · Ficha de mascota
**A cargo:** Leandro · 23/11 · 2 sub-tarjetas

Carrusel de fotos, insignias calculadas con su explicación, padrinos, desplegables de descripción, salud y notas, las acciones (¡Adoptame!, donaciones) y el estado "adoptada".

| Ficha | Insignias y acciones | Salud | Modo oscuro |
| :---: | :---: | :---: | :---: |
| ![Ficha de Rocco en el celular](imagenes/FR-07_CELULAR_01.jpg) | ![Insignias, padrinos y acciones](imagenes/FR-07_CELULAR_02.jpg) | ![Desplegable de salud abierto](imagenes/FR-07_CELULAR_03.jpg) | ![Ficha en modo oscuro](imagenes/FR-07_CELULAROSCURO_01.jpg) |

![Ficha de Rocco en escritorio](imagenes/FR-07_ESCRITORIO_01.png)

### FR-08 · Publicar, editar y dar de baja
**A cargo:** Leandro · 25/11 al 26/11 · 3 sub-tarjetas

El formulario para publicar una mascota con fotos y su confirmación "en revisión", "Mis publicaciones" con sus estados (marcar adoptada y dar de baja) y la edición de la publicación y de su carrusel de fotos. "Mis publicaciones" no estaba en el maquetado: se diseñó con su mismo sistema de diseño.

| Publicar | Mis publicaciones |
| :---: | :---: |
| ![Formulario para publicar una mascota](imagenes/FR-08_CELULAR_01.jpg) | ![Mis publicaciones con sus estados](imagenes/FR-08_CELULAR_02.jpg) |

### FR-09 · Cuestionario de adopción y respuesta
**A cargo:** Franco · 24/11 · 3 sub-tarjetas

Un cuestionario de adopción más completo que el del maquetado, armado a partir de formularios de refugios y guías de adopción responsable: 4 pasos (datos, hogar, experiencia y compromiso). La página de respuesta muestra si la solicitud está en revisión, aprobada (con el contacto de quien publicó) o rechazada (con el motivo).

| Cuestionario | Hogar y entorno | Aprobada | Rechazada |
| :---: | :---: | :---: | :---: |
| ![Cuestionario, paso 1](imagenes/FR-09_CELULAR_01.jpg) | ![Cuestionario, paso 2](imagenes/FR-09_CELULAR_03.jpg) | ![Solicitud aprobada con el contacto](imagenes/FR-09_CELULAR_04.jpg) | ![Solicitud rechazada con el motivo](imagenes/FR-09_CELULAR_05.jpg) |

### FR-10 · Panel de Staff
**A cargo:** Franco · 24/11 · 2 sub-tarjetas

Un único panel para Staff y Admin, con pestañas: solicitudes de adopción (aprobar o desaprobar con motivo) y publicaciones en revisión (aprobar, rechazar y validar el caso urgente).

| Solicitudes de adopción | Publicaciones en revisión |
| :---: | :---: |
| ![Panel de Staff con una solicitud pendiente](imagenes/FR-10_CELULAR_01.jpg) | ![Panel de Staff con una publicación que pidió caso urgente](imagenes/FR-10_CELULAR_02.jpg) |

### DB-02a · Fotos reales en los datos de prueba
**A cargo:** Franco · 26/11 · adelanto de v0.3

Fotos libres de derechos en lugar de rectángulos de color, para comparar las pantallas con el maquetado y mostrar la app.

![Catálogo en escritorio con las fotos reales de los datos de prueba](imagenes/DB-02_ESCRITORIO_01.jpg)

### BK-15 · Administración de usuarios
**A cargo:** Leandro · 27/11 · 3 sub-tarjetas · adelanto de v0.4

Roles y baja lógica de cuentas desde el panel de Django y desde una API solo para Admin, con historial. El contenido de una cuenta desactivada deja de mostrarse sin borrar nada.

![Usuarios en el panel de Django, con filtros por rol y estado](imagenes/BK-15_ADMIN_01.jpg)

### CR-04 · Publicación en línea
**A cargo:** Franco · 27/11 · 3 sub-tarjetas · adelanto de v1.0

El back en Render con PostgreSQL, las fotos en Cloudinary y el front en Vercel. La app quedó en <https://callejeros-app.vercel.app>.

![La app publicada: catálogo en escritorio, modo oscuro](imagenes/CR-04_ESCRITORIOOSCURO_01.jpg)

### BF-01 · Correcciones
**A cargo:** Franco · 23/11 al 26/11

Las fotos visibles en desarrollo, un test que fallaba solo en máquinas lentas, que una edición sin cambios no mande la mascota a revisión, y el texto de la casilla de seguimiento.
