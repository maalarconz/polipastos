# Poleas y polipastos

Simulador web de poleas, polipastos y tornos que funciona en el navegador, sin instalar nada. Es el compañero del simulador de [engranajes](https://github.com/maalarconz/engranajes) y sigue su mismo estilo: un único `index.html` con un lienzo de plano técnico y un panel de control.

## Qué hace

- Poleas con aspecto de libro de texto: disco con garganta, horquilla metálica y varilla al techo (fijas) o a la caja de carga (móviles); las poleas móviles de un mismo bloque comparten la carga. Las poleas de un bloque pueden ir **una al lado de otra o una encima de otra** (botones «+ Al lado», «+ Debajo», «+ Encima»; con Mayús se arrastra una sola polea del bloque).
- Tornos con bastidor metálico anclado al techo o al suelo, tambor (o dos tambores en el diferencial) y manivela con empuñadura.
- El panel de la derecha tiene su propio desplazamiento, así que el lienzo no se mueve al bajar por los controles.
- Dibuja a mano con el modo **Dibujar** (tecla D): un círculo se convierte en una **polea** (fija si está cerca del techo, móvil si está más abajo), un rectángulo en una **carga**, y un trazo abierto en una **cuerda**.
- Las cuerdas empiezan y terminan en un punto de enganche: el techo, una carga, el gancho de una polea (pulsa cerca de su centro) o el tambor de un torno. Si terminas el trazo en el aire, allí se pone la **mano** que tira. Al pasar alrededor de una polea, el lado por el que la rodeas decide por dónde va la cuerda.
- **Alargar una cuerda**: en modo Dibujar, empieza un trazo sobre la mano de una cuerda ya hecha y sigue dibujando: puedes rodear más poleas o acabar en el tambor de un torno o en un tirador.
- **+ Plano inclinado**: una rampa con una carga encima. Cambia el ángulo α (o arrastra el punto azul del vértice), el coeficiente de rozamiento μ, la masa y la longitud; elige si la carga **sube**, se **sujeta** o **baja**. Se dibujan P, Px = P·sen α, Py = P·cos α, N, Fr = μ·N y la fuerza F necesaria, con sus valores en N. Ejemplo «Plano inclinado». El ángulo llega hasta 90°, la rampa puede subir hacia la izquierda o hacia la derecha, y con Dibujar puedes atar una cuerda a la carga (empieza el trazo sobre ella) para tirar con una mano, poleas, un torno o un tirador. Ejemplo «Plano inclinado con cuerda y polea».
- **+ Palanca**: una barra con fulcro, fuerzas (F, rojas) y resistencias (R, verdes). Arrastra la palanca para girarla, el soporte para moverla y los puntos de las fuerzas para cambiarlos de sitio; con «+ Codo» y los puntos azules le das la forma que quieras (palancas acodadas). Una de las fuerzas la calcula el programa para que la suma de momentos sea cero; cada fuerza muestra su distancia d al fulcro (recta fulcro-punto) y, si no es perpendicular a esa recta, se descompone en sus componentes y (perpendicular) y x (paralela), con el ángulo marcado; el momento es componente ⊥ · d. El panel da el grosor de la barra, las longitudes de cada tramo y las distancias del fulcro y de cada fuerza en mm, además de momentos, género y ventaja mecánica. Se le pueden atar cuerdas: si la mueve una mano o un torno, la palanca gira como una pieza más; si no, la mueve su fuerza calculada. Ejemplos de primer, segundo y tercer género, acodada y con cuerda. Los valores del dibujo (resistencias, fuerzas fijas, distancias d, longitudes de los tramos, ángulos de los vectores y de los codos; en el plano inclinado α, μ y P) se editan haciendo clic sobre ellos.
- **+ Tirador**: una barra con asa donde enganchar varias cuerdas (empieza o termina el trazo sobre la barra). Al arrastrarla tira de todas a la vez; la F que se muestra es la suma. Ejemplo «Tirador: dos cuerdas a la vez». Si le atas una cuerda con su propia mano (o un torno), el tirador pasa a ser una pieza libre colgada de las cuerdas y se tira de esa mano.
- Añade poleas fijas y móviles, cargas, **tornos** y **tornos diferenciales** desde el panel. Varias poleas pueden formar un mismo **bloque** («+ Polea en el mismo bloque»), como en los polipastos de varias poleas.
- Calcula la **fuerza necesaria** para sostener la carga, la **ventaja mecánica** (P / F), cuánto sube la carga por cada metro de cuerda (o por vuelta de manivela) y la **tensión de cada cuerda**.
- **Simula** el movimiento: arrastra la mano roja en cualquier dirección o gira la manivela del torno. Al arrastrar una carga o una polea móvil, la mano no se mueve: así ajustas la longitud de la cuerda a la medida que quieras. Al mover el techo, una polea fija o un torno: las cargas y poleas móviles se recolocan para que ninguna cuerda cambie de longitud.
- Las **poleas fijas** se sujetan al techo o, si las colocas en la mitad de abajo del lienzo, **al suelo** (como los tornos). Las poleas giran con la cuerda.
- Cada carga muestra su **vector peso** `P = m · g` en newtons.
- La **gravedad** tira de las cargas y de los bloques móviles: si los sueltas desplazados, oscilan hasta quedar colgando en equilibrio con la cuerda tensa. Un bloque de varias poleas que no queda sostenido por igual se **inclina** hasta que su centro de gravedad queda bajo el punto que lo sujeta.
- **Sin manos, lo mueve la gravedad**: si en un mecanismo no hay mano ni torno y las cargas (colgadas o sobre un plano inclinado) solo pueden moverse de una manera, el panel dice qué sube y qué baja, la aceleración, las fuerzas que tiran y las que frenan (incluido el rozamiento del plano), la fuerza neta y la tensión de la cuerda. Si el rozamiento lo sujeta o los pesos se compensan, indica «En equilibrio». Con «▶ Soltar» se mueve solo a tiempo real hasta que algo hace tope, y «↺ Volver al inicio» lo deja como estaba.
- **Mecanismos de piezas rígidas** (modo «Prototipos», junto a Básico y Avanzado; un ejercicio con piezas rígidas se abre en ese modo): «✏ Pieza rígida» convierte un trazo a mano en una barra (trazo abierto) o una placa (trazo cerrado). Con Mayúsculas pulsada el trazo sale en tramos rectos (ángulos de 15 en 15°). Con «✎ Modo edición» (panel de la pieza) la pieza no choca ni cae (para colocarla encima de otra y articularlas) y aparecen sus vértices (arrastrables) y las cotas de cada tramo y los ángulos entre tramos (todos editables), y las opciones «+ Fulcro / articulación», «Soldar con otra pieza» (se unen rígidamente) y «Separar soldadura», «+ Ranura guiada» (traza una ranura, fija o hecha en otra pieza, por la que desliza la pieza, sin girar o girando); un trazo cerrado redondo o el botón «◯ Redondear» del panel (convierte cualquier pieza en redonda del tamaño más parecido) dan una pieza redonda (diámetro editable); las piezas chocan entre sí y con el suelo (rebotan, vuelcan, ruedan, con rozamiento), salvo las que ya se solapaban al crearlas o están unidas por un fulcro/articulación; casilla «Fijada al fondo» (no se mueve ni con gravedad); casilla «Sujeta a la gravedad» por pieza (por defecto no; masa editable, flecha P en su centro de masas: cae, oscila y se para en el suelo o en un tope), «+ Cable» (entre dos piezas o a un punto fijo: solo tira y puede quedar flojo), motor en un fulcro (casilla «Motor en este fulcro»: «Motor» con sentido, rpm y arrancar/parar, o «Servomotor» con posición en grados que alcanza y mantiene; se paran en un tope), «+ Muelle» (de la pieza a otra pieza o a un punto fijo; k y longitud en reposo editables; muestra F = k·Δx y, al soltar, tira o empuja: las piezas (acero de 10 mm) se aceleran, rebotan y se amortiguan hasta el reposo o un tope; diámetro editable). Con «+ Fulcro / articulación», tocando una pieza se le pone un fulcro (gira alrededor de ese punto) y tocando donde se cruzan dos piezas se articulan entre sí; al seleccionar el punto se puede cambiar entre fulcro y articulación. Los botones se desactivan solos tras cada pieza o punto. Al arrastrar una pieza, las demás la siguen. Una cuerda de poleas puede acabar en cualquier punto de una pieza rígida: la mano tira de la pieza a través de las poleas, la cuerda solo tira (si la pieza sube, queda floja) y la mano muestra la fuerza necesaria para sostenerla. Si al otro lado de la cuerda hay cargas o poleas móviles (sin mano), la pieza las sostiene o las levanta: la cuerda tira de la pieza con su tensión y las cargas siguen a la pieza. Un torno también puede enrollar una cuerda atada a una pieza: al girar la manivela la pieza sube o baja. Ejemplo: barrera articulada.
- Debajo de cada fuerza F se muestra su equivalente en kg.
- Dos botones discretos en la barra del lienzo (para plantear ejercicios): «123» tachado oculta solo los valores (quedan los dibujos y los vectores) y «↗123» tachado deja solo los dibujos y los nombres. Vuelve a pulsarlos para mostrarlo todo.
- **Etiquetas** (tecla T): añade etiquetas de texto en el lienzo que se pueden mover, editar (doble clic) y borrar, y se guardan con el diseño.
- **Tensiones**: muestra la tensión de cada cuerda sobre sus tramos y la fuerza que soporta el soporte de cada polea fija y la varilla de cada polea móvil.
- Puede haber **varios mecanismos independientes** en el mismo lienzo, cada uno con su mano o su torno: se mueven por separado y el panel muestra el de la pieza seleccionada (o el último que has movido).
- Opcionalmente tiene en cuenta la masa de las poleas móviles.
- Ejemplos: polea fija, polea móvil, polipasto de 4 poleas, polipasto con poleas en vertical, polipasto potencial (3 poleas móviles), torno, torno diferencial y dos mecanismos a la vez.
- Deshacer (Ctrl+Z), zoom y desplazamiento. Como en engranajes, los botones «📂 Abrir…» y «💾 Guardar…» están ocultos y se activan (hasta recargar la página) al escribir en una etiqueta la palabra de superusuario o la palabra «provisional» (que se cambia de vez en cuando); el código solo contiene sus huellas SHA-256. Si el texto de la etiqueta empieza por «*», se escribe oculto como una contraseña y no se queda en el lienzo.

## Fórmulas (poleas ideales)

| Mecanismo | Fuerza |
|---|---|
| Polea fija | `F = P` |
| Polea móvil | `F = P / 2` |
| Polipasto con *n* tramos de cuerda sujetando el bloque móvil | `F = P / n` |
| Polipasto potencial con *n* poleas móviles | `F = P / 2ⁿ` |
| Torno (tambor *r*, manivela *R*) | `F = P · r / R` |
| Torno diferencial (tambores *r₁* > *r₂*) | `F = P · (r₁ − r₂) / (2R)` |

El programa no usa estas fórmulas directamente: resuelve el equilibrio a partir de la geometría real de las cuerdas (trabajo virtual), así que también funciona con cuerdas inclinadas y combinaciones arbitrarias.

## Uso

Abre `index.html` en cualquier navegador moderno.

Todas las fuerzas y tensiones se muestran con un decimal.

**Básico / Avanzado** (arriba del panel): en Básico se ocultan + Torno diferencial, + Tirador, + Codo, Enderezar y los parámetros de la palanca que no se pueden cambiar con el ratón en el lienzo (grosor, longitud total, posición del fulcro, dirección en grados, y el ángulo y la distancia de cada fuerza, que se editan en el lienzo). Al abrir o refrescar la página siempre se empieza en Básico y con el lienzo en blanco.

**✍ Apuntes** (tecla E): escritura y dibujo a mano alzada sobre el lienzo, con cuatro colores, trazo fino o grueso, goma (borra el trazo que tocas), deshacer/rehacer (↶ ↷, Ctrl+Z / Ctrl+Y) y Borrar todo. Es incompatible con Dibujar: activar uno desactiva el otro.

La masa propia de cada polea móvil (0 = polea ideal) se pone en el panel de esa polea al seleccionarla.

Una cuerda se engancha a una polea si termina sobre la polea o sobre su varilla/gancho. Si ya quedó una mano suelta junto a una polea móvil, una carga o el techo, basta con arrastrarla (o tocarla) encima para que la cuerda se enganche y la mano desaparezca.

**Poleas en paralelo**: al seleccionar una polea, «+ En paralelo (mismo bloque)» añade otra polea en el mismo eje, de menor diámetro (en 2D se ven concéntricas, con una placa lateral translúcida). Basta con dibujar la cuerda rodeando el bloque una vez por pasada: cada pasada se asigna sola a una polea distinta del eje, de la pequeña a la grande hacia el extremo libre, para que los tramos no se crucen. Ejemplo «Polipasto con poleas en paralelo: 3 + 3 (VM = 6)».

Colores: las fuerzas (F) en verde; los pesos (P) y las resistencias (R) en rojo. En la palanca, cada resistencia se puede introducir en N o en kg (el valor principal siempre es N, con los kg debajo); la distancia del fulcro al extremo inicial aparece como cota editable bajo la palanca; y las longitudes (en el lienzo y en el panel) se muestran en m, cm o mm según el selector «Unidades de longitud» de su panel (la elección se recuerda).

El ángulo de cada vector de la palanca tiene signo: positivo si gira en sentido antihorario desde la perpendicular a la recta fulcro-punto y negativo en sentido horario (−45° es el simétrico de 45°).

**Abrir un ejercicio desde la dirección**: guarda el fichero (💾 Guardar…) en la carpeta `ejercicios/` del repositorio, junto a `index.html`, por ejemplo `ejercicios/ejercicio3.json`. Después abre `https://maalarconz.github.io/polipastos/ejercicio3` (o `…/polipastos/?ejercicio3`) y se carga solo. La primera forma funciona gracias a `404.html`, que redirige a la segunda. Hay un fichero de muestra: `…/polipastos/ejemplo`.
