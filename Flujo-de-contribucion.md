# Flujo de contribución

Expande [`CONTRIBUTING.md`](https://github.com/TomasPosada0626/PawFound/blob/main/CONTRIBUTING.md)
del repositorio, que es la versión canónica.

## Antes de empezar

- Revisa los Issues abiertos y evita duplicar trabajo — usá los filtros de label
  (`status: ready`, `area: *`) descritos en [Gobernanza del proyecto](Gobernanza-del-proyecto).
- Explica el problema y la propuesta antes de realizar cambios importantes.
- Mantén cada contribución pequeña, enfocada y verificable.

## Ramas

```text
main
└── develop
    └── feature/<issue>-<nombre-corto>
```

- `main`: producción. Nunca se hace push directo.
- `develop`: integra el trabajo en curso.
- `feature/<issue>-<nombre-corto>`: una rama por Issue, nombrada con el número de la
  Issue que resuelve (por ejemplo `feature/23-mapa-clustering`).

## Paso a paso

1. Tomá una Issue en `status: ready` o proponé una nueva con la plantilla correspondiente.
2. Creá tu rama `feature/<issue>-<nombre-corto>` desde `develop`.
3. Trabajá en checklist de la Issue; marcá los ítems a medida que avanzás.
4. Incluí pruebas o evidencia de validación cuando aplique.
5. Abrí un pull request hacia `develop` usando la
   [plantilla de PR](https://github.com/TomasPosada0626/PawFound/blob/main/.github/pull_request_template.md),
   enlazando la Issue que cierra.
6. Atendé la revisión — `CODEOWNERS` exige revisión del propietario para cambios en
   `docs/legal/`, `SECURITY.md` y `docs/PROJECT_MANAGEMENT.md`.
7. El workflow `Calidad documental` valida Markdown en cada PR — corré
   `npx markdownlint-cli2 "**/*.md"` localmente antes de abrir el PR si tocaste
   documentación.

## Estándares

- Escribe documentación y mensajes claros en español o inglés.
- No publiques datos personales, ubicaciones precisas ni información sensible de mascotas
  o personas.
- Conserva la accesibilidad, privacidad y seguridad como requisitos de producto, no como
  extras.
- Seguí el [Código de conducta](https://github.com/TomasPosada0626/PawFound/blob/main/CODE_OF_CONDUCT.md).

## Propuestas grandes

Para cambios de alcance, arquitectura o políticas, abrí primero una Issue de tipo
propuesta con motivación, alternativas y riesgos, etiquetada `type: feature` o
`type: chore` según corresponda y `status: needs-triage`.

## Ver también

- [Gobernanza del proyecto](Gobernanza-del-proyecto)
- [Arquitectura técnica](Arquitectura-tecnica)
