# 🎄 Árbol de Navidad Pixel

Juego de navegador en **pixel art**: lanza esferas al árbol de Navidad, haz que se queden atoradas en
las ramas y, al llegar a **10**, la estrella corona el árbol y el nivel termina.

**[▶ Jugar en el navegador](https://paolarocha.github.io/arbol-navidad-pixel/)**

| Lanzando esferas | ¡Estrella colocada! |
|---|---|
| ![Juego en curso](docs/captura_juego.png) | ![Árbol completo con la estrella](docs/captura_estrella.png) |

## Cómo se juega

- **Clic, toque o barra espaciadora**: lanza una esfera.
- El **lanzador** (un trineo de bastón de caramelo) se mueve de lado a lado y la **barra de fuerza** (F) sube y baja.
  Juntos deciden dónde cae la esfera; la **mira blanca** parpadeante marca ese punto.
- La esfera se atora si cae **sobre las ramas** y **sin tocar otra esfera**. Si cae fuera del árbol o choca, se rompe en el suelo.
- Atora **10 esferas** para colocar la estrella. Cada nivel tiene un número limitado de tiros.
- Cada nivel es más rápido, y desde el **nivel 4 sopla viento** que desvía las esferas (el marcador indica su fuerza y dirección).
- **M** activa o silencia el sonido. Tu mejor nivel se guarda en el navegador.

## Detalles técnicos

- Un solo archivo [`index.html`](index.html): HTML, CSS y JavaScript sin librerías ni imágenes externas.
- Todo el arte se dibuja con código en un `<canvas>` de 160×240 pixeles escalado sin suavizado (`image-rendering: pixelated`).
- Efectos de sonido de 8 bits generados con la Web Audio API.
- Funciona con ratón, teclado y pantallas táctiles.

## Jugar en local

Descarga el repositorio y abre `index.html` en cualquier navegador moderno. No necesita instalación.

## Licencia

[MIT](LICENSE) © 2026 Paola Rocha
