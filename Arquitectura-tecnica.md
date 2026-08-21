# Arquitectura técnica

Detalle técnico de [`docs/ARCHITECTURE.md`](https://github.com/TomasPosada0626/PawFound/blob/main/docs/ARCHITECTURE.md)
en el repositorio, que es la versión canónica y se actualiza a medida que se implementan
las épicas.

## Stack

| Área | Tecnología |
| --- | --- |
| Aplicación móvil | React Native + Expo + TypeScript + NativeWind |
| Backend | Go |
| API HTTP | Chi + OpenAPI (cliente TS generado desde el contrato) |
| Tiempo real (mensajería) | WebSockets |
| Base de datos | PostgreSQL + PostGIS (Supabase para MVP/dev, no definitivo para producción) |
| Acceso a datos | pgx + sqlc, migraciones SQL versionadas |
| Autenticación | JWT + Argon2id + OAuth (Google/Facebook/Apple) + verificación SMS |
| Imágenes | Cloudflare R2, subida directa con URL firmada + pHash |
| Notificaciones Android | Firebase Cloud Messaging |
| Caché y límites de uso | Upstash Redis |
| Errores y observabilidad | Sentry + logs estructurados |
| Pruebas y CI | GitHub Actions, golangci-lint/gofumpt, Renovate |
| Entorno local | Docker Compose |
| Estructura | Monorepo: apps/mobile, apps/api, packages/contracts, infra |

Lanzamiento inicial solo Android; no se asume soporte iOS o web hasta que se decida
explícitamente. Idioma inicial español, con inglés como segundo idioma previsto.

## Por qué estas piezas

- **PostGIS**: permite modelar el "círculo de vida" (radio de búsqueda por caso) como una
  consulta geoespacial nativa en vez de calcular distancias a mano.
- **sqlc**: genera código Go tipado a partir de SQL explícito, evitando un ORM opaco sobre
  un esquema que todavía va a cambiar mientras se valida el MVP.
- **Chi + OpenAPI**: router liviano en Go con contrato de API explícito y versionable,
  consumible desde la app Expo sin ambigüedad.
- **WebSockets**: necesarios para que los chats (DM y grupos de caso) se sientan en vivo,
  no solo para notificaciones push.
- **Docker Compose**: entorno local reproducible (API + PostgreSQL/PostGIS + Redis) sin
  depender de servicios en la nube para desarrollar.

## Proveedores externos

| Proveedor | Uso | Datos | Estado |
| --- | --- | --- | --- |
| Cloudflare R2 | Almacenamiento de imágenes | Archivos sin metadatos EXIF | Por evaluar |
| Firebase Cloud Messaging | Notificaciones push Android | Token de dispositivo y mensaje mínimo | Por evaluar |
| Upstash Redis | Caché y límites de uso | Claves técnicas efímeras | Por evaluar |
| Sentry | Telemetría de errores | Telemetría minimizada | Por evaluar |

Ningún proveedor se activa en producción sin completar su evaluación de seguridad y
privacidad — ver
[docs/legal/incidentes-y-proveedores.md](https://github.com/TomasPosada0626/PawFound/blob/main/docs/legal/incidentes-y-proveedores.md).

## Principios de datos

- No se muestran coordenadas ni direcciones exactas por defecto.
- Un caso y su chat se archivan al marcar la mascota como encontrada; no se eliminan
  automáticamente.
- Los consentimientos (ubicación, notificaciones) son granulares, revocables y auditables.

## Estrategia de pruebas y seguridad

Barra obligatoria para todo código: pruebas unitarias, análisis estático, end-to-end de
flujos completos y pruebas de vulnerabilidades, con cobertura ≥ 80 % en lo nuevo o
modificado.

| Capa | Unitarias | Estático | E2E | Vulnerabilidades |
| --- | --- | --- | --- | --- |
| API (Go) | `go test` + testify | `golangci-lint` | integración contra Postgres/PostGIS real (Docker Compose) | `govulncheck` + `gosec` |
| App (Expo/RN/TS) | Jest + React Native Testing Library | ESLint + TypeScript estricto | Detox o Maestro sobre flujos completos | `npm audit` / Dependabot |

Detalle completo en
[docs/ARCHITECTURE.md](https://github.com/TomasPosada0626/PawFound/blob/main/docs/ARCHITECTURE.md#estrategia-de-pruebas-y-seguridad)
en el repositorio.

## Decisiones ya resueltas

- Radio del círculo de vida **por perfil** (especie + evento traumático o no), no una sola fórmula — [issue #10](https://github.com/TomasPosada0626/PawFound/issues/10). Tabla completa en [PRODUCT.md](https://github.com/TomasPosada0626/PawFound/blob/main/PRODUCT.md).
- Ubicación en mapa/detalle siempre aproximada, nunca exacta por defecto — [issue #46](https://github.com/TomasPosada0626/PawFound/issues/46).
- Métricas de éxito del MVP: tasa de reencuentro a 14 días — [issue #9](https://github.com/TomasPosada0626/PawFound/issues/9).

## Decisiones abiertas

- Registro ante el RNBD (SIC) y tratamiento reforzado de datos de menores — pendientes de asesoría legal.

## Ver también

- [Visión y producto](Vision-y-producto)
- [Gobernanza del proyecto](Gobernanza-del-proyecto)
