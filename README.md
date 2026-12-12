# 🎄 Árbol de Navidad Pixel

Juego de navegador en **pixel art**: lanza adornos al árbol de Navidad, haz que se queden atorados en
las ramas y, al completar los que pide el nivel, la estrella corona el árbol. Pero cuidado con las bombas.

**[▶ Jugar en el navegador](https://paolarocha.github.io/arbol-navidad-pixel/)**

| Nivel 1: esferas | Nivel 2: caramelos | Nivel 3: ¡la bomba! | Si la atoras… | Nivel 4: dos árboles |
|---|---|---|---|---|
| ![Árbol completo con la estrella](docs/captura_estrella.png) | ![Árbol azul nevado con caramelos](docs/captura_caramelos.png) | ![Bomba lista en el lanzador](docs/captura_bomba.png) | ![El árbol quemado convertido en un palito](docs/captura_quemado.png) | ![Dos árboles, cada uno con su estrella](docs/captura_dos_arboles.png) |

## Niveles

| Nivel | Objetivo | Árbol | Detalle |
|---|---|---|---|
| 1 | Atorar **5 esferas** | Verde | Para aprender |
| 2 | Atorar **10 caramelos** | Azul nevado | Más rápido |
| 3 | Atorar **6 esferas** | Verde | Sale **1 bomba** que hay que **fallar**: si se atora, explota, se caen todos los adornos y el árbol se quema hasta quedar como un palito |
| 4 | **Dos árboles**: 2 esferas en cada uno | Uno verde y uno azul | Cada árbol tiene **su color** (su guirnalda y su contador lo indican) y sólo acepta esferas de ese color; cada uno recibe su propia estrella |
| 5 en adelante | Atorar **10** adornos | Alterna verde y azul | Más rápido, con **viento** y una bomba en cada nivel |

## Cómo se juega

- **Clic, toque o barra espaciadora**: lanza un adorno.
- El **lanzador** (un trineo de bastón de caramelo) se mueve de lado a lado y la **barra de fuerza** (F) sube y baja.
  Juntos deciden dónde cae la esfera; la **mira blanca** parpadeante marca ese punto.
- El adorno se atora si cae **sobre las ramas** y **sin tocar otro**. Si cae fuera del árbol o choca, se rompe en el suelo.
- Al completar los adornos del nivel, la estrella baja a la punta. Cada nivel tiene un número limitado de tiros.
- La **bomba** es negra con una mecha encendida y un aviso parpadeante: lánzala **fuera del árbol** para que explote en la nieve sin hacer daño.
- Desde el **nivel 5 sopla viento** que desvía los adornos (el marcador indica su fuerza y dirección).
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
