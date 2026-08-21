# Glosario

Términos propios de PawFound que no se explican por sí solos.

## Círculo de vida

El radio estimado de búsqueda alrededor del último punto donde se vio a una mascota
perdida, mostrado en el mapa y en el detalle de mascota. Se amplía automáticamente con el
tiempo, pero **no igual para todos los casos**: un perro asustado por un evento traumático
(fuegos artificiales, accidente, tormenta) puede recorrer varios kilómetros en horas por
pánico, mientras que un gato o mascota tímida/de interior típicamente se esconde cerca y
se queda quieta — para ese perfil el radio crece muy poco a propósito, porque la
estrategia recomendada es buscar intensivamente cerca, no esperar que se haya ido lejos.
Tabla completa de perfiles y fórmulas en
[PRODUCT.md](https://github.com/TomasPosada0626/PawFound/blob/main/PRODUCT.md) —
[issue #10](https://github.com/TomasPosada0626/PawFound/issues/10).

## Insignia azul

Marca de verificación que se otorga automáticamente a una cuenta cuando confirma su
número de teléfono por SMS durante el registro. No implica una revisión de identidad legal
completa ni es una certificación de buena conducta; solo confirma que el número de
teléfono de la cuenta es real y fue verificado.

## Alerta Ángel

Aviso por SMS que se envía a usuarios cercanos, con su consentimiento, cuando se reporta
una mascota perdida en su zona. Incluye un enlace profundo que abre el caso directamente
en la app. Es un aviso comunitario, explícitamente no una alerta gubernamental ni de
emergencia.

## Grupo de caso

El chat grupal que se crea automáticamente cada vez que se publica un reporte. Se nombra
**"Encontremos a [Nombre]"** (tema rojo) para una mascota perdida, o **"Encontremos a su
familia"** (tema azul) para una mascota encontrada. El nombre y el color no son editables
por la persona usuaria — son deterministas según el tipo de caso. El grupo se archiva
automáticamente cuando el caso se marca como encontrado.

## Tensión abierta: ubicación exacta vs. aproximada

El diseño de referencia de la pantalla de detalle de mascota muestra una dirección textual
específica, mientras que la política de datos exige ubicación aproximada por defecto. Es
una contradicción real, no resuelta todavía — ver la issue de decisión en la épica
Seguridad y privacidad, y [docs/legal/tratamiento-de-datos.md](https://github.com/TomasPosada0626/PawFound/blob/main/docs/legal/tratamiento-de-datos.md)
en el repositorio.

## Ver también

- [Visión y producto](Vision-y-producto)
- [Gobernanza del proyecto](Gobernanza-del-proyecto)
