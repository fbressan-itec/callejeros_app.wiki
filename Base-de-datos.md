# Base de datos

El modelo tiene **18 tablas**, agrupadas en cuentas y roles, adopción y colaborar, y comunidad (alertas, noticias, comentarios y notificaciones). Se diseñó completo antes de programar y se usa con el ORM de Django: SQLite en local y PostgreSQL en la app publicada. Ninguna fila de negocio se borra: todas usan **baja lógica**.

**El documento completo tiene:**
- la vista general de todas las tablas y sus relaciones;
- un diagrama entidad-relación por módulo, con sus campos;
- las convenciones (modelo base, historiales, nombres, valores fijos);
- qué guarda cada tabla y sus reglas;
- los índices para las búsquedas y los filtros.

👉 **[Ver la base de datos en el repositorio](https://github.com/fbressan-itec/callejeros_app/blob/develop/docs/base-de-datos.md)**

![Tablas de la base con los usuarios de prueba](imagenes/BK-02_DB_01.png)
