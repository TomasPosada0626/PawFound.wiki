# Guía de diseño

## Estado actual

Todavía no existe un `DESIGN.md` formal (sistema de diseño documentado). La fuente de
verdad visual, hoy, son las 16 pantallas de referencia en
[`Diseño ideal/`](https://github.com/TomasPosada0626/PawFound/tree/main/Diseño%20ideal)
en el repositorio, confirmadas por el dueño de producto como "las vistas como quiero que
sean". Cuando exista una implementación real, correr `/impeccable document` (o
`/impeccable new-work` si se decide reemplazar el mundo visual) formalizará un
`DESIGN.md`.

## Pantallas de referencia

| Pantalla | Archivo |
| --- | --- |
| Login | `login.png` |
| Registro | `Registro.png` |
| Inicio | `Home.png` |
| Mapa | `Mapa.png` |
| Detalle de mascota | `Mascota especifica.png` |
| Reportar perdida | `Reporte perdida.png` |
| Reportar encontrada | `Reporte encontrada.png` |
| Chats — DM | `Chats DM.png` |
| Chats — Grupos | `Chats Grupos.png` |
| Chats — Notificaciones | `Chatss notificaciones.png` |
| Notificaciones | `Notificaciones.png` |
| Perfil | `Pefil.png` |
| Editar perfil | `Editar perfil.png` |
| Privacidad y seguridad | `Privacidad y seguridad.png` |
| Soporte y ayuda | `Soporte y ayuda.png` |
| Alerta Ángel (SMS) | `Alerta Angel.png` |

## Identidad de marca

- **Nombre**: PawFound — wordmark con "Paw" en azul marino oscuro y "Found" en teal, y un
  isotipo de pin con silueta de perro/gato dentro de una huella, en gradiente teal.
- **Tagline**: "Conectamos patas, reunimos familias".
- **Tema**: soporta modo claro y modo oscuro (toggle visible desde el login).
- **Color por tipo de caso**: rojo para mascotas perdidas, azul para mascotas encontradas — consistente entre el mapa, el detalle de mascota y los grupos de chat.

## Principios de diseño heredados de producto

- No mostrar coordenadas ni direcciones exactas por defecto (ver la tensión activa entre
  diseño y legal documentada en el [glosario](Glosario#tensión-abierta-ubicación-exacta-vs-aproximada)
  y en la issue de decisión correspondiente).
- El "círculo de vida" debe leerse como algo vivo, no como un pin estático: comunica radio
  y frescura del último avistamiento en la misma vista.
- Accesibilidad: estándar objetivo todavía por confirmar (ver épica Experiencia móvil,
  issue "Revisión de accesibilidad de los flujos móviles").

## Ver también

- [Visión y producto](Vision-y-producto)
- [Arquitectura técnica](Arquitectura-tecnica)
