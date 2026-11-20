# Bitácora de progreso

La historia del proyecto, hito por hito: qué hicimos, qué decidimos y qué problemas resolvimos. Sale de las bitácoras que cada integrante escribe al terminar cada sesión de trabajo ([`docs/bitacora/`](https://github.com/fbressan-itec/callejeros_app/tree/develop/docs/bitacora)). Para ver el avance con capturas, ver [Cómo trabajamos](Cómo-trabajamos).

---

## El punto de partida: el maquetado

[Repositorio del maquetado](https://github.com/fbressan-itec/callejeros_web)

Antes de esta app existió el **maquetado de Callejeros**, el Proyecto Final de la materia Interfaz de Usuario: un prototipo navegable, *mobile first*, con todas las pantallas y recorridos, pero con los datos guardados en el navegador y las respuestas simuladas.

De ahí sale todo lo que construimos acá:

- **El diseño:** cada pantalla de la app se compara con su HTML del maquetado, en celular y escritorio, en modo claro y oscuro.
- **Las reglas:** las insignias, los roles, los estados de una publicación y los textos de la interfaz.
- **El alcance:** a partir del maquetado definimos qué se implementa de verdad, qué queda maquetado y qué no va.

Lo que en el maquetado era simulado (datos fijos, sesión guardada en el navegador, botones de prueba para cambiar de rol) **no se hereda**: acá pasa a un back con base de datos y permisos reales.

---

## v0.1 · Base del proyecto, cuentas y autenticación

**Del 16/11 al 20/11/2026** · 7 épicas, 20 sub-tarjetas y 30 Pull Requests · [Release v0.1](https://github.com/fbressan-itec/callejeros_app/releases/tag/v0.1)

### Planificación y configuración del repositorio
**A cargo:** Franco · 16/11 · tarjeta #1

- Analizamos la consigna y definimos el **alcance** a partir del maquetado: qué se implementa, qué queda maquetado y qué no va.
- Elegimos el stack: Django + Django REST Framework para el back, Next + TypeScript + Tailwind para el front, SQLite, Docker, pytest y Vitest.
- Definimos el flujo de trabajo: GitFlow simplificado, Conventional Commits, PR con revisión, tablero Kanban y controles automáticos.
- Creamos el repositorio con `main` y `develop` protegidas, el tablero con sus etiquetas e hitos (v0.1 a v1.0), las plantillas de tarjeta y de PR, y el control de mensajes de commit.

**Decisiones:** un solo repositorio para back y front; Franco es el responsable de la base de datos y aprueba los PR de los demás.

**Problemas:** sin una organización de GitHub no se puede restringir quién mergea. Lo resolvimos exigiendo la aprobación del dueño del código (`CODEOWNERS`).

### DB-01 · Diseño del modelo de datos
**A cargo:** Franco · 16/11 al 17/11 · sub-tarjetas #43, #44 y #45 · PR #46, #47 y #48

- Diseñamos el modelo completo antes de programar, dividido en tres partes: cuentas; adopción y colaborar; comunidad, índices y vista general.
- 18 tablas con diagramas entidad-relación en el README, restricciones de la base e índices para las búsquedas y los filtros.

**Decisiones:**
- **Baja lógica** en todas las tablas de negocio (un campo `is_active`), nunca borrado físico.
- **Historiales** de estados y roles, guardando *quién* hizo cada cambio como referencia al usuario.
- Salud de la mascota en una tabla aparte; comentarios de alertas y noticias en una sola tabla.
- Favoritos en la base y no en el navegador, para que se sincronicen entre dispositivos.
- Contraseña de mínimo 6 caracteres.

**Problemas:** al trabajar con dos PR abiertos a la vez, los diagramas se cruzaron en un conflicto de cinco bloques. Lo resolvimos dejando los dos bloques completos y verificando que no se perdiera ninguna línea.

### BK-01 · Proyecto base del back
**A cargo:** Franco · 17/11 · sub-tarjetas #49, #50 y #51 · PR #52, #53 y #54

- Proyecto Django con uv y Python 3.13, configurado por variables de entorno, con CORS limitado al front.
- Un modelo base común (`BaseModel`) con fechas de alta y modificación y la baja lógica escrita una sola vez.
- Linter (ruff) y tests (pytest), con un control automático en cada PR.
- Docker para el back y un `docker-compose.yml` para levantar todo.

**Decisiones:** cada tarjeta instala solo las librerías que usa; un Dockerfile por parte, porque el back y el front se publican por separado.

**Problemas:**
- El control automático falló por una versión mal escrita de una herramienta; se corrigió fijando la versión exacta.
- Problemas de instalación de Python en Windows, resueltos dejando que uv use la carpeta real de Python.

### FR-01 · Proyecto base del front
**A cargo:** Franco · 17/11 · sub-tarjetas #56, #57, #58 y #59 · PR #61, #62, #63 y #64

- Proyecto Next 16 con React 19, TypeScript estricto y Tailwind 4, con los colores, sombras, fuentes y el modo oscuro del maquetado.
- Linter, formato automático y tests (Vitest), con su control automático en cada PR.
- Un cliente único para hablar con el back, con los errores siempre en el mismo formato (aviso general y errores por campo).
- Docker para el front: back y front se levantan juntos o por separado.

**Decisiones:**
- **Tailwind 4 en lugar de 3** (la versión del maquetado): decidirlo al principio evita migrar todas las pantallas después. Armamos una tabla de equivalencias de clases para copiar el maquetado sin errores.
- Cada pantalla se compara con su HTML del maquetado en celular y escritorio, en modo claro y oscuro, y el PR lista las diferencias.

**Problemas:**
- Las fuentes podían quedar en la fuente genérica sin dar error; se corrigió la forma de declararlas.
- En Windows, Next no veía los cambios dentro de Docker; se resolvió con el modo `--watch` de Docker.

### Gestión: convención de ramas
**A cargo:** Franco · 17/11 · tarjeta GE-01 (#67) · PR #68

- Cambiamos el formato de las ramas para que lleven la épica adelante (`feature/bk02-68-…`) y queden agrupadas.
- Agregamos un control automático que rechaza los PR con ramas mal nombradas.
- Creamos la tarjeta permanente GE-01 para el trabajo de gestión que no es de ninguna funcionalidad.

### BK-02 · Usuarios, roles y autenticación JWT
**A cargo:** Ulises · 17/11 al 18/11 · sub-tarjetas #69, #70, #71 y #72 · PR #73, #74, #75 y #76

- **Usuarios y roles:** el modelo de usuario propio, los 4 roles (Miembro, Refugio verificado, Staff y Admin) y el comando `seed`, que carga una cuenta de prueba por rol.
- **Autenticación:** registro, ingreso, renovación y cierre de sesión con JWT. Con "Recordarme" la sesión dura 30 días; sin tildarlo, 1 día.
- **Permisos por rol** reutilizables para cada endpoint, y un endpoint para consultar el usuario con sesión.
- **Swagger:** la documentación interactiva de la API.
- 58 tests, entre ellos la matriz completa de los 4 roles contra cada permiso.

**Decisiones:**
- Las reglas de negocio del registro (largo de la contraseña, código de verificación, email único) viven en una capa de servicios, no en las vistas.
- Toda la API exige sesión por defecto; los endpoints públicos se marcan uno por uno.
- El comando `seed` solo corre en modo desarrollo, para no ejecutarlo por accidente en producción.

**Problemas:**
- Quien ya había creado la base antes del usuario propio recibía un error de migraciones; se documentó borrar la base una única vez.
- Una contraseña incorrecta devolvía "prohibido" (403) en lugar de "no autorizado" (401); se corrigió en la vista base de autenticación.

### FR-02 · Layout común
**A cargo:** Ulises · 19/11 · sub-tarjetas #79, #80 y #81 · PR #82, #83 y #84

- Barra superior con logo, notificaciones, modo claro/oscuro y menú; pie de página institucional.
- Menú hamburguesa con las secciones del sitio, la sección actual resaltada y el bloque de sesión con la insignia del rol.
- Botón flotante de alerta, que cambia de destino según la página y se despliega en el celular.
- Botón Volver, que regresa a la página anterior dentro del sitio.

**Decisiones:**
- **Insignias de rol:** Admin y Staff comparten "🛡️ Staff Callejeros", el Refugio verificado lleva "✓ Refugio verificado" y el Miembro no lleva insignia.
- Las opciones del menú salen de una sola lista, para no repetir código.

**Problemas:**
- Distintas versiones de npm en el equipo cambiaban el archivo de dependencias; acordamos todos usar npm 11.21.3.
- El botón Volver no sabía de qué página venía la persona, porque Next no actualiza ese dato al navegar dentro del sitio; se resolvió guardando la ruta anterior en la sesión del navegador.
- Al cerrar el menú con el teclado, el foco se perdía; ahora vuelve al botón del menú.

### BK-03a · Modelos de mascotas (adelanto de v0.2)
**A cargo:** Ulises · 19/11 · sub-tarjeta #85 · PR #88

- Las tablas de mascotas, salud, fotos e historial de estados, con 9 mascotas de prueba (las 6 del maquetado y 3 en otros estados).

**Decisiones:** la posición de cada foto es única solo entre las fotos activas, para poder reemplazar una foto dada de baja.

**Problemas:** la revisión encontró que el panel de administración permitía borrar mascotas de verdad y cambiar su estado sin dejar historial. Se corrigió con baja lógica en el panel y el historial de solo lectura, en piezas reutilizables para los próximos modelos.

### Correcciones: datos de prueba y variables de entorno
**A cargo:** Franco · 18/11 y 19/11 · tarjeta BF-01 (#77) · PR #78 y #94

- Cada módulo del back guarda sus propios datos de prueba, y el comando `seed` los encuentra solo.
- Definimos el **estado de carga** (no estaba en el maquetado): un único componente compartido para toda espera de datos.
- El front no leía las variables de entorno al correr fuera de Docker; se corrigió la forma de cargarlas.

### FR-03 · Login, registro y recuperar contraseña
**A cargo:** Leandro · 19/11 al 20/11 · sub-tarjetas #89, #90 y #91 · PR #92, #93 y #95

- **Sesión y login:** la sesión con JWT, la pantalla de ingreso con validación y las pantallas protegidas, que piden ingresar y después vuelven a la página de origen.
- **Registro en 3 pasos:** datos, teléfono y código de verificación por SMS (maquetado: el código es siempre `8596`).
- **Recuperar contraseña en 3 pasos:** por email o teléfono, código y contraseña nueva.
- 55 tests del front en total.

**Decisiones:**
- La vuelta a la página de origen solo acepta rutas internas del sitio, para evitar redirecciones a sitios externos.
- Los botones naranjas con texto blanco usan un tono más oscuro para cumplir el contraste de accesibilidad.
- El código de verificación se define en un solo lugar de la configuración, y lo leen el back y el front.

**Problemas:**
- Al recargar una pantalla protegida con la sesión abierta, mandaba al login antes de leer la sesión; ahora muestra la pantalla de carga mientras la lee.
- En recuperar, pasar de email a teléfono y volver no restauraba el campo; se corrigió y se sumó el caso a los tests.
- Con un código incorrecto, ahora se vacían los casilleros y el foco vuelve al primero.

### Cierre de la versión
**A cargo:** Franco · 20/11 · tarjeta GE-01 (#67) · PR #96 y #97

- Sumamos al README las cuentas de prueba y la sección de versiones.
- Pasamos `develop` a `main`, publicamos la [Release v0.1](https://github.com/fbressan-itec/callejeros_app/releases/tag/v0.1) y cerramos el hito.
