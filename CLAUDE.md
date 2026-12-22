# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Comandos

No hay build, lint, dependencias ni suite de tests (no existe `package.json`). Para jugar o probar:

- Abrir `index.html` directamente en el navegador, o servir la carpeta con un servidor estático (p. ej. `python -m http.server 8000`).
- No hay tests automatizados: verificar cambios jugando en el navegador (o consola de DevTools).

## Arquitectura

Juego de Tetris en JavaScript vanilla + Canvas 2D. Tres archivos que cooperan:

- `index.html`: DOM fijo. Un `<canvas id="board">` (300×600, debe coincidir con `COLS × BLOCK` × `ROWS × BLOCK`), un canvas `next-canvas` para la siguiente pieza, marcadores (`score`, `lines`, `level`) y `#overlay` para PAUSA / GAME OVER. Los IDs son el contrato con `game.js`.
- `style.css`: tema oscuro estilo arcade.
- `game.js`: toda la lógica, en un único script sin módulos (`'use strict'`, IIFE no usada: las variables son globales al script).

Estado en `game.js`: `board` (matriz `ROWS × COLS`, celdas 0 o índice de color 1–7), y `current` / `next` como `{ type, shape, x, y }`. Las piezas son matrices cuadradas de índices de color; el índice coincide con `COLORS[]` y `PIECES[]`.

Ciclo principal:
- `init()` reinicia todo (también lo usa el botón de reinicio) y arranca `loop` con `requestAnimationFrame`.
- `loop(ts)` acumula tiempo; cuando supera `dropInterval` baja la pieza o llama a `lockPiece()`. Después siempre llama a `draw()`.
- `lockPiece()` → `merge()` (fija la pieza en `board`) → `clearLines()` → `spawn()`. `spawn()` promueve `next` a `current`, y si colisiona al aparecer llama a `endGame()`.
- Entrada: un único listener de `keydown` en `document`. `KeyP` (pausa) se atiende antes del chequeo de `paused`/`gameOver`; el resto se ignora mientras está pausado o terminado.

Skins: `SKINS` (retro/neon/pastel/pixel), cada una `{ colors[1–12], bg, grid, drawBlock }`; `skin` es la activa (`bg`/`grid` null = usa CSS/tema). `drawBlock` delega en `skin.drawBlock`. `#skin-select` es contrato con `game.js`; preferencia en `localStorage['tetris-skin']`. Una skin con `bg` opaco manda sobre el tema claro/oscuro en el canvas.

Reglas de juego que cruzan varias funciones:
- Velocidad y puntuación dependen de `level`, que se recalcula en `clearLines()` (cada 10 líneas). `dropInterval` se recalcula ahí mismo.
- Puntos por líneas: `LINE_SCORES[n] × level`. Hard drop +2 por celda, soft drop +1 por fila.
- Rotación (`tryRotate`) prueba desplazamientos de kick `[0, -1, 1, -2, 2]` y descarta el giro si ninguno encaja.
- La pieza fantasma (`ghostY`) se dibuja en `draw()` con alpha 0.2 antes de la pieza actual.
- `collide()` es la única comprobación de límites y solapamiento; cualquier movimiento nuevo debe pasar por ella.

Al cambiar tamaños o número de columnas/filas, actualizar también el `width`/`height` del canvas en `index.html`.
