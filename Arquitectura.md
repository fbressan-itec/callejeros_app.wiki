# Arquitectura

Callejeros tiene dos partes que se hablan por una **API REST**: el **back** guarda los datos y aplica las reglas, y el **front** es lo que ve la persona en el navegador.

```
Navegador ──► Front (Next.js) ──► API REST (Django) ──► Base de datos (SQLite)
                                     │
                                     ├─ Vistas y serializers: reciben y validan cada pedido
                                     ├─ Servicios: las reglas de negocio
                                     └─ Modelos: los datos
```

Las reglas de negocio y los permisos de cada rol se controlan siempre en el back: ocultar un botón en el front no alcanza. Los datos se validan en las dos partes: en el front para avisar rápido, y en el back para que nada inválido llegue a la base.

## Del maquetado a la app

| | [Maquetado](https://github.com/fbressan-itec/callejeros_web) | Esta app |
| :--- | :--- | :--- |
| Pantallas | HTML, una página por sección | Next.js + React |
| Estilos | Tailwind CSS 3 | Tailwind CSS 4, con el mismo diseño |
| Lógica | JavaScript en el navegador | Reglas de negocio en el back (Django) |
| Datos | Guardados en el navegador (LocalStorage) | Base de datos (SQLite) |
| Sesión y roles | Simulados con botones de prueba | Ingreso con JWT y permisos por rol en cada endpoint |

## Tecnologías y para qué las usamos

### Back

| Tecnología | Para qué |
| :--- | :--- |
| **Python 3.13 + Django 5.2** | El servidor: modelos, panel de administración y migraciones de la base. |
| **Django REST Framework** | La API REST que consume el front. |
| **SimpleJWT** | El ingreso con tokens JWT, con "Recordarme" y cierre de sesión. |
| **drf-spectacular** | La documentación interactiva de la API (Swagger). |
| **django-cors-headers** | Que solo el front pueda llamar a la API desde el navegador. |
| **django-environ** | Leer la configuración y los secretos del `.env`, fuera del código. |
| **Pillow** | Las fotos de las mascotas. |
| **uv** | Instalar Python y las dependencias con versiones fijas. |
| **pytest + factory_boy** | Los tests del back y sus datos de prueba. |
| **ruff** | El linter y el formato del código Python. |

### Base de datos

| Tecnología | Para qué |
| :--- | :--- |
| **SQLite** | La base del proyecto (un archivo, sin instalar nada). Si se publica, pasar a PostgreSQL solo cambia la configuración. |
| **ORM de Django** | Leer y escribir la base sin SQL a mano. |
| **Mermaid** | Los diagramas entidad-relación del [README](https://github.com/fbressan-itec/callejeros_app#base-de-datos). |

### Front

| Tecnología | Para qué |
| :--- | :--- |
| **Next.js 16 + React 19** | Las pantallas y la navegación, cada una con su propia dirección. |
| **TypeScript** | Detectar errores antes de correr el código. |
| **Tailwind CSS 4** | Los estilos, con los colores, sombras y fuentes del maquetado. |
| **next-themes** | El modo claro y oscuro. |
| **react-hook-form + zod** | Los formularios y su validación. |
| **Vitest + Testing Library** | Los tests del front. |
| **ESLint + Prettier** | El linter y el formato del código. |

### Equipo y entrega

| Tecnología | Para qué |
| :--- | :--- |
| **Git + GitHub** | El código, las ramas y los Pull Requests con revisión. |
| **GitHub Projects** | El tablero Kanban con las tarjetas. |
| **GitHub Actions** | Los controles automáticos en cada PR: commits, nombre de rama, back y front. |
| **Docker + Docker Compose** | Levantar todo sin instalar Python ni Node. |
| **GitHub Wiki** | Esta documentación. |

## Base de datos

El modelo tiene 18 tablas, agrupadas en cuentas, adopción, colaborar y comunidad. Todas las tablas de negocio usan **baja lógica**: nada se borra, se desactiva. El diagrama completo está en el [README](https://github.com/fbressan-itec/callejeros_app#base-de-datos).

![Tablas de la base con los usuarios de prueba](imagenes/BK-02_DB_01.png)

## API

La API vive bajo `/api/` y está documentada con Swagger: con el back levantado, se prueba en <http://localhost:8000/api/docs/>.

![Swagger con los endpoints de autenticación](imagenes/BK-02_SWAGGER_01.png)
