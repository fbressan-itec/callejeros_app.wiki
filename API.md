# API

El back expone una **API REST** bajo `/api/`: autenticación con JWT, administración de usuarios, mascotas (catálogo, ficha, publicar, favoritos y revisión de Staff) y solicitudes de adopción. Cada endpoint controla en el back el permiso del rol que lo llama.

**El documento completo tiene** cada endpoint con su permiso, sus parámetros y sus reglas (por ejemplo, cuándo una mascota vuelve a revisión o qué datos se comparten al aprobar una solicitud), más cómo se calculan las insignias y cómo funciona el flujo de revisión.

👉 **[Ver la API en el repositorio](https://github.com/fbressan-itec/callejeros_app/blob/develop/docs/api.md)**

Para probarla directamente, está [Swagger](Swagger). Una tabla resumida de todos los endpoints está en el [README](https://github.com/fbressan-itec/callejeros_app#api).
