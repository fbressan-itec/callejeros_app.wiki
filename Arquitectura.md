# Arquitectura

Cómo está armada la app: el **front** (Next.js, publicado en Vercel) le pide los datos a una **API REST** (Django, publicada en Render), que guarda todo en **PostgreSQL** y las fotos en **Cloudinary**. En el back, cada pedido pasa por tres capas: las vistas reciben y validan, los servicios aplican las reglas de negocio y los modelos guardan los datos.

**El documento completo tiene:**
- el diagrama de cómo se conectan las partes en producción y en local;
- las capas del back y qué hace cada una;
- las reglas de diseño (permisos en el back, validación en dos capas, baja lógica, JWT);
- cómo está organizado el front;
- qué cambió del maquetado a la app.

👉 **[Ver la arquitectura en el repositorio](https://github.com/fbressan-itec/callejeros_app/blob/develop/docs/arquitectura.md)**

Las tecnologías y para qué usamos cada una están en [Tecnologías](Tecnologías).
