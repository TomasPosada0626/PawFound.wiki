# PawFound Wiki

> **Conectamos patas, reunimos familias.**

PawFound es una aplicación móvil gratuita para Android que ayuda a reportar mascotas perdidas o encontradas, conectar a personas cercanas y aumentar las posibilidades de reunir mascotas con sus familias.

La aplicación enviará alertas de mascotas perdidas a usuarios cercanos que hayan dado su consentimiento, mediante notificaciones push y sin revelar ubicaciones exactas.

![Logo de PawFound](URL_DEL_LOGO_CUANDO_ESTE_DISPONIBLE)

---

## Estado del proyecto

- **Plataforma inicial:** Android
- **Estado:** Planificación y preparación técnica
- **Versión objetivo inicial:** `v0.1.0`
- **Idioma inicial:** Español
- **Segundo idioma:** Inglés
- **Repositorio:** [PawFound](https://github.com/TomasPosada0626/PawFound)

---

## Principios del proyecto

PawFound se construye bajo estos principios no negociables:

- Seguridad y privacidad desde el diseño.
- Ubicación aproximada por defecto.
- Accesibilidad, facilidad de uso y diseño adaptable a todo tipo de celulares.
- Código limpio, modular, probado y documentado.
- Moderación responsable del contenido y protección ante abuso.
- Transparencia en el tratamiento de datos.
- Desarrollo incremental, con calidad verificable en cada fase.

---

## Arquitectura y tecnologías

| Área | Tecnología |
|---|---|
| Aplicación móvil | React Native + Expo + TypeScript |
| Backend | Go |
| API HTTP | Chi + OpenAPI |
| Tiempo real | WebSockets |
| Base de datos | PostgreSQL + PostGIS |
| Acceso a datos | pgx + sqlc |
| Imágenes | Cloudflare R2 |
| Notificaciones Android | Firebase Cloud Messaging |
| Caché y límites | Upstash Redis |
| Errores y observabilidad | Sentry + logs estructurados |
| Pruebas y CI | GitHub Actions |
| Entorno local | Docker Compose |

---

## Flujo de trabajo Git

```text
main
└── develop
    └── feature/ID-nombre-corto
```

`main` es la rama de producción, `develop` integra trabajo en curso, y cada tarea vive en
`feature/<issue>-<nombre-corto>` (por ejemplo `feature/1-gobierno-repositorio`), fusionada a
`develop` por pull request usando la [plantilla de PR](https://github.com/TomasPosada0626/PawFound/blob/main/.github/pull_request_template.md).
Detalle completo en [Flujo de contribución](Flujo-de-contribucion).

---

## Contenido de la wiki

- [Visión y producto](Vision-y-producto) — usuarios, propósito, posicionamiento.
- [Guía de diseño](Guia-de-diseno) — referencia visual y sistema de diseño.
- [Arquitectura técnica](Arquitectura-tecnica) — detalle de backend, app y proveedores.
- [Gobernanza del proyecto](Gobernanza-del-proyecto) — labels, hitos, épicas, sprints.
- [Flujo de contribución](Flujo-de-contribucion) — cómo proponer, ramear y enviar cambios.
- [Glosario](Glosario) — círculo de vida, Alerta Ángel, insignia azul, grupos de caso.
- [Preguntas frecuentes](Preguntas-frecuentes)

La fuente canónica versionada sigue siendo [`docs/`](https://github.com/TomasPosada0626/PawFound/tree/main/docs)
en el repositorio; esta wiki es la puerta de entrada legible para quien colabora.