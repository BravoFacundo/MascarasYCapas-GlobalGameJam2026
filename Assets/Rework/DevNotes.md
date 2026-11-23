# Máscaras y Capas — Notas de desarrollo

**Origen:** entrada individual para la Global Game Jam 2026 (Figurante fue el juego en equipo de esa misma jam).
**Estado al pausarlo (nov 2026):** sistema base armado, todavía sin jugabilidad. Falta probar si la idea es entretenida.
**Meta:** terminar la mecánica antes de febrero de 2027, para mostrarlo en la próxima Global Game Jam.

## Concepto

Un juego meta de UI que simula un editor de imágenes tipo Photoshop: la mecánica gira alrededor de capas, máscaras y herramientas.

## Lo que hay implementado

- **`LayersController` + `UILayerItem`:** el panel de capas, con el ítem de cada capa en la UI (lo más trabajado).
- **`UILayerMaskedDrag`:** arrastrar capas con máscara.
- **`CanvasLayersHandler` y `OriginalLayer`:** el lienzo y la capa original de referencia.
- **`ToolsController`:** las herramientas, incluida la varita mágica.
- **`GameController`:** refactor, más generación de NPC.
- Algunos niveles (commit "Magic Wand and Some Levels").

## Pendiente

- Definir el objetivo de cada nivel y qué hace que se gane o se pierda.
- Probar si es divertido antes de sumar contenido.
- README bilingüe con capturas cuando tenga algo jugable.

## Relación

- Comparte el enfoque de "juego dentro de una UI conocida" con **That One Friend** (que simula Instagram). Conviene pensar los dos juntos.
