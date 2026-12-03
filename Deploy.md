# Deploy

La app está publicada en internet:

| Parte | Dirección | Servicio |
| :--- | :--- | :--- |
| Front | <https://callejeros-app.vercel.app> | Vercel |
| API y Swagger | <https://callejeros-api.onrender.com/api/docs/> | Render |
| Admin de Django | <https://callejeros-api.onrender.com/admin/> | Render |

**Cuentas de la demo** (todas con la contraseña `seed_password_test_123`):

| Rol | Correo | Qué permite probar |
| :--- | :--- | :--- |
| Miembro | `miembro@callejeros.ar` | Favoritos, publicar mascotas y el cuestionario de adopción. |
| Refugio verificado | `refugio@callejeros.ar` | Lo mismo que Miembro, con la insignia de refugio y su dirección pública. |
| Staff | `staff@callejeros.ar` | El panel de Staff: revisar publicaciones y solicitudes. |
| Admin | `admin@callejeros.ar` | Lo mismo que Staff, más el panel de Django. |

**Vecinos de los comentarios** (14 Miembros ficticios, con la misma contraseña). Estarán en la demo cuando se publique la versión con los comentarios (BK-10):

| Nombre | Correo |
| :--- | :--- |
| Carla M | `carla@vecinos.callejeros.ar` |
| Diego R | `diego@vecinos.callejeros.ar` |
| Sofía L | `sofia@vecinos.callejeros.ar` |
| Marcelo P | `marcelo@vecinos.callejeros.ar` |
| Lucía G | `lucia@vecinos.callejeros.ar` |
| Veterinaria Pasteur | `veterinaria@vecinos.callejeros.ar` |
| Javier T | `javier@vecinos.callejeros.ar` |
| Ana B | `ana@vecinos.callejeros.ar` |
| Rocío F | `rocio@vecinos.callejeros.ar` |
| Martín S | `martin@vecinos.callejeros.ar` |
| Florencia D | `florencia@vecinos.callejeros.ar` |
| Gustavo A | `gustavo@vecinos.callejeros.ar` |
| Mariana C | `mariana@vecinos.callejeros.ar` |
| Raúl V | `raul@vecinos.callejeros.ar` |

Son datos de prueba: cada vez que el back arranca, se restauran las cuentas y los datos de la demo.

El back corre en **Render** con una imagen de Docker de producción, la base es un **PostgreSQL** de Render y las fotos se guardan en **Cloudinary**. El front está en **Vercel**. Los dos se publican solos cada vez que una versión nueva llega a la rama `main`.

**El documento completo tiene** la configuración de cada servicio paso a paso, sus variables de entorno, las limitaciones del plan gratis y cómo probar la imagen de producción en tu compu.

👉 **[Ver el deploy en el repositorio](https://github.com/fbressan-itec/callejeros_app/blob/develop/docs/deploy.md)**

> La primera visita puede tardar alrededor de un minuto: el back gratis se apaga tras 15 minutos sin uso.
