# gm — Mod para Game Dev Tycoon

Proyecto personal de **modding** para [Game Dev Tycoon](https://www.greenheartgames.com), el simulador de gestión de estudios de videojuegos de Greenheart Games.

El objetivo del repositorio es desarrollar un mod para el juego. Como punto de partida se incluye el código del propio juego a modo de **referencia**, para estudiar la API y los puntos de enganche (hooks) que un mod puede usar.

## Contenido del repositorio

| Archivo | Descripción |
| --- | --- |
| `codeNw.js` | Código del juego correspondiente a la build de escritorio **NW.js** (de ahí el sufijo `Nw`). Está minificado y se mantiene aquí **solo como referencia** para entender la lógica interna, la API y los eventos disponibles. No es código del mod. |

> Versión de formato de guardado detectada en el código: `GameManager.VERSION = 8`.

## Sobre el juego

Game Dev Tycoon es un *tycoon* en el que diriges un estudio de desarrollo: empiezas en un garaje, eliges temas y géneros, investigas tecnología, creas motores, contratas y formas personal, y lanzas juegos a lo largo de las distintas eras de la industria.

## Modding: puntos de enganche

El juego expone un sistema de eventos y de gestión de mods que sirven de base para cualquier extensión.

### Sistema de eventos (`GDT`)

Los mods reaccionan a la lógica del juego suscribiéndose a eventos, que el juego dispara con `GDT.fire(...)`. Las claves disponibles están agrupadas en `GDT.eventKeys`:

**`gameplay`**
`weekProceeded`, `researchStarted`, `researchCompleted`, `engineStarted`, `engineFinished`, `featureFinished`, `gameDefinitionCanceled`, `contractStarted`, `contractFinished`, `trainingFinished`, `staffHired`, `staffFired`, `staffApplicantsGenerated`, `beforeReleaseGame`, `afterReleaseGame`, `beforeGameReview`, `afterGameReview`, `salesCalculated`

**`saves`**
`newGame`, `loading`, `loaded`, `saving`

**`ui`**
`dialogOpen`, `dialogClose`, `contextMenuShowing`, `beforeShowingNotification`

### Gestión de mods (`ModSupport`)

Carga y administración de mods instalados: `init`, `enableMod`, `disableMod`, `sortMods`, `availableMods`, `currentMods`, `checkMissingMods`, `checkAdditionalMods`.

## Estado

Primer paso: documentación inicial del proyecto. El contenido del mod se añadirá en commits posteriores.

## Aviso legal

`codeNw.js` es propiedad de **Greenheart Games Pty. Ltd.** (© 2012–2025, todos los derechos reservados) y se conserva aquí únicamente como referencia para el desarrollo del mod. Cualquier actividad de modding debe cumplir el *Modding Agreement* oficial del juego (disponible bajo el directorio `./mods` de la instalación). Este repositorio no redistribuye el juego: para jugar, apoya a sus creadores comprándolo.
