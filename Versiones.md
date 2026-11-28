# Versiones

Cada versión es un hito del [tablero](https://github.com/users/fbressan-itec/projects/1). Al cerrarlo, el trabajo integrado pasa a la rama principal (`main`), se publica una [Release](https://github.com/fbressan-itec/callejeros_app/releases) con sus notas y, desde la v0.2, la app publicada se actualiza sola.

| Versión | Estado | Qué trae |
| :--- | :--- | :--- |
| [**v0.1**](https://github.com/fbressan-itec/callejeros_app/releases/tag/v0.1) | ✅ Publicada (20/11/2026) | Proyecto base, base de datos, cuentas con 4 roles y las pantallas de ingreso, registro y recuperar contraseña. |
| [**v0.2**](https://github.com/fbressan-itec/callejeros_app/releases/tag/v0.2) | ✅ Publicada (27/11/2026) | Adopción: catálogo, ficha con insignias, favoritos, publicar mascotas, cuestionario de adopción y panel de Staff. La app, publicada en internet. |
| v0.3 | Pendiente | Alertas con mapa, comentarios y notificaciones. |
| v0.4 | Pendiente | Apadrinamiento, tienda, noticias, Mi Cuenta y panel de Admin. |
| v1.0 | Pendiente | Cierre: revisión de accesibilidad, de la API y de los tests, y documentación final. |

## v0.2 · Adopción

El circuito completo de adopción responsable, desde el catálogo hasta la respuesta del equipo de Staff, y la app publicada en internet.

- **Catálogo:** mascotas por especie, filtros avanzados (edad, sociabilidad, convivencia, castración, urgencia, sexo), buscador por nombre, adoptadas y favoritos.
- **Ficha de la mascota:** fotos, **insignias calculadas** a partir de sus datos (edad legible, sociabilidad, convivencia, castración, caso urgente), salud y notas.
- **Publicar:** cualquier cuenta puede publicar una mascota con fotos; queda **en revisión** hasta que Staff la apruebe. Desde "Mis publicaciones" se edita, se marca como adoptada o se da de baja.
- **Adoptar:** un cuestionario de 4 pasos (datos, hogar, experiencia y compromiso) y una página para seguir la respuesta. Si se aprueba, se comparte el contacto de quien publicó.
- **Panel de Staff:** aprobar o rechazar publicaciones, validar casos urgentes y responder las solicitudes de adopción.
- **Adelantos:** administración de usuarios y roles desde el panel de Django y la API, fotos reales en los datos de prueba, y la **app publicada** en Vercel y Render, con la base en PostgreSQL y las fotos en Cloudinary.

Detalle tarjeta por tarjeta en [Cómo trabajamos](Cómo-trabajamos) y en la [Bitácora de progreso](Bitácora-de-progreso).

## v0.1 · Base del proyecto, cuentas y autenticación

La app funcionando de punta a punta: back y front conectados, con Docker y controles automáticos desde el primer día.

- **Base de datos:** el modelo completo diseñado antes de programar.
- **Back:** usuarios, 4 roles, ingreso con JWT, permisos por rol y documentación de la API (Swagger).
- **Front:** barra superior, menú, modo oscuro, pie de página, botón de alerta, y las pantallas de ingreso, registro y recuperar contraseña.
- **Adelanto de v0.2:** los modelos de mascotas.
