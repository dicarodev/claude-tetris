# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Tetris en JavaScript vanilla con HTML5 Canvas. Sin dependencias, sin `package.json` y sin build. La documentación, los comentarios y los textos de la interfaz están en español (las etiquetas del panel lateral, en inglés).

## Comandos

```powershell
start index.html              # abrir el juego directamente
python -m http.server 8000    # o servirlo en http://localhost:8000
node --check game.js          # comprobar la sintaxis
```

No hay linter ni tests. Los cambios se verifican jugando en el navegador.

## Arquitectura

Toda la lógica está en `game.js`, cargado como script clásico (sin módulos) al final de `index.html`; llama a `init()` al cargarse.

- **Estado global**: un único grupo de variables `let` (`board`, `current`, `next`, `score`, `paused`, `gameOver`, `dropAccum`, `animId`…). `init()` las reinicia todas y sirve también para "Reiniciar", así que cualquier estado nuevo debe inicializarse ahí.
- **Color y pieza comparten índice**: el valor `1–7` de una celda indica el tipo de pieza y es a la vez el índice en `COLORS` y en `PIECES`; `0` es celda vacía. Las matrices de `PIECES` ya contienen ese número, y `randomPiece()` tiene el `7` escrito a mano.
- **Cadena de fijado**: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`; `spawn()` es quien detecta el game over. A `lockPiece()` se llega desde tres sitios: `loop()` (gravedad), `softDrop()` y `hardDrop()`.
- **Dos vías de actualización**: `loop()` (con `requestAnimationFrame`) aplica la gravedad y llama a `draw()`; el listener `keydown` solo modifica el estado. La vista previa (`drawNext()`) y el HUD (`updateHUD()`) se redibujan aparte, cuando cambian sus datos.
- **Overlay compartido**: `#overlay` se usa tanto para PAUSA como para GAME OVER.

## Dimensiones acopladas

`COLS`, `ROWS` y `BLOCK` deben coincidir con `width`/`height` de `<canvas id="board">` en `index.html` (`COLS × BLOCK` por `ROWS × BLOCK`). La vista previa asume una rejilla de 4×4 celdas de 30 px (`NB` en `drawNext()`) sobre `#next-canvas` de 120×120.

El `README.md` documenta controles, puntuación y constantes configurables; actualízalo si cambian.
