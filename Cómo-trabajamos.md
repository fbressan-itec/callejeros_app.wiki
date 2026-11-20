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
- **Bitácora:** cada uno registra su avance al terminar cada sesión de trabajo ([detalle](Bitácora-de-progreso)).
- **IA:** la usamos como apoyo, principalmente para revisar el código y resolver errores.

---

## v0.1 · Tarjeta por tarjeta

### Configuración del repositorio
**A cargo:** Franco · 16/11

Repositorio, ramas protegidas, tablero con sus etiquetas e hitos, plantillas de tarjeta y de PR, y el primer control automático (mensajes de commit).

### DB-01 · Modelo de datos
**A cargo:** Franco · 16/11 al 17/11 · 3 sub-tarjetas

Las 18 tablas de la base diseñadas antes de programar, con diagramas en el README. Fue la primera vez que trabajamos con dos PR abiertos a la vez y resolvimos un conflicto entre ellos.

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
