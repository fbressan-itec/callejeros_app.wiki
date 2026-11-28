# Deploy

La app está publicada en internet:

| Parte | Dirección | Servicio |
| :--- | :--- | :--- |
| Front | <https://callejeros-app.vercel.app> | Vercel |
| API y Swagger | <https://callejeros-api.onrender.com/api/docs/> | Render |
| Admin de Django | <https://callejeros-api.onrender.com/admin/> | Render |

El back corre en **Render** con una imagen de Docker de producción, la base es un **PostgreSQL** de Render y las fotos se guardan en **Cloudinary**. El front está en **Vercel**. Los dos se publican solos cada vez que una versión nueva llega a la rama `main`.

**El documento completo tiene** la configuración de cada servicio paso a paso, sus variables de entorno, las limitaciones del plan gratis y cómo probar la imagen de producción en tu compu.

👉 **[Ver el deploy en el repositorio](https://github.com/fbressan-itec/callejeros_app/blob/develop/docs/deploy.md)**

> La primera visita puede tardar alrededor de un minuto: el back gratis se apaga tras 15 minutos sin uso.
