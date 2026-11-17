# Cómo trabajamos

## Tablero y tarjetas

Todo el trabajo está en un [tablero Kanban](https://github.com/users/fbressan-itec/projects/1) (Backlog · Para hacer · En curso · En revisión · Hecho). Cada funcionalidad es una **tarjeta épica** (por ejemplo, FR-01 · Proyecto base del front) que, al tomarla, se divide en **sub-tarjetas** chicas: cada sub-tarjeta es una rama y un Pull Request.

## Ramas (GitFlow simplificado)

```
main ──────────────●──────────────   versiones (v0.1, v0.2…)
                    \
develop ──●──●──●───●──●──●───────   integración (solo por PR)
           \   /     \   /
feature/43-…●─●       ●─●  feature/56-…
```

- `main`: versiones entregables.
- `develop`: integración; nadie sube directo, todo entra por Pull Request.
- `feature/<n° de tarjeta>-<nombre>`: una por sub-tarjeta.

## Pull Requests y revisión

1. Quien termina una tarjeta abre un **Pull Request** hacia `develop` con la plantilla completa y `Closes #<n°>`.
2. GitHub corre **tres controles obligatorios**: mensajes de commit (`commitlint`), back (ruff + pytest) y front (ESLint + Vitest). Si alguno falla, no se puede mergear.
3. Un integrante revisa y aprueba (revisión cruzada). Se mergea con *merge commit*, para que cada commit quede visible.

## Inteligencia artificial

Cada integrante trabaja con su propia IA (Claude Code, Gemini en Antigravity). Las tres leen el mismo contexto: las reglas del proyecto, el alcance, el maquetado y las decisiones del grupo. Así el código sale con el mismo criterio sin importar quién lo escriba.
