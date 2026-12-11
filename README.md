# Commander Spotter

Bitácora rápida de partidas **Magic: The Gathering — Commander** (4 jugadores). Una sola página HTML, sin build ni servidor: abre el archivo y captura la mesa en vivo.

## Cómo usarlo

```bash
open index.html
```

O sirve el archivo con cualquier static server. Requiere conexión para Tailwind/Fonts (CDN) y para búsqueda Scryfall opcional.

## Flujo

1. **Setup** — Título, fecha, notas; nombre, comandante, vida inicial y decklist (Plain / Moxfield / Archidekt) por asiento P1–P4. En **Orden de Turnos** reordena con ▲▼ (o 🎲 primer jugador aleatorio); el primero de la lista abre la partida.
2. **Captura** — Cronómetro, turnos (siguen el orden configurado), vida, eventos con autocomplete local, Steal o Scryfall; cada evento guarda `cardURL` del arte Scryfall. Para declarar que alguien perdió: botón **💀 Perdió** en su tarjeta, o evento **💀 Dead** (`⌥+D`) con ese jugador como actor (carta/nota opcional = qué lo mató). Sale del orden de turnos; si queda uno solo vivo, se marca como ganador.
3. **Historial / Exportar** — Archiva partidas; exporta Markdown (con links a Scryfall) o JSON.

## Decklists y arte

Pega texto en cualquiera de estos formatos (se preserva la impresión si viene set + número):

| Formato | Ejemplo |
|--------|---------|
| Plain | `1 Sol Ring` |
| Moxfield / Archidekt | `1 Sol Ring (CMM) 410` |

Las cartas del deck se guardan como `{ name, set?, collector? }`. Al registrar un evento se rellena `cardURL` (`https://scryfall.com/card/{set}/{collector}` o impresión default vía API). En el preview de la timeline puedes cambiar la impresión; eso actualiza `cardURL` y re-guarda el evento.

## Atajos (vista Captura)

| Atajo | Acción |
|-------|--------|
| `⌥/Alt + 1…4` | Actor P1–P4 |
| `⌥/Alt + L` | Evento Land |
| `⌥/Alt + C` | Evento Cast |
| `⌥/Alt + T` | Evento Trigger |
| `⌥/Alt + I` | Evento Interaction |
| `⌥/Alt + F` | Evento Combat/Life |
| `⌥/Alt + N` | Evento Note |
| `⌥/Alt + D` | Evento 💀 Dead (el actor queda eliminado) |
| `⌥/Alt + Space` | Siguiente turno |
| `⌥/Alt + P` | Play/pausa cronómetro |
| `⌥/Alt + S` | Toggle Steal (buscar en decks ajenos al turno activo) |
| `⌥/Alt + G` | Toggle Scryfall (o escribe `*` al inicio) |
| `↑` `↓` `↵` | Autocomplete de cartas |
| `Esc` | Cerrar modales |

En macOS el modificador se muestra como `⌥` (Option).

**Steal:** al activarlo, el autocomplete busca en todos los decks excepto el del jugador con el turno (`activePlayer`). Los eventos registrados llevan la marca `stolen` (badge en timeline y export).

## Eliminaciones

El evento `Dead` es la fuente de verdad: `actor` = quien perdió, `turn`/`timestamp` = cuándo. Para corregir el momento de una eliminación, edita ese evento en la timeline (turno, tiempo, jugador activo, actor); se reubica cronológicamente y el orden de turnos se recalcula. Borrar el evento (o **↺ Revivir**) regresa al jugador.

## Datos

- **Actual:** `localStorage` → `commander_spotter_current_v1`
- **Historial:** `commander_spotter_history_v1`
- **Export JSON:** schema `commander-spotter-v1` (`metadata.turnOrder`, `players[].eliminated` / `eliminatedTurn`)
- Cronómetro con precisión de milisegundos (`HH:MM:SS.mmm`); timestamps de eventos usan el mismo formato

## Stack

- [`index.html`](index.html) — UI + lógica (vanilla JS)
- Tailwind CSS + Google Fonts (CDN)
- Scryfall autocomplete API (opcional, con `*` o toggle)

## Estructura del código (secciones en `index.html`)

1. Constantes y paletas de asiento  
2. Estado de la partida  
3. Parseo de decklists  
4. Mesa de ejemplo  
5. Persistencia  
6–7. Vistas Setup / Live  
8. Cronómetro y turnos  
9–12. Captura, autocomplete, timeline  
13–15. Historial, export/import  
16–18. UI helpers, atajos, init  
