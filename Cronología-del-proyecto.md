# Cronología del proyecto

## v0.1 · Bases del proyecto (noviembre 2026)

### Modelo de datos (DB-01)

Diseñamos las 18 tablas de la base antes de programar, con diagramas en el README. Practicamos trabajar con dos Pull Requests abiertos a la vez y resolver el conflicto entre ellos.

### Back: proyecto base (BK-01)

Django + Django REST Framework, con linter, tests y Docker desde el primer día.

![Ingreso al panel de administración de Django](imagenes/004-bk-01-admin.png)

*El back funcionando: pantalla de ingreso al panel de administración (BK-01, #4).*

### Front: proyecto base (FR-01)

Next.js + Tailwind 4 con los colores, sombras y fuentes del maquetado. Página provisoria para comprobar el tema.

| Escritorio | Celular (375px) |
| :---: | :---: |
| ![Inicio provisorio en escritorio](imagenes/019-fr-01-escritorio.png) | ![Inicio provisorio en el celular](imagenes/019-fr-01-375px.jpg) |

*Inicio provisorio (FR-01, #19). El inicio real llega en FR-05.*

**Decisiones de esta etapa:** Tailwind 4 en lugar de 3 (como el maquetado), un solo `.env` para back y front, tres controles automáticos obligatorios en cada Pull Request.
