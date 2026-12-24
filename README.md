# STACK UP

<p align="center">
  <a href="https://hack.platan.us/26/arcade/stack-up"><img alt="Jugar STACK UP" src="https://img.shields.io/badge/%E2%96%B6%20JUGAR-STACK%20UP-ff4455?style=for-the-badge" /></a>
</p>

**Asalto táctico cooperativo para 1 o 2 jugadores** construido en **Phaser 3** dentro de un único archivo [`game.js`](game.js) sin assets externos — cada sprite, efecto CRT, cono de visión y sonido es generado por código.

> Fork de [`platanus-hack/platanus-hack-26-chile-arcade`](https://github.com/platanus-hack/platanus-hack-26-chile-arcade) con la entrega del juego **STACK UP** para el **Platanus Hack 26: Arcade Challenge**. Las reglas originales del reto se conservan en [`docs/CHALLENGE_RULES.md`](docs/CHALLENGE_RULES.md).

<p align="center">
  <img src="docs/screenshots/01-title.png" alt="STACK UP — Pantalla de título" width="760" />
</p>

## De qué trata

*Patea la puerta. Sorprende la sala. Corta la llamada.*

Te despliegas piso a piso en un edificio tomado por una banda armada. Cada sala está cubierta por niebla de guerra hasta que decides cómo entrar:

- **Patada (asalto rápido):** camina contra una puerta para volarla de golpe; la sala queda sorprendida por un instante, pero el ruido alerta al **vigía** (amarillo).
- **Sigilo (`B3`):** acércate a la puerta y pulsa `B3` para abrirla despacio y explorar por línea de visión; fuera del cono enemigo no te ven y `B3` por la espalda ejecuta un derribo silencioso.
- **El vigía y la horda:** elimina al enemigo amarillo antes de que llene su barra de radio. Si logra pedir refuerzos, suena la alarma y entra la horda por el acceso del piso.
- **Granadas y rehenes:** elige tu granada en el título (Flash / Choque / Fragmentación) — recuerda que también puede afectarte si cae cerca y que debes proteger a los rehenes.
- **Cooperativo local (1–2 jugadores):** el jugador 2 puede unirse desde la pantalla de título o en cualquier momento de la partida pulsando `START2`.

## Capturas del juego

| Cómo se juega | Despliegue táctico (2P) | Irrupción en sala |
| :---: | :---: | :---: |
| ![Cómo se juega](docs/screenshots/02-how-to-play.png) | ![Despliegue Piso 1](docs/screenshots/03-floor-start.png) | ![Irrupción y alerta de refuerzos](docs/screenshots/04-gameplay-breach.png) |

## Controles

Compatible tanto con el cableado físico del gabinete arcade de Platanus Hack 26 como con teclado/ratón en PC:

| Acción | Jugador 1 (Teclado) | Jugador 2 (Teclado) | Ratón (opcional P1) |
| :--- | :---: | :---: | :---: |
| **Iniciar / Unirse** | `Enter` | `2` | — |
| **Moverse** | `W` `A` `S` `D` | `↑` `↓` `←` `→` | Apunta con el cursor |
| **Disparar (`B1`, mantener fija mira)** | `U` | `R` | Clic izquierdo |
| **Granada (`B2`)** | `I` | `T` | Clic derecho |
| **Sigilo / Abrir puerta / Derribo (`B3`)** | `O` | `Y` | — |

## Cómo ejecutarlo localmente

Requisitos: Node.js `>= 18` y npm.

```bash
git clone https://github.com/Jrgil20/platanus-hack-26-chile-arcade.git
cd platanus-hack-26-chile-arcade
npm install
npm run dev
```

Se abrirá el entorno de pruebas del gabinete arcade en `http://localhost:3001`.

Para verificar las restricciones del reto:

```bash
npm run check-restrictions
```

## Estructura principal

- [`game.js`](game.js): implementación completa de **STACK UP** (escenas `Title`, `How` y `Play`, generación procedural de pisos, IA de enemigos/vigía/horda, renderizado CRT en Canvas y audio WebAudio sintetizado).
- [`metadata.json`](metadata.json): metadatos oficiales de la entrega (`STACK UP`, modo `two_player`).
- [`cover.png`](cover.png): portada del juego para el catálogo arcade.
- [`design/game-brief.md`](design/game-brief.md): documento de diseño y decisiones de jugabilidad.
- [`docs/screenshots/`](docs/screenshots/): capturas reales de ejecución.
- [`docs/CHALLENGE_RULES.md`](docs/CHALLENGE_RULES.md): documentación y reglas originales del Platanus Hack 26 Arcade Challenge.
