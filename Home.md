# Callejeros Río Cuarto

Plataforma web comunitaria de **adopción responsable** y **alertas de animales en la calle** para Río Cuarto (Córdoba, Argentina). Proyecto integrador de la **Práctica Profesionalizante II**: Tecnicatura Superior en Desarrollo de Software, ITEC, 2026.

| Recurso | Dirección |
| :--- | :--- |
| 🌐 **Probá la app** | <https://callejeros-app.vercel.app> |
| 📘 **API (Swagger)** | <https://callejeros-api.onrender.com/api/docs/> |
| 💻 **Repositorio** | <https://github.com/fbressan-itec/callejeros_app> |
| 🎨 **Maquetado** | <https://github.com/fbressan-itec/callejeros_web> |

> **Versión actual: v0.2** · La primera visita a la app puede tardar alrededor de un minuto: el back gratis se apaga tras 15 minutos sin uso.

## Equipo

| Integrante | Rol | GitHub |
| :--- | :--- | :--- |
| Franco Nicolás Bressan Nadal | Product Owner & Tech Lead · Desarrollador full stack | [@fbressan-itec](https://github.com/fbressan-itec) |
| Ulises Cabrera | Desarrollador full stack · Tester | [@Ulicrack](https://github.com/Ulicrack) |
| Leandro Odetto | Desarrollador full stack · Tester | [@leandroitec](https://github.com/leandroitec) |

## Qué es

Hoy la información sobre animales en adopción o perdidos en Río Cuarto está repartida entre las webs de cada refugio, grupos de redes sociales y publicaciones sueltas. **Callejeros la reúne en un solo lugar**: es una plataforma comunitaria, no la web de un refugio, donde refugios, particulares y vecinos trabajan juntos.

## Cómo empezó

Todo empezó en el [**maquetado de Callejeros**](https://github.com/fbressan-itec/callejeros_web), el Proyecto Final de la materia **Interfaz de Usuario** (ITEC 2026): un prototipo navegable, hecho con HTML, Tailwind CSS y JavaScript, que muestra todas las pantallas y recorridos de la plataforma, pero simulados en el navegador, sin servidor. Ahí nacieron el diseño, las reglas y los dos aportes propios. Este proyecto toma ese maquetado como punto de partida y lo convierte en una aplicación real, con back, base de datos y front, publicada en internet.

## Qué ofrece

| Módulo | Qué se puede hacer | Estado |
| :--- | :--- | :--- |
| 👤 **Cuenta** | Registro, ingreso, recuperar la contraseña y 4 roles: Miembro, Refugio verificado, Staff y Admin. | ✅ v0.1 |
| 🐾 **Adopción responsable** | Catálogo con filtros y buscador, ficha de cada mascota con sus insignias, favoritos, publicación de mascotas revisada por Staff, cuestionario de adopción y su respuesta. | ✅ v0.2 |
| 🛡️ **Panel de Staff** | Aprobar o rechazar publicaciones, validar casos urgentes y responder solicitudes de adopción. | ✅ v0.2 |
| 🚨 **Alerta Callejeros** | Avisar de un animal perdido, avistado o en emergencia, con mapa y comentarios de los vecinos para hacer el seguimiento. | 🔜 v0.3 |
| 🔔 **Notificaciones** | Avisos dentro de la app cuando se aprueba una publicación o se responde una solicitud. | 🔜 v0.3 |
| 🤝 **Colaborar** | Donaciones, apadrinamiento de un rescatado y tienda solidaria (no vende: conecta). | 🔜 v0.4 |
| 📰 **Noticias y eventos** | Ferias de adopción, castraciones y colectas, con comentarios. | 🔜 v0.4 |

**Dos aportes propios del proyecto:** el **sistema de insignias**, que resume a cada animal con íconos calculados a partir de sus datos, y **Alerta Callejeros**, el seguimiento comunitario de los animales que todavía están en la calle.

## Cómo leer esta Wiki

**El proyecto**

| Página | Qué cuenta |
| :--- | :--- |
| [Versiones](Versiones) | Los hitos del proyecto y qué trae cada uno. |
| [Cómo trabajamos](Cómo-trabajamos) | El método de trabajo y un resumen de cada tarjeta, con capturas del avance. |
| [Bitácora de progreso](Bitácora-de-progreso) | La historia detallada: qué hicimos, qué decidimos y qué problemas resolvimos. |
| [Tecnologías](Tecnologías) | Las tecnologías que usamos y para qué. |
| [Cierre](Cierre) | Qué queda a futuro, agradecimientos y condiciones de uso. |

**Documentación técnica** (cada página resume el tema y enlaza al documento del repositorio)

| Página | Qué cuenta |
| :--- | :--- |
| [Arquitectura](Arquitectura) | Cómo se conectan las partes y cómo está organizado el código. |
| [Desarrollo local](Desarrollo-local) | Cómo levantar el proyecto, los datos de prueba y los tests. |
| [API](API) · [Swagger](Swagger) | Los endpoints, sus permisos y la documentación interactiva. |
| [Base de datos](Base-de-datos) | Las tablas, sus relaciones y sus reglas. |
| [Deploy](Deploy) | Cómo está publicada la app en Render y Vercel. |
| [Cómo contribuir](Cómo-contribuir) | Ramas, commits, Pull Requests y reglas del código. |
