# 🎄 Navidad Pixel: Árbol de Navidad + 🪅 Piñata + 🍽️ Cena Navideña + 🧦 Botas Navideñas + ⛄ Muñeco de Nieve + 💡 Luces de Navidad + 🔥 Bombones

Juego de navegador en **pixel art** con siete modos, elegibles desde el **panel** inicial:

- **🎄 Árbol de Navidad (15 niveles):** lanza adornos al árbol, haz que se queden atorados en las ramas y, al
  completar los que pide el nivel, la estrella corona el árbol. En los últimos dos niveles se deslizan regalos hasta debajo del árbol.
- **🪅 Piñata (15 niveles):** se desbloquea al terminar el nivel 13 del árbol. Lánzale palos a la piñata hasta romperla y que lluevan los dulces.
- **🍽️ Cena Navideña (15 niveles):** se desbloquea al romper las primeras 4 piñatas. Pon la mesa, reparte aguinaldos, prepara el ponche, entrega pedidos y juega memorama.
- **🧦 Botas Navideñas (15 niveles):** se desbloquea al terminar la cena 7. Llena las botas colgadas de la chimenea, juega memoramas de pares y tríos y atínale a las botas columpio.
- **⛄ Muñeco de Nieve (15 niveles):** se desbloquea al terminar las botas 7. Arma muñecos pieza por pieza, cuida la zanahoria del reno y aguanta la ventisca.
- **💡 Luces de Navidad (15 niveles):** se desbloquea al terminar el muñeco 7. Lanza series de luces a la casa o completa series grandes con focos LED; si llueve, hay que esperar.
- **🔥 Bombones (10 niveles):** se desbloquea al terminar las luces 7. Asa bombones en una fogata y voltéalos a tiempo para que queden doraditos por los dos lados.

**[▶ Jugar en el navegador](https://paolarocha.github.io/arbol-navidad-pixel/)**

![Panel con los modos de juego](docs/captura_panel.png)

El **panel** es un solo camino continuo, como un mapa: cada modo es una parada con su ícono grande en pixel art, su nombre y su descripción, y de ahí sale el camino con sus 15 niveles en zigzag, que sigue hacia el siguiente modo. Los niveles terminados se ven en verde (con el camino verde), el que sigue en dorado y parpadeando, y los bloqueados en gris con el camino punteado. Los niveles van **numerados de corrido** del 1 al 100 a lo largo de todo el camino (Árbol 1–15, Piñata 16–30, Cena 31–45, Botas 46–60, Muñeco 61–75, Luces 76–90 y Bombones 91–100). El último de cada modo lleva una estrella. Cualquier nivel desbloqueado se juega tocándolo; cuando terminas un modo ya no aparece botón: eliges libremente qué nivel repetir.

| Nivel 1: esferas | Nivel 2: caramelos | Nivel 3: ¡la bomba! | Si la atoras… |
|---|---|---|---|
| ![Árbol completo con la estrella](docs/captura_estrella.png) | ![Árbol azul nevado con caramelos](docs/captura_caramelos.png) | ![Bomba lista en el lanzador](docs/captura_bomba.png) | ![El árbol quemado convertido en un palito](docs/captura_quemado.png) |

| Nivel 4: dos árboles | Nivel 5: el arbolito | Nivel 6: apagón | Nivel 7: árbol en movimiento |
|---|---|---|---|
| ![Dos árboles, cada uno con su estrella](docs/captura_dos_arboles.png) | ![Arbolito dorado y la estrella en el aire](docs/captura_arbolito.png) | ![Pantalla a oscuras con el árbol apenas visible](docs/captura_apagon.png) | ![Árbol rojo que se mueve con sus esferas](docs/captura_movimiento.png) |

| Nivel 8: el comodín | Nivel 9: el gatito | Nivel 10: gigantes por piso |
|---|---|---|
| ![Bastón de caramelo comodín listo para lanzarse](docs/captura_comodin.png) | ![Gatito dando un zarpazo a una esfera](docs/captura_gatito.png) | ![Una esfera gigante en cada piso](docs/captura_pisos.png) |

| Nivel 11: espejo | Nivel 12: árbol giratorio | Nivel 13: ¡Noche Buena! |
|---|---|---|
| ![Árbol morado del nivel espejo](docs/captura_espejo.png) | ![Árbol rojo que gira con sus esferas](docs/captura_giratorio.png) | ![Árbol dorado con fuegos artificiales y Feliz Navidad](docs/captura_noche_buena.png) |

| Piñata 3 con tendederos | ¡Se rompió! | Cena Navideña: ¡a comer! |
|---|---|---|
| ![Piñata de picos con tendederos de ropa](docs/captura_pinata.png) | ![Lluvia de dulces y confeti](docs/captura_pinata_rota.png) | ![Mesa servida con el pavo y las velas encendidas](docs/captura_cena.png) |

| Mira verde: ¡al objetivo! | Mira roja: la bomba va a la mesa |
|---|---|
| ![Mira verde sobre la mesa](docs/captura_mira_verde.png) | ![Mira roja sobre la mesa con la bomba lista](docs/captura_mira_roja.png) |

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
| 9 | Juntar **4 esferas** | Rosa | **Tres gatitos** se pasean por las ramas y tiran las esferas de un zarpazo; si le lanzas una encima a un gato, la avienta |
| 10 | **Una esfera gigante por piso** (4) | Verde | Cada piso tiene su color (su guirnalda y el indicador a la izquierda lo muestran); una gigante en otro piso o entre dos pisos se cae |
| 11 | Atorar **6 esferas** | Morado | **Árbol espejo**: todo va al revés (si el lanzador está a la derecha, la esfera cae a la izquierda) y no hay mira |
| 12 | Atorar **8 esferas** | Rojo | **Árbol giratorio**: las esferas (y las luces) dan la vuelta y se esconden por detrás; dos esferas no pueden quedar en el mismo lugar alrededor del tronco |
| 13 | Atorar **8 esferas** | Dorado | **¡Noche Buena!** Todo junto: apagón, tres gatitos, comodín y una bomba. Al ganar hay fuegos artificiales, "¡Feliz Navidad!" y se desbloquea la Piñata |
| 14 | Deslizar **1 regalo** bajo el árbol | Verde | Los regalos **se deslizan por el piso**: la barra de fuerza decide qué tan lejos llegan. **Dos trenecitos** recorren las vías en sentidos contrarios y se llevan el regalo si lo alcanzan |
| 15 | Deslizar **3 regalos** bajo el árbol | Rosa | Caen **copos de nieve gigantes** que se quedan un rato en el piso: si tocan el regalo, **lo congelan** |

![Niveles 14 y 15: trenecitos en las vías, un regalo bajo el árbol rosa y un regalo congelado por un copo gigante](docs/captura_regalos.png)

## Modo Piñata

Se desbloquea al completar el nivel 13 del árbol. La piñata cuelga de una cuerda bajo el papel picado, se balancea con cada golpe y **pierde un pico** por cada palo que le atinas. Al romperse **llueven dulces**: caramelos envueltos, paletas, bombones y bastones.

| Piñata | Reto |
|---|---|
| 1 | Romperla con **5 golpes** |
| 2 | Aparece en un **lugar al azar**, luego **se va la luz** y sólo se ve a ratos: hay que recordar dónde está (4 golpes) |
| 3 | La piñata **se mueve** de lado a lado **y sube y baja**, y hay **dos tendederos de ropa** que a veces la tapan: si el palo le pega a la ropa, pierdes ("¡Tiraste la ropa!") (4 golpes) |
| 4 | La piñata sube y baja, y el lanzador y la barra de fuerza van **cada vez más rápido** con cada tiro (5 golpes). Romperla desbloquea la Cena |
| 5 | Entre los palos salen **2 dinamitas**: si una toca la piñata, **explota** y pierdes (4 golpes) |
| 6 | Dos **nochebuenas** en la pared de adobe, detrás de la piñata que se mueve: si un palo les pega, pierdes (**2 golpes**) |
| 7 | **Niños corriendo** (y brincando) por debajo de la piñata: hay que evitar pegarles (**2 golpes**) |
| 8 | La piñata es de **la mitad del tamaño**, pero se rompe con **1 golpe** |
| 9 | Piñata de **burrito**: hay que pegarle **7 veces**, pero el palo es **el doble de grande** |
| 10 | Hay que **llenarla** con **1 dulce, 1 juguete y 1 fruta**; también sale **carbón**: si llega a la piñata, pierdes |

| 11 | Se mueve de lado a lado **y** sube y baja, con **2 dinamitas** (4 golpes) |
| 12 | **Piñata dorada**: sólo cuentan los golpes **cuando brilla** (3 golpes) |
| 13 | **Chiquita**, se mueve y sube y baja (2 golpes) |
| 14 | **Memorama de piñatas**: se juega tocando; cada piñata esconde un dulce, juguete o fruta. 6 pares, máximo 9 fallos |
| 15 | **La gran piñata**: llenarla con dulce, juguete y fruta mientras se mueve, con 2 dinamitas y carbón. Termina con fuegos artificiales |

![Piñatas 5 a 10: dinamita, nochebuenas, niños, piñata chica, burrito y piñata para llenar](docs/captura_pinatas_5_10.png)

![Piñatas 11 a 15: en movimiento, dorada, chiquita, memorama y la gran piñata](docs/captura_pinatas_11_15.png)

## Cómo se juega

- **Clic, toque o barra espaciadora**: lanza un adorno. Lo lanzado cae exactamente donde marca la mira.
- El **lanzador** (un trineo de bastón de caramelo) se mueve de lado a lado y la **barra de fuerza** (F) sube y baja.
  Juntos deciden dónde cae la esfera; la **mira** (una cruz con borde oscuro) marca ese punto y cambia de color:
  **verde** cuando apunta al objetivo, **roja** cuando apunta a algo que estorba (otra esfera, un gato, la ropa, un niño,
  el carbón, un tren o un copo gigante, o la mesa/el árbol si lo que sigue es una bomba) y clara en otro caso. A oscuras, durante los apagones, no cambia de color.
- El adorno se atora si cae **sobre las ramas** y **sin tocar otro**. Si cae fuera del árbol o choca, se rompe en el suelo.
- Al completar los adornos del nivel, la estrella baja a la punta. Cada nivel tiene un número limitado de tiros.
- La **bomba** es negra con una mecha encendida y un aviso parpadeante: lánzala **fuera del árbol** para que explote en la nieve sin hacer daño.
- El botón **☰ PANEL** (o la tecla **Esc**) vuelve al panel; los niveles se desbloquean conforme los completas.
- Los **memoramas** se juegan tocando las cartas (o con clic); el contador de arriba muestra los intentos que quedan.
- Al perder suena un "uy" suave y una melodía corta de cajita musical, en todos los modos: ya no hay explosiones, fuego ni zumbidos. Los fallos también suenan más suaves.
- Los dulces, paletas y caramelos tienen contorno oscuro y colores que se distinguen sobre la nieve y sobre fondos blancos.
- **M** activa o silencia el sonido. Tu mejor nivel se guarda en el navegador.

## Detalles técnicos

- Un solo archivo [`index.html`](index.html): HTML, CSS y JavaScript sin librerías ni imágenes externas.
- Todo el arte se dibuja con código en un `<canvas>` de 160×240 pixeles escalado sin suavizado (`image-rendering: pixelated`).
- Efectos de sonido de 8 bits generados con la Web Audio API.
- Funciona con ratón, teclado y pantallas táctiles.

## Cena Navideña

Se desbloquea al romper las primeras 4 piñatas. En el comedor hay una mesa con mantel y dos velas que se encienden al ganar.
Toda la mesa cuenta como acierto: lo que cae en ella se acomoda solo en un lugar libre.

| Cena | Reto |
|---|---|
| 1 | Con el **pavo** al centro, lanzar **5 platillos** (tamal, ponche, buñuelo, ensalada, pan). Un **niño cruza corriendo** de vez en cuando y puede tirar la comida. Sale **una bomba**: si llega a la mesa, **¡la cena se quemó!** Al ganar: **"¡A comer!"** |
| 2 | Con una **rosca de reyes** al centro, lanzar **4 tazas de chocolate**. También sale **basura** (cáscaras, papel, latas, espinas): hay que **fallarla** y se va sola volando al **bote de basura**. Si cae en la mesa, se pierde |
| 3 | Mesa servida con **4 personas sentadas**: lanzar **4 bolsas de dulces** (aguinaldos), una para cada quien. Cada bolsa que falla cae al piso y **un niño viene corriendo y se la lleva**. Si se acaban los tiros: **"¡Faltaron aguinaldos!"**; al ganar: **"¡Todos recibieron aguinaldos!"** |
| 4 | **4 personas sentadas** y **cuatro perritos** que brincan a la mesa para robarse el pollo: hay que juntar **3 piernas de pollo a la vez**, más rápido que ellos |
| 5 | **Luces intermitentes** y una **olla de ponche** grande al centro: meter **4 frutas** (naranja, manzana, guayaba, caña, tejocote). Si cae dentro algo que no es fruta: **"¡Has arruinado el ponche!"** |
| 6 | **4 comensales gigantes**, cada uno con su **barra de hambre** (distinta para cada quien): hay que darles de comer **acertándoles** hasta llenar todas las barras. El lanzador va **más lento** |
| 7 | Igual que la 6, pero con **6 comensales** (dos más), un poco más chicos para que quepan; cada uno necesita **1 o 2** platillos como máximo y hay 36 tiros. Terminarla desbloquea las Botas Navideñas |
| 8 | **6 platillos** con **basura** que va al bote y **niños** que cruzan corriendo |
| 9 | **6 frutas al ponche** mientras los niños pasan corriendo |
| 10 | **Memorama de platillos**: 16 campanas plateadas, 8 pares, máximo 12 fallos (se juega tocando) |
| 11 | **Pedidos**: cada comensal tiene un globito con el platillo que quiere; si le das otro: "¡No pidió eso!" |
| 12 | **Aguinaldos a oscuras**: luces intermitentes, niños que se llevan las bolsas y una bomba |
| 13 | **Piernas de pollo** con dos perritos, un niño corriendo y una bomba |
| 14 | **Memorama contra reloj**: 16 platillos en 80 segundos |
| 15 | **La gran cena**: 6 comensales con su pedido, basura y una bomba. Termina con fuegos artificiales |

| Cenas 2, 3 y 4 | Cenas 5 y 6, y la basura al bote |
|---|---|
| ![Chocolate y rosca, aguinaldos, piernas de pollo](docs/captura_cenas_2_3_4.png) | ![Olla de ponche, comensales gigantes y basura al bote](docs/captura_cenas_5_6.png) |

![Cena 5 con la olla de ponche al doble de tamaño y Cena 7 con seis comensales](docs/captura_cenas_5_7.png)

![Cenas 8 a 15: basura, ponche, memorama, pedidos, aguinaldos a oscuras, perritos, contra reloj y la gran cena](docs/captura_cenas_8_15.png)

## Botas Navideñas

Se desbloquea al terminar la cena 7. Las botas cuelgan de la repisa de una chimenea con el fuego encendido.

| Botas | Reto |
|---|---|
| 1 | **3 botas grandes**: un **regalo en cada una**. También sale **carbón**: hay que fallarlo, porque si cae en una bota, pierdes |
| 2 | **5 botas**, pero **2 ya están llenas** de dulces y un regalo (si le atinas a una, sale "¡Está llena!"): un regalo en cada bota vacía, sin carbón |
| 3 | **3 botas con etiqueta**: 2 de dulce y 1 de juguete. Cada cosa va en la bota de su etiqueta |
| 4 | **Memorama** de 3×4 = 12 botas: se juega **tocando** las botas; cada una muestra un juguete, un dulce o un adorno. Hay que encontrar los 6 pares con máximo 10 fallos |
| 5 | **3 botas con etiqueta** (1 dulce y 2 chocolates), **una sola cosa por bota**: si le pones una segunda, la bota se cae: **"¡Es mucho peso, la has tirado!"** |
| 6 | **2 botas columpio** que van y vienen: un **caramelo** en una y un **chocolate** en la otra |
| 7 | **7 botas** chiquitas, 3 ya llenas, y carbón |
| 8 | **Memorama de 16 botas** (8 pares, máximo 12 fallos) |
| 9 | **5 botas con etiqueta** (dulce, juguete y chocolate) y carbón |
| 10 | **3 botas columpio**: un caramelo, un chocolate y un dulce, uno en cada una |
| 11 | **5 botas con etiqueta** y una sola cosa por bota (si le pones 2, se cae) |
| 12 | **Memorama contra reloj**: 16 botas en 75 segundos |
| 13 | **Se va la luz** en la sala: 4 botas, un regalo en cada una, y carbón |
| 14 | **Memorama de tríos**: hay que encontrar 3 botas iguales (4 tríos, máximo 10 fallos) |
| 15 | **La gran noche**: 7 botas (2 llenas), etiquetas, carbón y una sola cosa por bota. Termina con fuegos artificiales |

| Botas 1, 2 y 3 | Botas 4, 5 y 6 |
|---|---|
| ![Chimenea con botas, regalos, carbón y etiquetas](docs/captura_botas_1_2_3.png) | ![Memorama de botas, bota caída por el peso y botas columpio](docs/captura_botas_4_5_6.png) |

![Botas 7 a 15: siete botas, memoramas, etiquetas, columpios, apagón y la gran noche](docs/captura_botas_7_15.png)

En el **nivel 5** (la estrella en la punta del arbolito) un **cuadro amarillo intermitente** marca la zona buena, que es más amplia.

![Nivel 5: cuadro intermitente en la punta](docs/captura_estrella_zona.png)

## Muñeco de Nieve

Se desbloquea al terminar las botas 7. Los muñecos son grandes (el doble que en la primera versión) para que sea fácil atinarles. El muñeco se arma **de abajo hacia arriba**: base, cuerpo, cabeza y después sus accesorios.
Una **guía transparente** muestra la pieza que toca y el letrero "SIGUE" dice cuál es. Cada muñeco tiene su diseño: color de
**bufanda** y tipo de **sombrero** (de copa, gorro o boina); en los niveles de dos muñecos hay que darle a cada uno el suyo.

| Muñeco | Reto |
|---|---|
| 1 | Base, cuerpo y cabeza |
| 2 | Además, **sombrero** |
| 3 | Completo, con **bufanda** |
| 4 | **Dos muñecos** (sólo las bolas), con el lanzador más lento |
| 5 | Completo, y un **reno** que a veces cruza, brinca y **se roba la zanahoria** (hay que volver a ponerla) |
| 6 | Completo, con **ventisca**: ráfagas que cambian de fuerza y de lado y desvían las bolas |
| 7 | **Dos muñecos** con sombrero y bufanda distintos: cada accesorio va en su muñeco |
| 8 | Con **botones** y **brazos de ramita**; salen **piedras** que hay que fallar (si le pegan, lo derrumban) |
| 9 | Dos muñecos con nariz, y el reno |
| 10 | Reno **y** ventisca |
| 11 | **De noche**: se va la luz y el muñeco sólo se ve a ratos |
| 12 | Dos muñecos completos en la ventisca |
| 13 | Dos muñecos con reno y piedras |
| 14 | **Tres muñequitos**: sólo se lanzan 2 bolas por muñeco; al poner la segunda aparecen solas la cabeza (con su cara y zanahoria) y el sombrero. Mira más sensible y lanzador más lento |
| 15 | **El gran muñeco**: dos muñecos completos con botones, reno, ventisca y piedras. Termina con fuegos artificiales |

La **zanahoria viene puesta** con la cabeza, como los ojos y la boca; sólo hay que lanzar otra si el reno se la lleva (2 veces como máximo por nivel). Un muñeco ya terminado está a salvo. En los niveles de **dos muñecos** hay el doble de tiros.

Si la mira estuvo en **verde** un instante antes del clic, la pieza va a ese punto: así no se falla por milésimas (esto funciona en todos los modos con lanzador).

![Muñecos de nieve: guía transparente, dos muñecos, el reno y la ventisca](docs/captura_munecos.png)

## Luces de Navidad

Se desbloquea al terminar el muñeco 7. Hay una casa con techo, canaleta, ventanas, puerta y cerca. En los niveles de **series**
se lanza un rollo de luces a cada lugar marcado con una línea punteada y la serie se enciende. En los niveles **LED** las series
grandes ya están puestas, pero les faltan focos: hay que lanzar un **foco LED a cada hueco** y, cuando la serie está completa, **se enciende**.

- **Lluvia:** primero se nubla (aviso) y luego llueve. Con lluvia **no se deben conectar luces**: si colocas una serie o un foco mientras llueve, hay un **cortocircuito** y pierdes. La mira se pone roja mientras está nublado o lloviendo.
- **Colores:** cada lugar (o cada hueco) tiene su color y sólo acepta series o focos de ese color.
- **Focos fundidos:** son grises; si se colocan, la serie no prende y pierdes. Hay que lanzarlos lejos.
- **Viento:** ráfagas que desvían lo que lanzas.

| Luces | Reto |
|---|---|
| 1 | 3 series: los dos lados del techo y la canaleta |
| 2 | 4 series (también la cerca) |
| 3 | **LED**: 3 series grandes con 2 huecos cada una; 30 tiros y un **cuadro amarillo intermitente** en cada hueco marca la zona donde cuenta el foco |
| 4 | 3 series con **lluvia** |
| 5 | 4 series, cada una de **su color** |
| 6 | **LED** en 4 series, con focos del **mismo color** que su serie; 30 tiros, lanzador más lento y cuadro intermitente en cada hueco |
| 7 | 4 series (techo y ventanas) con **viento** |
| 8 | **LED** con **lluvia**: 4 focos por completar (2, 1 y 1 en cada serie) |
| 9 | Series de colores con lluvia |
| 10 | **LED** con **focos fundidos**: 4 focos por completar, 24 tiros, lanzador más lento y cuadro intermitente en cada hueco |
| 11 | 4 series **de noche** |
| 12 | **LED** con viento y focos fundidos: 4 focos por completar, uno en cada serie |
| 13 | 5 series en una **tormenta**: lluvia y viento |
| 14 | **El gran reto LED**: colores, lluvia y focos fundidos; 4 focos por completar, uno en cada serie |
| 15 | **La casa más bonita**: 6 series de colores con lluvia y viento. Termina con fuegos artificiales |

![Luces de Navidad: series, focos LED, lluvia y casa iluminada](docs/captura_luces.png)

## Bombones

Se desbloquea al terminar las luces 7. Frente a una fogata grande, cada bombón se asa por el lado que ve al fuego.
Sobre cada bombón hay un **globito** que dice qué hacer:

- **Reloj blanco que se va llenando:** todavía está crudo, espera.
- **Globo verde con flechas que giran** (y el bombón con marco verde): **¡tócalo para voltearlo!**
- **Globo rojo con "!" que tiembla:** se está pasando, ¡voltéalo ya!

Debajo de cada bombón hay **dos puntitos**, uno por lado: se ponen verdes cuando ese lado quedó dorado. Cuando los dos
están verdes, el bombón sale solo del fuego. Si un lado se pasa hasta quemarse, pierdes. La barra grande de la derecha
(en lugar de la de fuerza) muestra el bombón que más urge; con la barra espaciadora se voltea ese.

| Bombones | Reto |
|---|---|
| 1 | Un bombón |
| 2 | Dos bombones |
| 3 | Un bombón con el fuego más fuerte |
| 4 | Tres bombones |
| 5 | **Llamaradas**: de pronto el fuego crece y asa el doble de rápido (hay un aviso antes) |
| 6 | Bombones a **distintas alturas**: los de abajo se asan más rápido |
| 7 | Cuatro bombones a distintas alturas |
| 8 | Llamaradas y alturas |
| 9 | **Zona verde chiquita** |
| 10 | **La gran fogata**: cuatro bombones, llamaradas, alturas y zona chiquita. Termina con fuegos artificiales |

![Bombones asándose en la fogata con sus barras de asado](docs/captura_bombones.png)

## Probar todo sin desbloquear

Agrega `?todo` a la dirección ([enlace de prueba](https://paolarocha.github.io/arbol-navidad-pixel/?todo)) para tener todos los
niveles de todos los modos disponibles. No modifica tu progreso guardado.

## Jugar en local

Descarga el repositorio y abre `index.html` en cualquier navegador moderno. No necesita instalación.

## Licencia

[MIT](LICENSE) © 2026 Paola Rocha
