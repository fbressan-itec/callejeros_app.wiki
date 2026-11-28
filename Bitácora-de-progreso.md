# Bitácora de progreso

La historia del proyecto, hito por hito: qué hicimos, qué decidimos y qué problemas resolvimos. Sale de los registros que cada integrante escribe al terminar cada sesión de trabajo. Para ver el avance con capturas, ver [Cómo trabajamos](Cómo-trabajamos).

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

---

## v0.2 · Adopción

**Del 20/11 al 27/11/2026** · 11 épicas, 26 sub-tarjetas y 40 Pull Requests · [Release v0.2](https://github.com/fbressan-itec/callejeros_app/releases/tag/v0.2)

### BK-03 · Mascotas y fotos
**A cargo:** Ulises · 20/11 · sub-tarjetas #86 y #87 · PR #98 y #99

- **Publicar, editar, adoptar y dar de baja** mascotas, con un validador de fotos reutilizable que revisa el formato real del archivo (JPG, PNG o WEBP) y el tamaño (hasta 5 MB).
- **Catálogo público** con filtros (especie, sexo, edad, sociabilidad, convivencia, castración, urgentes, adoptadas) y búsqueda por nombre, de a 12 por página, y la ficha de cada mascota.
- 53 tests nuevos del back.

**Decisiones:**
- Si quien publicó edita una mascota ya publicada, vuelve a revisión y queda en el historial.
- La ficha pública no muestra el teléfono de contacto ni los datos internos de la urgencia; solo los ven quien publicó, Staff y Admin.
- Una mascota en revisión o rechazada responde "no encontrada" a terceros, para no revelar que existe.
- Los cortes de edad (cachorro, adulto, senior) se calculan en un solo lugar y los usan el filtro y la ficha.

**Problemas:** al publicar con fotos (formulario `multipart`), los datos de salud anidados se perdían y los sí/no sin marcar llegaban como "no". Se resolvió leyendo la salud como JSON y exigiendo que esos campos vengan informados.

### BK-04 · Insignias calculadas
**A cargo:** Leandro · 20/11 al 22/11 · sub-tarjetas #100 y #101 · PR #102 y #109

- El servicio que calcula las insignias de cada mascota y su edad legible ("8 Años", "Menos de 1 Mes"), con 38 casos de prueba: cada insignia, su orden, sus variantes y los bordes de edad (incluido el 29 de febrero).
- Las insignias se exponen en todas las respuestas de mascotas, en el mismo orden, tono e ícono del maquetado.

**Decisiones:** cada insignia viaja como datos (`key`, `tone`, `icon`, `text`), sin HTML, y nunca se aceptan desde el cliente: solo las calcula el back.

**Problemas:** en la revisión apareció que una mascota de 7 años y meses decía "Senior (más de 7 años): 7 años". Se unificó el corte de senior en 8 años cumplidos, en la insignia y en el filtro.

### BK-05 · Favoritos
**A cargo:** Ulises · 23/11 · sub-tarjetas #115 y #116 · PR #117 y #120

- El modelo de favoritos con su migración, admin y datos de prueba.
- Marcar y quitar favoritos, la lista propia, el filtro en el catálogo y el campo "es favorito" en cada mascota.

**Decisiones:**
- Quitar un favorito es una baja lógica; volver a marcarlo reactiva el mismo registro, sin duplicar filas.
- Marcar y quitar son dos endpoints que se pueden repetir sin efectos raros (por ejemplo, ante un doble clic).
- "Es favorito" se calcula en la misma consulta del catálogo, sin una consulta extra por mascota.

**Problemas:** en la revisión apareció que el filtro "no favoritos" podía ocultar mascotas marcadas por otros usuarios; se corrigió y se sumó el test.

### BK-06 · Revisión de publicaciones por Staff
**A cargo:** Franco · 22/11 · sub-tarjetas #103, #104 y #105 · PR #106, #107 y #108

- **Aprobar y rechazar** publicaciones, con el motivo y quién lo hizo en el historial.
- **Validar el caso urgente** que pide quien publica (o quitarle la validación si deja de estar en riesgo).
- **La cola de revisión** del panel: primero las urgentes y, dentro de cada grupo, la más vieja primero.

**Decisiones:** el flujo de revisión se escribió una sola vez, reutilizable: las mascotas lo usan ahora y los productos de la tienda lo van a usar después. Tiene ganchos para enchufar las notificaciones.

**Problemas:** si dos personas de Staff revisaban la misma mascota a la vez, la segunda podía pisar a la primera. Ahora la fila queda bloqueada mientras se revisa y la segunda recibe un aviso.

### BK-07 · Solicitudes de adopción
**A cargo:** Leandro · 22/11 al 23/11 · sub-tarjetas #110 y #111 · PR #112, #113 y #114

- Una app nueva para las solicitudes: postularse a adoptar, consultar mis solicitudes y el detalle de cada una.
- La revisión desde Staff: la cola de pendientes, aprobar y desaprobar con motivo.
- Al aprobar, se valida que la mascota siga disponible.

**Decisiones:**
- El contacto de quien publicó solo se comparte cuando la solicitud está aprobada; nunca la dirección de la cuenta.
- Se pueden aprobar varias solicitudes para la misma mascota: aprobar habilita a conocerla, no la entrega.

### FR-05 · Inicio
**A cargo:** Franco · 23/11 · sub-tarjetas #123 y #124 · PR #125 y #126

- La portada del maquetado: carrusel institucional, secciones fijas y "Sobre nosotros".
- Las últimas 3 mascotas publicadas y el contador de mascotas en adopción, traídos de la API, con su pantalla de carga, error y estado vacío.

**Decisiones:** el "carrusel de mascotas" de la tarjeta era un error: el carrusel del inicio es el institucional y las mascotas van en su propia sección. Se corrigió la tarjeta.

**Problemas:** Tailwind 4 aplica el alto de línea distinto que Tailwind 3 cuando hay tamaños por pantalla, y el título del carrusel quedaba más alto en escritorio. Se igualó con clases explícitas.

### FR-06 · Catálogo de adopción
**A cargo:** Ulises · 23/11 al 26/11 · sub-tarjetas #129, #130 y #131 · PR #139, #161 y #167

- La página `/adopciones` con las tarjetas de cada mascota, pestañas por especie y paginación.
- El modal de filtros avanzados del maquetado, con buscador, adoptadas, favoritos y el contador de filtros activos.
- Favoritos desde la tarjeta: se marcan al instante y, si falla, vuelven atrás con un aviso. Sin sesión, el corazón y "+ Publicar" abren "Iniciá sesión para continuar".

**Decisiones:**
- Los filtros se aplican recién al tocar "Ver resultados", como en el maquetado, para no consultar la API en cada cambio.
- En el celular, "Filtros" y "+" bajan juntos a una segunda fila para no cortarse contra el borde.

**Problemas:**
- El modal de filtros no dejaba hacer scroll en pantallas chicas; se cambió la estructura del formulario y se volvió a comparar en los cuatro escenarios (celular y escritorio, claro y oscuro).
- Al volver de iniciar sesión, el aviso de "Iniciá sesión" quedaba abierto sobre el catálogo; ahora se cierra solo cuando hay sesión.

### FR-07 · Ficha de mascota
**A cargo:** Leandro · 23/11 · sub-tarjetas #118 y #119 · PR #121 y #128

- La ruta `/mascotas/[id]` con la barra superior, el carrusel de fotos y sus estados de carga y error.
- Las insignias con su explicación al tocarlas, los padrinos, los desplegables de descripción, salud y notas, las acciones y el estado "adoptada".

**Decisiones:** la renovación de la sesión se centralizó en una sola función, que usan tanto las pantallas privadas como las públicas que muestran más datos con sesión.

**Problemas:** Next 16 no deja leer la ruta actual fuera de un `Suspense` al armar páginas dinámicas; se envolvieron la barra superior y el botón de alerta.

### FR-08 · Publicar, editar y dar de baja
**A cargo:** Leandro · 25/11 al 26/11 · sub-tarjetas #154, #155 y #156 · PR #157, #158 y #159

- **Publicar:** el formulario con validaciones en las dos capas, las fotos obligatorias y la confirmación "en revisión".
- **Mis publicaciones:** el listado propio con sus estados, marcar adoptada y dar de baja con confirmación.
- **Editar:** el mismo formulario precargado y la gestión de las fotos del carrusel.

**Decisiones:**
- Publicar es una página propia (`/adopciones/publicar`) y no un modal, para reutilizar el formulario al editar.
- "Mis publicaciones" no existe en el maquetado: se diseñó con su sistema de diseño y sus piezas compartidas.

**Problemas:** guardar el formulario de edición sin cambiar nada mandaba la mascota a revisión; se corrigió en el back (ver BF-01) y el front avisa "No hiciste cambios".

### FR-09 · Cuestionario de adopción y respuesta
**A cargo:** Franco · 24/11 · sub-tarjetas #141, #142 y #143 · PR #144, #147 y #148

- **Un cuestionario más completo** que el del maquetado, armado a partir de formularios de refugios y guías de adopción responsable: vivienda (propia o alquilada, y si el alquiler permite mascotas), quiénes viven, experiencia, horas solo, quién lo cuida en viajes, qué haría si no puede seguir, y compromisos de castración, seguimiento y veracidad.
- **La página de respuesta** (`/solicitudes/[id]`), que se actualiza sola: en revisión, aprobada (con el contacto y, si es un refugio, su dirección pública) o rechazada (con el motivo).
- **El cuestionario en la ficha**, en 4 pasos, validado paso a paso.

**Decisiones:**
- Se publicó en Discussions (#146) qué cambia en el cuestionario y al aprobar, antes de aplicarlo.
- Los mensajes de error del front son los mismos que los del back.
- Los botones verdes usan un tono más oscuro que el maquetado para cumplir el contraste de accesibilidad.

**Problemas:** la regla del alquiler depende de otra respuesta y la validación no la mostraba si había otros errores; ahora sale junto con los demás.

### FR-10 · Panel de Staff
**A cargo:** Franco · 24/11 · sub-tarjetas #149 y #150 · PR #152 y #153

- La página `/panel-staff`, solo para Staff y Admin, con la pestaña de solicitudes de adopción (aprobar o desaprobar con motivo).
- La pestaña de publicaciones en revisión, con la ficha de gestión de cada mascota, aprobar, rechazar y validar el caso urgente.

**Decisiones:** un **panel único** para Staff y Admin, con pestañas según el rol, en lugar de paneles separados (publicado en Discussions, #151). La cola se armó con piezas compartidas para que las próximas pestañas (alertas, comentarios, productos) la reutilicen.

### Adelantos de próximas versiones

**DB-02a · Fotos reales en los datos de prueba** · Franco · 26/11 · PR #163
- Los rectángulos de un color se reemplazaron por fotos reales libres de derechos, guardadas en el repositorio para que los datos de prueba anden sin internet (decisión del grupo en Discussions, #136).
- Los datos de prueba se pueden volver a cargar sin duplicar y sin pisar lo que se cambió desde la app.

**BK-15 · Administración de usuarios** · Leandro · 27/11 · sub-tarjetas #164, #168 y #169 · PR #170, #171 y #172
- Cambiar el rol y desactivar o reactivar cuentas desde el panel de Django y desde una API solo para Admin, con historial y sin que un Admin pueda dejar el sistema sin administradores.
- El contenido de una cuenta desactivada deja de mostrarse en el catálogo, los favoritos y las colas de revisión, sin borrar ni modificar datos.
- En la revisión apareció que el formulario de contraseña de Django 5.1 permitía desactivar el ingreso de una cuenta sin pasar por la baja lógica; se quitó esa opción.

**CR-04 · Publicación en línea** · Franco · 27/11 · sub-tarjetas #176, #177 y #178 · PR #179, #180 y #183
- **Back listo para producción:** servidor de producción, estilos del admin y de Swagger, PostgreSQL y protecciones de HTTPS, con una imagen de Docker propia.
- **Fotos en Cloudinary:** el servidor gratis borra sus archivos en cada reinicio, así que las fotos se guardan aparte.
- **Publicación:** el back y la base en Render, el front en Vercel, los dos desde `main`. Antes se probó la app de punta a punta con cada rol.
- **Decisión:** publicar solo versiones cerradas; por eso se sacó la v0.2 antes de publicar.

**BF-01 · Correcciones** · Franco · PR #122, #127, #160 y #166
- Las fotos subidas no se veían en desarrollo: faltaba servirlas desde Django.
- Un test de la ficha fallaba solo en máquinas lentas: esperaba el título antes de que se actualizara.
- Una edición sin cambios ya no manda la mascota a revisión: el back compara con lo guardado.
- La casilla de seguimiento del cuestionario nombra a quien publicó.

### Cierre de la versión
**A cargo:** Franco · 27/11 · tarjeta GE-01 (#67) · PR #181 y #182

- Pasamos `develop` a `main`, publicamos la [Release v0.2](https://github.com/fbressan-itec/callejeros_app/releases/tag/v0.2) y cerramos el hito.
- Reorganizamos el README como portada del proyecto y pasamos la documentación técnica a `docs/` (PR #184).
