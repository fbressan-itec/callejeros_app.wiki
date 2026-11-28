# Tecnologías

Callejeros tiene dos partes que se hablan por una **API REST**: el **back** guarda los datos y aplica las reglas, y el **front** es lo que ve la persona en el navegador. Cómo se conectan y cómo está organizado el código: [Arquitectura](Arquitectura).

## Back

| Tecnología | Para qué |
| :--- | :--- |
| **Python 3.13 + Django 5.2** | El servidor: modelos, panel de administración y migraciones de la base. |
| **Django REST Framework** | La API REST que consume el front. |
| **django-filter** | Los filtros y la búsqueda del catálogo de mascotas. |
| **SimpleJWT** | El ingreso con tokens JWT, con "Recordarme" y cierre de sesión. |
| **drf-spectacular** | La documentación interactiva de la API ([Swagger](Swagger)). |
| **django-cors-headers** | Que solo el front pueda llamar a la API desde el navegador. |
| **django-environ** | Leer la configuración y los secretos del `.env`, fuera del código. |
| **Pillow** | Validar las fotos de las mascotas (formato real y tamaño). |
| **gunicorn + WhiteNoise** | Correr el back en producción y servir los estilos del admin y de Swagger. |
| **uv** | Instalar Python y las dependencias con versiones fijas. |
| **pytest + factory_boy** | Los tests del back y sus datos de prueba. |
| **ruff** | El linter y el formato del código Python. |

## Base de datos

| Tecnología | Para qué |
| :--- | :--- |
| **ORM de Django** | Leer y escribir la base sin SQL a mano. |
| **SQLite** | La base en la compu de cada uno: un archivo, sin instalar nada. |
| **PostgreSQL** | La base de la app publicada. Pasar de SQLite a PostgreSQL solo cambió la configuración. |
| **Mermaid** | Los diagramas entidad-relación de la [base de datos](Base-de-datos). |

## Front

| Tecnología | Para qué |
| :--- | :--- |
| **Next.js 16 + React 19** | Las pantallas y la navegación, cada una con su propia dirección. |
| **TypeScript** | Detectar errores antes de correr el código. |
| **Tailwind CSS 4** | Los estilos, con los colores, sombras y fuentes del maquetado. |
| **next-themes** | El modo claro y oscuro. |
| **react-hook-form + zod** | Los formularios y su validación. |
| **Vitest + Testing Library** | Los tests del front. |
| **ESLint + Prettier** | El linter y el formato del código. |

## Publicación

| Tecnología | Para qué |
| :--- | :--- |
| **Render** | Publicar el back (con Docker) y la base PostgreSQL. |
| **Vercel** | Publicar el front, y armar una vista previa de cada Pull Request. |
| **Cloudinary** | Guardar las fotos de las mascotas en la app publicada. |

Detalle de la configuración: [Deploy](Deploy).

## Equipo y entrega

| Tecnología | Para qué |
| :--- | :--- |
| **Git + GitHub** | El código, las ramas y los Pull Requests con revisión. |
| **GitHub Projects** | El tablero Kanban con las tarjetas. |
| **GitHub Actions** | Los controles automáticos en cada PR: commits, nombre de rama, back y front. |
| **GitHub Discussions** | Las decisiones del grupo y las guías para trabajar en el proyecto. |
| **Docker + Docker Compose** | Levantar todo sin instalar Python ni Node, y la imagen del back en producción. |
| **GitHub Wiki** | Esta documentación. |
