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