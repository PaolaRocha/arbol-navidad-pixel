# 🎄 Árbol de Navidad Pixel

Juego de navegador en **pixel art**: lanza adornos al árbol de Navidad, haz que se queden atorados en
las ramas y, al completar los que pide el nivel, la estrella corona el árbol. Pero cuidado con las bombas.

**[▶ Jugar en el navegador](https://paolarocha.github.io/arbol-navidad-pixel/)**

| Nivel 1: esferas | Nivel 2: caramelos | Nivel 3: ¡la bomba! | Si la atoras… |
|---|---|---|---|
| ![Árbol completo con la estrella](docs/captura_estrella.png) | ![Árbol azul nevado con caramelos](docs/captura_caramelos.png) | ![Bomba lista en el lanzador](docs/captura_bomba.png) | ![El árbol quemado convertido en un palito](docs/captura_quemado.png) |

| Nivel 4: dos árboles | Nivel 5: el arbolito | Nivel 6: apagón | Nivel 7: árbol en movimiento |
|---|---|---|---|
| ![Dos árboles, cada uno con su estrella](docs/captura_dos_arboles.png) | ![Arbolito dorado y la estrella en el aire](docs/captura_arbolito.png) | ![Pantalla a oscuras con el árbol apenas visible](docs/captura_apagon.png) | ![Árbol rojo que se mueve con sus esferas](docs/captura_movimiento.png) |

| Nivel 8: el comodín | Nivel 9: gigantes por piso | Nivel 10: el gatito |
|---|---|---|
| ![Bastón de caramelo comodín listo para lanzarse](docs/captura_comodin.png) | ![Una esfera gigante en cada piso](docs/captura_pisos.png) | ![Gatito dando un zarpazo a una esfera](docs/captura_gatito.png) |

## Niveles

Cada nivel tiene un árbol de **otro color**.

| Nivel | Objetivo | Árbol | Detalle |
|---|---|---|---|
| 1 | Atorar **5 esferas** | Verde | Para aprender |
| 2 | Atorar **10 caramelos** | Azul nevado | Más rápido |
| 3 | Atorar **6 esferas** | Morado | Sale **1 bomba** que hay que **fallar**: si se atora, explota, se caen todos los adornos y el árbol se quema hasta quedar como un palito |
| 4 | **Dos árboles**: 2 esferas en cada uno | Rosa y turquesa | Cada árbol tiene **su color** (su guirnalda y su contador lo indican) y sólo acepta esferas de ese color; cada uno recibe su propia estrella |
| 5 | **Colocar la estrella** | Dorado, de **un tercio del tamaño** | Se lanza la estrella misma y tiene que caer justo en la punta del arbolito |
| 6 | Atorar **4 esferas** | Plateado | **Se va la luz**: las luces se apagan, la pantalla se oscurece y el árbol sólo reaparece a ratos, en destellos |
| 7 | Atorar **5 esferas** | Rojo | El árbol **se mueve** de un lado a otro, con sus esferas |
| 8 | Atorar **9 mini esferas** | Turquesa | Una vez sale un **bastón de caramelo comodín**: si se atora, el nivel se completa de golpe |
| 9 | **Una esfera gigante por piso** (4) | Verde | Cada piso tiene su color (su guirnalda y el indicador a la izquierda lo muestran); una gigante en otro piso o entre dos pisos se cae |
| 10 | Juntar **4 esferas** | Rosa | Un **gatito** se pasea por las ramas y tira las esferas de un zarpazo; si le lanzas una encima, la avienta |
| 11 en adelante | Atorar **10** adornos | Va rotando de color | Más rápido, con **viento** y una bomba en cada nivel |

## Cómo se juega

- **Clic, toque o barra espaciadora**: lanza un adorno.
- El **lanzador** (un trineo de bastón de caramelo) se mueve de lado a lado y la **barra de fuerza** (F) sube y baja.
  Juntos deciden dónde cae la esfera; la **mira blanca** parpadeante marca ese punto.
- El adorno se atora si cae **sobre las ramas** y **sin tocar otro**. Si cae fuera del árbol o choca, se rompe en el suelo.
- Al completar los adornos del nivel, la estrella baja a la punta. Cada nivel tiene un número limitado de tiros.
- La **bomba** es negra con una mecha encendida y un aviso parpadeante: lánzala **fuera del árbol** para que explote en la nieve sin hacer daño.
- Desde el **nivel 11 sopla viento** que desvía los adornos (el marcador indica su fuerza y dirección).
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
