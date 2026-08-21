# Gobernanza del proyecto

Espejo legible de
[`docs/PROJECT_MANAGEMENT.md`](https://github.com/TomasPosada0626/PawFound/blob/main/docs/PROJECT_MANAGEMENT.md)
en el repositorio, que es la versión canónica.

## Tablero

[GitHub Project](https://github.com/users/TomasPosada0626/projects) con las columnas:

`Backlog` → `Ready` → `In progress` → `In review` → `Done`

Cada Issue tiene responsable, prioridad, estimación ligera (`points: *`) y criterio de
aceptación explícito en el cuerpo.

## Labels

| Grupo | Labels |
| --- | --- |
| Tipo | `type: feature`, `type: bug`, `type: docs`, `type: chore`, `type: epic` |
| Prioridad | `priority: critical`, `priority: high`, `priority: medium`, `priority: low` |
| Estado | `status: backlog`, `status: ready`, `status: in-progress`, `status: blocked`, `status: needs-triage` |
| Área | `area: product`, `area: design`, `area: backend`, `area: mobile`, `area: platform`, `area: security`, `area: legal` |
| Plataforma | `platform: android`, `platform: api`, `platform: infrastructure` |
| Seguridad y legal | `security`, `legal`, `privacy` |
| Estimación | `points: 1`, `points: 2`, `points: 3`, `points: 5`, `points: 8` |
| Dependencias | `dependency: blocked`, `dependency: external` |

Además se conservan `good first issue`, `help wanted` y `accessibility` de GitHub.

## Hitos

1. [Fase 0 — Fundación](https://github.com/TomasPosada0626/PawFound/milestone/1): visión, documentación, gobernanza y backlog inicial.
2. [Fase 1 — Descubrimiento](https://github.com/TomasPosada0626/PawFound/milestone/2): investigación de usuarios, requisitos y definición de MVP.
3. [Fase 2 — Diseño](https://github.com/TomasPosada0626/PawFound/milestone/3): flujos, prototipo y criterios de accesibilidad.
4. [Fase 3 — MVP (v0.1.0)](https://github.com/TomasPosada0626/PawFound/milestone/4): implementación, pruebas y piloto.
5. [Fase 4 — Lanzamiento Android](https://github.com/TomasPosada0626/PawFound/milestone/5): operación, métricas y mejora continua.

Sin fecha límite fijada todavía — no hay una fecha de lanzamiento comprometida.

## Épicas

Cada épica es una Issue `type: epic` con checklist de las issues que agrupa:

- [#2 — Producto y descubrimiento](https://github.com/TomasPosada0626/PawFound/issues/2)
- [#3 — Experiencia móvil](https://github.com/TomasPosada0626/PawFound/issues/3)
- [#4 — Plataforma y datos](https://github.com/TomasPosada0626/PawFound/issues/4)
- [#5 — Seguridad y privacidad](https://github.com/TomasPosada0626/PawFound/issues/5)
- [#6 — Operaciones de lanzamiento](https://github.com/TomasPosada0626/PawFound/issues/6)

El backlog completo (issues #7 a #51) está repartido entre estas cinco épicas; ver el
checklist de cada Issue de épica para la lista actualizada.

## Sprints

Cadencia de dos semanas. La planificación selecciona únicamente issues `status: ready`,
con dependencias resueltas (sin `dependency: blocked` activo) y capacidad explícita del
equipo. La revisión del sprint verifica los criterios de aceptación de cada Issue cerrada;
la retrospectiva registra mejoras accionables para el siguiente sprint.

## Definición de listo

Una Issue está lista (`status: ready`) cuando tiene contexto, alcance, criterio de
aceptación, riesgos conocidos y dependencias identificadas — no solo un título.

## Definición de terminado

Una tarea está terminada cuando cumple sus criterios de aceptación, está revisada,
documentada y validada de forma proporcional al riesgo. Para cualquier cambio de código
(no documentación), además: pruebas unitarias, análisis estático sin hallazgos nuevos,
pruebas end-to-end del flujo completo afectado, pruebas de vulnerabilidades, y cobertura
≥ 80 % en el código nuevo o modificado — ver
[Arquitectura técnica § Estrategia de pruebas y seguridad](Arquitectura-tecnica#estrategia-de-pruebas-y-seguridad).

## Ver también

- [Visión y producto](Vision-y-producto)
- [Flujo de contribución](Flujo-de-contribucion)
